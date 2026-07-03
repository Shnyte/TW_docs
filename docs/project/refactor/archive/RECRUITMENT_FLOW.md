# Flow de recrutement d'unités — Spec technique

> Document de référence pour l'implémentation. Lu en complément de :
> - `SPECS.md` §8 (unités), §6 (économie), §11 (réseau).
> - `ARCHITECTURE.md` §3 (modèle spatial), §5 (entity-prefabs), §7 (pipeline d'entrée).
> - `BUILD_FLOW.md` (flow joueur de construction, dont on hérite de `BuildingCatalog` et `on_complete_components`).
> - `INTEGRATION_SCENE.md` (état actuel de `test_09`, intégration des modes UI).
>
> Périmètre exclusif : **recrutement d'unités depuis bâtiment** — bascule
> du mode debug `UnitSpawnController` (click-to-spawn) vers une vraie
> mécanique de production. SPECS §8 "Recrutement d'unités depuis
> bâtiments : prévu, pas encore implémenté".

---

## 1. Objectif

Permettre au joueur de **recruter une unité depuis un bâtiment terminé**
de sa faction :

1. L'unité est spawnée à un **point exact défini sur la recipe du
   bâtiment** (typiquement à la porte / sortie visuelle du bâtiment).
2. L'unité reçoit immédiatement un **ordre de déplacement vers le
   point de rassemblement** (rally point) défini sur la même recipe.
3. Si le rally point est occupé, **le sequencer trouve une position
   libre à proximité** et y dirige la nouvelle unité.
4. Le bouton UI de production est **grisé tant qu'aucun bâtiment
   éligible (terminé) n'existe** dans la faction du joueur.

Périmètre V1 : **Castle → Warrior uniquement**. Le bouton Torch de
test_09 conserve son mode click-to-spawn debug via `UnitSpawnController`
(inchangé). Le bouton Warrior bascule en mode "recrutement".

---

## 2. État de référence

### 2.1 Acquis

| Brique | Statut | Source |
|---|---|---|
| `BuildingCatalog` + `RecipeCastle` (constructible) | ✓ en place | `INTEGRATION_SCENE.md` |
| `on_complete_components` (ajout de composants à finalisation) | ✓ en place | `BuildingRecipe.on_complete_components` consommé par `ConstructionSystem._finalize_completed` |
| `UnitFactory.spawn_prefab(scene, ctx)` (spawn par cell, claim premier node libre) | ✓ en place | `res://shared/unit_factory.gd` |
| `MapManager.find_best_node` + `NodeQuery` (filtre + scorer) | ✓ en place | `ARCHITECTURE.md §3.3` |
| `Behavior.emit_command` + priorités `AUTO`/`PLAYER` | ✓ en place | `Constants.ORDER_PRIORITY_AUTO` |
| `ClientGateway.submit_intent` | ✓ en place | autoload |
| `LocalSequencer._translate_*` pattern | ✓ en place | `res://sequencer/local_sequencer.gd` |
| `e_warrior.tscn` (entity-prefab) | ✓ en place | `res://ecs/entities/e_warrior.tscn` |
| `C_UnderConstruction` (marqueur chantier non terminé) | ✓ en place | utilisé par ConstructionSystem |
| `C_Faction.team` | ✓ en place | sur tout building/unit |

### 2.2 Écart à combler

| Manque | Effort |
|---|---|
| `UnitCatalog` (mapping `unit_id: StringName` → `PackedScene`) | Faible |
| `BuildingRecipe.spawn_offset_world` / `rally_offset_world` / `produces` | Faible |
| `C_ProductionCapability` (composant ECS) | Faible |
| Observer `o_production_capability_added` (résolution node_ids spawn/rally au finalize) | Moyen |
| `RecruitIntent` + `LocalSequencer._translate_recruit` | Moyen |
| `UnitFactory.spawn_prefab_at_node(scene, node_id, team, controllable)` | Faible |
| `ProductionButton` (Button custom, polling éligibilité) | Moyen |
| Adaptation `test_09.gd` : bootstrap UnitCatalog + bouton Warrior → ProductionButton | Faible |

### 2.3 Dépendance V1 : flag `instant_complete` sur la recipe

Le V1 d'intégration `INTEGRATION_SCENE.md` ne contient **pas de peon** —
donc un chantier posé via le flow normal reste à 1 HP indéfiniment,
jamais terminé, ce qui empêche de tester le recrutement.

**Décision pour cette feature** : `BuildingRecipe` porte un flag
`instant_complete: bool = false`. Quand `true`,
`LocalSequencer._translate_build` **court-circuite** le flow chantier
et appelle directement `UnitFactory.spawn_building_from_recipe` pour
poser un bâtiment **immédiatement fonctionnel** (HP plein, composants
`on_complete_components` déjà attachés via `add_component(comp.duplicate())`).

`RecipeCastle.instant_complete = true` au V1. Conséquence : la pose
d'un Castle (déclenchée par le mode placement standard) produit un
Castle fini sans passer par le chantier. Le bouton Warrior devient
visible dès la première pose.

**Pourquoi pas un spawn auto au bootstrap (option initialement spec'ée)** :
la cell de spawn devrait être hardcodée et donc fragile à la moindre
modification de la map. Le flag `instant_complete` laisse le joueur
poser le bâtiment où il veut, tout en gardant la cohérence "pose
manuelle = un bâtiment fonctionnel apparaît".

À retirer (passer `instant_complete` à `false` sur RecipeCastle) quand
l'étape "peons + construction effective" sera livrée — la pose
redeviendra alors un chantier normal à construire.

**Surface du raccourci** : 1 champ sur `BuildingRecipe`, 1 ligne dans
chaque recipe qui en profite, ~8 lignes dans `LocalSequencer._translate_build`.
Code mort à supprimer en une commit quand la dépendance disparaîtra.

---

## 3. Périmètre fonctionnel V1

### 3.1 Bootstrap

- `test_09.gd` instancie un `UnitCatalog`, y enregistre `&"warrior" → E_WARRIOR_SCENE`.
- Le catalog est injecté dans `LocalSequencer` (comme `BuildingCatalog`).
- **Pas de Castle spawné au bootstrap** — le joueur le pose lui-même via le mode placement. La pose produit directement un Castle fonctionnel grâce au flag `instant_complete` (cf. §2.3).

### 3.2 Bouton Warrior

- Devient un `ProductionButton` (custom Button extending Button).
- Champ `unit_id := &"warrior"`.
- Au `_process` : query l'ECS pour "au moins un bâtiment terminé de la faction PLAYER produisant `warrior`". Set `visible` selon le résultat — le bouton **n'apparaît** que lorsqu'un bâtiment éligible existe (cf. D8).
- Au click : émet `RecruitIntent { building_id, unit_id }` via `ClientGateway.submit_intent`. `building_id` = premier bâtiment éligible trouvé.

### 3.3 LocalSequencer._translate_recruit

> Depuis `CLAIMS_REGISTRY_PHASE2.md`, la recherche d'un node libre près du rally
> et le claim associé ont été déplacés dans `PathfindingSystem`. Le sequencer
> se contente d'émettre un MoveOrder vers `rally_world` — la redirection et
> le claim émergent de la traversée centralisée du MoveOrder.

- Récupère le building via `building_id`.
- Lit son `C_ProductionCapability` → `spawn_node_id`, `rally_node_id`.
- Résout l'unit_scene via `UnitCatalog.get_scene(unit_id)`.
- Spawne l'unité à `spawn_node_id` (avec fallback aux autres nodes de la même cell si occupé) via `UnitFactory.spawn_prefab_at_node`.
- Convertit `cap.rally_node_id` en `rally_world` via `MapManager.graph.node_position`.
- Émet `Behavior.emit_command(unit, MOVE, AUTO, null, rally_world)`. **`PathfindingSystem` fait le reste** : redirection vers un node libre proche du rally via `NodeQuery.find_free_near_node`, claim du node redirigé, calcul du path. En cas de saturation totale, aucun path n'est posé (unité idle au point de spawn). Cf. CLAIMS_REGISTRY_PHASE2 §3 D1.

### 3.4 Bouton Torch — inchangé

Reste en mode click-to-spawn via `UnitSpawnController`. Aucune
modification.

---

## 4. Décisions de design

### D1 — `UnitCatalog` minimaliste : `StringName → PackedScene`

Pas de Resource intermédiaire `UnitProductionRecipe`. Le catalogue est
un simple mapping (parallèle à `BuildingCatalog` mais sans les champs
métier — les stats vivent dans le `define_components()` de l'entity-prefab,
cf. AGENT_ONBOARDING §5).

```gdscript
class_name UnitCatalog extends Resource

var _scenes: Dictionary[StringName, PackedScene] = {}

func register(unit_id: StringName, scene: PackedScene) -> void
func get_scene(unit_id: StringName) -> PackedScene
func list() -> Array[StringName]

static func build_default() -> UnitCatalog
```

**Pourquoi minimaliste** : V1 n'a besoin que de résoudre l'id en scène
côté sequencer. Le HUD au V1 a 1 seul bouton Warrior, hardcoded — pas
besoin de métadonnées (icône / nom / coût). Si V2 ajoute un panneau
HUD dynamique listant les productions disponibles, on bascule vers
Resource `UnitProductionRecipe` à ce moment, pas avant.

**Possession** : Resource possédée par la scène (parallèle D6 BUILD_FLOW).
Pas d'autoload.

### D2 — Offsets en coords monde, relatifs au centre de l'origin_cell du footprint

Sur `BuildingRecipe` :

```gdscript
var produces: Array[StringName] = []      # unit_ids produisibles (vide = pas de production)
var spawn_offset_world: Vector2 = Vector2.ZERO
var rally_offset_world: Vector2 = Vector2.ZERO
```

`spawn_offset_world` et `rally_offset_world` sont exprimés **en pixels,
relativement au centre monde de la cell `origin_cell` du footprint**
(donc le centre de la cell (0, 0) du `footprint_cells`).

Au moment de la résolution (observer) :
```gdscript
origin_cell = _resolve_origin_cell(footprint.cells)   # min coords
origin_world = MapManager.cell_to_world_center(origin_cell)
spawn_world = origin_world + recipe.spawn_offset_world
spawn_node_id = MapManager.graph.closest_node_id(spawn_world)
rally_world = origin_world + recipe.rally_offset_world
rally_node_id = MapManager.graph.closest_node_id(rally_world)
```

**Pourquoi pixels** : le `closest_node_id` permet de viser un quadrant
spécifique de la quinconce (pas seulement le centre d'une cell).
Cohérent avec SPECS §1 "case divisée en cinq positions en quinconce".

**Pourquoi par rapport à `origin_cell`** : c'est la référence stable du
footprint (offset (0,0) par convention dans toutes les recipes existantes).
Au pire on calcule `min(cells)` pour la robustesse aux footprints non
rectangulaires (forme L, T, U).

**Valeurs V1 pour Castle (2×2 origin (0,0))** :
- `spawn_offset_world = Vector2(96, 96)` → centre du footprint (cells 1.5 × 1.5 depuis origin).
- `rally_offset_world = Vector2(96, 224)` → 2 cells en dessous du centre.

Ces valeurs sont indicatives — l'utilisateur peut les affiner après un
test visuel.

### D3 — `C_ProductionCapability` porte tout (V1)

Pas de composant séparé `C_RallyPoint` au V1.

```gdscript
class_name C_ProductionCapability extends Component

@export var produces: Array[StringName] = []
@export var spawn_offset_world: Vector2 = Vector2.ZERO
@export var rally_offset_world: Vector2 = Vector2.ZERO

# Résolus à la finalisation (par observer)
@export var spawn_node_id: int = -1
@export var rally_node_id: int = -1
```

**Pourquoi pas séparer** : V1 n'a aucun cas d'usage où "rally point sans
production" est utile. Si V2 en a besoin (entrepôts ?), on factorisera.

**Pourquoi `@export`** : `Component` autorise `@export` (cf. ARCHITECTURE
§1.2 "uniquement sur les Components GECS").

**Initialisation** : `RecipeCastle._init()` construit un
`C_ProductionCapability` template avec `produces`, `spawn_offset_world`,
`rally_offset_world` remplis ; `spawn_node_id`/`rally_node_id` à `-1`.
Le template est ajouté à `on_complete_components`. À la finalisation,
`ConstructionSystem._finalize_completed` le `.duplicate()` (préserve les
champs), l'attache au building. Un observer résout ensuite les node_ids.

### D4 — Observer pour résoudre les node_ids à la finalisation

`res://ecs/observers/o_production_capability_added.gd` :

```gdscript
extends Observer

func get_watch_component() -> Resource:
    return C_ProductionCapability

func match_components() -> Array:
    return [C_GridFootprint]

func on_component_added(entity: Entity, comp: C_ProductionCapability) -> void:
    var footprint := entity.get_component(C_GridFootprint) as C_GridFootprint
    var origin_cell := _resolve_origin_cell(footprint.cells)
    var origin_world := MapManager.cell_to_world_center(origin_cell)
    var spawn_world := origin_world + comp.spawn_offset_world
    var rally_world := origin_world + comp.rally_offset_world
    comp.spawn_node_id = MapManager.graph.closest_node_id(spawn_world)
    comp.rally_node_id = MapManager.graph.closest_node_id(rally_world)

func _resolve_origin_cell(cells: Array[Vector2i]) -> Vector2i:
    var min_x := INF
    var min_y := INF
    for c in cells:
        if c.x < min_x: min_x = c.x
        if c.y < min_y: min_y = c.y
    return Vector2i(int(min_x), int(min_y))
```

**Pourquoi un observer plutôt qu'une init dans `_finalize_completed`** :
modulaire, cohérent avec le pattern observer du projet (ARCHITECTURE
§4 sur les timers, et O_TerminateAnimation pour les FX). `ConstructionSystem`
reste agnostique de la production.

**Pourquoi `match_components: [C_GridFootprint]`** : on ne déclenche
que pour des entités qui ont un footprint (i.e. des bâtiments). Robuste.

**Cas où le building est spawné déjà terminé** (`UnitFactory.spawn_building`) :
le composant est-il ajouté ? Aujourd'hui non — `spawn_building` ne consomme
pas `on_complete_components`. **À ajouter** (cf. §5.3).

### D5 — `RecruitIntent { building_id, unit_id }`

Petit Intent réseau-able :

```gdscript
class_name RecruitIntent extends Intent

var building_id: int = 0           # instance_id du bâtiment
var unit_id: StringName = &""      # résolu côté serveur via UnitCatalog

func to_dict() -> Dictionary:
    var d := super.to_dict()
    d["type"] = "recruit"
    d["building_id"] = building_id
    d["unit_id"] = String(unit_id)
    return d
```

**Pas de `peer_id` payload** : la base `Intent` le porte déjà.

**Pas de `position` ni de `target_node_id`** : la position est déterminée
**par le bâtiment** (cf. SPECS §11 "Positions de gameplay sur le wire …
identifiants de nœud du graphe spatial"). Le client ne choisit pas où
spawne l'unité — le bâtiment le choisit via sa `C_ProductionCapability`.

### D6 — `LocalSequencer._translate_recruit` : spawn + move automatique vers rally

> **Superseded par `CLAIMS_REGISTRY_PHASE2.md`** (§3 D1 et D2). Depuis Phase 2,
> `_translate_recruit` ne fait plus ni claim, ni recherche élargie locale.
> La logique se réduit à : résoudre le building + sa capacité, résoudre la
> scène d'unité, spawn via `UnitFactory.spawn_prefab_at_node`, émettre un
> `Behavior.emit_command(unit, MOVE, AUTO, null, rally_world)`.
> `PathfindingSystem` centralise désormais le claim de la destination et la
> recherche de voisin libre via le helper `NodeQuery.find_free_near_node`
> (factorisation de l'ancienne boucle d'élargissement locale). Le pseudo-code
> et le helper local ci-dessous documentent le pattern V1 historique ; ils
> ne reflètent plus l'implémentation courante.

Logique :

```gdscript
func _translate_recruit(intent: RecruitIntent) -> void:
    if _unit_catalog == null:
        push_warning("LocalSequencer._translate_recruit: unit_catalog non injecté")
        return
    var building := instance_from_id(intent.building_id) as Entity
    if building == null:
        return
    var cap := building.get_component(C_ProductionCapability) as C_ProductionCapability
    if cap == null:
        return
    if not (intent.unit_id in cap.produces):
        push_warning("LocalSequencer._translate_recruit: unit_id %s non produite par ce bâtiment" % intent.unit_id)
        return
    var scene := _unit_catalog.get_scene(intent.unit_id)
    if scene == null:
        push_warning("LocalSequencer._translate_recruit: unit_id %s inconnue dans le catalog" % intent.unit_id)
        return

    var faction := building.get_component(C_Faction) as C_Faction
    var unit := _unit_factory.spawn_prefab_at_node(
        scene, cap.spawn_node_id, faction.team, true  # controllable = true V1
    )
    if unit == null:
        return  # spawn_prefab_at_node a déjà warné si tous les nodes pleins

    var target_node_id := _find_free_node_near_rally(cap.rally_node_id)
    if target_node_id == -1:
        # Aucune cell libre jusqu'au plafond — refus de superposition.
        # L'unité reste idle au point de spawn (forcément libre puisque le
        # spawn vient de réussir). Le joueur la déplacera manuellement.
        return

    var dest_world := MapManager.graph.node_position(target_node_id)
    Behavior.emit_command(unit, Behavior.MOVE, Constants.ORDER_PRIORITY_AUTO, null, dest_world)
```

**[OBSOLÈTE depuis CLAIMS_REGISTRY]** Le bloc qui suivait — argumentation
sur la nécessité d'exclure les destinations déjà ciblées (query ECS sur
`C_Path` + cache local `_pending_destinations` + filtre composite
`NodeQuery.and_([free_node, not_targeted])`) — n'est **plus pertinent**
depuis la refonte `docs/project/refactor/CLAIMS_REGISTRY.md`.

Le claim immédiat de la destination dans `_translate_recruit` (via
`MapManager.claim_node(target_node_id, unit)` juste après la recherche)
rend l'exclusion automatique : `is_node_free` reflète désormais
directement la disponibilité, sans cache local ni query `C_Path`. Le
helper `_find_free_node_near_rally` retrouve sa forme simple — filtre
`NodeQuery.free_node()` seul, scorer `closest_world_to(rally_world)`,
boucle d'élargissement préservée (3 → 6 → 12 → 20).

**Helper d'élargissement** (même fichier `local_sequencer.gd`) :

```gdscript
const INITIAL_SEARCH_RADIUS := 3
const MAX_SEARCH_RADIUS := 20

func _find_free_node_near_rally(rally_node_id: int) -> int:
    ## Recherche élargie d'un node libre autour du rally. Retourne -1 si
    ## épuisé jusqu'au plafond MAX_SEARCH_RADIUS.
    ##
    ## Réutilise NodeQuery + find_best_node (règle d'or ARCHITECTURE §3.6).
    ## Tri Euclidien strict via closest_world_to — pas de Manhattan.
    if MapManager.is_node_free(rally_node_id):
        return rally_node_id
    var rally_world := MapManager.graph.node_position(rally_node_id)
    var center_cell := MapManager.graph.node_cell(rally_node_id)
    var radius := INITIAL_SEARCH_RADIUS
    while radius <= MAX_SEARCH_RADIUS:
        var node := MapManager.find_best_node(
            NodeQuery.free_node(),
            NodeQuery.closest_world_to(rally_world),
            center_cell,
            radius
        )
        if node != -1:
            return node
        radius *= 2
    return -1
```

**Pourquoi le doublement** (3 → 6 → 12 → 20 plafonné) : convergence
rapide dans le cas usuel (rayon 3 suffit pour un rally légèrement
encombré), et garantie d'atteindre le plafond en peu d'itérations
même quand toute la zone proche est saturée. Le re-scan des cellules
déjà visitées par les rayons précédents est négligeable au volume V1
(coût quadratique acceptable jusqu'à ~50 cells).

**Pourquoi `MAX_SEARCH_RADIUS = 20`** : couvre largement les cas
raisonnables (un cercle de 20 cells autour du rally représente
~1200 cells, suffisant pour absorber un spam d'unités très important).
Ajustable si profilage le justifie ; à promouvoir en `@export` du
sequencer si besoin d'un override par scène.

**Pourquoi `Behavior.emit_command` (et pas un `MoveIntent`)** : le move
est posé directement côté serveur (le LocalSequencer est déjà côté
serveur en loopback), pas comme une intention client. Émettre un
MoveIntent réintroduirait un aller-retour inutile et déclencherait un
nouveau tick de séquencement.

**Pourquoi priorité AUTO** : permet au joueur de re-cliquer pour donner
un ordre (priorité PLAYER) qui écrasera proprement le mouvement vers
le rally. Cohérent SPECS §3 "Un ordre auto ne peut pas écraser un
ordre joueur. Les ordres de même niveau s'écrasent normalement."

**Injection des dépendances** : le LocalSequencer prend `unit_catalog`
et `unit_factory` (en plus du `building_catalog` déjà injecté). Trois
setters : `set_building_catalog`, `set_unit_catalog`, `set_unit_factory`.

### D7 — `UnitFactory.spawn_prefab_at_node(scene, node_id, team, controllable)`

Nouvelle méthode du factory :

```gdscript
func spawn_prefab_at_node(
    scene: PackedScene,
    preferred_node_id: int,
    team: int,
    controllable: bool
) -> Entity:
    ## Tente de claim preferred_node_id. Si occupé, fallback aux autres
    ## nodes de la même cell (centre puis 4 quadrants). Retourne null si
    ## tous occupés ou disabled.
    var entity := scene.instantiate() as Entity
    if entity == null:
        return null

    var cell := MapManager.graph.node_cell(preferred_node_id)
    var claimed := -1

    # 1) preferred d'abord
    if MapManager.claim_node(preferred_node_id, entity):
        claimed = preferred_node_id
    else:
        # 2) fallback sur les autres nodes de la cell
        var node_ids := MapManager.graph.cell_node_ids(cell)
        for id in node_ids:
            if id == preferred_node_id:
                continue
            if MapManager.claim_node(id, entity):
                claimed = id
                break

    if claimed == -1:
        push_warning("UnitFactory.spawn_prefab_at_node: cell %s pleine, spawn annulé" % cell)
        entity.queue_free()
        return null

    var grid := C_GridNode.new()
    grid.node_id = claimed
    var locatable := C_Locatable.new()
    locatable.position = MapManager.graph.node_position(claimed)
    var faction := C_Faction.new()
    faction.team = team

    var runtime: Array = [grid, locatable, faction]
    if controllable:
        runtime.append(C_Controllable.new())

    display_parent.add_child(entity)
    ECS.world.add_entity(entity, runtime)
    var display_comp := entity.get_component(C_Display) as C_Display
    if display_comp and display_comp.display:
        display_comp.display.reparent(display_parent)
    return entity
```

**Pourquoi pas réutiliser `spawn_prefab(scene, ctx)` après conversion
node→cell** : on perdrait la précision (le factory essaie le centre
d'abord, on ne pourrait pas viser un quadrant particulier).

### D8 — `ProductionButton` custom Button avec polling sur `visible`

```gdscript
class_name ProductionButton extends Button

@export var unit_id: StringName = &""
@export var producer_faction: int = C_Faction.Team.PLAYER

func _process(_delta: float) -> void:
    if ECS.world == null:
        visible = false
        return
    visible = _has_eligible_producer()

func _ready() -> void:
    pressed.connect(_on_pressed)
    visible = false   # masqué par défaut tant que le _process n'a pas tourné

func _on_pressed() -> void:
    var building_id := _find_first_eligible_producer_id()
    if building_id == 0:
        return  # safety, ne devrait pas arriver (bouton disabled)
    var intent := RecruitIntent.new()
    intent.building_id = building_id
    intent.unit_id = unit_id
    ClientGateway.submit_intent(intent)

func _has_eligible_producer() -> bool:
    return _find_first_eligible_producer_id() != 0

func _find_first_eligible_producer_id() -> int:
    var entities := ECS.world.query.with_all([
        C_ProductionCapability, C_Faction
    ]).with_none([C_UnderConstruction]).execute()
    for e in entities:
        var faction := e.get_component(C_Faction) as C_Faction
        if faction.team != producer_faction:
            continue
        var cap := e.get_component(C_ProductionCapability) as C_ProductionCapability
        if unit_id in cap.produces:
            return e.get_instance_id()
    return 0
```

**Pourquoi `visible` plutôt que `disabled`** : choix UX — le joueur
**découvre** la possibilité de recruter une unité au moment où elle
devient réelle (à la construction du bâtiment), plutôt que de voir un
bouton grisé qu'il ne sait pas comment activer. Le bouton est masqué
par défaut au `_ready()` (cf. ligne `visible = false`) pour éviter un
flash de visibilité au premier frame avant le premier `_process`.

**Pourquoi polling au `_process`** : simple, robuste, 60 Hz suffisant
pour de l'UI. Pas de signaux ECS à câbler. Cohérent avec le pattern du
`PlacementController` qui polle aussi. L'alternative événement-driven
(observer + bus + panel) est documentée en §8 pour V2 quand le HUD
deviendra multi-boutons dynamique.

**Pourquoi `with_none([C_UnderConstruction])`** : un chantier porte
`C_ProductionCapability` (ajouté à `on_complete_components`) mais
**uniquement à la fin** — donc en pratique un chantier n'a pas encore
ce composant. La garde reste là pour robustesse si on change le pattern
plus tard (ex: production possible pendant la fin de construction).

**Pas de cache** : `_find_first_eligible_producer_id` est appelé deux
fois par frame (`_has_eligible_producer` puis `_on_pressed`). À 60 Hz
sur quelques bâtiments, négligeable. Si V2 le hot path apparaît,
ajouter un cache invalidé par signaux ECS.

### D9 — Pas de durée de production au V1

Recrutement instantané. Le timer de production sera un
`C_ProductionTimer` ajouté en V2 (réplique du pattern combat /
construction — TimerComponent + TimerUtils, cf. ARCHITECTURE §4),
sans casser cette spec.

---

## 5. Surfaces nouvelles et modifiées

### 5.1 Nouveaux fichiers

#### `res://recipes/unit_catalog.gd`

```gdscript
class_name UnitCatalog extends Resource

## Catalogue d'unités produisibles : mapping unit_id (StringName) →
## PackedScene de l'entity-prefab.
##
## Voir docs/project/refactor/RECRUITMENT_FLOW.md §4 D1.

var _scenes: Dictionary[StringName, PackedScene] = {}

func register(unit_id: StringName, scene: PackedScene) -> void:
    if unit_id == &"" or scene == null:
        push_error("UnitCatalog.register: argument invalide")
        return
    _scenes[unit_id] = scene

func get_scene(unit_id: StringName) -> PackedScene:
    return _scenes.get(unit_id, null)

func list() -> Array[StringName]:
    var out: Array[StringName] = []
    for k in _scenes.keys():
        out.append(k)
    return out

static func build_default() -> UnitCatalog:
    var c := UnitCatalog.new()
    c.register(&"warrior", preload("res://ecs/entities/e_warrior.tscn"))
    return c
```

#### `res://ecs/components/c_production_capability.gd`

```gdscript
class_name C_ProductionCapability extends Component

## Cf. docs/project/refactor/RECRUITMENT_FLOW.md §4 D3.

@export var produces: Array[StringName] = []
@export var spawn_offset_world: Vector2 = Vector2.ZERO
@export var rally_offset_world: Vector2 = Vector2.ZERO

# Résolus à la pose du composant (observer)
@export var spawn_node_id: int = -1
@export var rally_node_id: int = -1
```

#### `res://ecs/observers/o_production_capability_added.gd`

Esquisse cf. D4. À placer comme child d'un `SystemGroup`
sous `default_systems.tscn` (l'auto-discovery du World le ramassera).
Groupe approprié : aucun à proprement parler — un observer n'a pas de
groupe, il vit sous le World et écoute. Vérifier la convention locale
en lisant un observer existant (ex: `o_terminate_animation.gd`).

#### `res://client/intent/recruit_intent.gd`

```gdscript
class_name RecruitIntent extends Intent

var building_id: int = 0
var unit_id: StringName = &""

func to_dict() -> Dictionary:
    var d := super.to_dict()
    d["type"] = "recruit"
    d["building_id"] = building_id
    d["unit_id"] = String(unit_id)
    return d
```

#### `res://client/recruit/production_button.gd`

Esquisse cf. D8. Pas de `.tscn` dédiée — `ProductionButton extends Button`,
attaché directement au nœud Button existant `BtnWarrior` dans
`test_09.tscn`.

### 5.2 Modifications

#### `res://recipes/building_recipe.gd` (ajouts)

```gdscript
var produces: Array[StringName] = []
var spawn_offset_world: Vector2 = Vector2.ZERO
var rally_offset_world: Vector2 = Vector2.ZERO
```

#### `res://recipes/recipe_castle.gd` (ajouts dans `_init`)

```gdscript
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

    # Production V1
    produces = [&"warrior"]
    spawn_offset_world = Vector2(96, 96)    # centre du footprint 2x2
    rally_offset_world = Vector2(96, 224)   # 2 cells sous le centre

    var prod := C_ProductionCapability.new()
    prod.produces = produces
    prod.spawn_offset_world = spawn_offset_world
    prod.rally_offset_world = rally_offset_world
    on_complete_components = [prod]

    display_scene = preload("res://rendering/buildings/knights/display_castle.tscn")
```

#### `res://shared/unit_factory.gd` (ajout `spawn_prefab_at_node`)

Cf. D7. Méthode autonome, ne remplace pas `spawn_prefab` (qui reste
utilisé par `UnitSpawnController`).

#### `res://recipes/building_recipe.gd` (ajout `entity_scene`)

`BuildingRecipe` distingue deux scènes :

- `display_scene: PackedScene` — la **scène display** seule (root `DisplayBase`, animations). Utilisée par `PlacementSystem._spawn_building` qui crée l'Entity à la main et lui attache ce display via `C_Display`.
- `entity_scene: PackedScene` *(nouveau)* — l'**entity-prefab** (root `Entity` + display child). Utilisé par `UnitFactory.spawn_building` quand on veut spawner un bâtiment directement en état "terminé" (cas du Castle initial au bootstrap de test_09). Peut rester `null` pour les recipes jamais spawnées en état terminé.

Les deux co-existent : le flow normal (construction via chantier) n'utilise que `display_scene`. Le bootstrap V1 (Castle initial) utilise `entity_scene`.

#### `res://recipes/recipe_castle.gd` (pointer `entity_scene`)

```gdscript
entity_scene = preload("res://ecs/entities/e_castle.tscn")
```

(en complément du `display_scene` existant). L'entity-prefab `e_castle.tscn` fournit déjà les composants statiques du Castle via `define_components()` : `C_Health`, `C_ResourceDropoff`, `C_Display`, `C_AnimationState`.

#### `res://shared/unit_factory.gd` (nouvelle méthode `spawn_building_from_recipe`)

Méthode qui spawne un bâtiment **déjà terminé** depuis sa recipe et applique ses `on_complete_components` (dupliqués, comme `ConstructionSystem` le ferait à la finalisation d'un chantier).

```gdscript
func spawn_building_from_recipe(
    recipe: BuildingRecipe,
    origin_cell: Vector2i,
    team: int
) -> Entity:
    if recipe == null:
        push_error("UnitFactory.spawn_building_from_recipe : recipe null")
        return null
    if recipe.entity_scene == null:
        push_error("UnitFactory.spawn_building_from_recipe : recipe.entity_scene null pour %s" % recipe.label)
        return null
    var entity := spawn_building(recipe.entity_scene, origin_cell, recipe.footprint_cells, team)
    if entity == null:
        return null
    for comp in recipe.on_complete_components:
        entity.add_component(comp.duplicate())
    return entity
```

**Pourquoi `recipe.entity_scene` et pas `recipe.display_scene`** : `spawn_building` attend une scène avec `Entity` en racine (cf. signature historique consommée par test_04). Lui passer une `display_scene` (root `DisplayBase`) plante au runtime ("la scène ne contient pas une Entity en racine"). C'est l'erreur attrapée par le bootstrap test_09 après livraison initiale.

L'observer `o_production_capability_added` se déclenche naturellement à l'`add_component`, et résout spawn/rally node_ids.

#### `res://sequencer/local_sequencer.gd` (modifications)

- Nouveau champ `_unit_catalog: UnitCatalog = null`.
- Nouveau setter `set_unit_catalog(c: UnitCatalog)`.
- Nouveau champ `_unit_factory: UnitFactory = null`.
- Nouveau setter `set_unit_factory(f: UnitFactory)`.
- Renommer `set_catalog` → `set_building_catalog` (cohérence) — **breaking change** sur le caller (test_07, test_09). Mettre à jour les deux call sites.
- Nouveau `_translate_recruit(intent: RecruitIntent)` (cf. D6).
- Dispatch dans `_translate(intent)` : `var recruit := intent as RecruitIntent; if recruit != null: _translate_recruit(recruit); return`.

#### `res://tests/test_09/test_09.gd`

- Préload `RECRUIT_CASTLE_CELL = Vector2i(...)` (cell de spawn du Castle initial — à définir).
- Bootstrap : créer `_unit_catalog = UnitCatalog.build_default()`, l'injecter sur le sequencer (`_sequencer.set_unit_catalog(_unit_catalog)`), injecter le factory (`_sequencer.set_unit_factory(_factory)`).
- Spawner le Castle initial : `_factory.spawn_building_from_recipe(_catalog.get_recipe(&"castle"), RECRUIT_CASTLE_CELL, C_Faction.Team.PLAYER)`. À faire **après** `_setup_factions()` et `_setup_catalog_and_sequencer()`.
- Le `BtnWarrior` est désormais un `ProductionButton`. Le callback `_on_warrior_pressed` est supprimé (le bouton émet l'Intent lui-même).
- L'exclusivité des modes (cf. INTEGRATION_SCENE D3) : cliquer Warrior n'entre plus dans un mode UI → pas besoin d'`exit_mode` sur le placement_controller. Mais cliquer Castle entre en mode placement — il faut donc que le clic sur Castle exit_mode l'UnitSpawnController (pour Torch). Inchangé.

#### `res://tests/test_09/test_09.tscn`

- Sur le nœud `CanvasLayer2/.../BtnWarrior` : changer le script attaché → `production_button.gd`. Set `unit_id = &"warrior"`, `producer_faction = C_Faction.Team.PLAYER`.

Via MCP (`script_attach` + `scene_set_property`).

---

## 6. Plan d'implémentation séquencé

Toutes les étapes via MCP `godot-agent-tools`. `refs_validate_project = 0`
après chaque étape.

### Étape 1 — `UnitCatalog`

- Créer `res://recipes/unit_catalog.gd` (cf. §5.1).
- **Critère** : `UnitCatalog.build_default().get_scene(&"warrior") != null`.

### Étape 2 — `C_ProductionCapability` + champs sur `BuildingRecipe`

- Créer `res://ecs/components/c_production_capability.gd`.
- Patcher `building_recipe.gd` (3 champs `produces`, `spawn_offset_world`, `rally_offset_world`).
- **Critère** : compile OK, `refs_validate_project = 0`.

### Étape 3 — Observer `o_production_capability_added`

- Créer `res://ecs/observers/o_production_capability_added.gd`.
- Vérifier la convention de child d'un SystemGroup (lire un observer existant).
- Brancher dans `default_systems.tscn` au bon endroit.
- **Critère** : un test ad-hoc qui ajoute `C_ProductionCapability` à une entité avec `C_GridFootprint` doit voir `spawn_node_id` et `rally_node_id` initialisés.

### Étape 4 — `RecruitIntent`

- Créer `res://client/intent/recruit_intent.gd`.
- **Critère** : compile OK.

### Étape 5 — `UnitFactory.spawn_prefab_at_node` + `spawn_building_from_recipe`

- Patcher `unit_factory.gd` (deux nouvelles méthodes, cf. §5.2).
- **Critère** : test ad-hoc qui spawne un Warrior à un node_id donné OK, spawn d'un Castle from_recipe OK avec `C_ProductionCapability` attaché.

### Étape 6 — `LocalSequencer` : catalog, factory, `_translate_recruit`

- Patcher `local_sequencer.gd` (nouveaux setters, dispatch, `_translate_recruit`).
- Renommer `set_catalog` → `set_building_catalog` et mettre à jour test_07.gd et test_09.gd en conséquence.
- **Critère** : `refs_validate_project = 0` ; test_07 et test_09 toujours jouables.

### Étape 7 — Mise à jour `RecipeCastle`

- Patcher `recipe_castle.gd` selon §5.2.
- **Critère** : `RecipeCastle.new().on_complete_components.size() == 1` et le composant est un `C_ProductionCapability` avec `produces = [&"warrior"]`.

### Étape 8 — `ProductionButton`

- Créer `res://client/recruit/production_button.gd`.
- **Critère** : test ad-hoc — un Button avec ce script set `disabled = true` quand aucun building éligible, `disabled = false` quand un Castle terminé existe.

### Étape 9 — Bootstrap test_09 + bouton Warrior

- Patcher `test_09.gd` (UnitCatalog, factory injection, Castle initial).
- Via MCP : sur `BtnWarrior`, attacher `production_button.gd`, set `unit_id = &"warrior"`, `producer_faction = PLAYER`.
- **Critère** : la scène se lance, le Castle initial est visible et fonctionnel, le bouton Warrior n'est pas grisé.

### Étape 10 — Test manuel

Vérifier les critères §7.

### Étape 11 — Documentation post-livraison

- Mettre à jour `SPECS.md §8` : retirer "Recrutement d'unités depuis bâtiments : prévu, pas encore implémenté" de la liste des features prévues. Ajouter une mention dans SPECS §12 que test_09 expose désormais le recrutement.
- Mettre à jour `ARCHITECTURE.md §7.4` : ajouter `RecruitIntent` à la table des intents.

---

## 7. Critères d'acceptation testables

### 7.1 Bouton Warrior visible / invisible

- [ ] Lancer test_09. Le Castle PLAYER initial est visible et **fonctionnel** (animation `idle`, pas `construction`).
- [ ] Le bouton **Warrior est visible** dès le démarrage (au moins un producer éligible).
- [ ] Ouvrir l'éditeur, supprimer manuellement le Castle initial du bootstrap, relancer → le bouton Warrior est **invisible** (aucun producer — le joueur ne le voit pas du tout, pas même grisé).

### 7.2 Recrutement nominal

- [ ] Cliquer le bouton Warrior. Un Warrior apparaît à la **position de spawn** du Castle (offset défini par la recipe — vérifier visuellement la cohérence).
- [ ] Le Warrior **commence immédiatement à se déplacer vers le rally point** (offset défini par la recipe).
- [ ] Le Warrior arrive au rally point et **s'arrête** (ordre AUTO complété).
- [ ] Re-cliquer le bouton Warrior. Un 2e Warrior apparaît au même spawn (ou un node libre proche si occupé), se dirige vers le rally.
- [ ] Le 2e Warrior trouve le rally **occupé par le 1er** et est routé vers **une position libre proche** (filtre `free_node` + scorer `closest_world_to(rally)`).

### 7.3 Override joueur (priorités AUTO vs PLAYER)

- [ ] Recruter un Warrior. Pendant qu'il marche vers le rally, le sélectionner et clic droit ailleurs → le Warrior change de destination immédiatement (PLAYER écrase AUTO).
- [ ] Recruter un Warrior. Pendant qu'il marche vers le rally, recruter un 2e Warrior — le 1er continue son trajet vers son rally (le nouveau move AUTO ne le concerne pas).

### 7.4 Pipeline G.U.I.D.E. et Intent

- [ ] Le clic sur Warrior **ne passe pas** par l'EventRouter (le bouton émet directement le `RecruitIntent` via `ClientGateway.submit_intent`).
- [ ] L'`UnitSpawnController` n'est **pas** activé par le bouton Warrior (régression silencieuse à éviter).
- [ ] Le bouton Torch fonctionne toujours en click-to-spawn (régression test_09 V1).

### 7.5 Recherche élargie autour du rally (Option C)

- [ ] Spawner manuellement (Torch click-to-spawn) plusieurs Torch dans un rayon de quelques cells autour du rally. Recruter un Warrior — il se dirige vers une cell libre **plus éloignée** trouvée par la boucle d'élargissement (cf. §4 D6, rayons 3 → 6 → 12 → 20).
- [ ] Saturer entièrement les ~20 cells de rayon autour du rally (Torch debug en masse) puis recruter un Warrior. Le Warrior est **spawné mais reste idle au point de spawn** (aucun move order posé, `_find_free_node_near_rally` retourne -1). **Aucune superposition** n'est créée. Le joueur peut le déplacer manuellement avec un clic droit.
- [ ] Recruter à nouveau pendant cette saturation : le 2e Warrior tente le spawn — si le spawn_node lui-même est occupé, fallback aux autres nodes de la cell de spawn (cf. D7). Si tout est saturé : `spawn_prefab_at_node` retourne null, pas de Warrior créé.

### 7.6 Pose d'un 2e Castle (régression placement)

- [ ] Avec le bouton Castle, poser un 2e Castle. Il reste à 1 HP (pas de peon V1) → pas de `C_ProductionCapability` ajouté → pas de 2e producer éligible.
- [ ] Le bouton Warrior reste actif (parce que le Castle initial fonctionne).

### 7.7 Cleanup

- [ ] Quitter la scène — aucun warning. Pas de leak (`UnitCatalog` retombe avec la scène).

---

## 8. Hors scope V2+

### Mécanisme événement-driven pour l'UI de production (V2)

Le V1 utilise un polling au `_process` du `ProductionButton` pour basculer
`visible` selon l'éligibilité (cf. D8). Quand le HUD deviendra dynamique
(panneau qui liste les unités produisibles par le bâtiment sélectionné,
modèle StarCraft, icônes contextuelles), bascule vers un mécanisme
réactif :

- **Observer lifecycle** `res://ecs/observers/o_production_capability_lifecycle.gd` qui watch `C_ProductionCapability.on_component_added` et `on_component_removed`. Émet vers un bus / autoload léger.
- **Bus** : autoload `ProductionEvents` ou équivalent qui expose les signaux `producer_appeared(unit_id: StringName, building_id: int, faction: int)` et `producer_disappeared(unit_id, building_id, faction)`. Possède la responsabilité de l'agrégation entre observer ECS et consommateurs UI.
- **Compteur par `unit_id`** côté `RecruitPanel` (`Dictionary[StringName, int]`) — comptabilise les producers éligibles. Indispensable pour gérer "deux Castles existent, on en détruit un, le bouton Warrior reste tant qu'il en reste". Incrémente sur `producer_appeared`, décrémente sur `producer_disappeared`.
- **`RecruitPanel`** central (HBoxContainer ou équivalent qui remplace le Panel/HBoxContainer actuel) qui instancie / détruit (ou show / hide) les boutons selon le compteur. Remplace le polling `_process` côté `ProductionButton` — les boutons deviennent passifs, c'est le panel qui décide de leur existence.

**Avantages V2** : pas de polling continu (60 Hz × N boutons devient prohibitif quand N grandit), sémantiquement correct ("apparition à l'événement"), scalable pour N bâtiments × M unités produisibles avec sélection contextuelle.

**Coût refusé au V1** : trois mécanismes nouveaux (observer + bus + panel) + un comptage de référence. Surface trop large pour 1 bouton et 1 producer. Bascule justifiée quand le HUD aura au moins 3-4 boutons à gérer dynamiquement et/ou un panneau d'inspection par bâtiment sélectionné.

### Court terme — prochaines étapes

- **Sélection de bâtiment pour activer les boutons** (modèle StarCraft) : V2 UI, co-livré avec le mécanisme événement-driven ci-dessus. V1 fait simple — bouton visible dès qu'un producer existe (faction PLAYER), sans tenir compte de la sélection courante.
- **Modifier le rally point in-game** : clic droit sur Castle sélectionné → définit nouveau rally. Demande UI de sélection des bâtiments (cf. ci-dessus) + `RallyPointIntent { building_id, target_node_id }`.
- **Durée de production** : `C_ProductionTimer` (sous-classe `TimerComponent`) + sous-système d'AttackSystem-like (windup → spawn). File de production multiple en V2.
- **Plusieurs unités par bâtiment** : modèle déjà supporté côté `produces: Array[StringName]` mais pas exposé UI au V1. À tester en V2 (Castle → Warrior + Peon).
- **Coût des unités** : champs `cost_wood`, `cost_food`, `cost_gold` sur `UnitProductionRecipe` (à introduire pour ce besoin). Débit du stockpile à la pose de l'Intent ou à la fin du timer.

### Moyen terme

- **Migration `e_castle` initial vers le PlacementSystem standard** quand l'étape "peons" sera livrée. À ce moment, supprimer le bootstrap `spawn_building_from_recipe` du Castle initial dans test_09.
- **Plusieurs bâtiments producteurs du même type** : ProductionButton choisit déjà "le premier éligible" — comportement à raffiner (round-robin ? plus proche du curseur ?).
- **Faction ENEMY recrute aussi** : un `producer_faction` configurable suffit. ProductionButton supporte déjà ce paramétrage.
- **HUD dynamique** : panneau de production qui liste les unités produisibles par le bâtiment sélectionné (modèle StarCraft). Bascule `UnitCatalog` → `UnitProductionRecipe` avec icônes + nom + coût.

### Conventions à ne pas violer

- Les `unit_id` et `building_id` **sur le wire** : `StringName` pour le catalogue, `int` (entity instance_id en loopback) pour les références entités. À terme, basculer vers `entity_id` GECS quand le réseau réel sera branché.
- **Spawn déterministe** : le node_id de spawn est **fixé** par la recipe + l'origin_cell du bâtiment. Pas de choix client. Cohérent avec SPECS §11 "Positions de gameplay sur le wire".
- **Priorité AUTO** sur les ordres de mouvement post-spawn — jamais PLAYER. Sinon on rend le re-ordering joueur fragile.

---

## 9. Récap des décisions intégrées

- **D1** : `UnitCatalog` minimaliste `StringName → PackedScene`, possédée par la scène (pas autoload).
- **D2** : offsets `spawn_offset_world` / `rally_offset_world` en pixels, relatifs au centre de l'origin_cell.
- **D3** : `C_ProductionCapability` unique (pas de `C_RallyPoint` séparé) ; `@export` car Component.
- **D4** : observer `o_production_capability_added` résout les node_ids à la pose du composant.
- **D5** : `RecruitIntent { building_id, unit_id }` minimal.
- **D6** : `LocalSequencer._translate_recruit` spawne via factory + pose `Behavior.emit_command MOVE AUTO` vers le rally. **Recherche de cell libre par boucle d'élargissement** (rayons 3 → 6 → 12 → 20 plafonné) via `find_best_node` + `NodeQuery`. Si épuisé sans succès : unité **reste idle au point de spawn** — pas de superposition créée.
- **D7** : `UnitFactory.spawn_prefab_at_node` (préféré → fallback quadrants) + `spawn_building_from_recipe` (pour Castle initial).
- **D8** : `ProductionButton` custom Button, polling `_process` sur `visible` (bouton **invisible** tant qu'aucun producer éligible, modèle "apparition à la disponibilité"). Choix du premier producer éligible au click. Mécanisme événement-driven (panel central + observer lifecycle + bus) documenté en §8 pour V2 quand le HUD deviendra multi-boutons dynamique.
- **D9** : pas de durée V1 (recrutement instantané).

Périmètre V1 : Castle → Warrior. `UnitSpawnController` conservé pour Torch debug. Castle initial spawné terminé au bootstrap (dépendance temporaire — à retirer quand les peons existeront).
