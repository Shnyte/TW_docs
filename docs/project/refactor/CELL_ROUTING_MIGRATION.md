# Migration — Routing par cell + occupation par spot (modèle CELL.H)

> **Statut : LIVRÉ.** Migration cell+spot terminée et validée statiquement
> (`refs_validate_project` = 0 issue). Ce document est conservé comme **trace de
> conception** ; la source de vérité maintenue est désormais `design/` (réécrits
> pour le modèle cell+spot). Ce doc **peut être archivé** sous `refactor/archive/`.
>
> **Bilan de livraison** : modèle **cell+spot livré**. Graphe A\* de cells (1
> node = 1 cell, 8-voisins) + couche d'occupation par spot (`spot_id =
> cell_id*5 + slot`). Déplacement en **arrival-grab** (saisie du spot à
> l'arrivée, aucun claim de transit) + moves dirigés (`target_spot_id`) pour
> attaque/recrutement/gather/build. Quinconce, API node, `_node_claims`,
> `C_GridNode`/`C_NodeReserved`/`C_NodeBlocked` supprimés. Lots livrés **A → B →
> C** (graphe cells → couche spot → adaptation systèmes/wire), en stratégie
> **additive** (cohabitation temporaire des deux modèles pendant la migration),
> **pas** en cut-net comme initialement esquissé au §8. Restes & évolutions :
> `SPATIAL_MIGRATION_BACKLOG.md`.
>
> Ce document **override D-CONSO-2** (`design/README.md`) : le graphe A\*
> quinconce (5 nodes/cell) est abandonné au profit d'un **graphe A\* sur cells**
> (1 node = 1 cell) doublé d'une **couche d'occupation par spot** (5 positions
> par cell), calquée sur `CellClass` de Command & Conquer (TIBERIANDAWN/CELL.H).
>
> Motivation : le jitter d'arrivée (marche-arrière des unités rejoignant un
> groupe) est **structurel** au modèle quinconce — l'unité s'engage trop tôt sur
> un node de slot précis (à l'ordre, isotrope) puis se déjuge à l'arrivée
> (réallocation directionnelle), et ce désaccord est résolu en plein transit par
> une réécriture de chemin. Deux fixes incrémentaux (A′ même-cell, puis tentative
> A⁗) n'ont pas suffi : la cause est l'engagement précoce lui-même. Le modèle
> cell-only le supprime.
>
> Remplace, pour la partie spatiale :
> - `design/SPATIAL_MODEL.md` (graphe quinconce, `node_id`),
> - `design/SPATIAL_CLAIMS.md` (modèle destination-only),
> - `design/MOVEMENT_PATHFINDING.md` (réallocation deux-phases),
> - `design/README.md` D-CONSO-1, D-CONSO-2, D-CONSO-4 (voir §11).
>
> Historique des fixes quinconce écartés : `refactor/archive/CNC_DIRECTIONAL_BIAS.md`,
> `LAZY_PATH_INVALIDATION.md`, `DROP_TRANSIT_CLAIMS_EXPERIMENT.md`.

---

## 1. Objet et principe

Reproduire le modèle spatial de C&C (1995) tel que figé dans `CELL.H` :

- **La cell est l'unité de carte ET de routing.** Le pathfinding A\* opère sur
  les cells. `CELL Cell_Number()` = index plat, position dérivée de l'index.
- **Les spots sont une sous-couche d'occupation dans la cell**, pas des nodes de
  graphe. C&C : `Flag.Occupy` = bitmap d'un octet (Center/NW/NE/SW/SE + flags
  Vehicle/Monolith/Building). `Is_Spot_Free`, `Closest_Free_Spot`, `Spot_Index`.
- **Le spot d'arrivée est choisi à l'arrivée**, pas à l'ordre — purement comme
  une décision d'occupation locale, jamais comme une destination de routing.

Conséquence directe sur le bug : l'unité route vers une **cell**. Elle ne
s'engage sur **aucun spot** pendant le transit. À l'entrée dans la cell cible,
elle saisit un spot libre. Il n'y a plus de spot « choisi trop tôt » à
abandonner → **plus de marche-arrière**. Le débordement (cell pleine → voisine)
se décide aussi à l'arrivée, du côté d'où vient l'unité → la queue se forme
naturellement, sans recul.

---

## 2. Décision — override de D-CONSO-2

| Avant (consolidation) | Après (ce doc) |
|---|---|
| D-CONSO-2 : quinconce synthétique conservé (5 nodes A\*/cell). | **Graphe A\* sur cells** (1 node = 1 cell). |
| `node_id` = node quinconce (1 des 5 positions), seule adresse wire. | **`spot_id`** = 1 des 5 positions (occupation/état) ; **cell** = routing + adresse wire des moves. |
| D-CONSO-1 : destination-only (claim de la destination à l'ordre). | **Arrival-grab** : aucune réservation ; saisie du spot à l'arrivée. |
| D-CONSO-4 : bias directionnel via réallocation deux-phases. | Bias intégré nativement dans `closest_free_spot` + débordement cell-level. |

D-CONSO-3 (placement V2), D-CONSO-5 (FLOW_FIELD backlog) : **inchangés**.

---

## 3. Terminologie (précision stricte)

| Notion | Terme | Type | Sens exact |
|---|---|---|---|
| Unité de routing / node A\* / destination d'ordre & wire | **cell** | `Vector2i` | Une case 64×64. Le graphe A\* n'a que ça. |
| Position précise dans une cell | **`spot_id`** | `int` | `= cell_index × 5 + slot`. Une des 5 positions. **Jamais une cell.** |
| Index local de la position | **slot** | `int 0..4` | `0=centre, 1=NW, 2=NE, 3=SW, 4=SE`. |

Le terme **« node » désigne désormais une cell** (node du graphe A\*). Le terme
**« slot »** redevient un index local légitime (0..4), distinct de `spot_id`
(l'adresse globale). Aucun usage de `node_id` ne survit.

---

## 4. Modèle cible

### 4.1 Graphe A\* — cells uniquement (`PathfinderGraph`)

- `AStar2D` à **1 point par cell habitable** (~N points, vs 5N avant).
- Connectivité **8-voisins** entre cells (cardinaux + diagonales). **Suppression**
  des ~70 lignes de connexions quinconce codées à la main (et de leurs arêtes
  commentées).
- `PathfinderGraph` conserve son nom (c'est le graphe du pathfinder, désormais
  cell-based) mais son cœur est réécrit. API cell-centrée (livrée) :
  - `find_path_cells(from_world, to_world) -> Array[Vector2i]` (suite de cells —
    `PackedVector2iArray` n'existe pas dans Godot).
  - `closest_cell(world) -> Vector2i`, `cell_center_world(cell) -> Vector2`.
  - `has_cell_node(cell) -> bool`, `set_cell_disabled(cell, bool)`, `is_cell_disabled(cell)`.
- **Passabilité** : terrain + bâtiments (footprint = cells désactivées). **L'occupation
  par les unités ne désactive PAS les cells** pour le routing (les unités sont
  transitoires ; elles peuvent se traverser en transit, comme C&C). La plénitude
  d'une cell est gérée **à l'arrivée** (débordement), pas dans l'A\*.
  → **Plus aucun pathfinding claims-aware** (suppression du toggle/restore
  `set_point_disabled` par claim) : c'était la source d'une partie du churn.

### 4.2 Couche d'occupation par spot (`MapManagerCore`, l'équivalent `CellClass`)

La gestion des `spot_id` vit **hors du graphe**, dans `MapManagerCore` (derrière
la façade statique `MapManager`). Aucune nouvelle classe.

- **Bijection arithmétique** `spot_id ↔ (cell, slot) ↔ world` :
  - `spot_id = cell_index(cell) × 5 + slot`, `cell_index` stable et déterministe
    (fonction fixe de la cell, indépendante de l'ordre de build — cf. §6).
  - `spot_world(spot_id) = cell_center_world(cell) + _QUINCUNX_OFFSET[slot]`.
  - `cell_of_spot(spot_id)`, `slot_of_spot(spot_id)`, `spot_id_of(cell, slot)` :
    arithmétique pure, O(1), sans dictionnaire.
- **Occupation** (registre `_spot_claims: spot_id → Entity`, `_entity_claims`
  index inversé conservé) :
  - `claim_spot(spot_id, entity) -> bool`, `release_spot(spot_id)`,
    `entity_at_spot(spot_id) -> Entity`, `is_spot_free(spot_id) -> bool`,
    `release_all_claims(entity)`.
- **Primitives C&C** (miroir direct de `CELL.H`) :
  - `spot_index(cell, world) -> int` ← `Spot_Index` : dans quel slot tombe une
    position monde dans la cell.
  - `closest_free_spot(cell, approach_origin) -> spot_id` ← `Closest_Free_Spot` :
    spot **libre** de la cell le plus aligné sur l'axe d'approche (« en queue »
    côté d'où vient l'unité), centre privilégié si approche directe. `-1` si la
    cell est pleine pour ce type d'unité.
  - `cell_full_for_infantry(cell) -> bool`, `cell_has_vehicle/building(cell)`.
- **Regroupements** (inchangés sémantiquement, ré-exprimés en spots) :
  - Véhicule = claim des 5 spots d'une cell. Arbre = 4 spots quadrants, centre
    libre. Footprint bâtiment = `set_cell_disabled` (canal séparé, permanent).

### 4.3 Mouvement et arrivée (le cœur du fix)

| Phase | Quoi | Claim |
|---|---|---|
| **Ordre** | `PathfindingSystem` : `C_MoveOrder.destination` → `find_path_cells` → `C_Path` (suite de cells). **Aucune sélection de spot, aucune réservation.** | rien |
| **Transit** | `MovementSystem` avance cell-centre → cell-centre le long de `C_Path`. | rien |
| **Arrivée** (entrée dans la dernière cell) | `closest_free_spot(dest_cell, approach = position courante)` → `spot_id` libre → **claim** → l'unité se pose sur `spot_world(spot_id)`. | **claim du spot d'arrivée** |
| **Cell pleine** | Débordement : choisir la cell voisine **côté approche** (miroir `Basic_Path` `_faceadjust`), la fixer comme nouvelle cell cible, recommencer l'arrivée. | rien jusqu'au spot final |
| **Repos** | L'unité détient le claim de son spot. | claim de présence |
| **Nouvel ordre / mort** | `release_all_claims` ou release du spot courant. | — |

**Pourquoi plus de backtrack** : l'unité vise une *cell*. Le spot est saisi
quand elle y entre — toujours « devant » ou « dans » la cell qu'elle pénètre,
jamais derrière. Le débordement choisit la voisine **côté approche** (= là d'où
elle vient / où elle est) : elle s'arrête une cell plus tôt au lieu de revenir
en arrière. La queue se forme par accumulation, sans recul.

**Anti-superposition sans réservation** : `claim_spot` est **atomique et
immédiat** (pas via CommandBuffer). Deux unités arrivant sur la même cell au même
tick sont traitées dans l'ordre déterministe ; la première claim le spot 0, la
seconde voit 0 pris et obtient le spot 1. Le bug historique de « convergence
rally » (qui motivait la réservation Phase 2) **disparaît de lui-même** :
puisque le spot est résolu à l'arrivée, deux unités ne peuvent pas saisir le même.

### 4.4 Débordement directionnel (miroir `Basic_Path` `_faceadjust`)

Quand `closest_free_spot(dest_cell, …) == -1` (cell pleine), choisir la cell
voisine à tenter, **biaisée par la direction d'approche** :

```
_faceadjust = [0, +1, -1, +2, -2, +3, -3, +4]   # offsets de facing (8 dirs)
f = direction(dest_cell → position_unité)        # vers l'amont = côté approche
pour off dans _faceadjust :
    voisine = cell_voisine(dest_cell, (f + off) mod 8)
    si voisine habitable et non pleine : nouvelle_cible = voisine ; stop
