# Grille isométrique comme source de vérité spatiale — Spec technique

> **Statut : DRAFT — décision en suspens.** Ce document explore un refactor
> structurel de la couche spatiale (`res://map/`) qui n'a pas encore été acté.
> Il décrit l'architecture cible, l'impact mesuré sur le code existant et un
> phasage de migration. Reprise à tête reposée avant arbitrage.
>
> Périmètre : remplacer la représentation interne du graphe de pathfinding
> (5 nodes synthétiques par cell carrée 64×64 + connexions inter-cells codées
> à la main) par une **grille isométrique native** matérialisée par un
> `TileMapLayer` iso. La grille iso devient la **source de vérité spatiale
> unique** pour les slots de pathfinding. L'API publique node-id-based
> (`MapManager.*`, `MapManager.graph.*`, composants `C_GridNode`/`C_Path`/…)
> est **intégralement préservée**. Le wire (`node_id: int`) ne change pas.
> Les assets, le rendu et le Y-sort ne changent pas.
>
> Complète :
> - `ARCHITECTURE.md §3` (modèle spatial actuel).
> - `ARCHI_PATHFINDING.md` + `ARCHI_PATHFINDING_STAB.md` (historique du modèle quinconce).
> - `CLAIMS_REGISTRY.md` + `CLAIMS_REGISTRY_PHASE2.md` (claims node-id-based — orthogonal au refactor).
> - `FLOW_FIELD.md` (bascule recommandée **avant** son implémentation — cf. §8.3).

---

## 1. Objectif

### 1.1 Constat

Le `PathfinderGraph` actuel (`res://map/pathfinder_graph.gd`) plaque une
structure quinconce **synthétique** par-dessus une `TileMapLayer` carrée :

- 5 nodes A* sont créés par cell habitable, positionnés à des offsets
  fractionnaires `(0.25, 0.5, 0.75)` × `CELL_SIZE`.
- Les arêtes inter-cells sont codées à la main dans 4 blocs de
  `_astar.connect_points` (voisins NW/NE/SW/SE, ~70 lignes — cf.
  `pathfinder_graph.gd:86-126`), incluant des connexions commentées qui
  trahissent une topologie pas parfaitement réglée.
- Le concept de "slot" n'a pas de représentation propre dans l'éditeur
  Godot : tout est reconstruit en runtime à partir de la TileMapLayer
  carrée.

Cette structure fonctionne mais elle **paye en code maison ce qui existe
nativement en Godot** : une grille iso est exactement une quinconce
géométrique projetée. Une `TileMapLayer` avec `tile_shape = 1` (iso) gère
nativement le voisinage, les conversions monde↔grille, la sérialisation,
les custom data par tile et la visualisation éditeur.

### 1.2 Cible

Faire du `TileMapLayer` iso (présent dans `test_09.tscn` sous le nom
`IsometricMap`) la **source de vérité spatiale unique** :

- 1 cell iso = 1 slot = 1 node A*.
- Le `TileSet` iso porte des custom data layers `blocked`, `cost`, `type`
  (éditables à la peinture en éditeur).
- L'`AStar2D` devient un **cache runtime** reconstruit au démarrage depuis
  la `TileMapLayer` iso.
- La cell carrée 64×64 (`Constants.CELL_SIZE`) **survit comme abstraction
  logique** pour les regroupements (footprints, conversion souris
  cell-based, rayon Chebyshev). Une cell carrée projette vers 5 cells iso
  via une bijection géométrique stable.
- L'API publique de `MapManager` et `PathfinderGraph` reste identique.

### 1.3 Non-objectifs

- **Aucune refonte du rendu, des assets ou du Y-sort.** Les sprites
  Tiny Swords restent top-down ; la grille iso est purement une structure
  de données spatiale, invisible au joueur en gameplay normal (visible en
  debug uniquement).
- **Aucune modification du wire** (`node_id: int` reste l'unité d'échange,
  cf. [[project-intent-node-id-wire]]).
- **Aucune modification des composants ECS** (`C_GridNode.node_id`,
  `C_Path.node_ids`, etc.) ni de leur sémantique.
- **Aucune modification du pipeline d'entrée** (InputManager, EventRouter,
  ClientGateway, Sequencer).
- **Aucune modification du registre de claims** (`_node_claims`,
  `_entity_claims` — cf. `CLAIMS_REGISTRY.md`).

---

## 2. État de référence

### 2.1 Acquis (déjà en place)

