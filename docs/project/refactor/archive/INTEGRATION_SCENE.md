# Intégration scène — Spec technique (test_09, première étape)

> Document de référence pour la **première étape d'intégration** des briques
> de gameplay dans une seule scène de jeu. Lu en complément de :
> - `SPECS.md` §2 (sélection), §3 (mouvement), §4 (combat), §5 (construction), §12 (scènes test).
> - `ARCHITECTURE.md` §7 (pipeline d'entrée), §1.3 (données réseau).
> - `BUILD_FLOW.md` (flow joueur de construction de bâtiments).
> - `INPUT_PIPELINE.md` (pipeline G.U.I.D.E. → EventRouter → ClientGateway).
>
> Périmètre exclusif : **intégration des 4 fonctionnalités existantes dans
> une scène commune** (`test_09`). Aucun système ECS n'est modifié.

---

## 1. Objectif

Faire cohabiter dans une même scène les 4 fonctionnalités déjà validées
isolément :

1. **Sélection et placement de bâtiment** (test_07 — pose seule sans pipeline G.U.I.D.E.).
2. **Sélection et spawn d'unités** (nouveau : substitut debug aux raccourcis Ctrl+clic / Shift+clic).
3. **Sélection d'unités** (test_08 — clic / drag / shift+clic via pipeline G.U.I.D.E.).
4. **Mouvement et attaque d'unités** (test_08 — clic droit contextuel via pipeline G.U.I.D.E.).

Cette étape ne livre **aucune nouvelle mécanique de gameplay**. Elle
matérialise pour la première fois la cohabitation des modes UI (placement
bâtiment, spawn d'unité) et du pipeline d'entrée standard (sélection /
ordres) dans la même boucle d'inputs.

---

## 2. État de référence et écart

### 2.1 Acquis

| Brique | Statut | Source |
|---|---|---|
| `InputManager` (signaux G.U.I.D.E. sémantiques) | ✓ en place | `res://input/input_manager.gd` |
| `EventRouter` (select_*, command move/attack) | ✓ en place | `res://input/event_router.gd` |
| `ClientGateway` (autoload, apply_local / submit_intent) | ✓ en place | autoload |
| `LocalSequencer._translate_move/attack/build` | ✓ en place | `res://sequencer/local_sequencer.gd` |
| `PlacementController` (mode placement bâtiment) | ✓ en place | `res://client/placement/placement_controller.gd` |
| `BuildingCatalog.build_default()` | ✓ en place (House seulement) | `res://recipes/building_catalog.gd` |
| `RecipeHouse` | ✓ en place | `res://recipes/recipe_house.gd` |
| `UnitFactory.spawn_prefab(scene, ctx)` | ✓ en place | `res://shared/unit_factory.gd` |
| `SelectionPanel` (rectangle de drag visuel) | ✓ en place | `res://rendering/ui/selection_panel.gd` |
| `e_warrior.tscn`, `e_torch.tscn` (entity-prefabs) | ✓ en place | `res://ecs/entities/` |

### 2.2 État actuel de test_09

`test_09.tscn` est déjà structurée : tilemap, Units y-sort, BuildingLayer,
SelectionPanel, Camera, PathfinderOverlay, DebugRenderer, UnitFactory,
InputManager (toutes actions G.U.I.D.E. connectées), EventRouter, et un
panneau UI avec 3 boutons (Castle / Warrior / Torch).

`test_09.gd` en revanche est un **copier-coller de test_08.gd** : aucun
catalogue, aucun PlacementController, aucune logique pour les boutons.
Le clic droit fonctionne (pipeline test_08), la sélection aussi, mais les
boutons sont inertes et il n'y a aucun moyen de poser un bâtiment.

### 2.3 Écart à combler

| Manque | Effort | Note |
|---|---|---|
| `RecipeCastle` (catalogue + classe) | Faible | Suivre le modèle `RecipeHouse` |
| `UnitSpawnController` (mode click-to-spawn) | Moyen | Symétrique à `PlacementController`, sans fantôme |
| `EventRouter` hooks pour modes actifs | Moyen | Délégation `try_commit` / `cancel_mode` |
| `test_09.gd` réécriture complète | Moyen | Bootstrap world + catalog + factions + boutons |
| `test_09.tscn` câblage (PlacementController, UnitSpawnController, signaux des boutons) | Faible | Via MCP scene_* |

Hors scope (laissé pour étapes suivantes — voir §7) :
- Attachement des peons au chantier (pas de peon dans la scène V1).
- Annulation du chantier via clic+Delete (`_translate_cancel` reste stub).
- BuildPanel canonique au sens `BUILD_FLOW.md §4.2`.
- Validation économique (wood_cost) et prereqs.

---

## 3. Périmètre fonctionnel V1

### 3.1 Placement de bâtiment

- Clic sur bouton **Castle** → entre en mode placement (`PlacementController.enter_mode(recipe_castle)`).
- Le curseur affiche un fantôme 2×2 qui suit la cell sous la souris.
- Couleur du fantôme : vert (cells libres) / rouge (au moins une cell occupée ou hors graphe).
  Jaune (ressources insuffisantes) inactif au V1 car `wood_cost = 0`.
- Clic gauche sur cell valide → pose un chantier Castle (1 HP, sans builder), **reste en mode** (pose successive).
- Clic droit ou Escape → sort du mode.

Le chantier posé **n'avance pas** (aucun peon avec `C_BuilderCapability`
dans la scène). C'est volontaire : on valide la pose et l'occupation du
footprint, pas la construction effective. Voir §6.5 D5.

### 3.2 Spawn d'unités (click-to-spawn debug)

- Clic sur bouton **Warrior** → arme le mode "click-to-spawn" Warrior (`UnitSpawnController.enter_mode(WARRIOR_SCENE, PLAYER, controllable=true)`).
- Pas de fantôme (le mode est invisible côté curseur — feedback UX minimal au V1).
- Clic gauche sur la carte → spawne un Warrior PLAYER contrôlable via `UnitFactory.spawn_prefab` à la cell cliquée.
- Si la case est pleine : `spawn_prefab` refuse silencieusement (warning console), le mode reste actif.
- **Reste en mode** après chaque spawn (pose successive, comme PlacementController).
- Clic droit ou Escape → sort du mode.
- Bouton **Torch** : même comportement avec `TORCH_SCENE` / `ENEMY` / `controllable=false`.

Ce mode est un **substitut debug** au Ctrl+clic / Shift+clic des scènes
test précédentes. Il n'est **pas** une préfiguration du recrutement
d'unités depuis bâtiment (qui restera spécifié à part — SPECS §8).

### 3.3 Sélection d'unités

Comportement test_08 inchangé :
- Clic gauche simple : sélectionne la première unité sous le curseur (alliée ou ennemie).
- Shift + clic : additive.
- Drag : box select (uniquement contrôlables, jamais additive).

### 3.4 Mouvement et attaque

Comportement test_08 inchangé : clic droit contextuel sur la sélection
courante — `MoveIntent` si la cell est vide, `AttackIntent` si elle
contient un ennemi (déterminé par cell via `MapManager.graph.node_cell` +
`C_GridNode`).

Ctrl + clic droit : patrol stub (push_warning, ne fait rien — comme test_08).

---

## 4. Décisions de design

### D1 — Modes UI portés par des controllers, EventRouter délègue

L'EventRouter détient des références vers les controllers de mode actifs
(`placement_controller`, `unit_spawn_controller`) et **consulte chacun en
tête de ses hooks** :

- `_on_select(world_pos)` : si un mode est actif, déléguer `try_commit(world_pos)` puis return. Sinon, comportement existant (`SelectionAction CLICK_SINGLE`).
- `_on_command(world_pos)` (clic droit) : si un mode est actif, déléguer `cancel_mode()` puis return. Sinon, comportement existant (`MoveIntent` / `AttackIntent`).
- `_on_select_started`, `_on_select_additive`, `_on_select_box` : si un mode est actif, ignorer (pas de `apply_local`).

**Pourquoi** : conforme à `INPUT_PIPELINE.md §2.2` (EventRouter = routeur
stateless) et `BUILD_FLOW.md §2.2 D2` (mode placement dans un controller,
pas dans l'EventRouter). Le couplage est local à la scène — les
controllers vivent dans `test_09.tscn`, l'EventRouter aussi.

**Exclusivité des modes** : enter_mode de l'un appelle exit_mode de
l'autre. Géré côté scène (callbacks des boutons), pas côté controllers
(qui restent autonomes).

**Pas d'interface SceneMode formelle** : duck typing sur deux méthodes
(`is_active()`, `try_commit()`, `cancel_mode()`). Au-delà de deux modes,
introduire un protocole formel (registre côté EventRouter, interface
implicite). YAGNI pour cette étape.

### D2 — UnitSpawnController parallèle à PlacementController

**Décision** : nouveau controller dédié `UnitSpawnController` (Node, pas
Node2D — pas de rendu propre), API symétrique à `PlacementController`.

**Pourquoi pas étendre PlacementController** : le PlacementController
porte une sémantique "footprint de bâtiment" (fantôme, validation
spatiale, BuildIntent). Le mode spawn unité n'a ni footprint, ni
BuildIntent (il appelle directement `UnitFactory.spawn_prefab` — c'est un
**outil de scène debug**, pas un Intent réseau-able). Mélanger les deux
casse la lisibilité.

**Pourquoi pas dans le HUD lui-même (capture d'input depuis les boutons)** :
le HUD ne doit pas court-circuiter le pipeline G.U.I.D.E. Tout input
gameplay doit transiter par InputManager → EventRouter.

### D3 — Boutons HUD = signal-only

Les 3 boutons existants (Castle, Warrior, Torch) émettent leur signal
`pressed` natif Godot. `test_09.gd` les connecte directement à des
méthodes qui appellent `enter_mode` sur le bon controller. **Le HUD ne
porte aucun état de mode** — ni "bouton actif visuellement", ni capture
d'input du viewport.

Si un feedback visuel "mode actif" est nécessaire, c'est un V2 (par
exemple : le bouton se grise ou s'entoure pendant le mode actif, via les
signaux `mode_entered` / `mode_exited` des controllers).

### D4 — `RecipeCastle` minimaliste au V1 intégration

Catalogue : ajouter `RecipeCastle` à `BuildingCatalog.build_default()`.

```
label = &"castle"
footprint_cells = [(0,0),(1,0),(0,1),(1,1)]   # 2×2
wood_cost = 0
work_required = 300.0
max_hp = 800.0
prereqs = []
on_complete_components = []
display_scene = preload("res://rendering/buildings/knights/display_castle.tscn")
```

**Pourquoi `wood_cost = 0`** : on n'a pas besoin d'exercer la validation
économique dans cette étape. Cohérent avec `RecipeHouse` V1 (même choix
fait dans `BUILD_FLOW.md §6` pour le jalon "pose seule").

**Pourquoi `prereqs = []`** : pas de House à construire avant le Castle
dans le V1 intégration. À durcir quand l'étape suivante exercera les
prereqs.

**Pourquoi `on_complete_components = []`** : pas de
`C_ResourceDropoff` au V1 intégration. La construction effective n'est
pas testable (pas de peon — D5 ci-dessous), donc pas besoin de définir
les composants de fin.

### D5 — Le chantier reste à 1 HP indéfiniment (pas de peon dans la scène V1)

Le V1 intégration **ne contient pas de peon** (pas d'entity-prefab Peon
créé dans le projet à ce stade). Un chantier posé reste donc à 1 HP, sans
progresser, jusqu'à la fin de la session.

**Conséquences** :
- `BuildOrderSystem` et `ConstructionSystem` ne sont jamais exercés dans test_09.
- L'animation "construction" du Castle reste figée (premier frame).
- Le footprint reste claim → la cell est désactivée du graphe A* → on
  peut tester que les unités contournent le chantier au pathfinding.

**Pourquoi c'est OK** : le critère "le bâtiment se construit" est
hors scope V1 (testé séparément via une étape ultérieure qui ajoute des
peons). Le critère V1 est "la pose fonctionne et n'interfère pas avec
les unités".

### D6 — Factions PLAYER et ENEMY au bootstrap

`test_09.gd` instancie deux entités `Faction` au démarrage (PLAYER et
ENEMY). Pas de stockpile applicatif au V1 (wood_cost = 0 partout).
Présence des deux factions nécessaire pour :
- Que les unités spawnées aient une `C_Faction.team` valide.
- Que les queries `C_Faction.team != PLAYER` (utilisées par EventRouter
  `_find_enemy_at_cell`) renvoient les Torch ennemis.
- Que le `PlacementController` puisse à terme lire le stockpile PLAYER
  (validation visuelle jaune — non exercée au V1).

### D7 — `_translate_cancel` reste un stub au V1

Pas d'annulation de chantier au V1 intégration (cf. hors scope §7).
Documenté comme dette à reprendre quand l'étape suivante introduira les
peons et l'annulation.

---

## 5. Surfaces nouvelles et modifications

### 5.1 `res://recipes/recipe_castle.gd` (nouveau)

```gdscript
class_name RecipeCastle
extends BuildingRecipe

func _init() -> void:
    label = &"castle"
    footprint_cells = [
        Vector2i(0, 0), Vector2i(1, 0),
        Vector2i(0, 1), Vector2i(1, 1),
    ]
    wood_cost = 0
    work_required = 300.0
    max_hp = 800.0
    prereqs = []
    on_complete_components = []
    display_scene = preload("res://rendering/buildings/knights/display_castle.tscn")
```

### 5.2 `res://recipes/building_catalog.gd` (modification)

Modifier `build_default()` pour enregistrer Castle :

```gdscript
static func build_default() -> BuildingCatalog:
    var catalog := BuildingCatalog.new()
    catalog.register(RecipeHouse.new())
    catalog.register(RecipeCastle.new())
    return catalog
```

### 5.3 `res://client/spawn/unit_spawn_controller.gd` + `.tscn` (nouveau)

Node simple (pas Node2D — pas de rendu propre).

```gdscript
class_name UnitSpawnController
extends Node

## Mode "click-to-spawn" d'unités, parallèle à PlacementController (cf.
## docs/project/refactor/INTEGRATION_SCENE.md §4 D2).
##
## Substitut debug aux raccourcis Ctrl+clic / Shift+clic des scènes test
## précédentes. Pas un préfiguration du recrutement d'unités depuis bâtiment
## (qui reste hors scope, cf. SPECS §8).

signal mode_entered(scene: PackedScene)
signal mode_exited

@export var factory: UnitFactory

var _scene: PackedScene = null
var _team: int = C_Faction.Team.PLAYER
var _controllable: bool = true

func is_active() -> bool:
    return _scene != null

func enter_mode(scene: PackedScene, team: int, controllable: bool) -> void:
    if scene == null:
        push_error("UnitSpawnController.enter_mode: scene null")
        return
    _scene = scene
    _team = team
    _controllable = controllable
    mode_entered.emit(scene)

func exit_mode() -> void:
    if _scene == null:
        return
    _scene = null
    mode_exited.emit()

func cancel_mode() -> void:
    exit_mode()

func try_commit(world_pos: Vector2) -> bool:
    ## Spawne une unité à la cell cliquée. Reste en mode après spawn
    ## (pose successive, cohérent avec PlacementController.try_commit).
    if _scene == null or factory == null:
        return false
    var ctx := SpawnContext.new()
    ctx.cell = MapManager.world_to_cell(world_pos)
    ctx.team = _team
    ctx.controllable = _controllable
    var entity := factory.spawn_prefab(_scene, ctx)
    return entity != null
```

Scène `unit_spawn_controller.tscn` : un seul nœud, script attaché.
L'export `factory` est pointé depuis la scène de partie.

### 5.4 `res://input/event_router.gd` (modification)

Ajouter deux exports et insérer les gardes en tête des hooks existants.

```gdscript
@export var input_manager: InputManager
@export var placement_controller: PlacementController
@export var unit_spawn_controller: UnitSpawnController

func _on_select_started() -> void:
    if _is_mode_active():
        return                                   # ne pas vider la sélection
    var action := SelectionAction.new()
    action.variant = SelectionAction.SelectionVariant.CLEAR
    ClientGateway.apply_local(action)

func _on_select(world_pos: Vector2) -> void:
    if placement_controller and placement_controller.is_active():
        placement_controller.try_commit(world_pos)
        return
    if unit_spawn_controller and unit_spawn_controller.is_active():
        unit_spawn_controller.try_commit(world_pos)
        return
    # logique existante (CLICK_SINGLE)
    var action := SelectionAction.new()
    action.variant = SelectionAction.SelectionVariant.CLICK_SINGLE
    action.click_pos = world_pos
    ClientGateway.apply_local(action)

func _on_select_additive(world_pos: Vector2) -> void:
    if _is_mode_active():
        return
    # logique existante (CLICK_ADDITIVE)
    ...

func _on_select_box(rect: Rect2) -> void:
    if _is_mode_active():
        return
    # logique existante (BOX)
    ...

func _on_command(world_pos: Vector2) -> void:
    if placement_controller and placement_controller.is_active():
        placement_controller.cancel_mode()
        return
    if unit_spawn_controller and unit_spawn_controller.is_active():
        unit_spawn_controller.cancel_mode()
        return
    # logique existante (MoveIntent / AttackIntent contextuel)
    ...

func _is_mode_active() -> bool:
    if placement_controller != null and placement_controller.is_active():
        return true
    if unit_spawn_controller != null and unit_spawn_controller.is_active():
        return true
    return false
```

**Compatibilité ascendante** : `placement_controller` et
`unit_spawn_controller` sont des exports nullables — l'EventRouter
fonctionne sans (régression-safe pour test_08 qui ne les pointe pas).

### 5.5 `res://tests/test_09/test_09.gd` (réécriture complète)

Squelette attendu :

```gdscript
extends Node2D

const E_WARRIOR_SCENE := preload("res://ecs/entities/e_warrior.tscn")
const E_TORCH_SCENE := preload("res://ecs/entities/e_torch.tscn")
const DEFAULT_SYSTEMS_SCENE := preload("res://ecs/default_systems.tscn")
const MAPPING_CONTEXT := preload("res://input/guide/km_mapping_context.tres")

var _world: World
var _systems: DefaultSystems
var _sequencer: LocalSequencer
var _catalog: BuildingCatalog

@onready var _factory: UnitFactory = %UnitFactory
@onready var _placement_controller: PlacementController = %PlacementController
@onready var _unit_spawn_controller: UnitSpawnController = %UnitSpawnController

# Boutons UI (sélecteurs unique_name_in_owner à câbler dans la .tscn)
@onready var _btn_castle: Button = %BtnCastle
@onready var _btn_warrior: Button = %BtnWarrior
@onready var _btn_torch: Button = %BtnTorch

func _ready() -> void:
    GUIDE.enable_mapping_context(MAPPING_CONTEXT)
    _setup_world()
    _setup_map()
    _setup_catalog_and_sequencer()
    _setup_factions()
    _setup_controllers()
    _wire_buttons()

func _physics_process(delta: float) -> void:
    _systems.tick_logic(delta)

func _process(delta: float) -> void:
    _systems.tick_render(delta)

func _exit_tree() -> void:
    GUIDE.disable_mapping_context(MAPPING_CONTEXT)
    MapManager.dispose()

func _input(event: InputEvent) -> void:
    ## Escape sort de tout mode actif (les controllers sont autonomes mais
    ## l'Escape global est plus pratique que de cliquer droit).
    if event is InputEventKey:
        var ke := event as InputEventKey
        if ke.pressed and ke.keycode == KEY_ESCAPE:
            if _placement_controller.is_active():
                _placement_controller.exit_mode()
            if _unit_spawn_controller.is_active():
                _unit_spawn_controller.exit_mode()

# ── Bootstrap ─────────────────────────────────────────────────────────────────

func _setup_world() -> void:
    _world = World.new()
    _world.name = "World"
    var systems_root := DEFAULT_SYSTEMS_SCENE.instantiate()
    systems_root.name = "Systems"
    _world.add_child(systems_root)
    _world.system_nodes_root = NodePath("Systems")
    add_child(_world)
    ECS.world = _world
    _systems = systems_root as DefaultSystems

func _setup_map() -> void:
    var tile_map_layer := %TileMapLayer as TileMapLayer
    MapManager.install(tile_map_layer)
    (%PathfinderOverlay as PathfinderOverlay).pathfinder = MapManager.graph

func _setup_catalog_and_sequencer() -> void:
    _catalog = BuildingCatalog.build_default()
    _sequencer = LocalSequencer.new()
    _sequencer.name = "LocalSequencer"
    add_child(_sequencer)
    _sequencer.set_catalog(_catalog)
    ClientGateway.connect_loopback(_sequencer)

func _setup_factions() -> void:
    var player := Faction.new()
    player.name = "Faction_Player"
    ECS.world.add_entity(player)
    (player.get_component(C_Faction) as C_Faction).team = C_Faction.Team.PLAYER

    var enemy := Faction.new()
    enemy.name = "Faction_Enemy"
    ECS.world.add_entity(enemy)
    (enemy.get_component(C_Faction) as C_Faction).team = C_Faction.Team.ENEMY

func _setup_controllers() -> void:
    _placement_controller.catalog = _catalog
    _unit_spawn_controller.factory = _factory

func _wire_buttons() -> void:
    _btn_castle.pressed.connect(_on_castle_pressed)
    _btn_warrior.pressed.connect(_on_warrior_pressed)
    _btn_torch.pressed.connect(_on_torch_pressed)

# ── Callbacks boutons ─────────────────────────────────────────────────────────

func _on_castle_pressed() -> void:
    _unit_spawn_controller.exit_mode()
    var recipe := _catalog.get_recipe(&"castle")
    if recipe != null:
        _placement_controller.enter_mode(recipe)

func _on_warrior_pressed() -> void:
    _placement_controller.exit_mode()
    _unit_spawn_controller.enter_mode(E_WARRIOR_SCENE, C_Faction.Team.PLAYER, true)

func _on_torch_pressed() -> void:
    _placement_controller.exit_mode()
    _unit_spawn_controller.enter_mode(E_TORCH_SCENE, C_Faction.Team.ENEMY, false)
```

### 5.6 `res://tests/test_09/test_09.tscn` (modifications)

Ajouts à effectuer **exclusivement via le MCP godot-agent-tools**
(`scene_add_node`, `script_attach`, `scene_set_property` — cf.
`AGENT_ONBOARDING.md §4` : Edit/Write interdit sur `.tscn`) :

1. **Instance `PlacementController`** (depuis `placement_controller.tscn`) — sibling de Camera2D, `unique_name_in_owner = true`, nom `PlacementController`.
2. **Instance `UnitSpawnController`** (depuis `unit_spawn_controller.tscn`) — sibling, `unique_name_in_owner = true`, nom `UnitSpawnController`.
3. **EventRouter** : pointer les nouveaux exports `placement_controller` et `unit_spawn_controller` vers les deux instances.
4. **Boutons UI** : ajouter `unique_name_in_owner = true` sur Castle, Warrior, Torch (renommer respectivement `BtnCastle`, `BtnWarrior`, `BtnTorch` pour cohérence avec test_09.gd).
5. **Connexions des signaux `pressed`** : faites côté `_ready` de `test_09.gd` (pas dans la .tscn), pour simplifier le diff de la scène.

---

## 6. Plan d'implémentation séquencé

Chaque étape laisse le projet jouable et `refs_validate_project = 0 issue`.
Toutes les modifications passent par MCP (`script_create`, `script_patch`,
`scene_*`) — voir `AGENT_ONBOARDING.md §4`.

### Étape 1 — `RecipeCastle` + catalogue

- Créer `res://recipes/recipe_castle.gd` (cf. §5.1).
- Patcher `res://recipes/building_catalog.gd` pour enregistrer Castle dans `build_default()` (cf. §5.2).
- **Critère** : `BuildingCatalog.build_default().get_recipe(&"castle") != null` exécutable depuis un test ad-hoc.

### Étape 2 — `UnitSpawnController`

- Créer `res://client/spawn/unit_spawn_controller.gd` (cf. §5.3).
- Créer `res://client/spawn/unit_spawn_controller.tscn` (un Node, script attaché).
- **Critère** : la scène instanciée dans un harness debug, `enter_mode(E_WARRIOR_SCENE, PLAYER, true)` puis `try_commit(world_pos)` spawne un Warrior visible.

### Étape 3 — `EventRouter` hooks de modes actifs

- Patcher `res://input/event_router.gd` (cf. §5.4) : ajouter les exports + les gardes en tête des 5 hooks.
- **Critère** :
  - `refs_validate_project = 0 issue`.
  - test_08 toujours jouable (les exports sont nullables — régression-safe).

### Étape 4 — `test_09.gd` bootstrap complet

- Réécrire `res://tests/test_09/test_09.gd` selon §5.5.
- **Critère** : la scène se lance sans erreur console, le world ECS est initialisé, les deux factions PLAYER et ENEMY existent, les controllers sont injectés.

### Étape 5 — `test_09.tscn` câblage

- Via MCP : ajouter les instances `PlacementController` et `UnitSpawnController`, marquer `unique_name_in_owner`, pointer les exports de l'EventRouter, renommer les boutons en `BtnCastle/BtnWarrior/BtnTorch` avec `unique_name_in_owner` (cf. §5.6).
- **Critère** : la scène se lance, les 4 fonctionnalités sont exerçables (cf. §7 ci-dessous).

### Étape 6 — Documentation post-livraison

- Mettre à jour `SPECS.md §12` (ajouter `test_09`).
- Optionnel : `ARCHITECTURE.md §8` (ajouter une ligne pour ce doc dans l'index).
- Marquer dans ce doc les étapes effectivement livrées (et signaler les déviations s'il y en a eu).

---

## 7. Critères d'acceptation testables

Vérifications à effectuer sur `test_09` une fois les 5 étapes livrées.

### 7.1 Placement de bâtiment

- [ ] Lancer la scène. Aucun mode actif. Aucun fantôme visible. Les 3 boutons sont cliquables.
- [ ] Clic sur Castle → fantôme 2×2 apparaît et suit la souris.
- [ ] Survol zone libre → fantôme vert.
- [ ] Survol zone occupée (bordure de map, autre chantier, unité) → fantôme rouge.
- [ ] Clic gauche sur zone valide → chantier Castle apparaît (display_castle avec anim construction), le fantôme reste (pose successive).
- [ ] Le chantier reste à 1 HP indéfiniment (D5).
- [ ] Le footprint 2×2 du chantier désactive les 4 cells dans le graphe A* (vérifiable visuellement via PathfinderOverlay : les nodes ne sont plus visités).
- [ ] Clic droit → sort du mode placement, fantôme disparaît.
- [ ] Escape → idem.
- [ ] Reposer un Castle qui chevaucherait le précédent → fantôme rouge, clic gauche ignoré silencieusement, le mode reste actif.

### 7.2 Spawn d'unités

- [ ] Aucun mode actif. Clic sur Warrior → mode spawn armé (pas de feedback visuel au V1, vérifier via `_unit_spawn_controller.is_active() == true` ou en cliquant ensuite).
- [ ] Clic gauche sur cell libre → un Warrior PLAYER contrôlable apparaît, mode reste actif.
- [ ] Clic gauche sur cell occupée par un chantier → spawn rejeté (warning console, pas d'unité créée).
- [ ] Clic droit ou Escape → sort du mode spawn.
- [ ] Idem avec Torch (faction ENEMY, non contrôlable — pas de cadre de sélection visible quand un Torch est cliqué).

### 7.3 Exclusivité des modes

- [ ] Cliquer Castle (entre placement) → cliquer Warrior (entre spawn) : le mode placement est sorti, le mode spawn actif. Vérifier qu'il n'y a plus de fantôme.
- [ ] Vice-versa : Warrior puis Castle → spawn quitté, placement actif.

### 7.4 Sélection d'unités (régression test_08)

- [ ] Aucun mode actif. Clic gauche sur un Warrior → sélectionné (cadre vert visible si le rendu de sélection est branché).
- [ ] Shift + clic sur un autre Warrior → additive (les deux sélectionnés).
- [ ] Drag de gauche à droite sur une zone contenant 3 Warriors et 1 Torch → les 3 Warriors sont sélectionnés, le Torch est ignoré (box select = contrôlables uniquement, SPECS §2).
- [ ] Pendant un mode actif (Castle ou Warrior), clic gauche → ne sélectionne pas (le clic est consommé par try_commit).
- [ ] Pendant un mode actif, drag de gauche à droite → **note UX V1** : le rectangle de drag du SelectionPanel apparaît visuellement (parce qu'il écoute `drag_box_*` de l'InputManager directement) mais le `select_box` final est ignoré par l'EventRouter. Aucune sélection effective. **Non bloquant — à raffiner V2** (cf. §8).

### 7.5 Mouvement et attaque (régression test_08)

- [ ] Sélectionner un Warrior. Clic droit sur cell vide → l'unité s'y déplace.
- [ ] Sélectionner un Warrior. Clic droit sur un Torch → l'unité l'attaque (animation attack, le Torch perd des HP).
- [ ] Sélectionner plusieurs Warriors. Clic droit sur cell vide → tous bougent (premier libre dans la cell).
- [ ] Ctrl + clic droit → patrol stub (push_warning, pas d'effet).
- [ ] Pendant un mode actif, clic droit → annule le mode au lieu d'émettre l'ordre (vérifier qu'aucune unité ne bouge).

### 7.6 Pipeline G.U.I.D.E.

- [ ] Tous les inputs gameplay passent par `InputManager → EventRouter`. Vérifier que `test_09.gd._input` ne traite plus que l'Escape (pas de Ctrl+clic / Shift+clic direct).

### 7.7 Cohabitation et exit_tree

- [ ] Quitter la scène (retour menu / fermeture éditeur) → aucun warning `MapManager non disposé`, `GUIDE context non disabled`, etc.
- [ ] Relancer la scène → tout fonctionne à nouveau (pas de fuite d'état autoload).

---

## 8. Hors scope (étapes ultérieures)

### À court terme — prochaine étape d'intégration

- **Peons + construction effective** : créer un entity-prefab Peon avec `C_BuilderCapability`, ajouter des Peons au bootstrap de test_09 (ou via le bouton spawn unité), permettre clic droit sur chantier → AssignBuildersIntent (cf. BUILD_FLOW §5.2). Exerce `BuildOrderSystem` + `ConstructionSystem`.
- **Annulation de chantier** : brancher `_translate_cancel` (cf. BUILD_FLOW §5.3), hotkey Delete sur chantier sélectionné.
- **Drag-select pendant mode actif** : faire que le SelectionPanel n'apparaisse pas (passer un état "scene mode" en lecture sur l'InputManager ou le SelectionPanel — V2 architectural).

### À moyen terme — flow joueur complet

- **BuildPanel canonique** (`BUILD_FLOW.md §4.2`) : panel séparé du test, avec House / Tower / Castle, grisé selon ressources et prereqs, hotkeys (B / T / C).
- **Validation économique** : wood_cost > 0 sur les recettes, stockpile initial PLAYER ≥ 0 visible, fantôme jaune si insuffisant.
- **Validation prereqs** : House prérequis du Tower, etc.
- **Animation construction → idle** sur display_castle (déjà préparé : transition à `progress >= work_required`).
- **Recrutement d'unités depuis bâtiment** : flow distinct, restera spécifié à part.

### Conventions à ne pas violer

- Tout ajout de mode UI passe par un **controller dédié** + délégation EventRouter. Pas de capture d'input dans le HUD.
- Tout nouveau geste joueur passe par le **pipeline G.U.I.D.E.** complet (InputManager → EventRouter → ClientGateway → Sequencer). Pas de raccourci `_input` direct.
- Toute donnée de gameplay sur le wire (futur réseau) reste en `node_id` / `entity_id` / `cell` (ARCHITECTURE §1.3).

---

## 9. Récap des décisions intégrées

- **D1** : EventRouter délègue à un controller "mode actif" en tête de chaque hook. Pas de SceneMode interface formelle au V1.
- **D2** : `UnitSpawnController` dédié, parallèle à `PlacementController`.
- **D3** : boutons HUD signal-only, pas de capture d'input.
- **D4** : `RecipeCastle` minimaliste (wood_cost=0, prereqs=[], on_complete=[]).
- **D5** : chantier reste à 1 HP — pas de peon dans la scène V1.
- **D6** : factions PLAYER + ENEMY au bootstrap.
- **D7** : `_translate_cancel` reste stub.

Format : doc dédié `INTEGRATION_SCENE.md`. Périmètre V1 : intégration sans nouvelle mécanique. Plan : 5 étapes + 1 étape de documentation.
