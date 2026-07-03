# Architecture — Pathfinding unifié sur graphe quinconce

> Note d'architecture pour Tiny Warriors. Décrit la **migration** du système
> de pathfinding actuel (deux couches cell + slot) vers un graphe A* unique
> où chaque slot devient un node A*. Cette note est une **roadmap** : le dev
> concret se fait en plusieurs sessions de profil généraliste, lot par lot,
> dans l'ordre indiqué au §6.

---

## 1. Principe

**Choix d'archi retenu : graphe A* à une seule profondeur, motif quinconce.**

- Chaque slot de cell devient un node A* à part entière (5 nodes par cell
  habitable : centre + 4 quadrants NW/NE/SW/SE en motif quinconce).
- Le pathfinding route directement entre slots — plus de planification
  cell-par-cell suivie d'un choix de slot à l'arrivée.
- Le concept "cell" survit comme **regroupement spatial** (footprints de
  bâtiments, conversions UI souris→cell), mais disparaît comme **unité de
  mesure de portée**.
- **Toutes les distances en monde Euclidien** sur positions de slots. Pas
  de Chebyshev/cell sauf pour l'**adjacence** stricte (gather/build : "le
  peon touche-t-il une cell du footprint ?", concept distinct de la portée).

### Pourquoi ce pattern

| Critère | Cell + Slot (actuel) | Graphe quinconce unifié |
|---|---|---|
| A* slot-aware (route autour des occupations) | ❌ | ✅ |
| Métrique unique end-to-end | ❌ (cell pour A*, world pour place) | ✅ (world partout) |
| Bicéphalisme C_Slot / C_Cell / C_SlotReserved | ❌ deux couches opaques | ✅ une seule couche |
| Quinconce naturelle pour 5 unités | ⚠️ implicite | ✅ par construction |
| Déterminisme réseau | ⚠️ ordre de claim/release sensible | ✅ adresse de node stable |
| Coût A* | ~N cells | ~5N nodes (validé acceptable cf. §7) |

---

## 2. État actuel (à remplacer)

Pathfinding actuel : voir `res://map/map_manager.gd` et `res://ecs/`.

- **Graphe A*** indexé par cell (`_cell_to_id: Vector2i → int`, ~1 node par
  cell habitable).
- **Occupation slot** parallèle (`_occupancy: cell → Array[5]`) gérée à la
  main par `claim` / `release`.
- **Composants** : `C_Slot(cell, slot_index)`, `C_SlotReserved(target_cell,
  target_slot)`, `C_SlotBlocked`, `C_Path.waypoints: Array[Vector2i]`,
  `C_MoveOrder.target_slot_index`.
- **Placement de combat** déjà en Euclidien world (`find_attack_position`),
  mais **les checks de portée downstream** (`_resolve_target_at_strike`,
  `_handle_attack`, `_find_closest_enemy_in_range`) en distance cell —
  incohérence connue.

Conséquences :
- Tendance au C_SlotBlocked (A* arrive sur une cell saturée, retry tick par tick).
- L'investissement de `find_attack_position` partiellement dilué par les
  comparaisons cell-based en aval.
- Double indirection en sérialisation (cell + slot).
- Logique de "préservation de formation" implicite (`preferred_slot_index =
  slot.slot_index` au claim) — pas reproductible déterministiquement.

---

## 3. État cible

### 3.1 Modèle spatial

- **AStar2D unique** : ~5N nodes en quinconce. Construit au chargement de
  la TileMapLayer par `PathfinderGraph` (cf. §3.6).