| Brique | Statut | Source |
|---|---|---|
| API publique node-id-based (`MapManager.*`) | ✓ | `REFACTOR_MAP_MANAGER.md` |
| `PathfinderGraph` unique détenteur du mapping `id ↔ position` | ✓ | `ARCHI_PATHFINDING.md` §9.6 |
| Registre de claims node-id-based | ✓ | `CLAIMS_REGISTRY.md` |
| Convention wire `node_id: int` / `cell: Vector2i` | ✓ | `INPUT_PIPELINE.md` §3.1 |
| `TileMapLayer` iso présent dans `test_09.tscn` (`IsometricMap`) | ✓ | scène test_09 |
| `TileSet` iso configuré (`tile_shape = 1`, `tile_size = (32, 32)`) | ✓ | sub_resource `TileSet_hmyrr` de `test_09.tscn` |
| Cell carrée 64×64 comme unité logique de regroupement (footprint, cell véhicule, quadrants arbre) | ✓ | `Constants.CELL_SIZE` |

### 2.2 Bijection cell carrée ↔ cells iso

Les 5 offsets quinconce actuels (`_QUINCUNX_OFFSETS` dans
`pathfinder_graph.gd:18-25`) :

| Index | Rôle | Offset (fraction CELL_SIZE) | Position monde (cell `(0,0)`, CELL_SIZE=64) |
|---|---|---|---|
| 0 | centre | `(0.5, 0.5)` | `(32, 32)` |
| 1 | NW | `(0.25, 0.25)` | `(16, 16)` |
| 2 | NE | `(0.75, 0.25)` | `(48, 16)` |
| 3 | SW | `(0.25, 0.75)` | `(16, 48)` |
| 4 | SE | `(0.75, 0.75)` | `(48, 48)` |

Ces 5 positions forment un motif géométrique `+` qui coïncide avec les
centres de 5 cells iso d'une `TileMapLayer` iso `tile_size = (32, 32)`
correctement alignée. **C'est exactement ce que montre l'image de
validation** (cell verte 64×64 + diagonales orange dessinant les 5
losanges iso correspondants).

Une bijection canonique est donc à fournir comme helper du
`PathfinderGraph` :

```gdscript
func square_cell_to_iso_cells(sq: Vector2i) -> PackedVector2iArray:
    ## Retourne les 5 cells iso correspondant aux 5 slots quinconce
    ## d'une cell carrée. Ordre garanti : [centre, NW, NE, SW, SE].

func iso_cell_to_square_cell(iso: Vector2i) -> Vector2i:
    ## Inverse : retourne la cell carrée qui contient ce slot iso.
```

La formule exacte de la bijection (transformation affine entre coords
carrées et coords iso natives de `TileMapLayer.local_to_map`) sera
arrêtée à l'étape 1 du phasage en fonction de l'origine du TileMapLayer
iso retenue. **Décision géométrique reportée** car indifférente à la
forme de l'API publique.

### 2.3 Écart à combler

