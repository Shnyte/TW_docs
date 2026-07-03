# Recrutement / production

> Source de vérité architecturale pour la production d'unités depuis un bâtiment.
> Consolide et tranche `docs/project/refactor/RECRUITMENT_FLOW.md` (archivé sous
> `refactor/archive/`, non maintenu). Lu en complément de
> [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md), [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md),
> [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md) et [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md).

---

## Objet

Permettre au joueur de **recruter une unité depuis un bâtiment terminé** de sa
faction. Le flux part d'un bouton UI, passe par un `RecruitIntent`, et aboutit au
spawn d'une unité à un point précis du bâtiment puis à un déplacement automatique
vers son point de rassemblement (rally point).

Périmètre exclusif : **production d'unités depuis bâtiment**. Bascule du mode debug
`UnitSpawnController` (click-to-spawn, conservé pour le bouton Torch) vers une vraie
mécanique de production (bouton Warrior). Périmètre fonctionnel V1 : **Castle →
Warrior uniquement**, production **instantanée** (pas de durée).

Hypothèses de conception alignées sur la cible : authoritative-server, positions de
gameplay exprimées en `node_id` (jamais `Vector2` sur le wire). Le client ne choisit
pas où spawne l'unité — le bâtiment le détermine via sa `C_ProductionCapability`.

---

## État d'implémentation

**Planifié.** Aucune brique de recrutement n'est encore livrée. Les dépendances en
amont existent :

| Brique acquise | Source |
|---|---|
| `BuildingCatalog` + `RecipeCastle` (constructible) | `BUILDING_CONSTRUCTION.md` |
| `on_complete_components` (ajout de composants à finalisation) | `ConstructionSystem._finalize_completed` |
| `UnitFactory.spawn_prefab(scene, ctx)` | `res://shared/unit_factory.gd` |
| `MapManager.find_best_node` + `NodeQuery` | `SPATIAL_MODEL.md` |
| `Behavior.emit_command` + priorités `AUTO` / `PLAYER` | `Constants.ORDER_PRIORITY_AUTO` |
| `ClientGateway.submit_intent` | autoload |
| `LocalSequencer._translate_*` (pattern) | `res://sequencer/local_sequencer.gd` |
| `e_warrior.tscn`, `e_castle.tscn` (entity-prefabs) | `res://ecs/entities/` |
| `C_UnderConstruction`, `C_Faction.team` | sur building / unit |

Écart à combler : `UnitCatalog`, champs `produces` / offsets sur `BuildingRecipe`,
`C_ProductionCapability`, observer `o_production_capability_added`, `RecruitIntent` +
`_translate_recruit`, `UnitFactory.spawn_prefab_at_node` + `spawn_building_from_recipe`,
`ProductionButton`, bootstrap test_09.

---

## Flux complet (de l'éligibilité au spawn + déplacement au rally)

1. **Éligibilité (UI).** `ProductionButton` (faction PLAYER, `unit_id = &"warrior"`)
   polle l'ECS à chaque `_process`. Il est **visible** ssi il existe au moins un
   bâtiment terminé (`with_none([C_UnderConstruction])`) de la faction du bouton
   portant `C_ProductionCapability` dont `produces` contient `unit_id`. Sinon il est
   **invisible** (pas grisé) — modèle « apparition à la disponibilité ».

2. **Clic.** Le bouton résout le `building_id` du **premier producer éligible**
   (`entity.id` GECS) et émet
   `RecruitIntent { building_id, unit_id }` via `ClientGateway.submit_intent`. Le clic
   ne passe **pas** par l'EventRouter / G.U.I.D.E. (le bouton émet l'Intent directement).

3. **Séquencement.** `LocalSequencer._translate(intent)` dispatche vers
   `_translate_recruit(recruit)` :
   - résout le building via `EcsHelpers.resolve_id(building_id)` ;
   - lit son `C_ProductionCapability` → `spawn_node_id`, `rally_node_id` ;
   - vérifie `unit_id in cap.produces` (garde) ;
   - résout la scène via `UnitCatalog.get_scene(unit_id)` ;
   - lit `C_Faction.team` du building.

