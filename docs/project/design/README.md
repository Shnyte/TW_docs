# Design consolidé — Tiny Warriors

> **Source de vérité architecturale par thème fonctionnel.** Ces documents
> consolident et tranchent les anciennes notes de `docs/project/refactor/`
> (désormais archivées sous `refactor/archive/`, conservées comme historique de
> motivation, **non maintenues**).
>
> Complémentaires de :
> - `docs/project/SPECS.md` — fonctionnel (ce que fait le jeu).
> - `docs/project/ARCHITECTURE.md` — conventions transverses, API publiques.
> - `docs/project/AGENT_ONBOARDING.md` — procédure agent.

---

## Les 7 documents

| # | Document | Périmètre |
|---|---|---|
| 1 | [SPATIAL_MODEL.md](SPATIAL_MODEL.md) | Grille (cell carrée = node A\*) + couche **spot** (5 positions précises par cell, `spot_id`), façade `MapManager` / `PathfinderGraph`, `NodeQuery`. |
| 2 | [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) | Registre d'occupation par **spot** (`_spot_claims`). **Modèle arrival-grab** (saisie à l'arrivée, aucun claim de transit). Cycle de vie, qui claim / qui libère. |
| 3 | [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) | Routing **cell** (A\* de cells), `C_Path`, voie de transit (`lane_slot`), arrival-grab + overflow, moves dirigés, remplissage rally groupé par cell. |
| 4 | [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md) | Flux de pose + construction d'un bâtiment, `PlacementController` (rendu par-cell single-shot). |
| 5 | [RECRUITMENT.md](RECRUITMENT.md) | Production d'unités depuis un bâtiment (rally point, file, catalogue). |
| 6 | [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) | Pipeline entrée → Intent → Sequencer, horloges client/serveur, conventions G.U.I.D.E. |
| 7 | [ECS_SCHEDULING.md](ECS_SCHEDULING.md) | Groupes de systèmes & ordre de tick, intégration de scène, pattern timers. |

---

## Statut de chaque thème

| Thème | État implémentation |
|---|---|
| Modèle spatial | **cell+spot livré** (graphe A\* de cells, 1 node = 1 cell, 8-voisins ; couche spot par-dessus). `MapManager` façade statique. Grille iso = backlog. |
| Réservations (claims) | **spot-based livré** (`_spot_claims`, arrival-grab, moves dirigés réservent en amont). Backlog : voir `SPATIAL_MIGRATION_BACKLOG.md`. |
| Déplacement & pathfinding | **cell-routing + arrival-grab livré** (`find_path_cells`, voie de transit, overflow, remplissage groupé). Backlog (timer prod, steering) : `SPATIAL_MIGRATION_BACKLOG.md`. |
| Construction | Côté ECS **livré** (assignation peon via `R_BuildsFor` incluse, testée test_10). Client/fantôme = `PlacementController` V2 à intégrer. **Évolution planifiée** : bâtiment en entity-prefab + recette-donnée (D-CONSO-6, non engagé). |
| Recrutement | **Livré** (remplissage rally groupé par cell, move dirigé). Timer de production = backlog. |
| Entrée & séquencement | **Largement livré** (loopback, migration horloges, wire cell). Couche réseau = hors scope. |
| Cadencement ECS | Groupes **livrés**. Intégration scène planifiée. Timers = pattern en place. |

---

## Décisions de design tranchées lors de la consolidation

Ces choix arbitrent des incohérences entre les anciennes notes. Ils sont la
référence ; les docs archivées qui les contredisent sont obsolètes.

