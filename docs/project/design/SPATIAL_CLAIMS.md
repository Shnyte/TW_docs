# Occupation spatiale (claims de spot)

> Comment les entités se réservent des positions sur la grille pour éviter de se
> superposer **au repos**. Socle de [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md),
> [RECRUITMENT.md](RECRUITMENT.md) et [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md).
> Modèle spatial : voir [SPATIAL_MODEL.md](SPATIAL_MODEL.md).

## Objet

Un **claim** est la réservation d'un `spot_id` par une `Entity` dans un registre
centralisé porté par `MapManager`. Il garantit qu'aucune autre entité ne
revendique le même spot, donc l'exclusion mutuelle des positions de gameplay
**au repos** (repos, position d'attaque réservée, point de ralliement).

Modèle livré (migration `CELL_ROUTING`) : **arrival-grab**. Une unité en
mouvement **ne réserve rien** ; elle saisit un spot libre **à l'arrivée** dans
sa cell de destination. Les **moves dirigés** (attaque, recrutement, approche
gather/build) font exception : ils réservent leur **spot cible en amont**. Ce
modèle a remplacé le destination-only (D-CONSO-1 superseded) et a éliminé le
jitter / la marche-arrière à l'arrivée.

## État d'implémentation

- **Registre d'occupation par spot (`_spot_claims` + index inversé) : livré.**
- **Arrival-grab (saisie à l'arrivée, aucun claim de transit) : livré.**
- **Moves dirigés (réservation amont du spot cible) : livré** pour combat,
  recrutement, approche gather/build.

## Registre

Porté par `MapManagerCore` (RefCounted, derrière la façade statique `MapManager`) :

| Structure | Contenu |
|---|---|
| `_spot_claims: Dictionary` | `spot_id (int) → Entity` qui revendique ce spot. Un spot = un revendiquant max. |
| `_entity_spot_claims: Dictionary` | `Entity → Array[int]` (index inversé : tous les spots revendiqués par une entité). |

L'index inversé permet une libération globale `O(k)` à la mort d'une entité sans
parcourir tout le registre. Ce ne sont **pas** des composants ECS (l'état vit
dans le registre runtime). C'est l'**unique couche d'occupation** depuis la
suppression de l'API node (graphe quinconce).

### API publique (façade `MapManager`)

```
claim_spot(spot_id: int, entity: Entity) -> bool     # idempotent ; false si pris par un autre
release_spot(spot_id: int) -> void                   # sans effet si non claim
is_spot_free(spot_id: int) -> bool                   # libre = valide, sans claim, ET cell non désactivée
entity_at_spot(spot_id: int) -> Entity               # null si libre
release_all_spots(entity: Entity) -> void            # idempotent — mort, cleanup, nouvel ordre
claim_cell_block(...) / release_cell_block(...)       # véhicule : 5 spots d'une cell
claim_quadrants(...) / release_quadrants(...)         # ressource : 4 spots quadrants (centre libre)
```

- `claim_spot` est **idempotent** : re-claimer un spot déjà revendiqué par la
  même entité renvoie `true` sans rien changer ; refuse (`false`) si un autre
  l'occupe. Il est **atomique et immédiat** (pas via CommandBuffer) : deux
  unités arrivant sur la même cell au même tick sont traitées dans l'ordre
  déterministe ; la première claim un spot, la seconde voit ce spot pris et en
  obtient un autre.
- `is_spot_free` exclut les spots des **cells désactivées** (footprint
  bâtiment) — on ne peut jamais saisir un spot à l'intérieur d'un footprint.
- `entity_at_spot` a la sémantique **« revendique »** (= au repos sur ce spot
  ou réservé via un move dirigé), pas « physiquement présent en transit ».

## Modèle arrival-grab

Deux régimes, **aucun claim de transit** :

| Phase de l'entité | Claims posés |
|---|---|
| **Au repos** | Claim de **présence** sur `C_GridSpot.spot_id`. |
| **En mouvement (move libre)** | **Aucun claim.** L'unité voyage sur une voie (`C_Path.lane_slot`) et saisit son spot **à l'arrivée**. |
| **En mouvement (move dirigé)** | Le **spot cible est déjà claim par l'appelant** avant la pose de l'ordre (`C_MoveOrder.target_spot_id`, recopié dans `C_Path.arrival_spot_id`). Pas d'arrival-grab. |

Composants : `C_GridSpot { spot_id }` (spot de repos), `C_Path { cells,
current_index, priority, arrival_spot_id, lane_slot }` (route + spot d'arrivée,
`-1` tant qu'aucun n'est saisi). `C_NodeReserved` / `C_NodeBlocked` **n'existent
plus**.

### Cycle de vie d'une unité (move joueur, arrival-grab)

1. **Spawn** → `UnitFactory` claim un spot de présence (`C_GridSpot.spot_id`).
2. **Ordre de déplacement** → `PathfindingSystem`, à la transformation
   `C_MoveOrder → C_Path` :
   - relâche le spot d'arrivée éventuel d'un ancien `C_Path` (ré-ordre),
   - **libère le spot de présence courant** (`C_GridSpot.spot_id`, l'unité part),
   - calcule le chemin de cells (`find_path_cells`),
   - pose `C_Path` (cells + `lane_slot` = `spot_index` de la cell de départ) avec
     `arrival_spot_id = -1`. **Aucun claim.**
3. **Transit** → `MovementSystem` avance cell-à-cell sur la voie (`lane_slot`),
   **sans claim ni release**.
4. **Arrivée** (entrée dans la dernière cell) → `closest_free_spot(dest_cell,
   position courante)` retourne un spot libre « en queue » côté approche → si la
   cell est pleine, `find_best_spot` cherche un spot libre proche dans un rayon
   borné (`OVERFLOW_SEARCH_RADIUS`) → `claim_spot` → `_settle` écrit
   `C_GridSpot.spot_id` et retire `C_Path`.
5. **Mort / cleanup** → `TerminateSystem` appelle `release_all_spots` ; tout spot
   (présence, arrivée en transit, bloc véhicule, quadrants) est libéré d'un coup.

### Cycle de vie (move dirigé)

Pour combat / recrutement / approche gather/build, l'appelant :
1. choisit le spot cible (`find_best_spot` pour le combat/approche ; parcours
   ordonné de `rally_cells` pour le recrutement),
2. **claim ce spot immédiatement** (`claim_spot`),
3. pose un `C_MoveOrder` avec `target_spot_id = spot` et `destination =
   spot_world(spot)`.

`PathfindingSystem` recopie `target_spot_id` dans `C_Path.arrival_spot_id` (pas
de re-claim, pas de `closest_free_spot`) ; `MovementSystem` marche droit sur le
spot puis se pose. La réservation amont garantit qu'aucune autre unité ne prendra
ce spot pendant l'approche.

### Qui claim / qui libère

| Acteur | Pose | Libère |
|---|---|---|
| `UnitFactory` (spawn) | présence (`C_GridSpot.spot_id`) | — |
| `PathfindingSystem` (tout ordre) | — (move libre) ; recopie `target_spot_id` (move dirigé, déjà claim) | présence courante + spot d'arrivée d'un ancien `C_Path` |
| `MovementSystem` (arrivée) | **spot d'arrivée** (arrival-grab) puis présence (`_settle`) | — |
| `BehaviourSystem._handle_attack` | **spot d'attaque** (move dirigé) | — |
| `BehaviourSystem._stop_movement` | présence dans la cell courante à l'arrêt anticipé | le spot d'arrivée du `C_Path` annulé |
| `GatherSystem` / `BuildOrderSystem` (approche) | **spot d'approche** adjacent (move dirigé) | — |
| `LocalSequencer._translate_recruit` | **spot de rally** (move dirigé) + libère le spot de spawn | — |
| `TerminateSystem` | — | tout via `release_all_spots` |

> **Arrêt anticipé (`_stop_movement`)** : quand une unité interrompt son
> déplacement avant l'arrivée (ex. cible déjà à portée), elle relâche le spot
> d'arrivée éventuel du `C_Path`, retire `C_Path`, puis saisit le spot libre le
> plus proche de sa cell courante (`closest_free_spot` + `claim_spot`) et s'y
> snappe (devient son spot de repos). Pas de « release fantôme » possible :
> il n'y a aucun spot de transit à libérer par erreur.

## Footprint de bâtiment — canal séparé

L'occupation par un bâtiment (`claim_footprint`) est sur un **canal distinct** :
elle utilise `set_cell_disabled` (désactivation des cells couvertes dans le
graphe A\*), **pas** `_spot_claims`. C'est une réservation statique permanente,
sémantiquement différente d'un claim transitoire d'unité :
- le routing (`find_path_cells`) contourne les cells désactivées ;
- `is_spot_free` exclut les spots de toute cell désactivée.

`TerminateSystem` libère ce canal séparément (`release_footprint`) en plus de
`release_all_spots`. Voir [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md).

## Occupation groupée (véhicule, arbre)

- **Véhicule** = `claim_cell_block(cell)` : réserve atomiquement les **5 spots**
  d'une cell (centre + 4 quadrants). Refuse si la cell n'a pas de node, si un
  spot est indisponible (cell désactivée) ou déjà claim par un tiers.
- **Arbre / source** = `claim_quadrants(cell)` : réserve les **4 spots
  quadrants** (slots 1..4), laisse le **spot centre libre** comme passage
  traversable. Atomique : échec sans rien claim si un quadrant n'est pas libre.

## Critères d'acceptation testables

- À tout instant, `_entity_spot_claims[entity]` ne contient que les spots
  réellement réservés (1 au repos pour l'infanterie ; 4 ou 5 pour
  arbre/véhicule). Aucun spot fantôme après une mort en transit (l'unité ne
  réservait rien).
- Deux unités ne partagent jamais le même `spot_id` au repos.
- À l'arrivée, le spot est saisi **une seule fois** ; `C_GridSpot.spot_id`
  correspond à un spot **libre au moment de la saisie**.
- Une unité **A** au repos ne perd jamais son claim parce qu'une unité **B**
  passe à proximité ou s'arrête (`_stop_movement`) près d'elle.
- Plusieurs recrutements vers un même rally se distribuent sur des spots
  distincts (remplissage groupé par cell ; move dirigé qui réserve en amont).
- `release_all_spots(entity)` est idempotent (double appel sans effet).
- `is_spot_free` retourne `false` pour tout spot d'une cell de footprint.

## Dette & nettoyage connus

- Approche gather/build : la **recherche du spot** d'approche est déjà
  spot-based (`find_best_spot` + `spot_adjacent_to_footprint`) ; le test
  d'adjacence du peon dérive sa cell de `world_to_cell(logical_world(entity))`.
  Reste à finir le décommissionnement de `C_GridNode` (cf.
  `SPATIAL_MIGRATION_BACKLOG.md` B-MIG-1/B-MIG-2).
- Unification footprint ↔ claims de spot sous une API commune : backlog non
  engagé (canaux volontairement distincts aujourd'hui).

## Pointeurs

- Registre : `MapManagerCore` (derrière `MapManager`), cf.
  [SPATIAL_MODEL.md](SPATIAL_MODEL.md).
- Consommateurs : `PathfindingSystem`, `MovementSystem`, `BehaviourSystem`,
  `GatherSystem`, `BuildOrderSystem`, `LocalSequencer`, `TerminateSystem`,
  `UnitFactory`.
- Composants : `C_GridSpot`, `C_Path`, `C_GridFootprint`.
- Migration : `refactor/CELL_ROUTING_MIGRATION.md` (livrée).
- Historique : `refactor/archive/CLAIMS_REGISTRY.md`,
  `CLAIMS_REGISTRY_PHASE2.md`, `DROP_TRANSIT_CLAIMS_EXPERIMENT.md`.
