# Backlog — migration spatiale cell+spot (loose ends & évolutions)

> Backlog vivant des points différés pendant la migration "cell+spot"
> (cf. `CELL_ROUTING_MIGRATION.md`, **livrée**). Sépare ce qui **reste à finir**
> de la migration de ce qui est une **évolution future** de design. Survit à
> l'archivage de la migration.
>
> **État global** : le cœur de la migration (graphe de cells, couche spot,
> arrival-grab, moves dirigés, wire cell, suppression quinconce) est **livré**.
> Restent surtout des évolutions de design (timer prod, steering, véhicules) et
> un peu de nettoyage de code mort.

## Évolutions de design (futures)

### B-EVO-1 — Spawn soumis à timer de production + déplacement initial *(demandé par l'utilisateur)* — **RESTANT**
Aujourd'hui le recrutement est **instantané** : un spam de clics produit un *burst*
de spawns dans le même tick sequencer, **tous empilés au même point de spawn**
(cause d'un gros amas qui se sépare, et de superposition en transit — cf. B-EVO-6).
Quand la **production passera sous timer** (file de production, 1 spawn par
cooldown), le burst **ne se produira plus** : sortie **une à une**, de cells de
sortie **réparties** → bien moins de superposition.

À ce moment-là, **reparler de la mécanique de spawn et du déplacement initial** :
- exit sur une **`ExitList` d'offsets de cell** autour du footprint, première libre ;
- **gate + retry** si aucune cell de sortie libre (au lieu de spawner-puis-empiler) ;
- un seul move dirigé `exit → rally`.

**Référence C&C (TIBERIANDAWN/BUILDING.CPP) — pattern à reproduire :**
- À la complétion, `Exit_Object(unit)` **gate** sur une cell de sortie libre. Codes :
  `0` = échec → abandon+remboursement ; `1` = **bloqué → `PlacementDelay=3s`, unité
  RETENUE, retry** ; `2` = succès.
- Cell de sortie = scan d'une **`ExitList` d'offsets**, première libre (`Can_Enter_Cell == MOVE_OK`).
- Après sortie : `MISSION_MOVE` + `Assign_Destination(exit_cell)` + `Scatter` (infanterie) ;
  véhicules : radio/tether/`MISSION_UNLOAD`.
- **Pas de rally point en TD** (rally = Red Alert+). Le rally de Tiny Warriors est
  une addition ; le cas « rally plein » est notre design (retenu : **remplissage
  groupé par cell**, déjà implémenté — cf. B-EVO-4).

**Leçon** : la résolution de placement est une affaire de **production/bâtiment**,
jamais de MovementSystem ; on **gate + retry** au lieu de déborder/empiler.

### B-EVO-2 — Réattribution de voie de transit (obstacle-aware) — **RESTANT**
La voie de transit (`C_Path.lane_slot`) est un offset **fixe** pour tout le trajet.
Évolution : basculer sur un slot plus dégagé pour une cell donnée si la voie longe
un obstacle. Non nécessaire tant que le rendu de transit convient.

### B-EVO-3 — Mouvement des véhicules sur cell+spot — **RESTANT**
Aucune unité véhicule n'existe encore ; le `MovementSystem` traite tout en
infanterie. À reprendre quand un véhicule (occupe la cell entière) sera ajouté
(claim de cell-block via `claim_cell_block`, pas de spot intra-cell).

### B-EVO-4 — Overflow rally : remplissage groupé par cell — **FAIT**
Décision retenue et **livrée** : **remplissage groupé cell par cell**
(`C_ProductionCapability.rally_cells` = liste ordonnée de cells calculée à la
pose par `o_production_capability_added` ; `LocalSequencer._translate_recruit`
alloue le premier spot libre en parcourant les cells dans l'ordre, 5 spots avant
la cell suivante ; re-remplit les trous via les futures recrues, sans re-shuffle).
Anneau isotrope et file côté approche écartés.

### B-EVO-5 — Vérification à la pose de bâtiment (rally/cells dispo) *(demandé par l'utilisateur)* — **RESTANT**
Quand un bâtiment est posé, **vérifier/avertir** s'il couvre le rally d'un autre
bâtiment (ou réduit trop ses cells libres). Robustesse runtime déjà acquise
(la liste de rally exclut les cells de footprint à la génération ET `is_spot_free`
les exclut au runtime → dégrade proprement), donc **non bloquant** ; couche **UX**
au-dessus. À brancher quand le flux de placement sera durci.

### B-EVO-6 — Évitement local / séparation (steering) *(demandé par l'utilisateur)* — **EN COURS (spec Phase 1)**
> **MAJ** : direction de conception arrêtée — **pas** de steering continu, mais un
> **modèle de réservation de slot dure** (régime conservateur, granularité spot,
> snapshot-pur, aligné C&C). **Phase 1 transit-vs-transit spec'd** dans
> `STEERING_SPEC.md` (substrat réservation dure + bump-and-wait + tiebreak + yield ;
> design technique complet : registre tri-état, `C_Path`, algorithme `MovementSystem`).
> Exploration d'options conservée dans `STEERING.md`. Différé : déflexion latérale
> (scatter de transit), coordination de voie (Option C), coûts A\* (prévention),
> scatter d'unité posée.

Modèle actuel = **arrival-grab** : aucun claim de transit → les unités **se
traversent en mouvement** (distinct au repos seulement). C'est le compromis qui a
**supprimé le jitter/backtrack**. Conséquence : superposition visible **pendant le
déplacement** (surtout en recrutement, amplifiée par le spawn empilé — cf. B-EVO-1).
**Solution propre** : une couche d'**évitement local / séparation** (steering,
type boids-séparation ou RVO/ORCA-lite) → mouvement fluide **sans** superposition et
**sans** la rigidité/jitter des claims de transit. Feature dédiée, à part du
pathfinding. Décision actuelle : **accepter la superposition en transit** ; steering
quand on voudra la finition visuelle du mouvement de groupe.
Option intermédiaire (moins complète) si besoin avant le steering : routing qui
**évite les cells entièrement occupées** (niveau cell, coût dynamique modéré) — ne
règle que le passage à travers les amas au repos, pas le chevauchement intra-flux.

