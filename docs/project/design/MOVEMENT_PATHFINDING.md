# Déplacement & pathfinding

> Comment une unité va d'un point A à un point B : calcul de chemin A\* sur le
> graphe de **cells**, transit sur une **voie**, et saisie du **spot** d'arrivée.
> S'appuie sur [SPATIAL_MODEL.md](SPATIAL_MODEL.md) (graphe de cells, `spot_id`)
> et [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) (arrival-grab).

## Objet

Transformer un ordre de déplacement (`C_MoveOrder`, destination en monde) en un
chemin de **cells**, puis faire avancer l'entité le long de ce chemin, tout en
évitant les superpositions **au repos** et en convergeant proprement quand
plusieurs unités visent la même zone — sans le jitter / la marche-arrière du
modèle quinconce abandonné.

## État d'implémentation

- A\* de cells (`PathfinderGraph.find_path_cells` + `C_Path`) : **livré**.
- **Arrival-grab** (saisie du spot à l'entrée de la cell de destination) :
  **livré**.
- **Voie de transit** (`C_Path.lane_slot`) : **livré**.
- **Overflow** (cell pleine → spot proche / cell voisine) : **livré**.
- **Moves dirigés** (`target_spot_id`) : **livré** (combat, recrutement,
  approche gather/build).
- **Remplissage rally groupé par cell** : **livré** (cf. [RECRUITMENT.md](RECRUITMENT.md)).
- **FLOW_FIELD** (D-CONSO-5) : **backlog V2** (cf. *Évolutions futures*).

## Calcul de chemin (A\* de cells)

- `PathfinderGraph` détient un `AStar2D` à **1 node par cell habitable**
  (8-voisins). Le pathfinding raisonne en **cells**.
- `MapManager.graph.find_path_cells(from_world, to_world) -> Array[Vector2i]`
  retourne la suite de cells traversées (première cell incluse), vide si pas de
  chemin. **`Array[Vector2i]`**, pas `PackedVector2iArray` (inexistant dans
  Godot).
- **Métrique** : Euclidien monde partout, **sauf** l'adjacence (gather, build)
  qui est une **Chebyshev = 1** sur cells — concept distinct, voir
  [SPATIAL_MODEL.md](SPATIAL_MODEL.md).
- **Claims-unaware** : l'occupation des unités ne désactive **pas** de cells
  pour l'A\* (les unités se traversent en transit). Seuls les **footprints** de
  bâtiments désactivent des cells (`set_cell_disabled`) ; A\* les contourne. La
  plénitude d'une cell est gérée **à l'arrivée** (overflow), pas dans l'A\*.
  Conséquence : plus aucun toggle/restore claims-aware (le churn associé a
  disparu).

## `PathfindingSystem` — de l'ordre au chemin

Transforme `C_MoveOrder → C_Path` pour **tous** les types d'ordre (joueur, AUTO
issu de `DetectionSystem`/`BehaviourSystem`, approche d'attaque, recrutement,
approche gather/build). À chaque ordre traité :

1. **Annule l'état précédent** : si un `C_Path` existe, relâche son
   `arrival_spot_id` éventuel et le retire.