| Manque | Effort estimé |
|---|---|
| Helpers `square_cell_to_iso_cells` / `iso_cell_to_square_cell` | Faible (~10 lignes arithmétiques) |
| Builder iso parallèle : `PathfinderGraph.build_from_iso(layer)` | Moyen (~30 lignes — bien plus court que l'actuel) |
| Custom data layers `blocked`/`cost`/`type` sur le TileSet iso | Faible (édition `.tres`) |
| Module `res://map/slot_grid.gd` encapsulant l'accès iso (lecture custom data, voisinage) | Moyen (~80 lignes) |
| Refonte `MapManagerCore.world_to_cell` / conversions souris | Faible (déjà cell-carrée-based, inchangé) |
| Bascule scènes test (`test_01..09`) sur `MapManager.install(iso_layer)` | Moyen (~10 lignes par scène × 9) |
| Adaptation `FlowField` (cf. `FLOW_FIELD.md`) vers buffer iso indexé | Moyen — **à faire avant FLOW_FIELD ou en remplacement** |
| Documentation : nouveau ARCHI_ISO_SLOT_GRID, refonte ARCHITECTURE §3, archivage ARCHI_PATHFINDING* | Moyen |

---

## 3. Décisions de design

### D1 — Le TileMapLayer iso est la source de vérité statique ; l'AStar2D est un cache runtime

**Source de vérité statique** (peinte en éditeur, sérialisée dans la
scène) :

- Existence d'un slot : présence d'une tile dans le `TileMapLayer` iso.
- Statut bloqué : custom data `blocked: bool` du TileSet (ou absence de
  tile pour les zones impassables — convention à arrêter).
- Coût de traversée : custom data `cost: int`.
- Type de terrain : custom data `type: enum`.

**Cache runtime** (reconstruit au `MapManager.install`) :

- `AStar2D._points` : 1 point par cell iso non-bloquée.
- `AStar2D._connections` : voisinage iso natif via
  `TileMapLayer.get_surrounding_cells(iso)`.
- Mapping `node_id ↔ iso_cell` et `node_id ↔ world` cachés dans
  `PathfinderGraph` (idem aujourd'hui pour `node_position(id)` /
  `node_cell(id)`).

**Justification** : la sérialisation native via `.tscn` rend la carte
spatiale éditable, versionnable et review-able sans code. Le cache
runtime conserve les performances A* de l'implémentation actuelle.

### D2 — API publique préservée intégralement

Aucune signature de `MapManager.*` ne change. La règle d'or `ARCHITECTURE.md
§3.6` "Un seul graphe A*, une seule représentation spatiale" reste valide
— la nature de cette représentation change, pas son interface. Conséquence
directe : **0 modification dans ECS systems, sequencer, EventRouter,
ClientGateway, composants gameplay, recettes, factories, observers**.

API préservée (extraits — cf. `ARCHITECTURE.md §3.1` et `§3.2` pour la
liste complète) :

```gdscript
# Inchangé — implémentation interne réécrite
MapManager.claim_node(id: int, entity: Entity) -> bool
MapManager.find_path_ids(from_world: Vector2, to_world: Vector2) -> PackedInt64Array
MapManager.find_best_node(filter, scorer, center_cell: Vector2i, radius_cells: int) -> int
MapManager.is_footprint_free(cells: Array[Vector2i]) -> bool
MapManager.claim_cell_block(cell: Vector2i, entity: Entity) -> bool
MapManager.claim_quadrants(cell: Vector2i, entity: Entity) -> bool
MapManager.world_to_cell(pos: Vector2) -> Vector2i
MapManager.cell_to_world_center(cell: Vector2i) -> Vector2

MapManager.graph.node_position(id: int) -> Vector2
MapManager.graph.closest_node_id(world: Vector2) -> int
MapManager.graph.cell_node_ids(cell: Vector2i) -> PackedInt32Array   # toujours 5 ids
MapManager.graph.has_node(id) -> bool
MapManager.graph.is_node_disabled(id) -> bool
```

### D3 — La cell carrée 64×64 survit comme abstraction logique

Elle reste l'unité naturelle pour :
- Footprints bâtiments (`Array[Vector2i]` cells carrées contiguës).
- Conversion souris (`world_to_cell` / `cell_to_world_center`).
- Rayon Chebyshev de `find_best_node`.
- Sémantiques de regroupement : véhicule occupe les 5 slots d'une cell ;
  arbre claim 4 quadrants en laissant le centre passable.

**`Constants.CELL_SIZE = (64, 64)` et `Constants.MAX_UNITS_PER_CELL = 5`
restent inchangés.** Ces constantes ne référencent plus directement la
structure du graphe mais expriment l'abstraction logique qui projette
1:5 vers la grille iso.

### D4 — Bijection géométrique stable et testable

`square_cell_to_iso_cells(sq)` doit garantir :
1. Toujours retourner 5 cells iso dans l'ordre `[centre, NW, NE, SW, SE]`.
2. Pour deux cells carrées adjacentes `sq1` et `sq2`, les cells iso
   retournées doivent être **disjointes** (pas de partage géographique —
   le quinconce actuel n'a aucun partage non plus, cf. positions monde
   en §2.2 : NE de `(0,0)` à `(48,16)` et NW de `(1,0)` à `(80,16)` sont
   distinctes).
3. La transformation inverse `iso_cell_to_square_cell(square_cell_to_iso_cells(sq)[k])`
   doit redonner `sq` pour `k ∈ {0..4}`.

Test unitaire ad-hoc à fournir à l'étape 1.

### D5 — Lookup spatial O(1)

`PathfinderGraph.closest_node_id(world)` passe de
`_astar.get_closest_point(world)` (O(log n) ou O(n) selon impl) à
`iso_layer.local_to_map(iso_layer.to_local(world))` (O(1)) + lookup
`iso_cell → node_id`.

Concrètement, dans `EventRouter` chaque clic gauche/droit déclenche un
`closest_node_id(world)` pour qualifier l'Intent. Le gain est net même
sur petites cartes, et critique pour les cartes futures.

À conserver toutefois en repli : un `closest_node_id_brute(world)` qui
itère tous les nodes en cas de zone hors grille (le `local_to_map`
renverra une cell iso hors graphe — fallback : node libre le plus proche
en distance Euclidienne).

### D6 — Custom data layers du TileSet iso

Trois custom data initiales (extensibles) :

| Nom | Type | Sémantique | Édition |
|---|---|---|---|
| `blocked` | `bool` | Slot intrinsèquement impassable (eau, falaise) | Peint en éditeur, statique |
| `cost` | `int` | Coût de traversée (1 par défaut, >1 = terrain difficile) | Peint en éditeur, statique. Exploité par Dijkstra V2+ (cf. `FLOW_FIELD.md §8`) |
| `type` | `int` (enum) | `GROUND` / `ROAD` / `FOREST` / `WATER` / `CLIFF` | Peint en éditeur, statique. Référence pour règles de gameplay (vitesse, gather, vision) |

L'occupation dynamique (claims runtime) **reste hors des custom data**
— elle vit dans `_node_claims` / `_entity_claims` de `MapManagerCore`,
inchangé. Justification : les custom data Godot ne sont pas conçues pour
des mutations à chaque tick.

Le footprint bâtiment (`claim_footprint` → `set_node_disabled`) reste
porté par `AStar2D.is_point_disabled`, **pas** par mutation du custom data
`blocked`. Justification : `blocked` reste la propriété statique
"terrain" ; les bâtiments sont une couche d'occupation par-dessus, qui
doit pouvoir être posée et retirée sans toucher la donnée statique. La
fonction `MapManager.graph.is_node_disabled(id)` agrège déjà les deux :
"je suis bloqué si je suis intrinsèquement bloqué OU si un footprint me
recouvre".

### D7 — Voisinage iso natif

`PathfinderGraph` connecte les nodes en itérant les cells iso et en
appelant `TileMapLayer.get_surrounding_cells(iso)` (Godot iso natif :
retourne les 4 voisins iso adjacents). Optionnellement, voisinage 8
points (les 4 voisins "intercardinaux iso") via lookup explicite.

Coût en lignes de code par rapport au builder quinconce actuel
(`pathfinder_graph.gd:86-126`) :

| Tâche | Actuel | Cible iso |
|---|---|---|
| Création des nodes | ~12 lignes (boucle 5 offsets) | ~8 lignes (boucle TileMapLayer cells) |
| Connexion topologique | ~75 lignes (4 blocs inter-cells manuels) | ~10 lignes (boucle `get_surrounding_cells`) |
| Total builder | ~120 lignes | ~30 lignes |

### D8 — FlowField stocké en buffer iso indexé

Si `FLOW_FIELD.md` est implémenté **après** ce refactor :
- `FlowField.costs` devient un `PackedInt32Array` indexé par
  `iso_y * iso_width + iso_x` (au lieu d'un `Dictionary[node_id, int]`).
- `compute_flow_field_to(target_id)` : BFS direct sur la grille iso, accès
  voisins en O(1) via offsets (sans passer par `AStar.get_point_connections`).
- Le `FlowField` Resource reste publiable et observable (consumer
  counting, attach/detach inchangés — cf. `FLOW_FIELD.md §D3`).
- Bonus : visualisation debug "gratuite" en peignant un `TileMapLayer`
  jumeau en runtime (overlay coût par cell iso).

Ordre de grandeur attendu : 3-5× plus rapide que la version Dictionary,
empreinte mémoire ~10-15 ko pour test_09.

### D9 — Migration en 6 étapes avec rollback

Le refactor n'est pas big-bang. Chaque étape est livrable indépendamment
et revertible. Détail en §5.

---

## 4. Surfaces nouvelles et modifiées

### 4.1 Nouveaux fichiers

#### `res://map/slot_grid.gd` (nouveau module)

Encapsule l'accès au `TileMapLayer` iso et son TileSet. Évite la
contamination de `PathfinderGraph` par les détails Godot iso.

```gdscript
class_name SlotGrid
extends RefCounted

## Accesseur iso : lecture custom data + voisinage + conversions iso↔world.
## Détenu par MapManagerCore, transmis à PathfinderGraph au build.

var _layer: TileMapLayer = null

func _init(layer: TileMapLayer) -> void:
    _layer = layer

func has_cell(iso: Vector2i) -> bool
func is_blocked(iso: Vector2i) -> bool          # via custom data
func get_cost(iso: Vector2i) -> int             # via custom data
func get_type(iso: Vector2i) -> int             # via custom data (enum)

func iso_to_world(iso: Vector2i) -> Vector2     # via local_to_map inverse
func world_to_iso(world: Vector2) -> Vector2i   # local_to_map

func get_surrounding_cells(iso: Vector2i) -> Array[Vector2i]
func iter_used_cells() -> Array[Vector2i]
```

#### `res://map/iso_terrain_type.gd` (enum partagé)

```gdscript
class_name IsoTerrainType

enum {
    GROUND = 0,
    ROAD,
    FOREST,
    WATER,
    CLIFF,
}
```

### 4.2 Modifications

#### `res://map/pathfinder_graph.gd` — réécriture du builder

- `build_graph(tilemap: TileMapLayer)` devient `build_graph(slot_grid: SlotGrid)`.
  - Phase 1 (création des nodes) : itère `slot_grid.iter_used_cells()`,
    ajoute un `AStar2D` point par cell iso non-bloquée.
  - Phase 2 (connexions) : pour chaque cell iso, itère
    `slot_grid.get_surrounding_cells(iso)` et appelle `connect_points`.
  - Suppression de tous les `_QUINCUNX_OFFSETS` et des 4 blocs de
    connexions inter-cells codées à la main.
- Ajout de `square_cell_to_iso_cells(sq: Vector2i) -> PackedVector2iArray`.
- Ajout de `iso_cell_to_square_cell(iso: Vector2i) -> Vector2i`.
- `cell_node_ids(cell: Vector2i)` (API publique préservée) → reimplémenté
  via `square_cell_to_iso_cells(cell)` + lookup `iso_cell → node_id`.
- `closest_node_id(world: Vector2)` → utilise `slot_grid.world_to_iso(world)`
  d'abord ; fallback `_astar.get_closest_point` si la cell iso n'est pas
  dans le graphe.

Estimation : passe d'environ 280 lignes à ~150-180 lignes, structure plus
linéaire.

#### `res://map/map_manager_core.gd` — câblage SlotGrid

- `build_from_tilemaplayers(ref: TileMapLayer)` devient
  `build_from_iso(iso_layer: TileMapLayer)`.
- Instancie un `SlotGrid` à partir du TileMapLayer iso et le passe au
  `PathfinderGraph.build_graph`.
- `world_to_cell` / `cell_to_world_center` (conversion souris cell carrée
  64×64) : **inchangés**.
- `claim_cell_block` / `claim_quadrants` / `is_footprint_free` /
  `claim_footprint` / `release_footprint` : **signatures inchangées**.
  Implémentation interne passe par `graph.cell_node_ids(cell)` qui agit
  désormais via la bijection — donc indistinct pour l'appelant.

#### `res://map/map_manager.gd` (façade statique)

- `install(layer)` : signature inchangée mais sémantique = "le layer
  passé est désormais le TileMapLayer **iso**, pas le carré".
- Aucune méthode publique modifiée.

#### Scènes test (`test_01..09`)

Chaque scène doit basculer son `MapManager.install(...)` vers le
TileMapLayer iso. Le TileMapLayer carré reste comme rendu décoratif du
sol (cf. §6.5).

Liste : `test_01.gd`, `test_02.gd`, `test_03.gd`, `test_04.gd`,
`test_05.gd`, `test_07.gd`, `test_08.gd`, `test_09.gd`. (`test_06` n'utilise
pas la map, le grep ne le sort pas comme call site direct
`MapManager.install`.)

#### `res://debug/pathfinder_overlay.gd`

Pas de changement de signature consommée — `iter_node_positions()` et
`iter_edges_world()` restent valides. Le motif visuel des nodes change
(losanges iso plutôt que quinconce 5 par cell) mais le code de dessin
reste indifférent.

### 4.3 Non-modifiés (confirmation par grep)

| Surface | Justification |
|---|---|
| `res://ecs/systems/*.gd` | Tous parlent en `node_id` ou en `world`, jamais en représentation interne du graphe. |
| `res://ecs/components/*.gd` (`C_GridNode`, `C_Path`, `C_NodeReserved`, `C_NodeBlocked`, `C_GridFootprint`) | Wire-format gameplay préservé. |
| `res://ecs/observers/*.gd` | Idem. |
| `res://sequencer/local_sequencer.gd` | `_translate_*` consomment `MapManager.graph.closest_node_id` et `node_position` — signatures préservées. |
| `res://input/event_router.gd` | Convertit world → node_id via `MapManager.graph.closest_node_id` — signature préservée (et désormais O(1) — cf. D5). |
| `res://client/intent/*.gd`, `res://client/placement/placement_controller.gd`, `res://client/spawn/unit_spawn_controller.gd` | Inchangés. |
| `res://shared/unit_factory.gd`, `res://recipes/unit_recipe.gd`, `res://shared/node_query.gd`, `res://shared/ecs_helpers.gd` | Consommateurs de `cell_node_ids` et `find_best_node` — signatures préservées. |
| `res://shared/constants.gd` | `CELL_SIZE` et `MAX_UNITS_PER_CELL` inchangés. |
| Wire (`MoveIntent`, `AttackIntent`, `GatherIntent`, `BuildIntent`, `AssignBuildersIntent`, `RecruitIntent`, `CancelIntent`) | `node_id: int`, `Vector2i cell`, `entity_id: int` — aucun changement. |

---

## 5. Plan d'implémentation séquencé

### Étape 0 — Décision et docs (ce document)

- Acter ou ajourner le refactor sur la base de cette spec.
- Si acté : statut DRAFT → ACTIVE, ce doc devient la référence.
- Si ajourné : conserver pour reprise ultérieure.

### Étape 1 — Bijection et SlotGrid (sans toucher au graphe)

- Créer `res://map/slot_grid.gd` avec accesseurs simples (sans custom data
  pour l'instant — `is_blocked` = `not _layer.get_cell_source_id(iso) == -1`).
- Ajouter `PathfinderGraph.square_cell_to_iso_cells` /
  `iso_cell_to_square_cell` (sans encore les utiliser ailleurs).
- Test ad-hoc : pour `sq = (0,0)..(4,4)`, vérifier que
  `square_cell_to_iso_cells` retourne 5 iso cells et que la fonction
  inverse boucle correctement (D4).
- **Critère** : tests bijection OK ; `refs_validate_project = 0` ; aucune
  scène test cassée (le code n'est pas encore utilisé).

### Étape 2 — Builder iso parallèle

- Ajouter `PathfinderGraph.build_from_iso(slot_grid: SlotGrid)` en parallèle
  de l'actuel `build_graph(tilemap)`.
- Implémenter via `iter_used_cells` + `get_surrounding_cells`.
- Vérification par diff : pour `test_09.tscn`, builder un graphe quinconce
  (actuel) et un graphe iso. Comparer :
  - Nombre de nodes (doit être identique : 5 × N cells habitables).
  - Positions monde des nodes (doit matcher via la bijection D4).
  - Connectivité A* (les `find_path_ids(A, B)` doivent retourner des paths
    équivalents — pas forcément identiques car la connectivité fine peut
    différer, mais cohérents en longueur).
- **Critère** : diff acceptable documenté, ou réglage de la bijection
  jusqu'à diff nul.

### Étape 3 — Bascule de la source de vérité

- `MapManagerCore.build_from_tilemaplayers` → `build_from_iso`.
- Chaque scène test bascule `MapManager.install(iso_layer)`.
- Ancien builder `build_graph(tilemap)` conservé en attente, non appelé.
- **Critère** : régression nulle sur `test_01..09` — checklist manuelle
  (spawn, pathfinding clic, claims, footprints, attaque, gather,
  recrutement, placement bâtiment).

### Étape 4 — Optimisation `closest_node_id` (O(1))

- `PathfinderGraph.closest_node_id` : implémentation iso d'abord, fallback
  `_astar.get_closest_point` sur miss.
- **Critère** : pour 100 positions monde aléatoires dans la zone du
  graphe, l'id retourné par l'implémentation iso doit être identique à
  celui de `_astar.get_closest_point` (différence acceptable uniquement
  sur les positions exactement équidistantes de plusieurs nodes — à
  documenter).

### Étape 5 — Custom data layers et terrain difficile

- Enrichir le TileSet iso avec `blocked: bool`, `cost: int`, `type: int`.
- `SlotGrid` lit les custom data au lieu de la présence de tile.
- `PathfinderGraph.is_node_disabled` agrège `custom_data.blocked` +
  `_astar.is_point_disabled` (footprint).
- (Optionnel) Préparer le coût pondéré dans l'AStar (`_astar.connect_points`
  ne prend pas de coût ; il faudra peut-être basculer sur `AStar2D` avec
  override `_compute_cost` ou stocker les coûts ailleurs). À éclaircir à
  cette étape.
- **Critère** : sur `test_09`, peindre quelques cells iso en `blocked` →
  les unités les contournent ; en `cost = 5` → A* les évite si possible.

### Étape 6 — Migration FlowField (si FLOW_FIELD non encore implémenté)

- Si `FLOW_FIELD.md` est implémenté **avant** ce refactor : refactor du
  `FlowField` Resource pour stocker `costs` en `PackedInt32Array` indexé
  iso ; `compute_flow_field_to` réécrit en BFS sur grille iso.
- Si `FLOW_FIELD.md` est implémenté **après** ce refactor : `FLOW_FIELD.md`
  est rédigé directement en mode "buffer iso" (et cette spec devient
  prérequis).
- **Recommandation forte** : faire ce refactor **avant** FLOW_FIELD. Le
  prix payé est plus faible et la spec FLOW_FIELD devient plus simple
  (§8.3).
- **Critère** : critères d'acceptation `FLOW_FIELD.md §7` rejoués sans
  régression.

### Étape 7 — Nettoyage

- Supprimer le builder quinconce historique (`build_graph(tilemap)`) et
  `_QUINCUNX_OFFSETS`.
- Supprimer l'argument TileMapLayer carré des call sites
  `MapManager.install`.
- Le TileMapLayer carré subsiste **uniquement** comme rendu décoratif du
  sol (les sprites de tuiles vertes / herbe que le joueur voit) — pas de
  rôle structurel.
- Archiver `ARCHI_PATHFINDING.md` et `ARCHI_PATHFINDING_STAB.md` (note de
  redirection vers le présent doc).
- Refondre `ARCHITECTURE.md §3` (cf. §6 ci-dessous).

---

## 6. Mise à jour `ARCHITECTURE.md §3` — texte cible

Substitue intégralement la section actuelle `§3 Modèle spatial et pathfinding` :

> ### 3.1 Source de vérité spatiale : `TileMapLayer` iso
>
> La spatialité du jeu est portée par un `TileMapLayer` iso (`tile_shape = 1`,
> `tile_size = (32, 32)`) qui matérialise un slot par cell iso. Le TileSet
> iso porte les custom data layers `blocked` (bool), `cost` (int), `type`
> (enum `IsoTerrainType`). Toute scène de jeu instancie ce layer (peint en
> éditeur) et le passe à `MapManager.install(iso_layer)` au `_ready`.
>
> ### 3.2 `MapManager` (façade statique)
>
> [API publique identique à la version actuelle — cf. ci-dessus]
>
> ### 3.3 Cell carrée 64×64 comme abstraction logique
>
> `Constants.CELL_SIZE = (64, 64)` reste l'unité de regroupement pour
> footprints bâtiments, conversions souris cell-based, et rayon Chebyshev
> de `find_best_node`. Une cell carrée projette vers 5 cells iso via la
> bijection canonique de `PathfinderGraph.square_cell_to_iso_cells`. Les
> 5 slots conservent leur sémantique historique : centre + 4 quadrants
> (NW, NE, SW, SE). Le concept "véhicule occupe 5 slots d'une cell" et
> "arbre claim 4 quadrants en laissant le centre passable" restent
> valides.
>
> ### 3.4 `PathfinderGraph`
>
> Détenteur unique du couple `node_id ↔ position monde` et du graphe A*.
> Au build : itère les cells iso de la `SlotGrid`, ajoute un point AStar
> par cell non-bloquée, connecte aux voisins iso natifs. Pas de
> connexions topologiques codées à la main.
>
> [Liste API préservée]
>
> ### 3.5 `SlotGrid`
>
> Module d'accès au TileMapLayer iso (lecture custom data, voisinage,
> conversions iso↔world). Détenu par `MapManagerCore`.
>
> ### 3.6 Règles d'or pathfinding (inchangées)
>
> [Les 6 règles actuelles restent valides — la règle 6 "PathfinderGraph
> est le seul détenteur du mapping `node_id ↔ position monde`" devient
> encore plus stricte car ce mapping est désormais cache d'une source de
> vérité éditée].

---

## 7. Critères d'acceptation testables

### 7.1 Bijection (étape 1)

- [ ] Pour `sq ∈ {(0,0), (1,0), (0,1), (3,4), (-1,-1)}` :
      `square_cell_to_iso_cells(sq).size() == 5`.
- [ ] L'ordre `[centre, NW, NE, SW, SE]` est respecté (le 1er élément doit
      correspondre à `(sq.x + 0.5, sq.y + 0.5) * CELL_SIZE` en monde via
      `iso_to_world`).