## Restes de migration

### B-MIG-1 — Décommissionnement `C_GridNode` pour l'infanterie — **FAIT**
`C_GridNode` est **entièrement supprimé** du code actif (plus de fichier
`c_grid_node.gd` ; les seules occurrences restantes du nom sont des commentaires
historiques « plus de C_GridNode »). Tous les lookups par cell
(`DetectionSystem`/`AttackSystem`, `event_router`, `o_projectile_arrival`,
`s_gather`/`s_gather_hit_event`) sont passés sur
`world_to_cell(EcsHelpers.logical_world(entity))` — donc à jour pendant le
mouvement. Les queries spatiales utilisent `C_GridSpot`.

### B-MIG-2 — Approche gather/build spot-based — **FAIT**
`GatherSystem`/`BuildOrderSystem` choisissent leur spot d'approche via
`MapManager.find_best_spot` + `NodeQuery.and_([spot_free(),
spot_adjacent_to_footprint(cells)])` (recherche spot-based cohérente avec le
combat), puis posent un **move dirigé** (`target_spot_id`) vers ce spot, avec
garde anti-reset pour ne pas fuir de claims. L'ancien `find_best_node` (quinconce)
n'est plus utilisé.

### B-MIG-3 — Overflow de spawn : `approach_origin` dégénéré (mineur) — **RESTANT (mineur)**
Largement absorbé par l'allocation rally en amont (remplissage groupé) et le
blocage footprint. Sera de toute façon revu avec B-EVO-1 (ExitList + gate).

### B-MIG-4 — Wire en cell — **FAIT**
`MoveIntent.destination_cell: Vector2i` (sérialisé `[x, y]`) ; `EventRouter`
résout via `MapManager.world_to_cell` ; `LocalSequencer._translate_move` valide
(`has_cell_node` / `not is_cell_disabled`) puis pose `C_MoveOrder.destination =
graph.cell_center_world(cell)`.

### B-MIG-5 — Suppression de la quinconce + consolidation doc — **FAIT**
- Supprimé : build 5-nodes/cell, API node (`claim_node`/`node_position`/
  `cell_node_ids`…), `_node_claims`, composants `C_NodeReserved`/`C_NodeBlocked`,
  `C_GridNode`. Le graphe est désormais 1 node A\* = 1 cell (8-voisins) + couche
  spot.
- Doc : **D-CONSO-2 overridé** dans `design/README.md` ;
  `design/SPATIAL_MODEL.md` / `SPATIAL_CLAIMS.md` / `MOVEMENT_PATHFINDING.md`
  réécrits pour le modèle cell+spot ; `ARCHITECTURE.md §3` aligné ;
  `CELL_ROUTING_MIGRATION.md` passé LIVRÉ (archivable).
- *Reste cosmétique* : **définition spawn/rally en offsets de cell** dans la
  recipe (aujourd'hui `spawn_offset_world`/`rally_offset_world`, résolus en
  cells par `o_production_capability_added`). Robustesse, non bloquant.

### B-MIG-6 — Dette doc de la migration — **FAIT**
`CELL_ROUTING_MIGRATION.md` corrigé : statut **LIVRÉ** + bilan en tête ; §8
clarifié (stratégie **additive**, pas cut-net) ; §10 décisions marquées
**confirmées** ; §4.1/§5 `PackedVector2iArray` (inexistant) → `Array[Vector2i]` ;
critères §9 alignés sur les vrais noms (`cell_node_count`, `release_all_spots`).

### B-MIG-7 — Nettoyage code résiduel — **RESTANT**
Fichiers morts / vestiges à retirer (aucun impact fonctionnel, hors scope doc) :
- `res://map/OBSOLETE_pathfinder_graph.gd` — ancien graphe quinconce, code mort
  (plus référencé). À supprimer.
- `res://shared/debug_renderer.gd` — `DebugRenderer` réduit à un **no-op**
  (`_draw` vide depuis la suppression de `C_NodeReserved`), mais encore **attaché
  par 6 scènes test** (`test_02/03/04/07/08/09`). À retirer du code **et** des
  scènes, ou ré-implémenter sur le modèle cell+spot si un overlay d'occupation
  s'avère utile.
- **Doublon racine de l'ex-autoload MapManager** : `res://map_manager.gd` (stub
  `extends Node` vide) + la scène orpheline `res://map/map_manager.tscn` qui
  pointe dessus. Vestiges de l'époque où `MapManager` était un autoload ; la
  façade statique vit dans `res://map/map_manager.gd`. À supprimer.
- Renommage cosmétique `C_Projectile.target_slot` → `target_cell` (le champ
  contient une cell, pas un slot). 3 sites : `c_projectile.gd`, `s_attack.gd`,
  `o_projectile_arrival.gd`.

---

**Auteur** : agent Claude, rôle Architecte. Tenu à jour au fil de la migration.
