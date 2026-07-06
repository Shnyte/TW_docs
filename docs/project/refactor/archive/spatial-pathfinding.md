# Archives — Spatial & pathfinding

!!! abstract "Historique de motivation — non maintenu"
    Notes d'exploration antérieures au modèle **cell-routing + arrival-grab** actuel.
    Superséde par [Modèle spatial](../../design/SPATIAL_MODEL.md),
    [Réservations](../../design/SPATIAL_CLAIMS.md) et
    [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md). Conservé pour la
    motivation ; ne pas s'y fier pour l'état courant. Originaux détaillés dans le dépôt Godot.

## Grille iso comme source de vérité spatiale

Cette note explorait le remplacement du graphe quinconce synthétique (5 nodes A* par
cell carrée 64×64 + connexions inter-cells codées à la main) par un `TileMapLayer`
isométrique natif, promu source de vérité unique : 1 cell iso = 1 slot = 1 node A*,
custom data `blocked`/`cost`/`type` peintes en éditeur, l'`AStar2D` réduit à un cache
runtime reconstruit au chargement. L'API publique `MapManager.*` et le wire `node_id`
restaient intégralement préservés ; la cell carrée survivait comme abstraction logique
(footprints, conversion souris, Chebyshev) via une bijection 1:5. Gains visés :
builder passant de ~120 à ~30 lignes, `closest_node_id` en O(1), terrain éditable et
sérialisable, FlowField futur plus rapide. Resté à l'état DRAFT, décision jamais actée.
Le modèle spatial courant conserve un A* cell-only avec couche spot dédiée plutôt que
la grille iso.

*Statut : abandonné / supersédé par [Modèle spatial](../../design/SPATIAL_MODEL.md).*

## Pathfinding unifié sur graphe quinconce

Roadmap de la migration depuis le double système « cell + slot » vers un graphe A*
unique où chaque slot devient un node (motif quinconce, 5 nodes par cell). Elle actait
les décisions clés — node id `int`, composants `C_GridNode`/`C_NodeReserved`/`C_Path`
hybride (`node_ids` + `world_positions`), primitive `NodeQuery` de filtres/scorers
composables, séparation `PathfinderGraph`/`MapManager`, distances Euclidiennes partout
sauf adjacence gather/build — et découpait le travail en lots A→G livrés « cut net ».
La migration a effectivement été appliquée et validée statiquement (`refs_validate = 0`).
Ce graphe quinconce a depuis été remplacé : le modèle courant route en cell-only puis
attribue le spot d'arrivée (arrival-grab), abandonnant les 5 nodes synthétiques par cell.

*Statut : supersédé par [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md) et [Modèle spatial](../../design/SPATIAL_MODEL.md).*

## Figeage des décisions pathfinding (addendum)

Court addendum de stabilisation listant, à un instant donné, la référence gelée
(doc d'archi, SPECS, code en place) et surtout les options explicitement écartées :
cells 32×32, Chebyshev généralisé, variantes hybrides Chebyshev/Euclidien, cohabitation
transitoire de deux pathfinders, fusion `MapManager`+`PathfinderGraph`, adressage
`Vector2i`/`Vector2`, formation déterministe. Il pointait aussi les nommages historiques
abandonnés (`QuincunxPathfinder`, `C_Slot*`, `slot_index`) et les restes non urgents
(renommage `C_Projectile.target_slot`, tests visuels à rejouer). Purement documentaire,
sans décision propre au-delà du figeage de l'itération quinconce.

*Statut : abandonné / supersédé par [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md).*

## Invalidation paresseuse de path (replan claims-aware)

Réponse légère et incrémentale aux blocages de mouvement de groupe (file indienne
figée après arrivées partielles, cluster interbloqué), pensée comme alternative
minimaliste au flow field : aucun nouveau composant ni système. Deux leviers —
`find_path_ids` rendu claims-aware par défaut (toggle/restore de `set_node_disabled`,
`requester` obligatoire) pour que les paths d'un groupe divergent d'emblée, et un replan
paresseux déclenché quand une unité bute sur un allié non-en-transit, borné par un
`REPLAN_BUDGET`. Le doc a évolué V1→V1.1 (assouplissement du critère de blocage,
couvrant du même coup le cluster) puis V1.2 (tri des ordres par distance croissante pour
supprimer l'« explosion » de formation à courte distance). Ce mécanisme reposait sur le
graphe quinconce et les claims de transit, tous deux remplacés depuis par le modèle
arrival-grab, qui traite ces pathologies différemment.

*Statut : supersédé par [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md) et [Réservations](../../design/SPATIAL_CLAIMS.md).*

## Flow field pour mouvement de groupe

Alternative lourde aux mêmes pathologies de mouvement de groupe : calculer un unique
champ Dijkstra inverse (BFS uniforme depuis la cible) que toutes les unités d'un ordre
groupé (≥ 3 unités, seuil détecté par le sequencer) consultent pour choisir leur
next-step, produisant une progression en front plutôt qu'en file. Elle introduisait une
`FlowField` Resource avec consumer counting, un composant `C_FlowFollower` mutuellement
exclusif de `C_Path`, une branche dédiée dans `MovementSystem`, et laissait Phase 2 actif
pour les ordres single-unit/AUTO/attaque/recrutement. Explicitement présentée comme
sur-investissement à ne retenir que si l'invalidation paresseuse ne suffisait pas —
elle n'a jamais été engagée. Option de groupe restée théorique.

*Statut : abandonné (option de groupe non engagée) / supersédé par [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md).*

## Biais directionnel C&C (choix de slot en deux phases)

Raffinement visuel visant le rendu Command & Conquer : débordement en queue derrière la
cible plutôt qu'en anneau, et slot intra-cell choisi selon l'axe d'approche réel. Le
mécanisme central décomposait le choix de slot en deux phases — provisoire et isotrope
au moment de l'ordre (`PathfindingSystem`), définitif avec biais directionnel à
l'approche (`MovementSystem`, refinement one-shot déclenché à ≤ 3 cells, flag `refined`).
Il ajoutait un scorer composite paramétré dans `NodeQuery`, un sentinel `bias_weight`,
l'auto-claim awareness via `requester`, et incluait au passage un correctif de release
fantôme de claims. Resté DRAFT en attente de validation, jamais calibré ni acté. Le
modèle arrival-grab courant gère l'attribution du spot d'arrivée sans cette machinerie
de biais en deux passes.

*Statut : abandonné / supersédé par [Déplacement & pathfinding](../../design/MOVEMENT_PATHFINDING.md).*

## Fil directeur

Ces notes retracent une convergence progressive. Le point de départ était un graphe A*
en quinconce (5 nodes synthétiques par cell), un temps envisagé pour bascule sur une
grille iso native — deux pistes finalement abandonnées au profit d'un A* **cell-only**
doublé d'une couche **spot** dédiée. En parallèle, la gestion de l'occupation a glissé
des claims de transit (path-aware, replan paresseux) vers un modèle **arrival-grab** où
le spot d'arrivée est saisi à destination. Enfin, les réponses au mouvement de groupe —
flow-field lourd d'un côté, biais directionnel C&C de l'autre — sont restées des options
explorées mais **non engagées**, la version courante traitant ces cas sans ces
mécanismes dédiés.