- [ ] `iso_cell_to_square_cell(square_cell_to_iso_cells(sq)[k]) == sq` pour
      `k ∈ {0..4}`.
- [ ] Pour `sq1 = (0,0)` et `sq2 = (1,0)` : intersection des cells iso
      retournées = vide (pas de partage).

### 7.2 Équivalence builder quinconce ↔ iso (étape 2)

- [ ] Pour `test_09.tscn` : nombre de nodes identique entre les deux
      builders.
- [ ] Pour 50 paires `(A, B)` aléatoires dans la zone habitable :
      `find_path_ids(A, B)` retourne un path connecté (chaque step adjacent
      au précédent dans le graphe correspondant).

### 7.3 Régression scènes test (étape 3)

- [ ] `test_01` (pathfinding stress) : 100 unités spawnent et bougent
      vers une cible commune sans erreur.
- [ ] `test_02` (combat) : flux complet attaque/dégât/mort sans
      régression.
- [ ] `test_07` (placement bâtiment) : footprint refusé sur cell occupée,
      accepté sur cell libre.
- [ ] `test_08` (input pipeline) : clic gauche/droit produit les bons
      `node_id`.
- [ ] `test_09` (scène complète recrutement + production) : recrutement
      Warrior, distribution autour du rally, placement Castle, gather.