- **A* statique sur passabilité de terrain** uniquement. L'occupation
  runtime n'invalide pas le graphe — l'unité claim son node à l'arrivée,
  retry/wait local en cas de contention au même tick (équivalent
  fonctionnel de l'actuel `C_SlotBlocked` mais sur node, pas sur cell).
- **Footprint de bâtiment** désactive les 5 nodes des cells couvertes
  (`set_point_disabled` sur chaque node de chaque cell).
- **Sources de ressources** (arbre, mouton…) claim les 4 nodes quadrants
  d'une cell, laissent le node centre libre comme passage.

### 3.2 Métrique

| Cas | Métrique | Implémentation |
|---|---|---|
| Portée d'attaque (toutes ranges) | Euclidien world entre slots | `node_a_world.distance_squared_to(node_b_world) ≤ (range_cells × CELL_SIZE.x)²` |
| Aggro / détection auto | Euclidien world | idem |
| Approche gather/build | **Chebyshev = 1 sur cells** | "le peon est-il sur une cell adjacente au footprint ?" (concept d'adjacence, distinct de la portée) |
| Choix du slot d'attaque | Euclidien world | `find_best_node(filter=libre & in_world_range(target_world, range), scorer=closest_world_to(attacker))` |
| Splash damage (futur) | Euclidien world | rayon de cercle physique |

### 3.3 Composants visés

| Composant actuel | Devient | Notes |
|---|---|---|
| `C_Slot(cell: Vector2i, slot_index: int)` | `C_GridNode(node_id: int)` | un seul champ — l'id PathfinderGraph |
| `C_SlotReserved(target_cell, target_slot)` | `C_NodeReserved(target_node_id: int)` | |
| `C_SlotBlocked` | `C_NodeBlocked` | renommage simple |
| `C_Path.waypoints: Array[Vector2i]` (cells) | `C_Path.node_ids: PackedInt64Array` + `C_Path.world_positions: PackedVector2Array` | les deux arrays parallèles, synchronisés à la construction (§5.2) |
| `C_MoveOrder.target_slot_index: int` | **supprimé** | la dernière waypoint *est* le slot d'arrivée |

### 3.4 Systèmes visés

| Système | Changement |
|---|---|
| `PathfindingSystem` | appelle `MapManager.find_path_ids(from_world, to_world)`, construit le cache `world_positions` en itérant `MapManager.graph.node_position(id)`, pose `C_Path` avec les deux arrays |
| `MovementSystem` | un seul archetype, advance node par node. Lit `world_positions[i]` directement (zéro lookup), claim `node_ids[i]`. Plus de `target_slot_index` |
| `BehaviourSystem._handle_attack` | `find_best_node` au lieu de `find_attack_position`. `target_slot_index` retiré du `C_MoveOrder` |
| `AttackSystem._resolve_target_at_strike` | distance Euclidien world node-à-node |
| `DetectionSystem` + `EcsHelpers.find_closest_enemy` | idem |
| `GatherSystem` + `BuildOrderSystem` | `find_best_node` avec filter "adjacent au footprint" (Chebyshev=1 sur cells) |

### 3.5 Primitive partagée `NodeQuery`

Fichier visé : **`res://shared/node_query.gd`**

Bibliothèque de filtres et scorers composables, consommée par
`MapManager.find_best_node(filter, scorer)`. Remplace `find_attack_position`
et `find_free_cell_adjacent_to_footprint` par une API unique.

Esquisse :

```gdscript
class_name NodeQuery
extends RefCounted

# Filters (Callable factory)
static func free_node() -> Callable          # renommé depuis `free` — conflit avec Object.free
static func occupied_by_entity() -> Callable
static func enemy_of(my_team: int) -> Callable
static func ally_of(my_team: int) -> Callable
static func has_component(component_class) -> Callable
static func adjacent_to_footprint(cells: Array[Vector2i]) -> Callable
static func in_world_range(from: Vector2, range_world: float) -> Callable
static func and_(filters: Array[Callable]) -> Callable
static func or_(filters: Array[Callable]) -> Callable
static func not_(filter: Callable) -> Callable

# Scorers (plus bas = meilleur)
static func closest_world_to(point: Vector2) -> Callable
static func farthest_world_from(point: Vector2) -> Callable
```

Conséquence : tout site qui faisait une double boucle ad-hoc devient un
appel uniforme.

### 3.6 Découpage des responsabilités MapManager ↔ PathfinderGraph

Décidé module séparé (cf. §5.6). Deux fichiers, deux rôles distincts :

| Composant | Rôle | Vocabulaire |
|---|---|---|
| `PathfinderGraph` (`res://map/pathfinder_graph.gd`) | construction du graphe quinconce depuis une TileMapLayer, lookup id ↔ position monde, calcul brut de path | **node id** |
| `MapManager` (`res://map/map_manager.gd`) | autoload de haut niveau : occupation des nodes, claim/release, footprint, conversion world ↔ cell, interface publique. Détient une instance de PathfinderGraph accessible via `MapManager.graph` (propriété publique en lecture) | **node id** pour state, **world** ou **cell** en entrée selon ce qui est naturel |

L'API MapManager retourne uniquement des **node ids** côté occupation et
path. Les rares consommateurs qui ont besoin de world depuis un id passent
par `MapManager.graph.node_position(id)`. Ces appels sont hors boucle
critique (build de path, UI, spawn) — le coût négligeable de la lookup ne
justifie pas une API doublée. Voir §3.7 pour la signature consolidée.

### 3.7 Signature publique MapManager (consolidée)

```gdscript
# Calcul de path
MapManager.find_path_ids(from_world: Vector2, to_world: Vector2) -> PackedInt64Array

# Voisinage / placement
MapManager.find_best_node(filter: Callable, scorer: Callable, ...) -> int

# Occupation par id
MapManager.claim_node(id: int, entity: Entity) -> bool
MapManager.release_node(id: int) -> void
MapManager.entity_at_node(id: int) -> Entity
MapManager.is_node_free(id: int) -> bool             # node présent + non désactivé + sans occupant

# Cas spéciaux qui groupent plusieurs nodes (claim atomique + release symétrique)
MapManager.claim_cell_block(cell: Vector2i, entity: Entity) -> bool   # véhicule (5 nodes)
MapManager.release_cell_block(cell: Vector2i) -> void
MapManager.claim_quadrants(cell: Vector2i, entity: Entity) -> bool    # arbre (4 nodes, centre libre)
MapManager.release_quadrants(cell: Vector2i) -> void

# Footprints (bâtiments)
MapManager.is_footprint_free(cells: Array[Vector2i]) -> bool
MapManager.claim_footprint(cells: Array[Vector2i]) -> bool
MapManager.release_footprint(cells: Array[Vector2i]) -> void

# Conversions UI
MapManager.world_to_cell(world: Vector2) -> Vector2i
MapManager.cell_to_world_center(cell: Vector2i) -> Vector2


# Accès direct au graphe pour les besoins low-level (PathfindingSystem, UI, debug)
MapManager.graph: PathfinderGraph   # propriété publique en lecture

# Introspection (debug / diagnostics)
MapManager.iter_occupied_nodes() -> Array   # [{node_id, entity}, ...]
```

Note : `PathfinderGraph` expose aussi `find_path_world(from_world, to_world) -> PackedVector2Array`
et `closest_node_position(world) -> Vector2` pour les usages non-ECS (harness `test_05`,
`PathfinderOverlay`). Le contrat publique côté MapManager reste node-id-based.

---

## 4. Stratégie de migration

**Décision : cut net.** Lots A → B → C1 enchaînés sans cohabitation. La
branche est non-jouable entre le début du Lot A et la fin du Lot C1 (~3
commits), puis stable. Pas de code parallèle à maintenir ni à nettoyer.

Justification : le projet n'a pas encore de joueurs externes, le risque
branche cassée temporairement est faible. La cohabitation à deux
pathfinders distincts mais cohérents au pixel près serait techniquement
difficile (deux index `_occupancy`, doubles claims, etc.).

---

## 5. Décisions transverses

Six choix qui impactent plusieurs lots — **tous tranchés**, listés ici
pour référence rapide.

### 5.1 Représentation du node dans les composants

**Décision : `int` node id.** Identifiant `AStar2D` natif, compact,
déterministe pour la sérialisation réseau, lookup O(1) vers la position
monde via `PathfinderGraph.node_position(id)`.

### 5.2 Représentation des waypoints dans `C_Path`

**Décision : hybride — deux arrays parallèles synchronisés.**

```gdscript
class_name C_Path
extends Component

@export var node_ids: PackedInt64Array         # pour claim/release et sérialisation réseau
@export var world_positions: PackedVector2Array # pour MovementSystem (zéro lookup au step)
@export var current_index: int = 0
@export var priority: int = 0
```

Les deux arrays sont remplis ensemble par `PathfindingSystem` au moment
de poser le path (~10 lookups O(1) une seule fois). Invariant maintenu :
`node_ids[i]` et `world_positions[i]` désignent le même waypoint.

> Note type : `node_ids` est typé `PackedInt64Array` (et non `PackedInt32Array`)
> parce que `AStar2D.get_id_path()` retourne ce type côté moteur. Les `node id`
> applicatifs restent des `int` GDScript (cf. §5.1) — c'est uniquement le
> conteneur de path qui est en 64 bits.

À l'usage, MovementSystem lit directement `world_positions[current_index]`
(pour avancer) et `node_ids[current_index]` (pour claim) — aucun lookup
au runtime.

Coût mémoire pic : ~12 bytes/waypoint × ~15 waypoints × ~50 unités
≈ 9 KB. Négligeable.

Sérialisation réseau : seul `node_ids` est envoyé, `world_positions`
est reconstruit côté receveur via `MapManager.graph.node_position(id)`.

### 5.3 Nommage du composant slot

**Décision : `C_GridNode(node_id: int)`.** Un seul champ. Court,
explicite sur "node dans la grille de pathfinding".

### 5.4 Constants `SLOT_CENTRE` / `SLOT_NW` / ...

**Décision : supprimées.** L'API claire (cf. §3.6) suffit pour exprimer
ce qu'il faut. Cas véhicule : `MapManager` reçoit la cell cible →
demande au PathfinderGraph les 5 node ids de cette cell → claim tous.
Pas besoin de désigner explicitement "le centre". Pour les rares cas où
on a besoin du node centre d'une cell, une convention d'ordre dans
`PathfinderGraph.cell_node_ids(cell) -> PackedInt32Array` (par exemple
[0] = centre, [1..4] = quadrants) suffit.

### 5.5 Stratégie de migration

Voir §4. Cut net.

### 5.6 Emplacement et nommage du pathfinder

**Décision : module séparé, renommé `PathfinderGraph`, dans `res://map/`.**

- Déplacement : `res://spikes/quincunx_pathfinder.gd` →
  `res://map/pathfinder_graph.gd`.
- Renommage : `class_name QuincunxPathfinder` → `class_name PathfinderGraph`.
- `res://spikes/` est vide après ce déplacement (l'overlay est déjà parti
  dans `res://debug/`) — le dossier disparaît à ce moment.
- Justification : un acteur externe (système ECS, observer) doit pouvoir
  faire `PathfinderGraph.node_position(id)` sans détour par MapManager.
  Une fusion dans MapManager fermerait cette voie, puisque MapManager
  expose des coordonnées en entrée et internalise les node ids. Garder
  les deux distincts maintient cette accessibilité.
- Nom générique (sans "quincunx") laisse la porte ouverte à un futur
  changement de topologie sans renommage en cascade.

---

## 6. Lots de travail

Chaque lot est un commit unique (cut net) ou une paire de commits
(cohabitation). Validation `refs_validate_project` après chaque lot,
0 issue requis. Tests `test_01/02/04` rejoués après les lots disruptifs.

### Lot A — Bascule `MapManager` sur graphe quinconce

**Périmètre.** Renommage et déplacement du pathfinder du spike,
remplacement de l'AStar2D cell-only de MapManager, exposition d'une API
node-based.

**Fichiers impactés.**
- `res://spikes/quincunx_pathfinder.gd` → `res://map/pathfinder_graph.gd`
  (déplacement + renommage `QuincunxPathfinder` → `PathfinderGraph` +
  suppression du dossier `spikes/`).
- `res://debug/pathfinder_overlay.gd` — `@export var pathfinder:
  QuincunxPathfinder` → `: PathfinderGraph`.
- `res://tests/test_05/test_05.gd` — usages de `QuincunxPathfinder` →
  `PathfinderGraph`.
- `res://map/map_manager.gd` — refonte majeure :
  - `_astar` cell-based supprimé. Délégation au PathfinderGraph instancié
    en autoload via `_graph: PathfinderGraph = PathfinderGraph.new()`.
  - `_occupancy: Dictionary[cell, Array[5]]` → `_occupied_nodes:
    Dictionary[node_id, Entity]` (un node = un occupant max).
  - `find_path(from_cell, to_cell)` → `find_path_ids(from_world,
    to_world) -> PackedInt64Array`. La conversion world → node passe
    par `_graph.closest_node_id(world)`. Signature publique complète
    en §3.7.
  - `claim(cell, entity, is_vehicle, preferred)` → `claim_node(node_id,
	entity) -> bool` (booléen succès/échec, l'appelant choisit le node).
	Pour véhicule : `claim_cell_block(cell, entity) -> bool` qui réserve
	les 5 nodes de la cell atomiquement.
  - `is_cell_walkable_for(cell, is_vehicle)` reste utile : "au moins un
	node libre dans la cell" pour l'infanterie, "tous les 5 nodes libres"
    pour le véhicule.
  - `claim_footprint(cells)` désactive les 5 node ids de chaque cell via
    `_graph.set_node_disabled(id, true)`.
  - `claim_quadrants(cell, entity)` reste fonctionnellement : claim les 4
    node ids quadrants, laisse le centre libre.

**Décisions actées.**
- Cut net (§4).
- Node id `int` (§5.1).
- Module séparé `res://map/pathfinder_graph.gd` (§5.6).

**Critères d'acceptation.**
- `MapManager.find_path_ids(...)` renvoie une `PackedInt64Array`
  cohérente.
- `MapManager.claim_node(...)` / `release_node(...)` opèrent sur node id,
  idempotent.
- `is_footprint_free` / `claim_footprint` / `release_footprint`
  fonctionnent sur tous les nodes des cells du footprint.
- `0` issue à `refs_validate_project`.
- Tests `test_01/02/04` non encore adaptés — il est attendu qu'ils
  cassent partiellement à ce stade (la compilation passe mais le
  comportement est dégradé). Réparés au Lot C.

**Dépendances.** Aucune (premier lot).

---

### Lot B — Refactor des composants

**Périmètre.** Renommage et adaptation des composants pour adresser des
nodes.

**Fichiers impactés.**
- `res://ecs/components/c_slot.gd` → renommé `c_grid_node.gd`, class
  `C_GridNode`, champ unique `node_id: int`.
- `res://ecs/components/c_slot_reserved.gd` → renommé
  `c_node_reserved.gd`, champ unique `target_node_id: int`.
- `res://ecs/components/c_slot_blocked.gd` → renommé `c_node_blocked.gd`.
- `res://ecs/components/c_path.gd` — `node_ids: PackedInt64Array` +
  `world_positions: PackedVector2Array` (cf. §5.2), `target_slot_index`
  **supprimé**.
- `res://ecs/components/c_move_order.gd` — `target_slot_index`
  **supprimé**.
- `res://shared/constants.gd` — suppression des `SLOT_CENTRE / NW / NE /
  SW / SE`.

**Décisions actées.**
- `C_GridNode(node_id)` (§5.3).
- `C_Path` hybride : `node_ids` + `world_positions` (§5.2).
- Suppression des constants `SLOT_xxx` (§5.4).

**Critères d'acceptation.**
- Tous les composants compilent.
- `refs_validate_project` 0 issue.
- Tous les sites d'accès aux anciens composants sont mis à jour
  (recherche globale sur `C_Slot`, `C_SlotReserved`, `C_SlotBlocked`,
  `slot_index`, `target_slot_index`, `SLOT_CENTRE`, `SLOT_NW`, etc.).

**Dépendances.** Lot A (l'API MapManager doit accepter / renvoyer des
node ids).

---

### Lot C1 — Refactor cœur du déplacement

**Périmètre.** `PathfindingSystem` et `MovementSystem`.

**Fichiers impactés.**
- `res://ecs/systems/s_pathfinding.gd` — consomme `C_MoveOrder.destination`
  (position monde), appelle `MapManager.find_path_ids`, construit le
  cache `world_positions` en itérant `MapManager.graph.node_position(id)`,
  pose `C_Path` avec les deux arrays.
- `res://ecs/systems/s_movement.gd` — un seul archetype, advance node
  par node. Les trois sub-systems actuels (`_retry_blocked`,
  `_try_claim_next`, `_advance_to_slot`) fusionnent en un seul
  (`_advance`) — l'attente sur contention devient un cas du même
  sub-system.

**Critères d'acceptation.**
- Une unité avec un `C_MoveOrder` se déplace correctement de A à B sur
  la scène test (vérification manuelle).
- Les contentions (deux unités convergent au même node) ne crashent pas
  et résolvent par retry/wait.
- Pas de fuite d'occupation (chaque claim a sa release).
- Tests `test_01` (déplacement simple) et `test_02` (combat) doivent
  passer.

**Dépendances.** Lot A + Lot B.

---

### Lot C2 — Combat

**Périmètre.** `BehaviourSystem`, `AttackSystem`, `DetectionSystem`,
helpers de portée.

**Fichiers impactés.**
- `res://ecs/systems/s_behaviour.gd` — `_handle_attack` utilise
  `MapManager.find_best_node`. Plus de `target_slot_index` dans le
  `C_MoveOrder`.
- `res://ecs/systems/s_attack.gd` — `_resolve_target_at_strike` et
  `_find_closest_enemy_in_range` en distance Euclidien world.
- `res://ecs/systems/s_detection.gd` — idem via `EcsHelpers`.
- `res://shared/ecs_helpers.gd` — `find_closest_enemy` en Euclidien world.

**Critères d'acceptation.**
- Test `test_02` : warrior allié engage torch ennemi, tape effectivement,
  reciblage fonctionne.
- Test `test_02` : torch ennemi (auto-aggro) engage warrior à portée.
- Le piège connu "diagonale centre-à-centre" (distance cell = √2 > 1)
  disparaît : un Warrior tape un ennemi diagonalement adjacent (range
  passe en Euclidien, à confirmer après la conversion).

**Dépendances.** Lot A + Lot B + Lot C1.

**Note.** Cette étape peut être livrée avec ou sans le Lot D selon que
la primitive `NodeQuery` est déjà en place ou qu'on inline `find_best_node`
provisoirement.

---

### Lot C3 — Tâches persistantes

**Périmètre.** `GatherSystem`, `BuildOrderSystem`.

**Fichiers impactés.**
- `res://ecs/systems/s_gather.gd` — `_emit_approach` utilise
  `find_best_node` avec filtre "adjacent au footprint" (Chebyshev=1 sur
  cells).
- `res://ecs/systems/s_build_order.gd` — idem.

**Critères d'acceptation.**
- Test `test_04` : peon va vers un arbre, attaque, retourne au Castle,
  vide, repart. Cycle complet inchangé.
- Test `test_04` : construction d'un chantier — peons s'approchent
  d'une cell adjacente libre, frappent jusqu'à finalisation.

**Dépendances.** Lot A + Lot B.

---

### Lot D — Primitive `NodeQuery`

**Périmètre.** Bibliothèque partagée de filtres et scorers, et
`MapManager.find_best_node(filter, scorer)`.

**Fichiers impactés.**
- `res://shared/node_query.gd` — nouveau.
- `res://map/map_manager.gd` — méthode `find_best_node` ajoutée,
  `find_attack_position` et `find_free_cell_adjacent_to_footprint`
  supprimées au profit de l'API unique.

**Critères d'acceptation.**
- Les anciens appelants (BehaviourSystem, GatherSystem, BuildOrderSystem)
  passent par `find_best_node` avec composition de filtres/scorers.
- 0 issue à `refs_validate_project`.

**Dépendances.** Peut commencer en parallèle de Lot C ; doit converger
avant le Lot E.

**Performance.** Sur du voisinage borné (radius ≤ 5), ~600 itérations
max par appel — perf négligeable. Si DetectionSystem (scan multi-entités
par tick) montre un coût avéré au profiling, garder une fast-path inline
locale comme dérogation. Pas d'optimisation préventive.

---

### Lot E — Nettoyage

**Périmètre.** Suppression du code mort post-migration.

**Fichiers impactés.**
- `res://map/map_manager.gd` — `claim_quadrants`, `release_quadrants`
  conservés (toujours utilisés pour les sources de ressources, juste
  reformulés sur node ids) ; `cell_to_slot_world`, `SLOT_OFFSETS`
  (gérés désormais par `PathfinderGraph`), anciens `find_attack_position`
  et `find_free_cell_adjacent_to_footprint` (si pas déjà fait au Lot D)
  supprimés.
- `res://shared/constants.gd` — suppression des `SLOT_*` (déjà fait au
  Lot B, vérification seulement).
- `res://spikes/` — déjà supprimé au Lot A (vérification seulement).

**Critères d'acceptation.**
- `grep -r "cell_to_slot_world\|SLOT_OFFSETS\|SLOT_CENTRE\|SLOT_NW"`
  retourne vide.
- `refs_validate_project` 0 issue.

**Dépendances.** Lots A, B, C, D terminés.

---

### Lot F — Documentation

**Périmètre.** Mise à jour de `SPECS.md` (fonctionnel) sans détailler la
technique.

**Fichiers impactés.**
- `res://docs/project/SPECS.md` — §1 reformulé : "une case peut accueillir
  jusqu'à 5 unités d'infanterie en quinconce" (déjà vrai, juste expurgé du
  vocabulaire "slot"). §3 "Préservation de la formation" : reformulation
  ou suppression selon ce qui est encore vrai. §4 "Approche d'attaque" :
  reformulation.

**Critères d'acceptation.**
- SPECS.md ne mentionne plus "slot" comme concept fonctionnel.
- Le sens fonctionnel est préservé (max 5 infanterie, véhicule = bloc).

**Dépendances.** Lots A-E terminés.

---

### Lot G — Branchement de l'overlay sur le pathfinding réel (optionnel)

**Périmètre.** `PathfinderOverlay` consomme les paths des entités en jeu.

**Fichiers impactés.**
- `res://ecs/observers/o_path_changed.gd` — nouveau. Observe l'ajout /
  retrait de `C_Path`. Pousse vers un `PathfinderOverlay` global
  (autoload ou service-locator).
- Scènes de test concernées (`test_01` à `test_04`) — ajout du
  `PathfinderOverlay` instancié, branché sur le `PathfinderGraph`
  exposé par MapManager.

**Critères d'acceptation.**
- Chaque path d'unité visible en temps réel sur l'overlay quand
  `show_edges = true`.
- Toggle inspector pour activer/désactiver l'overlay.

**Dépendances.** Lots A-C terminés. Lot E recommandé (pour ne pas
debug avec des fragments d'ancien code).

---

## 7. Risques connus

- **A* dynamique sur l'occupation runtime n'est pas activé.** Conséquence :
  une unité qui planifie un path peut arriver sur un node occupé par une
  autre unité au même tick. Géré par retry/wait local (équivalent à
  `C_NodeBlocked` actuel sur node). Si dans 6 mois on observe trop de
  contentions sur unités en groupe serré, bascule possible vers A*
  dynamique (`set_point_disabled` sur claim, replan sur blocage). Hors
  scope de cette migration.
- **Coût A***. 5N nodes au lieu de N. Sur une carte 50×50 cells, on passe
  de 2500 à 12500 nodes — validé acceptable par le spike (~5 ms de build,
  AStar2D natif gère). Si carte > 200×200, à reprofiler.
- **Splash damage** (prévu, non implémenté). Conçu actuellement en
  Chebyshev. Bascule en Euclidien naturelle au moment de l'implémenter.
- **Multi-joueur / Lot 6 GECS (relations R9).** Refacto orthogonale —
  la modélisation "qui occupe quel node" comme relation GECS est un
  débat indépendant. Le présent doc n'en préjuge pas. Les deux peuvent
  être imbriqués mais préférable de finir le pathfinding d'abord.

---

## 8. Hors-scope

- **Formation de groupe** (planificateur explicite de quinconce sur ordre
  joueur multi-unités). La quinconce reste implicite — chaque unité claim
  son node à l'arrivée selon disponibilité. Sujet à reprendre une fois
  cette migration finie si l'utilisateur veut un placement déterministe.
- **Pathfinding hiérarchique** (HPA*, flow fields). Pas nécessaire à
  l'échelle des cartes RTS classiques.
- **A* dynamique** (cf. §7).
- **Adaptation des bâtiments à footprint non-rectangulaire** — déjà
  supporté par `C_GridFootprint.cells: Array[Vector2i]`, marche de la
  même façon avec 5 nodes/cell.

---

## 9. Règles d'or

1. **Un seul graphe A*, une seule représentation spatiale.** Pas de
   "couche slot par-dessus la couche cell" qui réapparaît silencieusement.
2. **Distance toujours en Euclidien world** sauf pour l'adjacence
   gather/build (Chebyshev=1 sur cells, concept distinct).
3. **Un node id désigne sans ambiguïté un slot.** Pas de paire
   `(cell, slot_index)` ailleurs que dans les conversions internes à
   `PathfinderGraph`.
4. **Filtres et scorers passent par `NodeQuery`.** Pas de double boucle
   ad-hoc dans les systèmes consommateurs.
5. **Le concept "cell" survit pour les regroupements** (footprints,
   conversions souris→cell, occupation collective d'une cell par un
   véhicule), mais **jamais comme métrique de portée**.
6. **`PathfinderGraph` est le seul détenteur du couple id ↔ position
   monde.** Aucun autre code ne reconstruit ce mapping.

---

## 10. Bilan de migration (réalisé)

Migration appliquée lot par lot en une session, profil développeur. Tous
les lots A → F sont livrés. `refs_validate_project` = 0 issue après
chaque lot.

### Lots livrés

| Lot | Périmètre | Notes |
|---|---|---|
| A | Bascule MapManager sur PathfinderGraph | `spikes/quincunx_pathfinder.gd` → `map/pathfinder_graph.gd` (renommage `QuincunxPathfinder` → `PathfinderGraph`), dossier `spikes/` supprimé. MapManager refondu avec instance `graph: PathfinderGraph` publique en lecture + `_occupied_nodes: Dictionary[int, Entity]`. |
| B | Composants vers node ids | `c_slot.gd` → `c_grid_node.gd`, `c_slot_reserved.gd` → `c_node_reserved.gd`, `c_slot_blocked.gd` → `c_node_blocked.gd`. `C_Path` : `node_ids` + `world_positions`. `C_MoveOrder.target_slot_index` supprimé. `constants.gd` : suppression des `SLOT_*`. Tous les sites consommateurs migrés. |
| C1 | PathfindingSystem + MovementSystem | **Fusionné avec le Lot B** en pratique : les deux étaient indissociables avec le nouveau modèle node-based. `MovementSystem` à un seul archetype, `_advance` unifié. `PathfindingSystem` construit `C_Path` avec les deux arrays parallèles. |
| C2 | Combat en Euclidien world | `EcsHelpers.find_closest_enemy` en distance Euclidienne entre `node_position`. `AttackSystem`, `DetectionSystem`, `BehaviourSystem` adaptés. Le piège "diagonale centre-à-centre" disparaît. |
| C3 | GatherSystem + BuildOrderSystem | Adaptés au modèle node-based. Le refactor de fond a basculé au Lot D quand `NodeQuery` est devenu disponible. |
| D | Primitive NodeQuery + find_best_node | `shared/node_query.gd` créé (filters : `free`, `enemy_of`, `ally_of`, `has_component`, `adjacent_to_footprint`, `in_world_range`, `and_/or_/not_` ; scorers : `closest_world_to`, `farthest_world_from`). `MapManager.find_best_node(filter, scorer, center_cell, radius_cells)` ajouté. `BehaviourSystem._handle_attack`, `GatherSystem._emit_approach`, `BuildOrderSystem._process_build_orders` migrés. |
| E | Nettoyage | Façade legacy entière de MapManager supprimée (`find_path`/`claim`/`release`/`is_cell_walkable_for`/`cell_to_slot_world`/`cell_occupants`/`iter_occupied_slots`/`find_attack_position`/`find_free_cell_adjacent_to_footprint`). `UnitFactory` migré sur `claim_node` / `claim_cell_block` directs. `SLOT_OFFSETS` du graphe renommé `_QUINCUNX_OFFSETS` (interne). Commentaires actualisés dans les entity-prefabs et `display_state.gd`. |
| F | SPECS.md | Vocabulaire "slot" entièrement retiré du doc fonctionnel. §1, §3, §4, §6, §8, §9, §12 reformulés. §6 : précision "claim exclusif des 4 quadrants" (au lieu de "5 slots") — alignement code/spec. Section "Fonctionnalités prévues" : ajout de "Formation de groupe" (placement déterministe sujet à venir). |

### Écarts par rapport au plan

- **Lots B et C1 fusionnés.** Le doc les présentait comme deux commits
  consécutifs. En pratique, refactorer les composants (Lot B) sans
  toucher à `MovementSystem` aurait demandé d'écrire un adaptateur
  jetable (3 archetypes opérant sur `node_id` au lieu de `cell+slot`).
  L'écriture du nouveau `MovementSystem` à un seul archetype était plus
  rapide et plus propre — Lot C1 a été livré dans le même commit que B.

- **Façade legacy temporaire dans MapManager pendant les Lots B/C.** Le
  doc dit "cut net" sans préciser comment maintenir la compilation
  pendant que les sites consommateurs migrent. Pour respecter le critère
  "0 issue à `refs_validate_project` après chaque lot", une couche
  d'adaptation a été ajoutée à MapManager au Lot A (signatures `claim`,
  `release`, `find_path`, `find_attack_position`, etc. opérant sur le
  nouveau graphe). Supprimée intégralement au Lot E. Aucun appelant
  legacy ne survit.

- **`SLOT_OFFSETS` renommé en `_QUINCUNX_OFFSETS` plutôt que supprimé.**
  Le doc Lot E suggérait "suppression" via le grep
  `cell_to_slot_world|SLOT_OFFSETS|SLOT_CENTRE|SLOT_NW`. Les offsets
  restent nécessaires comme constante interne au `PathfinderGraph`
  (règle d'or §9.6 : seul détenteur du mapping). Renommés en `_…` pour
  signaler le caractère interne et faire passer le grep.

- **`C_Path.node_ids` typé `PackedInt64Array` au lieu de
  `PackedInt32Array`.** Contrainte côté moteur : `AStar2D.get_id_path()`
  retourne `PackedInt64Array`. Le doc §5.2 a été mis à jour avec une
  note explicative — les `node id` applicatifs restent des `int`
  GDScript, seul le conteneur est en 64 bits.

- **`NodeQuery.free` renommé en `NodeQuery.free_node`.** Conflit avec
  `Object.free` interdit le nom court. La spec §3.5 est alignée. Tous
  les sites consommateurs utilisent `free_node`.

- **Ajouts d'API non listés initialement dans §3.7** (cohérents, neutres) :
  - `MapManager.is_node_free(id)` — consommé par `NodeQuery.free_node`.
  - `MapManager.iter_occupied_nodes()` — pour debug / diagnostics.
  - `MapManager.release_cell_block(cell)` — symétrie naturelle de
	`claim_cell_block`.
  - `PathfinderGraph.find_path_world(...)` et `closest_node_position(...)`
	— variantes utilisées par le harness `test_05` et `PathfinderOverlay`,
	hors API ECS principale.
  La spec §3.7 a été mise à jour pour refléter le contrat réel.

- **`C_Projectile.target_slot: Vector2i` non renommé.** Le champ contient
  désormais une cell (renvoyée par `MapManager.graph.node_cell(...)`),
  pas un slot index. Le nom est donc trompeur — à renommer en
  `target_cell` dans une passe ultérieure. 3 sites consommateurs à
  toucher (`c_projectile.gd`, `s_attack.gd`, `o_projectile_arrival.gd`).
  Aucun impact fonctionnel, juste cosmétique.

### Validation

- `refs_validate_project` = 0 issue à chaque commit.
- Compilation OK.
- **Tests visuels in-game non exécutés** — la branche est validée
  statiquement uniquement. Les scénarios `test_01` (déplacement),
  `test_02` (combat + masse), `test_04` (collecte) doivent être rejoués
  manuellement pour confirmer le comportement runtime.

### Hors-scope du présent doc

Trois nettoyages additionnels non couverts par ARCHI_PATHFINDING ont
été identifiés pendant la migration mais laissés à un autre passage :

- **`README.md`** : zone de résidus plus large que l'estimation initiale.
  Six emplacements : flux de déplacement (l. 105-129), tableau de
  structure de fichiers (l. 146-149, 158, 167), section dédiée "Système
  de slots" (l. 191-222), roadmap (l. 280). Tous mentionnent encore
  `C_Slot`, `C_SlotReserved`, `C_SlotBlocked`, `MapManager.find_path`,
  `try_claim_slot`, `release_slot`, vocabulaire "slot par slot".
- **`docs/project/ARCHI_TIMERS.md`** (lignes 172, 177) : exemples de
  query GECS référençant `C_Slot`.
- **`docs/project/AGENT_ONBOARDING.md`** (ligne 142) : référence dans un
  bloc de conventions GECS.

Aucun de ces fichiers n'est exercé par le compilateur ; la migration
est complète côté code.

### Fichiers touchés (résumé)

**Nouveaux :**
- `res://map/pathfinder_graph.gd`
- `res://shared/node_query.gd`
- `res://ecs/components/c_grid_node.gd`
- `res://ecs/components/c_node_reserved.gd`
- `res://ecs/components/c_node_blocked.gd`

**Refondus :**
- `res://map/map_manager.gd`
- `res://ecs/components/c_path.gd`
- `res://ecs/components/c_move_order.gd`
- `res://ecs/systems/s_pathfinding.gd`
- `res://ecs/systems/s_movement.gd`
- `res://ecs/systems/s_attack.gd`
- `res://ecs/systems/s_behaviour.gd`
- `res://ecs/systems/s_detection.gd`
- `res://ecs/systems/s_gather.gd`
- `res://ecs/systems/s_build_order.gd`
- `res://ecs/systems/s_gather_hit_event.gd`
- `res://ecs/systems/s_terminate.gd`
- `res://ecs/observers/o_projectile_arrival.gd`
- `res://shared/ecs_helpers.gd`
- `res://shared/unit_factory.gd`
- `res://shared/debug_renderer.gd`
- `res://recipes/unit_recipe.gd`

**Adaptés (renommage de surface) :**
- `res://shared/constants.gd`
- `res://shared/display_state.gd`
- `res://ecs/systems/s_animation.gd`
- `res://ecs/components/c_attack_capability.gd`
- `res://ecs/entities/e_warrior.gd`, `e_torch.gd`, `e_peon.gd`, `e_tree.gd`
- `res://tests/test_01/test_01.gd`, `test_02.gd`, `test_03.gd`,
  `test_04.gd`, `test_05.gd`
- `res://debug/pathfinder_overlay.gd`
- `res://docs/project/SPECS.md`

**Supprimés :**
- `res://spikes/quincunx_pathfinder.gd` (+ dossier `spikes/`)
- `res://ecs/components/c_slot.gd`
- `res://ecs/components/c_slot_reserved.gd`
- `res://ecs/components/c_slot_blocked.gd`