4. **Spawn.** `UnitFactory.spawn_prefab_at_node(scene, cap.spawn_node_id, team, controllable=true)`
   tente de claim `spawn_node_id` ; si occupé, fallback aux autres nodes de la même cell
   (centre puis 4 quadrants de la quinconce). Retourne `null` si la cell de spawn est
   entièrement saturée (aucune unité créée).

5. **Ordre de déplacement (destination-only).** Le sequencer convertit
   `cap.rally_node_id` en `rally_world` (`MapManager.graph.node_position`) et émet
   `Behavior.emit_command(unit, Behavior.MOVE, Constants.ORDER_PRIORITY_AUTO, null, rally_world)`.
   **Le sequencer ne fait que ça** : aucun claim, aucune recherche de cell libre locale.

6. **Redirection + claim (PathfindingSystem).** À la transformation
   `C_MoveOrder → C_Path`, `PathfindingSystem` trouve le node libre proche du rally via
   `NodeQuery.find_free_near_node` **et** pose le **claim de destination** (modèle
   destination-only : un seul claim sur la cible finale, pas de claim de transit ni de
   présence courante). En cas de saturation totale, aucun path n'est posé : l'unité
   reste idle au point de spawn (forcément libre puisque le spawn vient de réussir) et
   le joueur la déplacera manuellement.