### 7.4 Performance `closest_node_id` (étape 4)

- [ ] Benchmark : 10 000 appels `closest_node_id(random_world)` sur la
      zone habitable de `test_09`. Implémentation iso doit être ≥ 3×
      plus rapide que `_astar.get_closest_point` brute.

### 7.5 Custom data terrain (étape 5)

- [ ] Peindre 5 cells iso en `blocked` dans `test_09.tscn`. Les unités
      les contournent dans leur pathfinding.
- [ ] Peindre une bande en `cost = 5`. A* préfère un chemin à `cost = 1`
      même légèrement plus long.

### 7.6 Régression FlowField (étape 6, si applicable)

- [ ] Critères `FLOW_FIELD.md §7.1` à `§7.9` rejoués sans régression.
- [ ] Bench : `compute_flow_field_to` ≥ 3× plus rapide qu'en
      implémentation Dictionary.

---

## 8. Hors scope / extensions V2+

### 8.1 Coûts variables (Dijkstra à la place de BFS)

Une fois `custom_data.cost` peint, A* peut l'exploiter via override
`AStar2D._compute_cost(from_id, to_id)`. Idem pour FlowField (BFS → vrai
Dijkstra avec heap). Aucune modification d'API.

### 8.2 Niveaux multiples (étages, ponts)