```

Probe d'abord la voisine pile côté approche, puis en éventail croissant. C'est ce
qui produit la **traînée en queue** caractéristique de C&C (et non un anneau).

---

## 5. Composants ECS

| Avant | Après | Note |
|---|---|---|
| `C_GridNode { node_id }` | **`C_GridSpot { spot_id }`** | spot d'occupation courant. |
| `C_NodeReserved { target_node_id }` | **supprimé** | plus de réservation transit/destination. |
| `C_NodeBlocked` | **supprimé** | plus de contention slot-level. |
| `C_Path { node_ids, world_positions, current_index, priority, destination_reallocated }` | **`C_Path { cells: Array[Vector2i], current_index, priority, arrival_spot_id, lane_slot }`** | route de cells (`PackedVector2iArray` n'existe pas) ; `destination_reallocated`/`world_positions` supprimés ; `lane_slot` = voie de transit, `arrival_spot_id` = spot saisi à l'arrivée. |
| `C_MoveOrder { destination, priority }` | **`C_MoveOrder { destination, priority, target_spot_id }`** | `target_spot_id == -1` → move libre (arrival-grab) ; `>= 0` → move dirigé vers un spot déjà claim. Conversion world→cell dans `PathfindingSystem`. |
| `C_GridFootprint { cells }` | inchangé | footprint = cells désactivées. |

---

## 6. Wire et déterminisme

- **`MoveIntent`** : `destination_node_id: int` → **`destination_cell: Vector2i`**.
  `EventRouter` : `closest_node_id(world)` → `MapManager.world_to_cell(world)`.
  `LocalSequencer._translate_move` : pose `C_MoveOrder.destination =
  cell_center_world(cell)` (ou route directement la cell).
- **`AttackIntent` / `GatherIntent`** : inchangés (ciblent `entity_id` ; la
  position d'attaque/approche est dérivée par la sim, jamais sur le wire).
- **`spot_id`** : adresse interne d'occupation/état. Apparaît dans les snapshots
  serveur→client (rendu des positions exactes), pas comme destination d'ordre.
- **Déterminisme** : `cell_index` et `spot_id` sont des fonctions arithmétiques
  stables (mêmes valeurs serveur/clients construits depuis la même map). L'ordre
  de saisie des spots à l'arrivée suit l'ordre de tick déterministe + tie-break
  `entity_id`. La cell sur le wire est `Vector2i` (déterministe sous
  sérialisation, déjà la convention des footprints).

---

## 7. Surfaces touchées

| Fichier | Nature |
|---|---|
| `res://map/pathfinder_graph.gd` | **Réécriture cœur** : graphe cells, connectivité native, `find_path_cells`, API cell-centrée. Suppression `_QUINCUNX_OFFSETS` du graphe (les offsets passent côté occupation pour `spot_world`). |
| `res://map/map_manager_core.gd` | **Refonte** : registre `_spot_claims`, bijection `spot_id↔(cell,slot)↔world`, `closest_free_spot`, `spot_index`, `cell_full_for_infantry`, débordement `_faceadjust`. Footprint inchangé (cell-level). |
| `res://map/map_manager.gd` | Façade : renommage `node`→`spot` des passe-plats ; `find_path_cells` ; conserve `world_to_cell`/`cell_to_world_center`. |
| `res://shared/node_query.gd` | Renommage `node`→`spot` (filtres/scorers sur spots) ; `find_free_near_node` → recherche de cell/spot adaptée. Le scorer biaisé disparaît (le bias vit dans `closest_free_spot`). |
| `res://ecs/components/c_grid_node.gd` → `c_grid_spot.gd` | `C_GridSpot { spot_id }`. |
| `res://ecs/components/c_node_reserved.gd`, `c_node_blocked.gd` | **Supprimés**. |
| `res://ecs/components/c_path.gd` | `cells` au lieu de `node_ids` ; suppression `destination_reallocated`. |
| `res://ecs/systems/s_pathfinding.gd` | `find_path_cells` ; **aucun claim, aucune redirection de spot, aucun tri-pour-réallocation**. Pose `C_Path` de cells. (Le tri par distance D9 peut être conservé si utile au look, mais n'est plus nécessaire à la divergence.) |
| `res://ecs/systems/s_movement.gd` | **Réécriture** : avance cell-par-cell ; à l'arrivée `closest_free_spot` + claim + débordement. **Suppression** de toute la réallocation et des branches de claim transit. |
| `res://ecs/systems/s_behaviour.gd` | `_handle_attack` : position d'attaque via `find_best_*` cell-level + `closest_free_spot` ; `_stop_movement` simplifié (claim du spot courant, plus de release fantôme à gérer). |
| `res://ecs/systems/s_detection.gd`, `s_gather.gd`, `s_build_order.gd`, `s_attack.gd`, `s_terminate.gd` | Renommage `node`→`spot`, adaptation aux nouvelles API. Métrique Euclidien world inchangée. |
| `res://shared/unit_factory.gd` | Spawn : claim d'un spot (centre + fallback quadrants) via `claim_spot` ; véhicule/arbre via regroupements. |
| `res://client/intent/move_intent.gd` | `destination_cell: Vector2i`. |
| `res://input/event_router.gd` | `world_to_cell` au lieu de `closest_node_id`. |
| `res://sequencer/local_sequencer.gd` | `_translate_move` adapté à la cell. |
| `res://debug/pathfinder_overlay.gd` | Adaptation (cells + spots). |
| Docs `design/SPATIAL_MODEL.md`, `SPATIAL_CLAIMS.md`, `MOVEMENT_PATHFINDING.md`, `README.md` | Réécriture pour refléter le modèle cell-only (cf. §11). |

---

## 8. Lots de migration (stratégie additive — telle que livrée)

> **Note de livraison** : la stratégie réellement suivie a été **additive**, pas
> cut-net. La couche spot a été ajoutée **en parallèle** de l'API node existante
> (cohabitation temporaire des deux modèles), puis l'API node et la quinconce
> ont été retirées une fois la couche spot exploitée par tous les systèmes. La
> branche est ainsi restée jouable/validable à chaque étape. `refs_validate_project`
> = 0 issue après chaque lot. L'ordre de lots ci-dessous (esquissé en cut-net)
> reste fidèle pour le **contenu** de chaque étape ; seule la stratégie de bascule
> diffère.

1. **Graphe cells** — réécriture `PathfinderGraph` (cells + connectivité native +
   `find_path_cells`). `MapManagerCore.build_*` adapté.
2. **Couche occupation spot** — `MapManagerCore` : bijection `spot_id↔(cell,slot)↔world`,
   registre `_spot_claims`, `claim_spot`/`release_spot`/`is_spot_free`/`entity_at_spot`,
   `spot_index`, `closest_free_spot`, débordement `_faceadjust`, regroupements
   véhicule/arbre/footprint. Façade `MapManager` renommée.
3. **Composants** — `C_GridSpot` ; suppression `C_NodeReserved`/`C_NodeBlocked` ;
   `C_Path` cell-based. `NodeQuery` renommé/adapté.
4. **PathfindingSystem** — cell path, zéro claim/réservation/réallocation.
5. **MovementSystem** — avance cell-par-cell + arrivée `closest_free_spot` +
   débordement. Suppression de l'ancienne machinerie.
6. **Combat / gather / build / detection / terminate / factory** — adaptation aux
   nouvelles API (renommage + position d'attaque/approche via `find_best_*`/`closest_free_spot`).
7. **Wire** — `MoveIntent.destination_cell`, `EventRouter`, `LocalSequencer`.
8. **Docs design** — override D-CONSO-2 ; réécriture SPATIAL_MODEL/CLAIMS/MOVEMENT_PATHFINDING ; archivage de l'historique quinconce.
9. **Nettoyage** — overlay, résidus de vocabulaire, probes de test.

---

## 9. Critères d'acceptation testables

**Le symptôme cible (régression du bug)**
- Une unité seule spawnée pour rejoindre un groupe va **directement** se ranger
  en queue derrière le groupe — **aucune marche-arrière**.
- Un ordre de groupe vers une cell : les unités convergent sans jitter
  d'arrivée ; débordement en **queue** le long de l'axe d'approche (look C&C),
  pas en anneau, pas d'oscillation.

**Modèle spatial**
- `PathfinderGraph.cell_node_count() == nombre de cells habitables` (≈ ÷5 vs avant).
- `find_path_cells(A, B)` retourne un `Array[Vector2i]` de cells adjacentes connectées.
- `spot_id_of(cell_of_spot(s), slot_of_spot(s)) == s` (bijection stable).
- `spot_world(spot_id)` = centre cell + offset du slot.

**Occupation / arrivée**
- À l'arrivée, le spot est saisi **une seule fois** ; `C_GridSpot.spot_id`
  correspond à un spot **libre au moment de la saisie** ; deux unités ne
  partagent jamais un spot.
- Cell pleine → l'unité déborde sur la cell voisine **côté approche** (pas une
  voisine arbitraire), sans revenir en arrière.
- Recrutement en rafale (10 unités, rally) → spots distincts, aucune
  superposition, **sans réservation**.
- Mort en transit → aucun spot fantôme (l'unité ne réservait rien ; au repos,
  `release_all_spots` suffit).

**Pathfinding**
- Le pathfinding ne thrash plus : aucune réécriture de chemin en transit, aucune
  recomputation en boucle. Pic CPU `PathfindingSystem` nettement réduit.
- Un bâtiment posé désactive ses cells ; les chemins les contournent.

**Combat (non-régression)**
- Position d'attaque = spot libre à portée du target, le plus proche de
  l'attaquant ; engagement en **anneau** autour de la cible (pas en queue).
- Métrique de portée en Euclidien world ; ennemi diagonalement adjacent à portée.

**Wire / déterminisme**
- `MoveIntent` sérialise une cell (`Vector2i`) ; aucun `spot_id` comme
  destination d'ordre sur le wire.
- `refs_validate_project` = 0 issue après chaque lot.

---

## 10. Décisions confirmées (livrées)

Toutes les décisions ci-dessous ont été **confirmées et livrées** :

1. **Renommage `PathfinderGraph` conservé** (vs `CellGraph`) — **confirmé** :
   nom conservé (graphe du pathfinder, désormais cells).
2. **`C_GridSpot { spot_id }`** (vs `C_Spot { id }`) — **confirmé** : préfixe
   spatial cohérent conservé.
3. **Arrival-grab sans réservation pour les moves joueur** — **confirmé**
   (cf. §4.3). Les moves **dirigés** (attaque/recrutement/gather/build) font
   exception : ils réservent leur spot cible en amont (`target_spot_id`).
   Risque résiduel surveillé en jeu : sur cartes très denses, une cell cible se
   remplit pendant le transit → l'unité déborde à l'arrivée (comportement voulu).
   Pas de réservation préventive de cell en V1.
4. **Connectivité 8 voisins** pour le graphe cells — **confirmé** (diagonales,
   `_CELL_NEIGHBOR_OFFSETS`).
5. **Tri par distance D9 dans `PathfindingSystem`** — **confirmé retiré** :
   inutile à la divergence (la contention est résolue à l'arrivée). À
   réintroduire seulement si le look de groupe l'exige.

---

## 11. Mises à jour documentaires à la livraison

- `design/README.md` : **D-CONSO-2 overridé** (cell-only) ; D-CONSO-1
  (destination-only) remplacé par arrival-grab ; D-CONSO-4 (réallocation
  deux-phases) remplacé par `closest_free_spot` + débordement ; glossaire
  (`node`=cell, `spot_id`=position, `slot`=index local). D-CONSO-3 et D-CONSO-5
  inchangés.
- `design/SPATIAL_MODEL.md` : réécriture (graphe cells, bijection spot,
  `MapManager`/`PathfinderGraph` cell-centrés).
- `design/SPATIAL_CLAIMS.md` : réécriture (arrival-grab, registre par spot,
  plus de réservation transit/destination, plus de release fantôme).
- `design/MOVEMENT_PATHFINDING.md` : réécriture (cell path + arrivée
  `closest_free_spot` + débordement `_faceadjust`).
- `ARCHITECTURE.md §3` : API `MapManager`/`PathfinderGraph` cell/spot.
- `SPECS.md §1, §3` : reformulation fonctionnelle (routing cell, jusqu'à 5
  unités/cell, débordement en queue) sans vocabulaire technique.
- Archivage : ce doc rejoint `refactor/archive/` une fois la migration livrée.

---

## 12. Hors-scope

- **FLOW_FIELD** (D-CONSO-5) : backlog V2 inchangé ; deviendrait même plus
  simple sur un graphe cell.
- **Grille iso** (ancien ARCHI_ISO_SLOT_GRID) : indépendant ; un graphe cell est
  un pas vers une éventuelle bascule iso, mais non engagé.
- **Avoidance / steering local** entre unités voisines : non couvert.
- **Réservation préventive de cell** (si la densité l'exige un jour) : non V1.

---

**Auteur** : agent Claude, rôle Architecte, session 2026-05-29.
**Statut** : DRAFT — override de D-CONSO-2 en attente de validation.
**Fil conducteur** : TIBERIANDAWN/CELL.H (la cell est l'unité de carte ; les
spots sont une sous-couche d'occupation ; le spot se choisit à l'arrivée).
