# Modèle spatial

> Source de vérité architecturale — thème « Modèle spatial ». Consolide et
> tranche les anciennes notes `refactor/ARCHI_PATHFINDING.md`,
> `refactor/ARCHI_PATHFINDING_STAB.md`, `refactor/REFACTOR_MAP_MANAGER.md`,
> `refactor/ARCHI_ISO_SLOT_GRID.md` (désormais historique, non maintenues), et
> la migration `refactor/CELL_ROUTING_MIGRATION.md` (livrée).
>
> Voisins : [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) (registre d'occupation),
> [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) (routing, déplacement),
> [README.md](README.md) (glossaire, décisions D-CONSO-*).

## Objet

Définit la représentation spatiale du jeu : la **grille** (cell carrée logique
= **node du graphe A\***), la couche **spot** (5 positions précises par cell,
adressées par `spot_id: int`), le graphe **`PathfinderGraph`**, la façade
**`MapManager`**, la primitive de requête **`NodeQuery`**, et les composants
spatiaux de base. Ce document décrit le **modèle** (structures, conventions,
API). La sémantique runtime de l'occupation et du déplacement est traitée dans
[SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) et
[MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md).

## État d'implémentation

**Livré (modèle cell+spot, migration `CELL_ROUTING`).** Graphe A\* de cells (1
node = 1 cell) + couche d'occupation par spot + `MapManager` façade statique +
`NodeQuery` (variantes spot) en place et validés statiquement
(`refs_validate_project` = 0 issue).

| Brique | Statut | Fichier |
|---|---|---|
| `PathfinderGraph` (graphe de cells, AStar2D unique, RefCounted) | Livré | `res://map/pathfinder_graph.gd` |
| `MapManager` façade statique (hors autoload) | Livré | `res://map/map_manager.gd` |
| `MapManagerCore` (RefCounted, occupation + bijection spot) | Livré | `res://map/map_manager_core.gd` |
| `NodeQuery` (filtres + scorers, variantes **spot**) | Livré | `res://shared/node_query.gd` |
| Composants `C_GridSpot` / `C_Path` / `C_GridFootprint` | Livrés | `res://ecs/components/` |
| Grille iso (`TileMapLayer`) | **Backlog non engagé** (cf. Évolutions futures) | — |

Décision de cadrage : **D-CONSO-2 est OVERRIDÉ** — le quinconce synthétique (5
nodes A\*/cell) a été abandonné au profit du modèle **cell-only** (1 node = 1
cell + couche spot). La migration vers une grille iso reste explicitement non
engagée.

## Design (grille, spot, PathfinderGraph, MapManager façade, NodeQuery)

### Grille : cell carrée = node A\*, couche spot par-dessus

- **Cell carrée** = cellule logique **64×64** px (`Constants.CELL_SIZE =
  Vector2(64, 64)`), type `Vector2i`. C'est l'**unité de routing** : le graphe
  A\* a exactement **1 node par cell habitable** (8-voisins). C'est aussi
  l'abstraction logique : unité des footprints de bâtiments, des conversions
  souris → cell, de la distance **Chebyshev** (adjacence stricte pour
  gather/build : « le peon touche-t-il une cell du footprint ? »), et
  **l'adresse des moves sur le wire**.
- **Spot** : chaque cell porte **5 positions précises** = centre + 4 quadrants.
  Ce ne sont **pas** des nodes du graphe A\* : c'est une **couche d'occupation**
  construite arithmétiquement par-dessus le graphe de cells.
- Ordre canonique fixe des 5 slots (`_SPOT_OFFSETS` interne au graphe) :
  `0=centre`, `1=NW`, `2=NE`, `3=SW`, `4=SE`. Offsets en fraction de
  `CELL_SIZE` : centre `(0.5, 0.5)`, NW `(0.25, 0.25)`, NE `(0.75, 0.25)`,
  SW `(0.25, 0.75)`, SE `(0.75, 0.75)`. `Constants.MAX_UNITS_PER_CELL = 5`.
- La cell sert de **regroupement** (footprints, conversions souris, occupation
  collective d'une cell par un véhicule = 5 spots, arbre = 4 quadrants centre
  laissé passable), **jamais comme métrique de portée**.

### Convention `spot_id: int`

- Un **`spot_id: int`** désigne sans ambiguïté une des 5 positions précises
  d'une cell : `spot_id = cell_id*5 + slot` (slot 0..4). C'est l'**adresse
  d'occupation/état** : registre de claims, position de repos d'une unité
  (`C_GridSpot.spot_id`), cible des moves dirigés (combat / recrutement /
  approche). Ce n'est **jamais** une destination de routing ni une adresse de
  move sur le wire (le wire passe par la **cell**, cf. §Wire).
- **Bijection arithmétique** O(1) `spot_id ↔ (cell, slot) ↔ monde` portée par
  `MapManagerCore`, sans dictionnaire dédié : elle réutilise le mapping
  `cell ↔ cell_id` du graphe.
  - `spot_id_of(cell, slot) = cell_id(cell)*5 + slot` (-1 si la cell n'a pas de
    node) ; `cell_of_spot(spot_id) = cell_from_id(spot_id / 5)` ;
    `slot_of_spot(spot_id) = spot_id % 5`.
  - `spot_world(spot_id) = (cell + _SPOT_OFFSETS[slot]) * CELL_SIZE`.
- `PathfinderGraph` est l'**unique détenteur** du couple `cell ↔ cell_id ↔
  position monde` (et des offsets de spot). Aucun autre code ne reconstruit ce
  mapping.
- **Métrique** : Euclidien monde **partout** (portée d'attaque, aggro,
  détection, choix de spot, splash futur) **SAUF l'adjacence** gather/build
  (Chebyshev = 1 sur cells, concept distinct de la portée).

### `PathfinderGraph` (`res://map/pathfinder_graph.gd`)

- `class_name PathfinderGraph extends RefCounted`. Détient un **AStar2D unique**
  de cells (`_cell_astar`, ~N nodes pour N cells habitables).
- **Construction** : `build_graph(tilemap: TileMapLayer)` — idempotent. Phase 1 :
  un point par cell habitable (`get_cell_source_id != -1`), id incrémental
  déterministe (scan row-major : `i` (x) extérieur, `j` (y) intérieur). Phase 2 :
  connecter chaque cell à ses **8 voisins** habitables (cardinaux + diagonales,
  `_CELL_NEIGHBOR_OFFSETS`) ; arête posée une seule fois (voisin d'id supérieur).
- **Pathfinding de cells** :
  - `find_path_cells(from_world, to_world) -> Array[Vector2i]` — suite de cells
    traversées (première cell incluse), vide si graphe vide ou pas de chemin.
    **NB : type de retour `Array[Vector2i]`** — `PackedVector2iArray` n'existe
    pas dans Godot.
  - `closest_cell(world) -> Vector2i`, `cell_center_world(cell) -> Vector2`.
- **Lookups cell ↔ id** : `cell_id(cell) -> int` (-1 si absente),
  `cell_from_id(id) -> Vector2i`, `has_cell_node(cell) -> bool`,
  `cell_node_count() -> int`, `cell_neighbors(cell) -> Array[Vector2i]`.
- **Couche spot** : `spot_world(cell, slot) -> Vector2` (offsets de spot ;
  retombe sur le centre si slot hors 0..4).
- **Désactivation (footprint)** : `set_cell_disabled(cell, disabled)`,
  `is_cell_disabled(cell)` (renvoie `true` si la cell n'a pas de node).
- **Introspection / debug** : `build_time_msec()`,
  `iter_cell_centers_world() -> PackedVector2Array`,
  `iter_cell_edges_world() -> Array` (arêtes en positions monde, pour `_draw`).
- Note : `PathfinderGraph` est un objet purement **runtime** (RefCounted —
  AStar2D + dictionnaires mutables ; aucun `.tres` n'y pointe). Ne pas
  rebasculer vers `Resource`.

### `MapManager` — façade statique (`res://map/map_manager.gd`)

- `class_name MapManager extends Object` — **jamais instancié** (pur namespace
  de méthodes/champs statiques). `extends Object` rend tout `MapManager.new()`
  accidentel visible. N'est **plus un autoload**.
- Délègue **1-pour-1** à une instance `MapManagerCore` (RefCounted,
  `res://map/map_manager_core.gd`) qui détient le graphe et l'occupation.
- **Lifecycle** (réservé au point d'entrée de la scène de jeu) :
  - `install(layer: TileMapLayer)` — au `_ready` ; instancie le core et construit
    le graphe. Idempotent : `push_warning` + `dispose()` implicite si déjà
    installé.
  - `dispose()` — au `_exit_tree` ; libère le core.
  - `is_installed() -> bool`.
- **Garde-fou** : chaque délégation métier vérifie `_current == null` →
  `push_error` explicite + valeur neutre. Aucun call site ne touche
  `install`/`dispose`/`_current`.
- `static var graph: PathfinderGraph` — alias public en lecture du graphe du
  core installé (null tant que non installé).
- **API publique (signatures réelles vérifiées dans la source)** :

| Domaine | Méthode |
|---|---|
| Conversion | `world_to_cell(pos) -> Vector2i`, `cell_to_world_center(cell) -> Vector2` |
| Pathfinding | via `MapManager.graph.find_path_cells(from_world, to_world) -> Array[Vector2i]` |
| Bijection spot | `spot_id_of(cell, slot) -> int`, `cell_of_spot(spot_id) -> Vector2i`, `slot_of_spot(spot_id) -> int`, `spot_world(spot_id) -> Vector2` |
| Occupation par spot | `claim_spot(spot_id, entity) -> bool`, `release_spot(spot_id)`, `is_spot_free(spot_id) -> bool`, `entity_at_spot(spot_id) -> Entity`, `release_all_spots(entity)` |
| Occupation groupée | `claim_cell_block(cell, entity) -> bool` (véhicule, 5 spots), `release_cell_block(cell)`, `claim_quadrants(cell, entity) -> bool` (arbre, 4 spots), `release_quadrants(cell)` |
| Footprint | `is_footprint_free(cells) -> bool`, `claim_footprint(cells) -> bool`, `release_footprint(cells)` |
| Placement C&C | `spot_index(cell, world) -> int`, `closest_free_spot(cell, approach_origin) -> int`, `cell_full_for_infantry(cell) -> bool`, `overflow_cell(dest_cell, approach_origin) -> Vector2i` |
| Voisinage / placement | `find_best_spot(filter, scorer, center_cell, radius_cells) -> int` |
| Accès graphe | `MapManager.graph` (lecture) → `find_path_cells`, `cell_id`, `cell_center_world`, `has_cell_node`, … |

- Le pathfinding est **claims-unaware** : l'occupation par les unités ne
  désactive **pas** les cells pour le routing (les unités sont transitoires,
  elles se traversent en transit, comme C&C). La plénitude d'une cell est gérée
  **à l'arrivée** (overflow), pas dans l'A\*. Seuls les footprints de bâtiments
  désactivent des cells (`set_cell_disabled`). Détail runtime dans
  [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md).

### `NodeQuery` (`res://shared/node_query.gd`)

`class_name NodeQuery extends RefCounted` — bibliothèque de **filtres** et
**scorers** composables consommée par `MapManager.find_best_spot(filter, scorer,
center_cell, radius_cells)`. Modèle cell+spot : **tous les filtres/scorers
prennent un `sid: int` (spot_id)** et retournent bool (filtres) ou float
(scorers, plus bas = meilleur). Les variantes node (graphe quinconce) ont été
supprimées.

- **Filtres spot** (factories de `Callable`) :
  - `spot_free()` — spot libre (valide, sans claim, cell non désactivée).
  - `spot_in_world_range(from, range_world)` — position monde du spot ≤
    `range_world` de `from` (Euclidien).
  - `spot_adjacent_to_footprint(cells)` — cell du spot Chebyshev=1 d'une cell du
    footprint, hors footprint lui-même.
  - combinateurs génériques sur l'id : `and_`, `or_`, `not_`.
- **Scorers** (plus bas = meilleur) : `closest_world_to_spot(point)` — distance
  au carré de la position monde du spot à `point`.
- Position monde d'un spot dans un filtre/scorer : `MapManager.spot_world(sid)`.
- Perf : voisinage borné (`radius_cells` petit), nombre d'itérations modeste —
  négligeable ; fast-path inline tolérée seulement si profiling l'exige.

## Composants spatiaux (pointeurs)

Composants de base de l'adressage spatial. Leur **sémantique runtime** (qui
claim, quand, cycle de vie) est décrite dans
[SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) et
[MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) — **non détaillée ici**.

| Composant | Fichier | Rôle (existence seule) |
|---|---|---|
| `C_GridSpot` | `res://ecs/components/c_grid_spot.gd` | `spot_id: int` — spot d'occupation/repos courant de l'entité (`-1` si aucun). |
| `C_Path` | `res://ecs/components/c_path.gd` | Chemin de cells : `cells: Array[Vector2i]`, `current_index`, `priority`, `arrival_spot_id`, `lane_slot`. |
| `C_GridFootprint` | `res://ecs/components/c_grid_footprint.gd` | `cells: Array[Vector2i]` absolues d'un bâtiment (forme non-rectangulaire possible). |

> Supprimés avec la migration cell-only : `C_GridNode` (`node_id`),
> `C_NodeReserved`, `C_NodeBlocked`.

## Critères d'acceptation testables

- `MapManager.install(layer)` construit un graphe non vide ; `MapManager.graph`
  est non null après install, null avant et après `dispose()`.
- Tout appel d'API métier `MapManager.xxx` avant `install` émet un `push_error`
  et retourne une valeur neutre (pas de crash, pas de NPE silencieux).
- `PathfinderGraph.cell_node_count() == nombre de cells habitables`.
- Bijection spot stable :
  `spot_id_of(cell_of_spot(s), slot_of_spot(s)) == s` pour tout `spot_id` valide.
- `spot_world(spot_id)` = centre cell + offset du slot.
- `MapManager.graph.find_path_cells(A, B)` retourne un `Array[Vector2i]` de cells
  adjacentes connectées (chaque step voisin du précédent dans le graphe).
- `claim_spot` / `release_spot` opèrent par `spot_id`, `claim_spot` idempotent ;
  aucune fuite d'occupation (`release_all_spots(entity)` purge l'index inversé).
- `claim_cell_block(cell)` réserve atomiquement les 5 spots ; `claim_quadrants`
  réserve les 4 quadrants et laisse le centre libre.
- `is_footprint_free` / `claim_footprint` / `release_footprint` opèrent sur les
  cells du footprint via `set_cell_disabled` ; `is_spot_free` exclut les spots
  des cells désactivées.
- `find_best_spot(NodeQuery.spot_free(), NodeQuery.closest_world_to_spot(p),
  cell, r)` retourne le spot libre le plus proche dans le rayon, ou `-1`.
- Métrique : la portée d'attaque est évaluée en Euclidien monde ; un ennemi
  diagonalement adjacent est à portée.
- Enchaîner deux scènes de jeu (`install` → `dispose` → `install`) ne laisse
  aucune occupation fantôme de la partie précédente.
- `refs_validate_project` = 0 issue.

## Dette & nettoyage connus

- **Renommage cosmétique restant** : `C_Projectile.target_slot` → `target_cell`.
  Le champ contient désormais une **cell** (renvoyée par
  `MapManager.world_to_cell(...)`), pas un slot index — le nom est trompeur.
  3 sites : `c_projectile.gd`, `s_attack.gd`, `o_projectile_arrival.gd`. Aucun
  impact fonctionnel.
- **`C_GridNode` encore peuplé pour l'infanterie** (sans claim) car lu par
  certains lookups par cell — son `node_id` n'est plus mis à jour pendant le
  mouvement. Migration en cours (cf. `SPATIAL_MIGRATION_BACKLOG.md` B-MIG-1).
- **Fichiers morts** : `res://map/OBSOLETE_pathfinder_graph.gd` (ancien graphe),
  doublon racine `res://map_manager.gd` + scène orpheline
  `res://map/map_manager.tscn` (vestiges de l'ex-autoload). À supprimer
  (cf. backlog).
- **Tests visuels in-game** à rejouer manuellement : la migration est validée
  **statiquement** ; le runtime cell+spot n'est confirmé que partiellement.

## Évolutions futures (backlog non engagé)

### Grille isométrique native (`TileMapLayer` iso) — NON engagé

La migration iso explorée dans `refactor/ARCHI_ISO_SLOT_GRID.md` (statut DRAFT,
décision en suspens) reste un backlog. Avec le modèle cell-only, elle est
naturelle (1 cell iso = 1 node A\*) :

- Idée : un `TileMapLayer` iso devient la **source de vérité spatiale statique**,
  **peinte en éditeur** et sérialisée dans le `.tscn`.
- L'`AStar2D` de cells devient un **cache runtime** reconstruit au `install`
  depuis le layer iso ; le **voisinage** est natif via
  `TileMapLayer.get_surrounding_cells`.
- Le `TileSet` iso porte des **custom data** `blocked` / `cost` / `type`
  (terrain éditable à la peinture) ; l'occupation runtime (spots, footprints)
  reste hors custom data, dans `MapManagerCore`.
- L'**API publique `MapManager.*` et `MapManager.graph.*` reste inchangée** ; le
  wire (cell `Vector2i`) ne change pas. 0 impact ECS / gameplay.
- **Recommandation** : si décidé, faire ce refactor **avant FLOW_FIELD** (et de
  préférence avant le Lot 6 / relations GECS).

## Pointeurs

Fichiers code clés :

- `res://map/pathfinder_graph.gd` — `PathfinderGraph` (graphe de cells, AStar2D,
  bijection spot).
- `res://map/map_manager.gd` — façade statique `MapManager`.
- `res://map/map_manager_core.gd` — `MapManagerCore` (occupation + bijection +
  primitives C&C).
- `res://shared/node_query.gd` — `NodeQuery` (filtres / scorers spot).
- `res://shared/constants.gd` — `CELL_SIZE`, `MAX_UNITS_PER_CELL`.
- `res://ecs/components/c_grid_spot.gd`, `c_path.gd`, `c_grid_footprint.gd`.
- `res://debug/pathfinder_overlay.gd` — overlay de visualisation.

Docs voisines : [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md),
[MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md), [README.md](README.md).

Migration : `docs/project/refactor/CELL_ROUTING_MIGRATION.md` (livrée).
Historique : `docs/project/refactor/archive/ARCHI_PATHFINDING.md`,
`ARCHI_PATHFINDING_STAB.md`, `REFACTOR_MAP_MANAGER.md`, `ARCHI_ISO_SLOT_GRID.md`.