Plusieurs `TileMapLayer` iso superposés (`z_index` différents), chaque
layer porte sa SlotGrid. `PathfinderGraph` agrège plusieurs SlotGrid
avec connexions verticales explicites (escaliers, échelles). Hors scope
V1.

### 8.3 Pathfinding hiérarchique

Pour cartes >50×50 cells iso, introduire un graphe abstrait par chunks.
Le graphe iso reste valide localement, le graphe abstrait pour la
navigation longue portée. Hors scope V1.

### 8.4 Brouillard de guerre

Le TileMapLayer iso peut porter une custom data `visible: bool` per slot
per faction. Système de découverte = mise à jour de cette donnée. Hors
scope V1.

### 8.5 Steering behaviors / local avoidance

Aucun impact du refactor iso sur le futur ajout de comportements de
séparation/alignement entre unités voisines. Hors scope V1.

### 8.6 Conventions à ne pas violer après ce refactor

- **`PathfinderGraph` reste le seul détenteur** du mapping
  `node_id ↔ position monde ↔ iso_cell`. Aucun autre code ne reconstruit
  ce mapping.
- **La cell carrée logique** reste une abstraction et ne porte aucune
  donnée — toute donnée vit sur la cell iso (custom data) ou dans
  l'AStar (cache runtime) ou dans le registre de claims (runtime).