2. **Libère le spot de présence** (`C_GridSpot.spot_id`, l'unité part).
3. **Distingue le type d'ordre** via `C_MoveOrder.target_spot_id` :
   - `-1` = **move libre** : `dest_world = order.destination` ; `C_Path` posé
     avec `arrival_spot_id = -1` (le spot sera saisi à l'arrivée).
   - `>= 0` = **move dirigé** : `dest_world = spot_world(target_spot_id)` ;
     `C_Path.arrival_spot_id = target_spot_id` (spot **déjà claim par
     l'appelant** — pas de re-claim, pas de `closest_free_spot`).
4. Calcule `find_path_cells(loc.position, dest_world)`. Si vide → aucun `C_Path`
   posé (l'ordre est consommé quand même).
5. Pose `C_Path` : `cells`, `current_index` (= 1 si le chemin a plus d'une
   cell, sinon 0), `priority`, `arrival_spot_id`, et **`lane_slot` =
   `spot_index(cell de départ, loc.position)`** (voie de transit fixe).

> Pas de tri par distance, pas de logique claims-aware, pas de réservation pour
> les moves libres : la contention de placement est résolue à l'arrivée.

## `MovementSystem` — transit + arrivée (arrival-grab)

Fait progresser les unités le long de `C_Path`, cell par cell. Tourne **avant**
`BehaviourSystem` (`Runs.Before`) pour que les décisions de portée/arrêt opèrent
sur la position fraîchement mise à jour.

### Transit (`current_index < cells.size() - 1`)

- Vise la **voie** de la cell courante : `spot_world(cells[current_index],
  lane_slot)` — **pas le centre**. Ce slot de voie fixe évite que toutes les
  unités convergent sur le centre des cells intermédiaires.
- À l'arrivée sur le waypoint, incrémente `current_index`. Aucun claim, aucun
  release pendant le transit.

### Approche destination (`current_index >= cells.size() - 1`)

- **Saisie du spot d'arrivée** (si `arrival_spot_id == -1`, donc move libre) :
  1. `closest_free_spot(dest_cell, loc.position)` → spot libre « en queue » côté
     approche (centre privilégié si approche directe).
  2. Si `-1` (cell pleine) → **overflow** : `find_best_spot(spot_free(),
     closest_world_to_spot(loc.position), dest_cell, OVERFLOW_SEARCH_RADIUS)` —
     recherche **unique bornée** (pas de cascade) du spot libre le plus proche
     de l'unité autour du rally.
  3. Si toujours `-1` → `_settle_fallback` (se pose dans un spot libre de la cell
     courante si possible, sinon abandonne le `C_Path`).
  4. `claim_spot(spot, entity)` (atomique ; si race au même tick → retente au
     tick suivant). Pose `arrival_spot_id`.
  5. Si le spot saisi tombe dans une **cell voisine** (overflow), **re-route**
     vers elle (`find_path_cells` vers `spot_world(spot)`) — devient de fait un
     move dirigé sur le spot déjà claim.
- **Move dirigé** (`arrival_spot_id` déjà rempli) : pas de saisie, on va droit
  au spot.
- **Pose** : avance vers `spot_world(arrival_spot_id)` ; à l'arrivée, `_settle`
  écrit `C_GridSpot.spot_id = arrival_spot_id` et retire `C_Path`.

Le facing (`C_AnimationState.facing`) est mis à jour pendant le pas physique
(`_step_toward`) et conservé après l'arrêt.

> **Pourquoi plus de marche-arrière** : l'unité route vers une *cell* et ne
> s'engage sur **aucun spot** en transit. Elle saisit le spot quand elle entre
> dans la cell — toujours « devant » ou « dans » la cell qu'elle pénètre, jamais
> derrière. L'overflow choisit un spot/voisine **côté approche** : elle s'arrête
> une cell plus tôt au lieu de revenir. La queue se forme par accumulation.

## Débordement directionnel (overflow)

Deux niveaux, tous **à l'arrivée** :

- **Spot proche** (`MovementSystem`) : `find_best_spot` prend le spot libre le
  plus proche de l'unité dans un rayon Chebyshev borné autour de la cell de
  destination.
- **Cell voisine** (`MapManager.overflow_cell(dest_cell, approach_origin)`,
  miroir C&C `Basic_Path` `_faceadjust`) : quand une cell est pleine, sonde les
  voisines **biaisées par la direction d'approche** selon
  `_FACEADJUST = [0, +1, -1, +2, -2, +3, -3, +4]` (probe d'abord la voisine pile
  côté approche, puis en éventail), retourne la première habitable non pleine
  (`NO_CELL` si aucune). Produit la **traînée en queue** caractéristique de C&C.

## Moves dirigés (combat, recrutement, approche)

Quand l'appelant connaît à l'avance la position cible exacte (un spot précis), il
**claim ce spot en amont** et pose un `C_MoveOrder.target_spot_id`. Pas
d'arrival-grab : `PathfindingSystem` recopie le spot dans `arrival_spot_id`,
`MovementSystem` marche droit dessus.

- **Combat** (`BehaviourSystem._handle_attack`, hors portée) : spot d'attaque =
  `find_best_spot(and_([spot_free(), spot_in_world_range(target_world,
  range_world)]), closest_world_to_spot(my_world), target_cell, ceil(range))`,
  puis `claim_spot` + move dirigé. Donne un engagement **en anneau** autour de la
  cible (le plus proche libre à portée).
- **Approche gather/build** (`GatherSystem` / `BuildOrderSystem`) : spot libre
  adjacent au footprint = `find_best_spot(and_([spot_free(),
  spot_adjacent_to_footprint(cells)]), closest_world_to_spot(peon), …)`, puis
  `claim_spot` + move dirigé. Une **garde anti-reset** (présence de `C_Path` /
  `C_MoveOrder` / `C_CommandEvent`) empêche de re-poser l'approche et de fuir des
  claims.
- **Recrutement** (`LocalSequencer._translate_recruit`) : voir ci-dessous.

## Remplissage rally groupé par cell (recrutement)

Le rally d'un bâtiment producteur est rempli **cell par cell**, pas en anneau ni
en file isotrope :

- `C_ProductionCapability.rally_cells` : liste **ordonnée** de cells calculée à
  la pose du composant (observer `o_production_capability_added`).
- À chaque recrutement, `_translate_recruit` parcourt `rally_cells` dans l'ordre
  et, pour chaque cell, ses 5 slots ; il prend le **premier spot libre**
  (`is_spot_free`), le `claim_spot`, libère le spot de spawn, puis pose un
  **move dirigé** (`target_spot_id`) de la recrue vers ce spot.
- Effet : les recrues se **groupent** (la cell courante se remplit avant la
  suivante) et les **trous** laissés par des unités reparties sont **re-remplis**
  sans re-shuffle des unités déjà en place. Rally saturé → la recrue reste sur
  son spot de spawn (dégradation gracieuse).

## Critères d'acceptation testables

- Une unité seule rejoignant un groupe va **directement** se ranger en queue —
  **aucune marche-arrière**.
- Un ordre groupé vers une cell : destinations **distinctes** (deux unités ne
  partagent jamais un spot au repos), débordement en **queue** le long de l'axe
  d'approche (look C&C), pas en anneau, sans oscillation.
- En transit, les unités peuvent se chevaucher (elles se traversent) ; aucun
  thrashing de chemin (pas de réécriture en boucle).
- Cell pleine → l'unité déborde sur la cell voisine **côté approche**, sans
  revenir en arrière.
- Recrutement en rafale → spots distincts, remplissage groupé cell-par-cell.
- Combat : position d'attaque = spot libre à portée le plus proche de
  l'attaquant ; engagement en anneau.
- Un bâtiment posé désactive ses cells ; les chemins les contournent.
- Le pic CPU de `PathfindingSystem` est réduit vs l'ancien modèle (plus de
  claims-aware, plus de replan/réallocation).

## Évolutions futures (backlog non engagé)

### Évitement local / séparation (steering)

Le modèle arrival-grab tolère la **superposition en transit** (compromis
anti-jitter). Pour un mouvement de groupe fluide **sans** superposition visible,
une couche d'**évitement local / séparation** (boids-séparation ou RVO/ORCA-lite)
est envisagée — feature dédiée, à part du pathfinding. Cf.
`SPATIAL_MIGRATION_BACKLOG.md` B-EVO-6. Décision actuelle : **accepter la
superposition en transit** ; steering quand la finition visuelle sera prioritaire.

### FLOW_FIELD — champ vectoriel partagé (V2)

Pour les **ordres groupés (≥ 3 unités)**, remplacer le pathfinding A\* per-unit
par un **champ de coûts partagé** (BFS inverse depuis la cell cible). Devenu plus
simple sur un graphe de cells. **Non engagé** — à déclencher uniquement si
l'arrival-grab montre des pathologies de groupe en jeu. Cf.
`refactor/archive/FLOW_FIELD.md`.

## Pointeurs

- `MapManager.graph.find_path_cells`, `closest_free_spot`, `find_best_spot`,
  `overflow_cell`, `spot_index`.
- `NodeQuery.spot_free` / `spot_in_world_range` / `spot_adjacent_to_footprint` /
  `closest_world_to_spot`.
- Systèmes : `PathfindingSystem`, `MovementSystem`, `RenderSystem`,
  `BehaviourSystem`, `DetectionSystem`, `GatherSystem`, `BuildOrderSystem`.
- Composants : `C_MoveOrder` (+ `target_spot_id`), `C_Path` (`cells`,
  `lane_slot`, `arrival_spot_id`), `C_GridSpot`, `C_Locatable`,
  `C_ProductionCapability` (`rally_cells`).
- Constantes : `Constants.OVERFLOW_SEARCH_RADIUS`.
- Migration : `refactor/CELL_ROUTING_MIGRATION.md` (livrée).
- Historique : `refactor/archive/ARCHI_PATHFINDING.md`,
  `ARCHI_PATHFINDING_STAB.md`, `LAZY_PATH_INVALIDATION.md`, `FLOW_FIELD.md`,
  `CNC_DIRECTIONAL_BIAS.md`.