- **D-CONSO-1 — Réservations en transit : ~~modèle destination-only~~ →
  superseded par arrival-grab.** Le modèle destination-only (claim de la
  destination dès la pose de l'ordre) a été **abandonné** avec la migration
  `CELL_ROUTING`. Le modèle livré est l'**arrival-grab** :
  - Pendant un déplacement, une unité **ne réserve rien** : ni le spot de
    présence courant, ni un spot de destination. Elle voyage sur une **voie**
    (`C_Path.lane_slot`) et **saisit un spot libre à l'entrée de la cell de
    destination** (`closest_free_spot` + `claim_spot`).
  - Les **moves dirigés** (placement d'attaque, recrutement, approche
    gather/build) font exception : ils réservent leur **spot cible en amont**
    (`C_MoveOrder.target_spot_id`, déjà claim par l'appelant) et vont droit
    dessus, sans arrival-grab.
  - Les composants `C_NodeReserved` / `C_NodeBlocked`, le « release fantôme » et
    toute la machinerie de claim de transit ont été **supprimés**.

- **D-CONSO-2 — Grille : ~~quinconce synthétique conservé~~ → OVERRIDÉ
  (modèle cell-only).** Le graphe A\* quinconce (5 nodes A\* par cell carrée) a
  été **abandonné** au profit d'un **graphe A\* sur cells** : **1 node A\* = 1
  cell** (8-voisins, cardinaux + diagonales). Les 5 positions précises d'une
  cell deviennent une **couche d'occupation « spot »** construite par-dessus le
  graphe (elles ne sont plus des nodes A\*). Référence : la migration
  `CELL_ROUTING` (`refactor/CELL_ROUTING_MIGRATION.md`). La migration vers un
  `TileMapLayer` iso reste un **backlog non engagé** (cf. SPATIAL_MODEL
  §évolutions).

- **D-CONSO-3 — Fantôme de placement : design V2.** Validité **par cell**
  (vert/rouge) rendue via `TileMapLayer` (`BuildingLayer`), `PlacementController`
  en `Node` (pas `Node2D`), mode **single-shot**. Le 3ᵉ état « ressources
  insuffisantes » (jaune) est **reporté V2** (pas de tuile dédiée ; recettes
  d'intégration à `wood_cost = 0` en attendant). Remplace l'approche
  Node2D+ColorRect / validité globale de l'ancien `BUILD_FLOW`.

- **D-CONSO-4 — Bias directionnel C&C : ~~réallocation deux-phases~~ →
  superseded.** La sélection directionnelle du slot d'arrivée par réallocation
  en deux phases (provisoire isotrope à l'ordre, puis définitive à l'approche) a
  été **retirée** — c'était la source structurelle du jitter / de la
  marche-arrière à l'arrivée. Le bias directionnel est désormais natif :
  - la sélection du spot se fait **à l'arrivée** (`closest_free_spot` privilégie
    le spot « en queue » côté approche ; `spot_index` pour la voie de transit) ;
  - le débordement de cell pleine choisit la voisine **côté approche** (miroir
    C&C `_faceadjust`) via `overflow_cell` ;
  - pour le **rally** (recrutement), un **remplissage groupé par cell** (liste
    de cells ordonnée calculée à la pose, remplissage cell-par-cell, move
    dirigé) remplace la réallocation.

- **D-CONSO-5 — FLOW_FIELD : backlog V2 documenté.** Champ vectoriel partagé pour
  les ordres groupés (≥3). Non engagé ; à déclencher si l'arrival-grab montre
  des pathologies de groupe en jeu.

- **D-CONSO-6 — Bâtiment en entity-prefab + recette = donnée de placement
  (PLANIFIÉ, non engagé).** Le spawn d'un bâtiment converge vers le pattern
  entity-prefab (déjà amorcé : `e_castle.tscn` + `e_castle.gd::define_components`).
  Motivation : aujourd'hui **deux chemins de spawn divergent** (chantier =
  `PlacementSystem` assemble l'`Entity` à la main et attache le display hors §5.2 ;
  instant/bootstrap = prefab via `UnitFactory`), et le jeu de composants du
  bâtiment fini est **éclaté** (ex. Castle : `C_ResourceDropoff` dans le prefab,
  `C_ProductionCapability` dans `recipe.on_complete_components`). Décisions :
  - **Split données / entité** : `BuildingRecipe` ne porte plus que la **donnée
    de placement/construction** (footprint, coût, `work_required`, prérequis,
    + réf. prefab) — ce qui est nécessaire *avant* l'existence de l'entité
    (fantôme, validation). L'**entité finie** (composants fonctionnels + display)
    vit dans `e_<bât>.tscn` + `define_components()`. Les bâtiments **gardent une
    recette** (contrairement aux unités) car ils ont une **pré-phase placement**
    sans entité.
  - **`on_complete_components` supprimé** : ses composants reviennent dans
    `define_components()` (instances fraîches par bâtiment → plus de piège
    sub-resources partagées, plus de `.duplicate()` au finalize).
  - **Construction par gating** : `PlacementSystem` instancie le prefab et
    **superpose** l'état chantier (`C_Buildable` + `C_UnderConstruction`, HP→1) ;
    le finalize ne fait plus qu'**enlever `C_UnderConstruction`**. Les composants
    fonctionnels sont **présents mais inertes** pendant le chantier — chaque
    système fonctionnel de bâtiment exclut `with_none([C_UnderConstruction])`.
    Unifie les deux chemins de spawn. Variantes écartées : *prefab fin +
    add-at-finalize* (un même prefab ne peut servir « instant fini » et
    « coquille chantier » sans gating) ; *entity-swap au finalize* (casse
    l'identité d'entité → sélection, `R_BuildsFor`, identité réseau).
  - **Convergence avec recette→`.tres`** : la recette réduite à de la donnée
    native + réf. `PackedScene` devient un **candidat `.tres` propre** (cf.
    correction de la convention `@export`, ARCHITECTURE §1.2). Détail + étapes :
    `BUILDING_CONSTRUCTION.md` (§ Évolution planifiée). **Non engagé** — exécution
    par étapes (House d'abord, validé sur test_10) après go utilisateur.

---

## Glossaire & conventions (partagé par toutes les docs)

| Terme | Définition |
|---|---|
| **cell (carrée)** | Cellule logique 64×64 (`Constants.CELL_SIZE`). **Unité de routing : 1 cell = 1 node du graphe A\*** (`_cell_astar`, 8-voisins). Aussi l'unité des footprints, des conversions souris, de la distance Chebyshev (adjacence/gather/build), et **l'adresse des moves sur le wire**. `Vector2i`. |
| **spot / spot_id** | Position **précise** : une des **5** d'une cell (slot 0=centre, 1=NW, 2=NE, 3=SW, 4=SE). `spot_id = cell_id*5 + slot` (`int`). C'est l'**adresse d'occupation/état** : registre de claims, position de repos d'une unité, cible des moves dirigés. Position monde via `MapManager.spot_world(spot_id)`. **Jamais une destination de routing ni une adresse de move sur le wire.** |
| **slot** | Index local 0..4 d'un spot dans sa cell (`0=centre, 1=NW, 2=NE, 3=SW, 4=SE`). Distinct de `spot_id` (l'adresse globale). |
| **claim** | Réservation d'un `spot_id` par une `Entity` dans le registre `_spot_claims` de `MapManager`. |
| **entity_id** | Identité d'entité. En loopback = `instance_id` Godot (int) ; cible réseau = UUID GECS (`entity.id`). Conversion à faire avant branchement réseau (dette connue). |
| **Intent** | Ordre joueur sérialisable, réseau-able (`RefCounted`). Positions exprimées en **cell** (`Vector2i`), footprints en cell. |
| **LocalAction** | Action purement client (sélection, caméra), jamais sur le wire. |

### Modules / fichiers de référence

| Rôle | Fichier |
|---|---|
| Façade spatiale statique | `MapManager` (`res://map/map_manager.gd`) → délègue à `MapManagerCore` (RefCounted) |
| Graphe A\* de cells + bijection spot | `PathfinderGraph` (`res://map/pathfinder_graph.gd`) |
| Primitive de requête de spots | `NodeQuery` (`res://shared/node_query.gd`) |
| Pipeline d'entrée | `InputManager` → `EventRouter` → `ClientGateway` (autoload) → `LocalSequencer` |
| Cadencement | `DefaultSystems` (`default_systems.tscn`, `LOGIC_GROUPS` / `RENDER_GROUPS` / `BACKGROUND_GROUPS`) |
| Helpers timers | `TimerUtils`, `TimerComponent` (abstrait) |

### Cible architecturale

Authoritative-server, **simulation au fil de l'eau** (~60 Hz `_physics_process`,
serveur autoritaire), rendu interpolé à la fréquence d'affichage. Le **10 Hz** est
la **fréquence d'egress des snapshots réseau** (gatée par accumulateur côté
serveur), **pas** une cadence de simulation déterministe. Toute décision prépare
cette cible même si le réseau n'est pas branché. Détail : [ECS_SCHEDULING.md §A.6](ECS_SCHEDULING.md).