- **Aucune mutation runtime du custom data** d'une tile iso. Statique =
  statique. Les états dynamiques (footprint, claims) vivent dans
  `MapManagerCore` et `PathfinderGraph`.

---

## 9. Récap des décisions intégrées

- **D1** : TileMapLayer iso = source de vérité statique ; AStar2D = cache runtime.
- **D2** : API publique `MapManager.*` et `MapManager.graph.*` intégralement préservée.
- **D3** : cell carrée 64×64 survit comme abstraction logique pour footprints, conversions souris, Chebyshev.
- **D4** : bijection canonique `square_cell ↔ [5 iso_cells]` dans `PathfinderGraph`, testable, sans partage géographique.
- **D5** : `closest_node_id` accéléré en O(1) via `TileMapLayer.local_to_map`.
- **D6** : 3 custom data layers initiales (`blocked`, `cost`, `type`) ; occupation runtime reste hors custom data.
- **D7** : voisinage iso natif via `get_surrounding_cells` — builder pathfinding ~5× plus court.
- **D8** : FlowField stocké en buffer iso indexé ; recommandation forte de faire ce refactor avant FLOW_FIELD.
- **D9** : migration 6 étapes (+ étape 7 cleanup), chaque étape revertible.

**Conséquences fonctionnelles** :
- Aucune (pour le joueur).