> **Supersession (D-CONSO-1 + Phase 2).** L'ancien D6 du doc source — où le sequencer
> cherchait lui-même une cell libre près du rally (helper `_find_free_node_near_rally`,
> rayons d'élargissement 3 → 6 → 12 → 20) puis posait un claim immédiat — est
> **retiré**. Cette logique (recherche de voisin libre + claim) est désormais
> centralisée dans `PathfindingSystem` à la traversée du `MoveOrder`. Voir
> [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) et [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md).

7. **Override joueur.** L'ordre AUTO laisse le joueur écraser le mouvement par un ordre
   PLAYER (clic droit) : un ordre auto ne peut pas écraser un ordre joueur ; un ordre
   PLAYER écrase un AUTO. Émettre un `MoveIntent` n'est **pas** utilisé ici car le
   `LocalSequencer` est déjà côté serveur en loopback — `emit_command` pose le move
   directement sans aller-retour.

---

## Composants & modules

### `UnitCatalog` — `res://recipes/unit_catalog.gd`

Catalogue minimaliste : mapping `unit_id: StringName → PackedScene` de l'entity-prefab.
**Pas** de Resource intermédiaire `UnitProductionRecipe` en V1 (les stats vivent dans le
`define_components()` de l'entity-prefab). Possédé par la scène (parallèle au
`BuildingCatalog`), **pas d'autoload**.

API : `register(unit_id, scene)`, `get_scene(unit_id) -> PackedScene`,
`list() -> Array[StringName]`, `static build_default()` (enregistre
`&"warrior" → res://ecs/entities/e_warrior.tscn`).

### `C_ProductionCapability` — `res://ecs/components/c_production_capability.gd`

`Component` (autorise `@export`) qui porte tout en V1 (pas de `C_RallyPoint` séparé) :

```gdscript
@export var produces: Array[StringName] = []
@export var spawn_offset_world: Vector2 = Vector2.ZERO
@export var rally_offset_world: Vector2 = Vector2.ZERO
# Résolus par l'observer à la pose du composant
@export var spawn_node_id: int = -1
@export var rally_node_id: int = -1
```

Initialisé via un template dans `RecipeCastle._init()` (champs `produces` / offsets
remplis, node_ids à `-1`), ajouté à `on_complete_components`. À la finalisation,
`ConstructionSystem._finalize_completed` le `.duplicate()` et l'attache au building ;
l'observer résout ensuite les node_ids.

### Observer `o_production_capability_added` — `res://ecs/observers/`

Watch `C_ProductionCapability`, `match_components: [C_GridFootprint]` (ne déclenche que
pour des bâtiments). Sur ajout du composant :

```
origin_cell  = _resolve_origin_cell(footprint.cells)   # min(x), min(y)
origin_world = MapManager.cell_to_world_center(origin_cell)
spawn_node_id = MapManager.graph.closest_node_id(origin_world + comp.spawn_offset_world)
rally_node_id = MapManager.graph.closest_node_id(origin_world + comp.rally_offset_world)
```

Vit sous le World (auto-discovery), pas dans un SystemGroup à proprement parler —
vérifier la convention en lisant un observer existant (ex. `o_terminate_animation.gd`).
Préféré à une init dans `_finalize_completed` : modulaire, `ConstructionSystem` reste
agnostique de la production. Se déclenche aussi naturellement quand un building est
spawné déjà terminé via `spawn_building_from_recipe` (à l'`add_component`).

### `ProductionButton` — `res://client/recruit/production_button.gd`

`extends Button`. Champs `@export unit_id: StringName`, `@export producer_faction: int`
(`C_Faction.Team.PLAYER`). `_ready()` : `visible = false`, connecte `pressed`.
`_process` : `visible = _has_eligible_producer()`. Query :
`with_all([C_ProductionCapability, C_Faction]).with_none([C_UnderConstruction])`, filtré
sur `faction.team` et `unit_id in cap.produces`. Click : résout le premier producer et
émet `RecruitIntent`.

- **`visible` plutôt que `disabled`** : choix UX, le joueur découvre la possibilité au
  moment où elle devient réelle. Masqué au `_ready()` pour éviter un flash au 1er frame.
- **Polling `_process`** : simple, 60 Hz suffit pour 1 bouton / 1 producer. L'alternative
  événement-driven (observer lifecycle + bus + panel + comptage de références) est
  reportée V2 (cf. Hors scope).
- Pas de `.tscn` dédiée — script attaché au `Button` existant `BtnWarrior` de
  `test_09.tscn` (`unit_id = &"warrior"`, `producer_faction = PLAYER`).

### `RecruitIntent` — `res://client/intent/recruit_intent.gd`

`extends Intent`. Payload minimal `{ building_id: String, unit_id: StringName }`.
`to_dict()` ajoute `type = "recruit"`. Pas de `peer_id` (porté par la base `Intent`),
pas de `position` ni `target_node_id` (la position est déterminée par le bâtiment).
`building_id` = `entity.id` GECS (UUID String), résolu côté Sequencer via
`EcsHelpers.resolve_id`. Cf. `docs/project/refactor/WIRE_ENTITY_ID_MIGRATION.md`.

### `UnitFactory` — `res://shared/unit_factory.gd` (ajouts)

- `spawn_prefab_at_node(scene, preferred_node_id, team, controllable) -> Entity` :
  claim `preferred_node_id` ; sinon fallback aux autres nodes de la cell
  (`cell_node_ids`) ; `null` si tous occupés. Attache `C_GridNode`, `C_Locatable`,
  `C_Faction` (+ `C_Controllable` si `controllable`). Ne remplace pas `spawn_prefab`
  (conservé pour `UnitSpawnController`).
- `spawn_building_from_recipe(recipe, origin_cell, team) -> Entity` : spawne un bâtiment
  **déjà terminé** depuis `recipe.entity_scene` (root `Entity`, **pas** `display_scene`
  qui a un root `DisplayBase`), puis applique `recipe.on_complete_components` dupliqués —
  ce qui déclenche l'observer et résout les node_ids. Sert au Castle initial du bootstrap.

### `BuildingRecipe` étendue — `res://recipes/building_recipe.gd`

Nouveaux champs :

```gdscript
var produces: Array[StringName] = []
var spawn_offset_world: Vector2 = Vector2.ZERO
var rally_offset_world: Vector2 = Vector2.ZERO
var instant_complete: bool = false        # dette — cf. Dette connue
var entity_scene: PackedScene = null      # root Entity (vs display_scene root DisplayBase)
```

`display_scene` (flow normal via chantier) et `entity_scene` (spawn direct terminé)
co-existent. `RecipeCastle` au V1 : `produces = [&"warrior"]`,
`spawn_offset_world = Vector2(96, 96)` (centre du footprint 2×2),
`rally_offset_world = Vector2(96, 224)` (2 cells sous le centre — valeurs indicatives,
affinables après test visuel), `entity_scene = e_castle.tscn`, `instant_complete = true`.

### `LocalSequencer` — `res://sequencer/local_sequencer.gd` (modifications)

Nouveaux champs `_unit_catalog`, `_unit_factory` + setters `set_unit_catalog`,
`set_unit_factory`. Renommer `set_catalog → set_building_catalog` (breaking : mettre à
jour test_07 et test_09). Dispatch `RecruitIntent → _translate_recruit` dans
`_translate`. `_translate_recruit` : résout building + capability + scène + faction,
spawne via `spawn_prefab_at_node`, émet `emit_command MOVE AUTO` vers `rally_world`
(cf. Flux). **Plus de helper `_find_free_node_near_rally` ni de claim local.**

---

## Résolution des node_ids (ordre footprint → composant, edge case)

Les `spawn_offset_world` / `rally_offset_world` sont exprimés **en pixels**,
relativement au **centre monde de l'`origin_cell`** du footprint, où `origin_cell` est
le `min` des coordonnées des cells (`Vector2i(min_x, min_y)` — robuste aux footprints
non rectangulaires en L / T / U). `origin_cell` est l'offset `(0,0)` par convention dans
les recipes existantes. `closest_node_id` permet de viser un quadrant précis de la
quinconce (pas seulement le centre d'une cell).

**Edge case critique — ordre d'attachement.** L'observer `o_production_capability_added`
résout les node_ids en lisant `C_GridFootprint` de l'entité. Le composant
`C_ProductionCapability` **doit donc être posé APRÈS le `C_GridFootprint`**, sinon
`footprint` est introuvable au moment de `on_component_added`, la résolution échoue, et
`spawn_node_id` / `rally_node_id` restent à `-1` (recrutement cassé silencieusement).

`ConstructionSystem` respecte cet ordre : il attache le footprint **d'abord**, puis les
`on_complete_components` (dont `C_ProductionCapability`). De même,
`spawn_building_from_recipe` passe `footprint_cells` à `spawn_building` (qui pose le
`C_GridFootprint`) avant d'appliquer les `on_complete_components`. Toute nouvelle voie de
spawn de bâtiment producteur **doit** maintenir cet ordre.

---

## Critères d'acceptation testables

**Éligibilité / visibilité**
- [ ] Lancer test_09 : le Castle PLAYER initial est visible et **fonctionnel** (anim `idle`, pas `construction`).
- [ ] Le bouton Warrior est **visible** dès le démarrage (un producer éligible).
- [ ] Supprimer manuellement le Castle initial puis relancer → bouton Warrior **invisible** (pas grisé).

**Recrutement nominal**
- [ ] Clic Warrior : un Warrior apparaît à la **position de spawn** définie par la recipe.
- [ ] Il **se déplace immédiatement vers le rally**, y arrive et **s'arrête** (AUTO complété).
- [ ] 2e clic : 2e Warrior au spawn (ou node libre proche si occupé) ; il trouve le rally occupé et est routé par PathfindingSystem vers **une position libre proche** du rally.

**Override (priorités)**
- [ ] Pendant le trajet vers le rally, sélectionner + clic droit ailleurs → destination change (PLAYER écrase AUTO).
- [ ] Recruter un 2e Warrior pendant le trajet du 1er → le 1er continue son trajet (l'AUTO du 2e ne le concerne pas).

**Destination-only / saturation**
- [ ] Saturer les cells autour du rally puis recruter → le Warrior est **spawné mais reste idle** au point de spawn (aucun path posé par PathfindingSystem), **aucune superposition**, déplaçable au clic droit.
- [ ] Si le spawn_node lui-même est occupé : fallback aux autres nodes de la cell de spawn. Si tout est saturé : `spawn_prefab_at_node` retourne `null`, pas de Warrior créé.

**Pipeline / régressions**
- [ ] Le clic Warrior **ne passe pas** par l'EventRouter ; `UnitSpawnController` n'est **pas** activé.
- [ ] Le bouton Torch fonctionne toujours en click-to-spawn.
- [ ] Poser un 2e Castle (bouton Castle) : reste à 1 HP (pas de peon V1) → pas de `C_ProductionCapability` → pas de 2e producer ; le bouton Warrior reste visible (Castle initial fonctionne).
- [ ] Résolution node_ids : ajouter `C_ProductionCapability` à une entité **avec** `C_GridFootprint` → `spawn_node_id` et `rally_node_id` ≠ `-1`.
- [ ] Quitter la scène : aucun warning, pas de leak (`UnitCatalog` retombe avec la scène).

---

## Hors scope / V2

- **Sélection de bâtiment pour activer les boutons** (modèle StarCraft) : V1 montre le bouton dès qu'un producer PLAYER existe, sans tenir compte de la sélection courante.
- **Rally point modifiable in-game** : clic droit sur Castle sélectionné → nouveau rally ; demande la sélection de bâtiments + un `RallyPointIntent { building_id, target_node_id }`.
- **Durée de production** : `C_ProductionTimer` (sous-classe `TimerComponent`) + sous-système windup → spawn (pattern combat / construction). File de production en V2.
- **Multi-unités par bâtiment** : `produces: Array[StringName]` le supporte déjà côté données, non exposé UI en V1 (ex. Castle → Warrior + Peon).
- **Coûts des unités** : champs `cost_wood` / `cost_food` / `cost_gold` (introduits avec un `UnitProductionRecipe`), débit du stockpile à la pose de l'Intent ou à la fin du timer.
- **HUD dynamique** : panneau listant les productions du bâtiment sélectionné — bascule `UnitCatalog → UnitProductionRecipe` (icône + nom + coût) et mécanisme événement-driven (observer lifecycle `o_production_capability_lifecycle` + bus `ProductionEvents` + `RecruitPanel` + comptage de références par `unit_id`) remplaçant le polling `_process`.

---

## Dette connue

**`BuildingRecipe.instant_complete`** (flag debug temporaire). Quand `true`,
`LocalSequencer._translate_build` court-circuite le flow chantier et appelle
`UnitFactory.spawn_building_from_recipe` pour poser un bâtiment immédiatement
fonctionnel (HP plein, `on_complete_components` déjà attachés). `RecipeCastle.instant_complete = true`
au V1 : la pose d'un Castle produit un Castle fini, donc le bouton Warrior apparaît dès
la première pose.

Justification : sans peon, un chantier posé via le flow normal reste à 1 HP
indéfiniment, ce qui empêche de tester le recrutement. Un spawn auto hardcodé au
bootstrap serait fragile à la moindre modif de map.

**À RETIRER** quand l'étape « peons + construction effective » sera livrée : repasser
`instant_complete` à `false` sur `RecipeCastle`, supprimer le bootstrap
`spawn_building_from_recipe` du Castle initial dans test_09, et migrer le Castle vers le
`PlacementSystem` standard. Surface du raccourci : 1 champ sur `BuildingRecipe`, 1 ligne
par recipe concernée, ~8 lignes dans `_translate_build` — suppressible en une commit.

---

## Pointeurs

- [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) — modèle destination-only, cycle de vie des claims, qui claim / qui libère.
- [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) — transformation `C_MoveOrder → C_Path`, `NodeQuery.find_free_near_node`, claim de destination.
- [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md) — `BuildingCatalog`, `on_complete_components`, `ConstructionSystem._finalize_completed`, ordre footprint → composants.
- [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) — `Intent`, `ClientGateway.submit_intent`, pattern `LocalSequencer._translate_*`.
- Fichiers : `res://recipes/unit_catalog.gd`, `res://ecs/components/c_production_capability.gd`, `res://ecs/observers/o_production_capability_added.gd`, `res://client/intent/recruit_intent.gd`, `res://client/recruit/production_button.gd`, `res://shared/unit_factory.gd`, `res://sequencer/local_sequencer.gd`, `res://recipes/building_recipe.gd`, `res://recipes/recipe_castle.gd`.
- Historique : `refactor/archive/RECRUITMENT_FLOW.md`.