**Conséquences techniques** :
- Builder pathfinding passe de ~120 à ~30 lignes.
- `closest_node_id` en O(1).
- Custom data terrain éditables en éditeur Godot, sérialisées dans `.tscn`.
- FlowField (futur) plus rapide et plus simple à implémenter.
- Surface code modifié confinée à `res://map/` + adaptation scènes test.

**Conséquences documentaires** :
- `ARCHITECTURE.md §3` refondu.
- `ARCHI_PATHFINDING.md` + `ARCHI_PATHFINDING_STAB.md` archivés.
- `FLOW_FIELD.md` simplifié (BFS-on-Dictionary → BFS-on-iso-buffer) si ce refactor le précède.
- Ce document devient référence active après acte de décision.

---

## 10. Questions ouvertes pour la décision finale

À résoudre avant de basculer DRAFT → ACTIVE :

1. **Géométrie exacte de la bijection** : quelle origine pour le
   `TileMapLayer` iso (offset par rapport à la cell carrée `(0,0)`) ?
   Choix arrêté à l'étape 1 du phasage, indifférent à la forme de l'API.
2. **Distance non-isotrope** : faut-il préserver les distances exactes
   du quinconce actuel (centre↔quadrant ≈ 22.6 px, quadrant↔quadrant
   horizontal = 32 px) ou accepter une grille isotrope (toutes les
   arêtes égales) ? Impact : les paths A* peuvent différer légèrement
   en *forme* sans différer en *résultat fonctionnel*. Recommandation :
   préserver les distances exactes via `_astar.set_point_position(id,
   exact_world_pos)` — coût nul.
3. **Custom data `blocked` vs absence de tile** : pour les zones
   impassables (eau, falaise), peint-on une tile "obstacle" avec
   `blocked = true`, ou n'y peint-on simplement aucune tile ? Impact
   sur le workflow level design. Recommandation : peindre une tile
   visuelle (rendu) + `blocked = true` (logique) ; cohérence avec
   l'idée "source de vérité unique".
4. **Calendrier vs Lot 6 et réseau** : faire avant FLOW_FIELD est
   acquis. Faire avant ou après Lot 6 (relations GECS) ?
   Recommandation : **avant Lot 6** car Lot 6 ne touche pas la spatialité,
   et FLOW_FIELD pourrait dépendre des deux. Mais ce point est un
   arbitrage projet, pas technique.

---

**Auteur** : généré par analyse d'architecture du 2026-05-27.
**Statut** : DRAFT — décision en suspens.
**Lecture suivante recommandée** : `FLOW_FIELD.md` (impact sur sa propre spec).
