# Architecture technique — Tiny Warriors

> **Référence centralisée des conventions, interfaces internes et API publiques.**
> Ce document est complémentaire à :
> - `docs/project/SPECS.md` — source de vérité **fonctionnelle** (ce que fait le jeu).
> - `docs/project/AGENT_ONBOARDING.md` — règles **procédurales** pour un agent (outillage, workflow).
> - `docs/project/design/` — **design consolidé par thème** (source de vérité architecturale).
> - `docs/project/refactor/ARCHI_*.md` — **motivations détaillées** des choix transverses par feature.
>
> Cette spec liste **quoi** utiliser, **quelles signatures** existent et **quelles règles** appliquer. Les **pourquoi** détaillés vivent dans les docs de design / refactor par feature.

---

## 1. Conventions transverses

### 1.1 Outillage Godot

Règle d'or : sur tout fichier sous `res://`, lecture **et** écriture passent par le MCP `godot-agent-tools` tant qu'une session est disponible. Détail complet : `AGENT_ONBOARDING.md` §4. Récapitulatif :

| Type | Lecture | Écriture |
|---|---|---|
| `.gd` | `fs_read_text` | `script_patch` / `script_create` |
| `.tres` | `fs_read_text` | `resource_set_property` / `resource_create` / `resource_call_method` — **Edit/Write interdit** |
| `.tscn` | `fs_read_text` | `scene_*` / `script_attach` — **Edit/Write interdit** |
| `.md`, `.json` | `fs_read_text` | Edit/Write standard |
| `res://addons/**` | `fs_read_text` | **Interdit** (read-only — chercher la cause côté projet d'abord) |

### 1.2 GDScript et Resources

- **`@export` sur Resource** : autorisé pour les **types natifs** (int, float, String, `Vector2i`, enum…) et les **références vers d'autres Resources** (sub-resources, `PackedScene`, `Array`/`Dictionary` de ceux-ci). **Interdit pour une référence Object/Node** (`Entity`, `Node`…) : dans une Resource, un tel `@export` **ne se sérialise pas** (comportement Godot — symptôme : valeur en mémoire mais perdue au save). Pour un lien runtime → `var` simple ; pour un lien entité→entité → **relation GECS** (cf. §8). **Ce n'est PAS réservé aux Components** : recettes, configs et règles peuvent exporter leurs champs natifs/Resource — le debugger GECS *bénéficie* de l'`@export` sur les Components, il ne l'*exclut* pas ailleurs. *(Correction : l'ancienne règle « `@export` réservé aux Components » généralisait à tort le seul cas réel — une référence Node typée dans une Resource. Voir D-CONSO-6 dans `design/README.md`.)*
- **`class_name`** : préférer la résolution par nom global GDScript 2 quand un fichier doit être référencé ailleurs (Components, Systems, helpers).
- **Templates** : `script_templates/Node/system.gd` ne pose **plus** `group = "..."` (cf. §2.2).

### 1.3 Données réseau et identifiants

Toute donnée qui transite sur le réseau (Intent client→serveur, snapshot serveur→client, log de séquencement) doit utiliser des identifiants déterministes :

| Donnée | Type wire | Conversion |
|---|---|---|
| Position de gameplay (move) | `destination_cell: Vector2i` | `MapManager.world_to_cell(world)` côté EventRouter ; `MapManager.graph.cell_center_world(cell)` côté Sequencer |
| Footprint de bâtiment | `target_cell: Vector2i` | natif |
| Cible / source (attack, gather, recruit) | `entity_id: String` (UUID GECS) | résolution via `ECS.world.get_entity_by_id` (registre O(1)) ; la position d'attaque/approche est dérivée par la sim, jamais sur le wire |

L'`entity_id` est l'**identité durable** d'une entité (`entity.id` GECS, UUID String stable posé à `add_entity`), transmise **une seule fois** dans `ENTITY_SPAWN` (reliable). Le trafic **par-tick** (snapshots serveur→client, champs d'identité des Intents) n'utilise **jamais** l'UUID String 36 o : il référence un **handle compact de session** (`u32`, alloué au spawn par le serveur, alias de l'`entity.id`). Le mapping bidirectionnel `handle ↔ entity.id` est tenu par `res://net/net_handle_registry.gd` (`NetHandleRegistry`), répliqué côté client ; la conversion `entity.id ↔ handle` se fait à la frontière `ClientGateway` (uplink) / décodeur serveur (downlink), de sorte que les `_translate_*` restent en `entity.id`. Voir `docs/project/refactor/SERVER_SKELETON.md` §6 (et `WIRE_ENTITY_ID_MIGRATION.md` pour la migration `entity.id` durable).

Le `spot_id` est une **adresse interne d'occupation/état** (registre de claims, position de repos exacte) — il apparaît dans les snapshots serveur→client (rendu des positions précises), **jamais** comme destination d'ordre sur le wire (les moves passent par la **cell**).

Le flux **snapshot par-tick** est **incrémental** (delta + ack, lot 3) : il transporte les **handles** + un **bitmask de champs** (`field_mask`) + les **valeurs absolues** des seuls champs ayant changé depuis le dernier tick **acquitté** par le peer (format `PStateSnapshot` v2). Depuis le **lot 4** (`NET_SNAPSHOT_CONTENT.md`), le bitmask porte, en plus de **POSITION** (`1<<0`), les champs **HP** (`current_hp` absolu, `1<<1`) et **ANIM** (état d'animation : action / facing / carry / depleted quantifiés, `1<<2`). Le client acquitte via un paquet **`ACK`** (C→S, unreliable). Cf. §7.7 et `docs/project/refactor/NET_DELTA_ACK.md` (mécanisme delta+ack) / `NET_SNAPSHOT_CONTENT.md` (contenu des champs).

Le paquet **`ENTITY_SPAWN`** (`PEntitySpawn`, reliable) porte désormais, outre l'identité durable : une **baseline statique** `max_hp` / `faction_color` et une **baseline dynamique au spawn** `current_hp` / état d'animation / facing, pour que la réplique soit correcte et animée **dès la 1ère frame** sans attendre un premier delta (corrige l'unité figée à l'entrée d'intérêt / sortie de fog).

Interdits sur le wire : `Vector2`, `Vector3`, pointeurs `Entity`, références `Node`. Détail : `docs/project/refactor/archive/INPUT_PIPELINE.md` §3.1.

---

## 2. Cadencement ECS

### 2.1 Bootstrap d'une scène ECS

Source unique du cadencement : `res://ecs/default_systems.tscn` + `res://ecs/default_systems.gd` (`class_name DefaultSystems`, attaché à la racine `Systems`).

```gdscript
const DEFAULT_SYSTEMS_SCENE := preload("res://ecs/default_systems.tscn")
@onready var _systems: DefaultSystems

func _setup_world() -> void:
    _world = World.new()
    _world.name = "World"
    var systems_root := DEFAULT_SYSTEMS_SCENE.instantiate()
    systems_root.name = "Systems"
    _world.add_child(systems_root)
    _world.system_nodes_root = NodePath("Systems")
    add_child(_world)
    ECS.world = _world                 # setter — déclenche finalize_system_setup(), NE PAS appeler à la main
    _systems = systems_root as DefaultSystems

func _physics_process(delta: float) -> void:
    _systems.tick_logic(delta)
    _systems.tick_background(delta)    # driver solo/serveur uniquement — PAS la réplique

func _process(delta: float) -> void:
    _systems.tick_render(delta)
```

Interdits :
- `add_system(MySystem.new())` à la main.
- `ECS.process(delta, "...")` direct dans le code de scène.
- Déclarer `group = "..."` dans le `_init()` d'un système.

Rattachement système→groupe : déterminé par le `SystemGroup` parent dans `default_systems.tscn` (script `res://addons/gecs/lib/system_group.gd`, `auto_group = true`). Pour changer un système de groupe : drag & drop dans la scène.

**Variante réseau (squelette M0–M2 livré, `SERVER_SKELETON.md`)** : l'instanciation de `default_systems` est **portée par le sequencer**, pas par la scène bootstrap, et le **sous-ensemble de groupes tiqué dépend du rôle** :
- `LocalSequencer` (solo/loopback) : **inchangé** — la scène instancie `default_systems` et tique logique + rendu + background.
- `AuthoritativeSequencer` (serveur) : instancie `default_systems` sous le World et tique **les groupes LOGIC + BACKGROUND** (sim au fil de l'eau, pas de rendu).
- `RemoteSequencer` (client réseau) : instancie `default_systems` et tique **les groupes de rendu seuls** (la sim et le pathfinding sont distants ; la réplique n'appelle **pas** `tick_background`). La sélection (`SelectionSystem`) vit désormais dans le groupe RENDER `selection`, donc le client la tique naturellement sans tiquer aucun groupe logique.

### 2.2 Grille des groupes sémantiques (lot 0 — `SYSTEM_GROUPS_CADENCE_RENDER`)

```gdscript
const LOGIC_GROUPS      := [&"physics", &"perception", &"decision", &"combat",
                            &"construction", &"gathering", &"capture", &"run-last"]
const RENDER_GROUPS     := [&"selection", &"animation", &"render"]
const BACKGROUND_GROUPS := [&"background"]
```

| Groupe | Tick | Rôle | Contenu actuel |
|---|---|---|---|
| `physics` | logic | intégration spatiale (positions, transit de cells) | `MovementSystem` |
| `perception` | logic | scan de l'environnement | `DetectionSystem` |
| `decision` | logic | dispatch des ordres concrets | `BehaviourSystem` |
| `combat` | logic | chaîne attaque → projectile → dégâts | `AttackSystem`, `ProjectileSystem`, `DamageSystem` |
| `construction` | logic | pose, ordre, construction, annulation | `PlacementSystem`, `BuildOrderSystem`, `ConstructionSystem`, `BuildCancelSystem` |
| `gathering` | logic | récolte | `GatherSystem`, `GatherHitEventSystem` |
| `capture` | logic | dérivation d'état rendu en fin de tick | `PositionCapture` *(producteur solo de `C_RenderInterp` ; `AnimResolveSystem` au lot 4)* |
| `run-last` | logic | cleanup en fin de tick | `TerminateSystem` |
| `selection` | render | sélection joueur (client-pur) | `SelectionSystem` |
| `animation` | render | calcul du `DisplayState` pré-rendu | `AnimationSystem` |
| `render` | render | push **interpolé** positions/animations vers les Views | `RenderSystem`, `ProjectileRenderSystem`, `ImpactEventSystem` |
| `background` | background | calcul A\* lourd, hors tick 60 Hz | `PathfindingSystem` |

L'ancien fourre-tout `simulation` est **dissous** en pipeline de domaine (`perception → decision → combat → construction → gathering`) ; l'ancien groupe `input` disparaît (`SelectionSystem` passé sur l'horloge de rendu, groupe `selection`) ; `background` sort sur sa propre clock (`tick_background`).

> **Règle d'ordonnancement** : GECS ne résout `deps()` qu'**intra-groupe**. Les dépendances **inter-groupes** (ex. `Movement.Before(Behaviour)`, `Damage.After(Attack)` quand ils sont dans des groupes distincts) reposent sur l'**ordre des tableaux** ci-dessus, **pas** sur `deps()`. Réordonner un tableau peut casser une dépendance sans que GECS ne le signale.

Cette grille prépare la cible auth-server. **Précision (squelette réseau livré)** : la sim serveur tourne **au fil de l'eau** (chaque frame physique, **non bridée** ; `Engine.max_fps` cappé en headless) ; le **10 Hz est la cadence de *synchronisation réseau*** (émission des `STATE_SNAPSHOT`), portée par un **accumulateur de temps** dans le bootstrap serveur (egress construit après un `tick_logic` complet), **découplée** de la sim. Le rendu client reste à la fréquence d'affichage, **interpolé** (`C_RenderInterp`, cf. §6). Les systèmes restent en place ; seul l'orchestrateur de tick (le sequencer, §2.1 / §7.7) varie par rôle.

### 2.3 Conventions queries

- **`query.execute()` n'est pas un snapshot.** Deux disciplines dès qu'une boucle de système touche aux composants des entités qu'elle itère :
  1. **`.duplicate()` si la boucle mute la structure** (ajout/retrait de composant), surtout si elle retire son **propre** composant de filtre :
     ```gdscript
     for entity in q.with_all([...]).execute().duplicate():
         ...
     ```
     Sinon : entités sautées / traitées deux fois. Symptôme : « une partie des unités réagit, l'autre non ». Vaut **aussi** pour la liste `entities` reçue par `process()` / un sub_system — `for e in entities.duplicate():`.

     **Typage : typer l'`Array`, pas la variable de boucle.** `query.execute()` et `Array.duplicate()` renvoient un `Array` **non typé** (éléments `Variant`, pas `Entity`) → un `for entity in …` donne un `entity` non typé (aucune vérif statique, pas de complétion, casts inattendus). **Convention projet : pré-assigner un array typé, puis itérer dessus** :
     ```gdscript
     var dup: Array[Entity] = q.with_all([...]).execute().duplicate()
     for entity in dup:
         ...
     ```
     Typer **directement la variable de boucle** (`for entity: Entity in …`) est **à éviter** : le parser GDScript ne l'accepte pas de façon fiable sur un `Array` non typé. Typer l'`Array` en `Array[Entity]` fonctionne et donne un `entity` typé dans la boucle. S'applique à **toute** boucle sur un résultat de query ou un `.duplicate()`.
  2. **Null-guard sur tout composant re-fetché « churn-prone »** (ordre / event / timer / marqueur). Un composant présent au moment de la query peut avoir **disparu** au moment de la lecture, par churn concurrent : écrasement de priorité (`Behavior.emit_command` retire les `C_*Order`), retrait de marqueur, **retrait de relation** (`R_*`), ou flush différé d'un autre système. Toujours garder **avant tout déréférencement / claim** :
     ```gdscript
     var order := entity.get_component(C_FooOrder) as C_FooOrder
     if order == null:
         continue
     ```
     Sinon : `Invalid access to property … on a base object of type 'Nil'`. **Cas vécu** : déplacer un peon en construction retire `C_BuildOrder` **+** la relation `R_BuildsFor` au même tick que la pose du `C_MoveOrder` → `PathfindingSystem` recevait l'entité mais son `C_MoveOrder` était déjà nul. Les consommateurs d'ordres (`PathfindingSystem`, `AttackSystem`, `GatherSystem`) sont gardés en conséquence ; **tout nouveau consommateur d'ordre/event doit l'être**, d'autant plus quand un lien `var target: Entity` deviendra une relation GECS (le churn de relation est le déclencheur le plus probable).
- **Ordre intra-groupe** : porté par les `deps()` GECS (`Runs.After` / `Runs.Before`) et par l'ordre des enfants dans le `SystemGroup`.
- **Property query** : pattern accepté pour dispatcher un système en sub_systems sur un champ d'event (ex: `BehaviourSystem` dispatche sur `C_CommandEvent.behavior`). Trade-off **clarté > perf** assumé ; bascule possible vers composants distincts si bottleneck mesuré.

---

## 3. Modèle spatial et pathfinding

Référence détaillée : `docs/project/design/SPATIAL_MODEL.md`, `SPATIAL_CLAIMS.md`, `MOVEMENT_PATHFINDING.md`. Modèle **cell+spot** (migration `CELL_ROUTING`, override de l'ancien quinconce) : **1 node A\* = 1 cell** (8-voisins) + couche d'occupation par **spot** (`spot_id = cell_id*5 + slot`).

### 3.1 `MapManager` (façade statique)

Façade statique (`class_name MapManager extends Object`) déléguant à une instance runtime `MapManagerCore` (RefCounted) installée par la scène de jeu via `MapManager.install(layer)` et libérée via `MapManager.dispose()` au teardown. Plus un autoload : aucun état n'est chargé tant qu'une scène de jeu ne l'installe pas. Le routing opère sur des **cells** (`Vector2i`) ; l'occupation sur des **`spot_id`** (int).

```gdscript
# Lifecycle (scène de jeu uniquement)
MapManager.install(layer: TileMapLayer) -> void
MapManager.dispose() -> void
MapManager.is_installed() -> bool

# Conversions
MapManager.world_to_cell(world: Vector2) -> Vector2i
MapManager.cell_to_world_center(cell: Vector2i) -> Vector2

# Pathfinding (claims-unaware : seuls les footprints désactivent des cells)
MapManager.graph.find_path_cells(from_world: Vector2, to_world: Vector2) -> Array[Vector2i]

# Bijection spot_id <-> (cell, slot) <-> world (arithmétique O(1))
MapManager.spot_id_of(cell: Vector2i, slot: int) -> int       # -1 si la cell n'a pas de node
MapManager.cell_of_spot(spot_id: int) -> Vector2i
MapManager.slot_of_spot(spot_id: int) -> int
MapManager.spot_world(spot_id: int) -> Vector2

# Occupation par spot (registre _spot_claims)
MapManager.claim_spot(spot_id: int, entity: Entity) -> bool   # idempotent ; false si pris par un autre
MapManager.release_spot(spot_id: int) -> void
MapManager.is_spot_free(spot_id: int) -> bool                 # valide + sans claim + cell non désactivée
MapManager.entity_at_spot(spot_id: int) -> Entity            # null si libre
MapManager.release_all_spots(entity: Entity) -> void          # libère tous les spots de l'entité ; idempotent

# Occupation groupée (claim atomique + release symétrique)
MapManager.claim_cell_block(cell: Vector2i, entity: Entity) -> bool    # véhicule (5 spots)
MapManager.release_cell_block(cell: Vector2i) -> void
MapManager.claim_quadrants(cell: Vector2i, entity: Entity) -> bool     # arbre (4 quadrants, centre libre)
MapManager.release_quadrants(cell: Vector2i) -> void

# Footprint bâtiment (canal séparé : set_cell_disabled sur le graphe, pas un claim _spot_claims)
MapManager.is_footprint_free(cells: Array[Vector2i]) -> bool
MapManager.claim_footprint(cells: Array[Vector2i]) -> bool
MapManager.release_footprint(cells: Array[Vector2i]) -> void

# Primitives de placement C&C-like
MapManager.spot_index(cell: Vector2i, world: Vector2) -> int                       # dans quel slot tombe world
MapManager.closest_free_spot(cell: Vector2i, approach_origin: Vector2) -> int      # spot libre "en queue", -1 si pleine
MapManager.cell_full_for_infantry(cell: Vector2i) -> bool
MapManager.overflow_cell(dest_cell: Vector2i, approach_origin: Vector2) -> Vector2i  # voisine côté approche, NO_CELL sinon

# Voisinage / placement (filtres + scorers spot)
MapManager.find_best_spot(filter: Callable, scorer: Callable,
                          center_cell: Vector2i, radius_cells: int) -> int

# Accès graphe (lecture)
MapManager.graph: PathfinderGraph
```

#### 3.1.1 Lifecycle

Tout `_ready` de scène de jeu qui builde la tilemap doit appeler `MapManager.install(layer)` avant le setup ECS ; le `_exit_tree` correspondant doit appeler `MapManager.dispose()`. Une seule installation à la fois — `install()` sur un état déjà installé émet un `push_warning` et exécute un `dispose()` implicite, mais cette tolérance n'est pas à exploiter. Les call sites (systèmes, helpers, recettes, observers) ne touchent jamais `install`/`dispose` — réservés au point d'entrée de la scène de jeu.

### 3.2 `PathfinderGraph`

`res://map/pathfinder_graph.gd`. Détenteur **unique** du couple `cell ↔ cell_id ↔ position monde` (et des offsets de spot).

`class_name PathfinderGraph extends RefCounted`. Objet runtime — instancié par `MapManagerCore` à l'install, libéré au dispose. Graphe A\* à **1 point par cell habitable**, connectivité **8-voisins** (cardinaux + diagonales). Pas de sérialisation `.tres`.

```gdscript
PathfinderGraph.build_graph(tilemap: TileMapLayer) -> void              # idempotent

# Pathfinding de cells
PathfinderGraph.find_path_cells(from_world: Vector2, to_world: Vector2) -> Array[Vector2i]
PathfinderGraph.closest_cell(world: Vector2) -> Vector2i
PathfinderGraph.cell_center_world(cell: Vector2i) -> Vector2

# Lookups cell <-> id
PathfinderGraph.cell_id(cell: Vector2i) -> int                          # -1 si absente
PathfinderGraph.cell_from_id(id: int) -> Vector2i
PathfinderGraph.has_cell_node(cell: Vector2i) -> bool
PathfinderGraph.cell_node_count() -> int
PathfinderGraph.cell_neighbors(cell: Vector2i) -> Array[Vector2i]

# Couche spot + footprint
PathfinderGraph.spot_world(cell: Vector2i, slot: int) -> Vector2        # offset du slot (centre si slot hors 0..4)
PathfinderGraph.set_cell_disabled(cell: Vector2i, disabled: bool) -> void
PathfinderGraph.is_cell_disabled(cell: Vector2i) -> bool                # true si la cell n'a pas de node

# Debug / overlay
PathfinderGraph.build_time_msec() -> int
PathfinderGraph.iter_cell_centers_world() -> PackedVector2Array
PathfinderGraph.iter_cell_edges_world() -> Array
```

> **NB** : `find_path_cells` / `cell_neighbors` retournent `Array[Vector2i]` — `PackedVector2iArray` n'existe pas dans Godot.

### 3.3 `NodeQuery`

`res://shared/node_query.gd`. Bibliothèque de filtres et scorers composables consommée par `MapManager.find_best_spot`. **Tous prennent un `sid: int` (spot_id)** et retournent bool (filtres) ou float (scorers, bas = meilleur). Les variantes node (graphe quinconce) ont été supprimées.

```gdscript
# Filtres spot (Callable factories)
NodeQuery.spot_free()                                          # libre : valide + sans claim + cell non désactivée
NodeQuery.spot_in_world_range(from: Vector2, range_world: float)
NodeQuery.spot_adjacent_to_footprint(cells: Array[Vector2i])  # Chebyshev=1 d'une cell du footprint, hors footprint
NodeQuery.and_(filters: Array[Callable])
NodeQuery.or_(filters: Array[Callable])
NodeQuery.not_(filter: Callable)

# Scorers (bas = meilleur)
NodeQuery.closest_world_to_spot(point: Vector2)               # distance au carré world->point
```

Règle : tout site qui ferait une double boucle ad-hoc passe par `find_best_spot(filter, scorer, center_cell, radius_cells)`. Position monde d'un spot dans un filtre/scorer : `MapManager.spot_world(sid)`.

### 3.4 Composants spatiaux

| Composant | Champs | Sémantique |
|---|---|---|
| `C_GridSpot` | `spot_id: int` (`-1` = aucun) | Spot d'occupation/repos courant de l'entité |
| `C_MoveOrder` | `destination: Vector2`, `priority: int`, `target_spot_id: int` | Événement consommé par `PathfindingSystem`. `target_spot_id == -1` → move libre (arrival-grab) ; `>= 0` → move **dirigé** vers un spot déjà claim par l'appelant |
| `C_Path` | `cells: Array[Vector2i]`, `current_index: int`, `priority: int`, `arrival_spot_id: int`, `lane_slot: int` | Route de cells. `lane_slot` = voie de transit fixe (offset de slot). `arrival_spot_id` = spot saisi à l'arrivée (`-1` tant qu'aucun) |
| `C_GridFootprint` | `cells: Array[Vector2i]` | Cells absolues d'un bâtiment (forme non-rectangulaire possible) |

> Supprimés avec la migration cell-only : `C_GridNode`, `C_NodeReserved`, `C_NodeBlocked`.

### 3.5 Métriques

| Cas | Métrique |
|---|---|
| Portée d'attaque (toutes ranges) | Euclidien world entre positions logiques (`EcsHelpers.logical_world`) |
| Aggro / détection automatique | Euclidien world |
| Approche gather/build | **Chebyshev=1 sur cells** (concept d'adjacence, distinct de la portée) |
| Choix du spot d'attaque | Euclidien world via `find_best_spot` |
| Splash damage (futur) | Euclidien world (rayon physique) |

### 3.6 Règles d'or pathfinding

1. Un seul graphe A\* (de cells), une seule représentation spatiale.
2. Distance toujours en **Euclidien world**, sauf adjacence gather/build (Chebyshev=1 sur cells).
3. Une **cell** désigne sans ambiguïté un node de routing ; un **`spot_id`** désigne sans ambiguïté une position d'occupation précise.
4. Filtres et scorers passent par `NodeQuery` ; recherche via `find_best_spot`.
5. La cell est l'unité de routing **et** l'adresse des moves sur le wire ; le `spot_id` est l'adresse d'occupation/état, jamais une destination de routing.
6. `PathfinderGraph` est le **seul détenteur** du mapping `cell ↔ cell_id ↔ position monde` ; l'occupation (`_spot_claims`) vit dans `MapManagerCore`.

---

## 4. Timers ECS

Référence : `docs/project/refactor/archive/ARCHI_TIMERS.md`.

### 4.1 `TimerComponent` (superclasse abstraite)

`res://shared/timer_component.gd`.

```gdscript
class_name TimerComponent extends Component

@export var remaining: float = 0.0
@export var duration: float = 0.0   # sert au feedback UI via progress_ratio

func _init() -> void:
    if get_script() == TimerComponent:
        push_error("TimerComponent est abstraite — utiliser une sous-classe.")
```

Nommage des sous-classes : `C_XxxTimer` (`C_AttackTimer`, `C_BurningTimer`, `C_PoisonTimer`, …). **Une classe de timer = un cycle de vie.**

### 4.2 `TimerUtils` (helper statique)

`res://shared/timer_utils.gd`.

```gdscript
TimerUtils.tick(comp: TimerComponent, delta: float) -> bool   # true au franchissement de 0
TimerUtils.start(comp: TimerComponent, duration: float) -> void
TimerUtils.progress_ratio(comp: TimerComponent) -> float       # 1.0 = début, 0.0 = fini
```

### 4.3 Pattern d'usage

```
1. Déclenchement de l'action
   → cmd.add_component(entity, C_XxxTimer.new())
   → TimerUtils.start(timer, duration)

2. Sub-system avec query [C_XxxOrder, C_XxxTimer, ...]
   → if TimerUtils.tick(timer, delta):
         # vérifier conditions de l'action finale (cible, validité…)
         # appliquer l'effet
         cmd.remove_component(entity, C_XxxTimer)
```

### 4.4 Règles d'or timers

1. Décrémentation **toujours** via `TimerUtils.tick` — jamais `comp.remaining -= delta`.
2. **Présence du composant = état actif.** À zéro, retirer le composant ; pas de "fini mais encore présent".
3. **Pas de polymorphisme en query** (`with_all([TimerComponent])` ne matche pas les sous-classes — GECS indexe par script exact). Toujours query la classe concrète.
4. `TimerComponent` jamais instanciée directement (garde-fou `push_error`).
5. **Un timer ne survit jamais à son ordre porteur.** Pour chaque couple `C_XxxOrder ↔ C_XxxTimer`, créer un observer `res://ecs/observers/o_xxx_order_removed.gd` qui purge le timer à la disparition de l'ordre.
6. **`SceneTreeTimer` interdit pour le gameplay.** Autorisé uniquement pour les VFX/UI client purement décoratifs (cas légitime existant : `s_impact_event.gd`).

### 4.5 Application combat

- `C_AttackCapability.windup_duration` (ex-`cooldown_duration`).
- `C_AttackCapability.cooldown_remaining` **supprimé** (état porté par la présence de `C_AttackTimer`).
- `AttackSystem` en 2 sub_systems : `_trigger_attack` (pose le timer si une cible est à portée, **pas de hit immédiat**) puis `_tick_attack_timer` (à zéro : revalidation + retargeting unique + hit mêlée ou projectile).
- `o_attack_order_removed.gd` purge `C_AttackTimer` à la disparition de `C_AttackOrder`.

---

## 5. Entity-prefabs

### 5.1 Convention `define_components()`

Toute entité persistante (unité, bâtiment, véhicule) :
- Scène `res://entities/e_<nom>.tscn` — racine `Entity` (extends `Node`), display `Node2D` en child.
- Script `res://entities/e_<nom>.gd` qui implémente `define_components() -> Array`.

**Statiques** (configs au build : stats, règles, capacités) retournés par `define_components()`. **Jamais** via `component_resources` dans l'inspecteur.

Raison : GECS shallow-copie `component_resources` (entity.gd:124-129), mais les **sub-resources nested restent partagées** entre instances (ex: `C_Detection.rules` mutable). `define_components()` retourne des `.new()` frais par instance, sans risque de partage.

**Runtime** (dépendants du spawn) passés au 2e argument de `add_entity` :

```gdscript
ECS.world.add_entity(entity, [
    C_Locatable.new_at(ctx.position),
    C_GridSpot.new(),                  # spot_id rempli par la factory au spawn
    C_Faction.new_for(ctx.team),
    # ...
])
```

Pattern de référence : `UnitFactory.spawn_prefab`.

### 5.2 Pattern Y-sort

Le Y-sort de Godot ne trie que les enfants directs d'un `Node2D` y-sort-enabled. Avec le pattern entity-prefab, l'`Entity` (extends `Node`) est l'enfant direct ; son display est petit-enfant et serait ignoré.

**Tout factory de prefab doit reparenter le display** vers le node y-sort en sibling de l'Entity, après `add_entity` :

```gdscript
var display_comp := entity.get_component(C_Display) as C_Display
if display_comp and display_comp.display:
    display_comp.display.reparent(display_parent)
```

`reparent` déplace sans dupliquer — `C_Display.display` reste valide.

### 5.3 Mort et destruction unifiée

**Un seul composant** `C_TerminateAnimation(scene: PackedScene)` pour toutes les entités susceptibles d'être supprimées avec un effet visuel (unités, bâtiments, véhicules).

- Recette assigne le `scene` du FX.
- Observer unique `TerminateAnimationObserver` watch `C_Terminate.on_component_added`, spawne le FX (sous "Entities"), s'auto-free via `AutoFreeOnAnimation`.
- L'entité ECS est cleanup immédiatement par `TerminateSystem` ; le FX vit indépendamment côté scene tree.

Interdit : créer un composant spécialisé par type (`C_DeathAnimation`, `C_BuildingDestructionAnimation`, …). Interdit : pattern PendingDelete avec délai sur l'entité.

---

## 6. Logique vs rendu

- **Logique = ECS, Rendu = MVC.**
- **`C_Locatable.position` = source de vérité** (autoritaire). Seul `RenderSystem` est autorisé à écrire `display.global_position`. Toute autre lecture/écriture spatiale **logique** passe par `C_Locatable` (helper : `EcsHelpers.logical_world(entity)`).
- **Rendu interpolé uniforme (lot 0, `SYSTEM_GROUPS_CADENCE_RENDER`).** `RenderSystem` n'échantillonne **pas** `C_Locatable` : il lit le composant **dérivé** `C_RenderInterp {p0,t0,p1,t1,snap}` et interpole par timestamps (`alpha = clamp((now - t1) / (t1 - t0))`), `snap=true` affichant `p1` net (discontinuité). Un seul chemin de rendu, solo comme client réseau. **Producteurs** (uniques par déploiement) : `PositionCapture` (groupe LOGIC `capture`) en solo/serveur ; `ClientGateway.drain_inbound` (pont 0b) sur la réplique cliente (`snap=true` au spawn, `snap=false` glissé à chaque snapshot). `C_RenderInterp` est 100 % rendu ; `C_Locatable` reste la vérité autoritaire écrite par la sim / l'application de snapshot.
- Les scènes display sont des **Views muettes** pilotées par `DisplayState`.
- **Teardown du node display** : le display d'une entité (sibling de l'`Entity` après reparent y-sort) est libéré par le helper partagé `EcsHelpers.free_entity_display(entity)` — appelé par `TerminateSystem` (solo/serveur) **et** `ClientGateway._despawn_replica` (réplique, qui ne tique pas `TerminateSystem`). Mutualise le teardown ; la politique de despawn (`FOG_EXIT`/`REMOVED`) reste au gateway.
- **Séquenceur indépendant de l'ECS** : reçoit les intentions joueur et les injecte sous forme de composants-événements (cf. §7).
- **Anti-triche cooldown** : client = feedback visuel via présence de `C_AttackTimer` ; serveur = validation par horodatage.

### 6.1 Overlay brouillard de guerre client (LIVRÉ — lot `FOG_OF_WAR_CLIENT`)

Rendu tri-état **100 % client**, sur l'horloge RENDU, sans toucher sim ni réseau. Trois préoccupations découplées (la **vue** est isolée → swappable vers un shader sans toucher le reste) :

- **Modèle** : `FogManager` (`res://map/fog_manager.gd`), **façade statique** miroir de `MapManager` (install/dispose au lifecycle de la scène cliente). Tient la **mémoire d'exploration** par cell (`PackedByteArray`, `EXPLORED` **monotone**) + la **visibilité du frame** (recalculée : union des disques `C_Vision` des répliques **possédées**, `owner_peer_of == ClientGateway.my_peer_id`, distance Euclidienne au carré comme le serveur). État de cell : `UNEXPLORED / EXPLORED / VISIBLE`.
- **Vue** : 2ᵉ `TileMapLayer` « Shroud » (créée dans `net/client_main.gd`, enfant de `Map` après le terrain → au-dessus du terrain, sous `Units`). `FogManager.repaint_shroud()` peint noir (non-exploré) / gris translucide (exploré) / effacé (visible). Tileset construit au runtime (v1 brut — **à retravailler en finitions** : tuiles dédiées + disposition).
- **Occultation** : `FogSystem` (`res://ecs/systems/s_fog.gd`) lit l'état de la cell de chaque réplique et pilote `C_Display.display` : visible = normal ; exploré + bâtiment (`is_ghostable`) = `modulate` gris (fantôme) ; sinon (unité hors-vue) = `visible=false`. N'agit que sur le display de la réplique → le FX de mort (node détaché) n'est jamais masqué.
- **Cadence client-only** : groupe `fog` dans `default_systems.tscn` **hors** des constantes `LOGIC/RENDER/BACKGROUND_GROUPS` ; tiqué uniquement par `RemoteSequencer.tick` (`ECS.process(delta, &"fog")` après `RENDER_GROUPS`) → le solo (`LocalSequencer`) ne l'exécute jamais. `FogSystem` (`process_empty=true`) fait le travail global (recompute + repaint) une fois par frame via une garde `Engine.get_process_frames()`, puis l'occultation par lot.

---

## 7. Pipeline d'entrée et séquencement

**Statut : pipeline en service sur `test_08`** (sélection clic / drag / shift+clic, ordres clic droit move/attack, patrol stub via Ctrl+clic droit). Migration des autres scènes test pas encore faite. Référence : `docs/project/refactor/archive/INPUT_PIPELINE.md`.

**Pièges déjà rencontrés à lire avant de toucher le pipeline d'inputs** : voir `INPUT_PIPELINE.md §14` (Panel `mouse_filter`, consommation d'input par chord G.U.I.D.E, latence du `completed` sur action chordée, **convention modifiers fonctionnels §14.4**, hitbox de sélection).

### 7.1 Topologie

```
   Périph → InputManager → EventRouter → ClientGateway → (Sequencer | apply_local) → ECS
                                              ▲
                                      drain_inbound
                                              │
                                       réseau ou loopback
```

Trois cadences : InputManager + EventRouter à 60 Hz (contexte UI frais), tick_logic + ClientGateway.drain_inbound à 60 Hz (sim au fil de l'eau ; en loopback le `LocalSequencer` traduit les Intents immédiatement dans `submit()`, sans tick), tick_render à 60 Hz (interpolation). Le 10 Hz n'est que la cadence de synchro réseau des snapshots.

### 7.2 Composants

| Composant | Type | Statut | Rôle |
|---|---|---|---|
| `InputManager` | node de scène | en place (test_08) | Qualifie les gestes G.U.I.D.E, émet des signaux sémantiques bruts |
| `EventRouter` | node de scène | en place (test_08) | Décide selon contexte : `LocalAction`, UI directe, `Intent`, swallow |
| `ClientGateway` | autoload | en place | **Mutex unique d'écriture ECS local** |
| `Sequencer` | possédé (Gateway en loopback, node serveur en networked) | en place (loopback uniquement) | Valide + ordonne + log + injecte |

### 7.3 API publiques

**InputManager** — signaux sémantiques émis vers EventRouter :

```gdscript
# Sélection — pipeline gameplay
signal select_started                        # press clic gauche pur (libère sélection)
signal select(world_pos: Vector2)            # clic gauche simple (release sans drag)
signal select_additive(world_pos: Vector2)   # shift+clic (additive_modifier actif)
signal select_box(rect: Rect2)               # drag clic gauche (release après drag)

# Ordres — pipeline gameplay
signal command(world_pos: Vector2)           # clic droit pur
signal patrol(world_pos: Vector2)            # ctrl+clic droit (patrol_modifier actif)

# Feedback drag — UI uniquement, ne rentre PAS dans EventRouter
signal drag_box_started(pos: Vector2)
signal drag_box_updated(rect: Rect2)
signal drag_box_ended()
```

Les modifiers (`additive_modifier`, `patrol_modifier`) sont des actions
G.U.I.D.E **indépendantes** que InputManager query via `.is_triggered()` au
moment où la décision est nécessaire (press / release). Voir
`INPUT_PIPELINE.md §14.4` pour la convention et les anti-patterns à éviter
(notamment : **pas** de trigger `chorded_action` sur des inputs partagés —
ça casse la résolution G.U.I.D.E).

**ClientGateway** :

```gdscript
enum Mode { LOOPBACK, NETWORKED }

ClientGateway.connect_loopback(local_sequencer: Sequencer) -> void
ClientGateway.connect_networked(transport: NetworkTransport) -> void
ClientGateway.disconnect() -> void

ClientGateway.apply_local(action: LocalAction) -> void
ClientGateway.submit_intent(intent: Intent) -> void
ClientGateway.drain_inbound() -> void           # appelé avant tick_logic

ClientGateway.get_selection_snapshot() -> Array[String]
```

Note : pas de `current_tick()` — le Gateway ne connaît aucun tick, il
estampille les Intent avec son horloge locale `Time.get_ticks_msec()` au
`submit_intent`.

**Sequencer** (après refactor) :

```gdscript
Sequencer.set_world(world: World) -> void
Sequencer.set_logger(logger: SequencerLog) -> void
Sequencer.register_peer(peer_id: int, client_clock_at_handshake: int) -> void
Sequencer.unregister_peer(peer_id: int) -> void
Sequencer.submit(intent: Intent, peer_id: int = 0) -> void
Sequencer.tick(delta: float) -> void           # appelé avant tick_logic
```

### 7.4 Types `Intent` et `LocalAction`

- Base : `RefCounted` (pas Resource).
- Chaque sous-classe implémente `to_dict()` / `from_dict()`.
- Champs communs Intent : `peer_id: int`, `client_ts: int` (rempli par
  Gateway), `server_ts: int` (calculé par Sequencer via
  `client_ts + _clock_delta_per_peer[peer_id]`). Pas de tick partagé entre
  client et serveur — voir `docs/project/refactor/archive/INPUT_PIPELINE.md` §2.4.1.

> **Ordre des intents — révisé (fil de l'eau).** L'ordering par `(server_ts, peer_id)`
> et la machinerie `client_ts + _clock_delta_per_peer` étaient liés à un traitement
> **batché par tick**. Le serveur autoritaire traite désormais les intents **au fil de
> l'eau** (application à la frame de sim suivante), l'ordre venant d'un **numéro de
> séquence serveur monotone** attribué à l'arrivée — plus résistant à la triche qu'une
> horloge client, et suffisant pour un **ordering déterministe** (arbitrage équitable) ; le replay éventuel repose sur la réplication de **snapshots**, pas sur une re-simulation du journal. La contention
> simultanée (même spot/cell) reste arbitrée par les **opérations atomiques de la sim**
> (`claim_footprint`…), pas par l'ordering. `client_ts` est conservé (debug / future
> lag-comp), pas requis pour l'ordre. Détail : `docs/project/refactor/SERVER_SKELETON.md`.

**Intent (sérialisable, périmètre initial) :**

| Classe | Champs |
|---|---|
| `MoveIntent` | `entity_ids: Array[String]`, `destination_cell: Vector2i` |
| `AttackIntent` | `entity_ids: Array[String]`, `target_id: String` |
| `GatherIntent` | `entity_ids: Array[String]`, `source_id: String` |
| `BuildIntent` | `recipe_id: StringName`, `target_cell: Vector2i`, `peon_ids: Array[String]` (champ conservé pour compat ; **ignoré** par `_translate_build` — cf. `BUILD_FLOW.md` D1) |
| `AssignBuildersIntent` | `builder_ids: Array[String]`, `target_id: String` — affecte des peons à un chantier existant (`C_BuildOrder` posé par `_translate_assign_builders`). Cf. `BUILD_FLOW.md` §5.2. |
| `RecruitIntent` | `building_id: String`, `unit_id: StringName` — recrute une unité depuis un bâtiment producteur. Pas de champ `entity_ids` ni de position : le `building_id` désigne le producteur, l'`unit_id` est résolu côté sequencer via `UnitCatalog`, et la position de spawn / rally est fixée par la `C_ProductionCapability` du bâtiment. Cf. `RECRUITMENT_FLOW.md` §4 D5. |
| `CancelIntent` | `entity_ids: Array[String]` — dispatch par `_translate_cancel` selon les composants de l'entité (chantier → `C_BuildingCancelRequest` ; cf. `BUILD_FLOW.md` §5.3) |

Les champs identité (`entity_ids` / `target_id` / `source_id` / `building_id` / `builder_ids` / `peon_ids`) portent l'`entity.id` GECS (UUID String), résolu côté Sequencer via `EcsHelpers.resolve_id` → `ECS.world.get_entity_by_id`. Sentinelle « pas de cible » = `""`. Cf. `docs/project/refactor/WIRE_ENTITY_ID_MIGRATION.md`.

**LocalAction (non sérialisable, périmètre initial) :**

| Classe | Champs |
|---|---|
| `SelectionAction` | `variant: SelectionVariant ∈ {CLICK_SINGLE, CLICK_ADDITIVE, BOX}`, `click_pos: Vector2`, `box_rect: Rect2` |

### 7.5 Ordre par tick (loopback)

```
_physics_process(delta):
    ClientGateway.drain_inbound()       # no-op en loopback
    _systems.tick_logic(delta)          # physics → perception → decision → … → capture → run-last

_process(delta):
    _systems.tick_render(delta)         # selection → animation → render
```

En loopback, le `LocalSequencer` **n'a pas de `tick()`** : il traduit chaque Intent
immédiatement dans `submit()` (fil-de-l'eau, `LOCAL_SEQUENCER_FILDELEAU.md`).

En networked, `drain_inbound()` consomme les snapshots reçus et pose les composants correspondants.

> **Cadences serveur autoritaire (réseau) — fil de l'eau.** Le serveur **ne batche
> pas** la sim à 10 Hz : il fait tourner les groupes logiques **au fil de l'eau**
> (chaque frame physique), applique les intents **immédiatement** (frame suivante,
> ordre = seq serveur monotone), et **synchronise** les clients par snapshots à
> **10 Hz** (cadence réseau découplée). Trois cadences indépendantes : sim continue ·
> application intent immédiate · snapshot 10 Hz — le `10 Hz` n'est **pas** la cadence
> de la sim. Détail : `SERVER_SKELETON.md` §9/§11. *(Le `LocalSequencer` solo traduit
> lui aussi les Intents **immédiatement** dans `submit()` — fil de l'eau, plus de
> buffer 10 Hz ; `LOCAL_SEQUENCER_FILDELEAU.md`, livré 2026-06-28.)*

### 7.6 Dépréciations effectuées

Anciennes APIs `Sequencer.emit_intent()`, `Sequencer.emit_gather_intent_local()`,
`Sequencer.receive_intention(...)` retirées. Toute production d'Intent passe
désormais par `ClientGateway.submit_intent(intent)` ; le `LocalSequencer`
n'expose plus que `submit(intent)` (traduction immédiate, plus de `tick(delta)` —
`LOCAL_SEQUENCER_FILDELEAU.md`).

### 7.7 Solo vs multi : où vit la distinction

**Règle** : la séparation solo / multijoueur ne vit pas dans un flag de code, mais dans la **forme du sequencer instancié** par le bootstrap. Deux fichiers distincts, deux rôles distincts.

| Mode | Fichier instancié | Rôle |
|---|---|---|
| **Solo (loopback)** | `res://sequencer/local_sequencer.gd` (`class_name LocalSequencer`) | **Tuyau pur.** Reçoit les `Intent` via `submit(intent)` et les **traduit immédiatement** (fil-de-l'eau, plus de buffer ni de tick — `LOCAL_SEQUENCER_FILDELEAU.md`), dispatche par type vers les composants ECS via `_translate_*`. **Aucune validation.** Pas de clamping timestamp, pas de check de catalogue, pas de check d'ownership. |
| **Multi (serveur dédié)** | `res://sequencer/authoritative_sequencer.gd` (`class_name AuthoritativeSequencer`, **squelette M0–M2 livré**) | **Filtre autoritaire.** Reçoit les `Intent` décodés depuis un transport potentiellement hostile, leur attribue un **numéro de séquence serveur monotone** à l'arrivée, applique (v1 : validation minimale, ownership permissif ; clamping timestamp + check catalogue serveur = hors squelette, mais c'est ici que ça vivra) puis dispatche via le module partagé `SequencerTranslate` (`res://sequencer/sequencer_translate.gd`) et broadcaste les conséquences (snapshots). Instancie lui-même les groupes logiques de `default_systems` (sim **au fil de l'eau**). |

Le ClientGateway choisit selon le mode :

- `connect_loopback(local_sequencer: LocalSequencer)` → instancie et possède un `LocalSequencer`. Pas de transport, pas de sérialisation. Le Sequencer tourne dans le process client.
- `connect_networked(transport: NetworkClient, display_parent)` → **livré** (`SERVER_SKELETON.md` §10). Le Gateway sérialise les Intents (`entity.id → handle`) et les envoie via le transport ; `drain_inbound()` consomme les paquets downlink (spawn/despawn/snapshot) et écrit la réplique (**écrivain unique** de l'ECS répliqué). L'`AuthoritativeSequencer` tourne dans le process serveur.

**Côté client en multi, un `RemoteSequencer` tourne — mais rendu + pipeline d'entrée seulement, aucune sim.** Le ClientGateway expédie les Intents au transport et `drain_inbound()` applique les snapshots reçus à l'ECS répliqué local.

**Transport (squelette livré)** : le lien client↔serveur est un **transport eNet bas-niveau maison** (`res://net/` : `NetworkServer` / `NetworkClient` sur `ENetConnection` / `ENetPacketPeer`, paquets binaires forgés via `NetWriter` / `NetReader` bornés), **PAS** le multijoueur haut-niveau Godot (`@rpc` / `MultiplayerSynchronizer`), **PAS** `addons/gecs/network/` (couche transport/sync RPC, écartée — cf. `NETWORK_GECS.md` §10). On ne réutilise de GECS que le modèle d'identité `entity.id`, le shape de recette de relation `{r, tt, t}` (données, pour plus tard) et `CN_NetworkIdentity` comme simple composant de données d'ownership (`peer_id`). Handshake `HELLO`/`WELCOME`, peer_id maison (u8) ≠ entity_id (handle/UUID), canaux reliable/unreliable séparés (anti head-of-line), décodage **borné** côté serveur (client hostile). Détail : `docs/project/refactor/SERVER_SKELETON.md`.

**Pas d'anti-triche en solo** : c'est une décision projet, pas un effet de bord. Si un joueur veut mod son catalogue, son stockpile ou ses positions dans sa partie solo, c'est sa partie, c'est son droit. Le `LocalSequencer` ne porte aucune logique de protection — il ne saurait pas contre quoi se protéger (le client est lui-même la source des Intents).

**Cohérence ECS vs anti-triche** : à ne pas confondre. La cohérence ECS (atomicité de `claim_footprint`, application des coûts par `PlacementSystem`, ordering déterministe par tick d'arrivée) est **toujours active**, dans tous les modes — c'est la simulation elle-même, pas une protection. L'anti-triche est une couche au-dessus, qui filtre les Intents **avant** qu'elles n'atteignent la simulation. Elle vit dans l'`AuthoritativeSequencer`, jamais dans le `LocalSequencer`.

**Anti-triche v1 livrée dans `AuthoritativeSequencer._apply` (`NET_OWNERSHIP_SESSION`)** — ordre : (a) hook d'ownership → (b) garde de validité catalogue/cible → (c) `translate`.

- **Garde de validité catalogue/cible (ACTIVE)** : un Intent invalide est **rejeté + loggué au sequencer** (pas seulement `push_warning` en aval dans `translate`). Checks par Intent : `MoveIntent` (cell existante non désactivée), `AttackIntent`/`GatherIntent` (cible résout en entité vivante), `AssignBuildersIntent` (cible vivante sous `C_UnderConstruction`), `BuildIntent` (`recipe_id` connu du `BuildingCatalog`), `RecruitIntent` (bâtiment vivant avec `C_ProductionCapability` produisant l'`unit_id`). Ces checks subsistent en aval dans `sequencer_translate.gd` comme **filet partagé avec le solo** (qui ne passe pas par cette garde — `SequencerTranslate` reste sans validation anti-triche).
- **Hook d'ownership (PERMISSIF — fork F1 ouvert)** : `_ownership_ok` extrait le `CN_NetworkIdentity.peer_id` de chaque entité d'un Intent (via `EcsHelpers.entities_of_intent` / `owner_peer_of`), le compare au `peer_id` émetteur, et **logge tout mismatch** (observabilité de triche). v1 **ne bloque pas** : la politique d'enforcement (rejet total / filtrage / warn-only) est différée (`NET_OWNERSHIP_SESSION` D2, fork F1).

**Roster de factions par peer (serveur)** : `server_main.gd` tient un roster ordonné de slots `{team, color, spawn_cell}` (v1 = 2 slots, réutilise `C_Faction.Team`), attribués dans l'ordre d'arrivée via `assign_faction(peer_id, choice := null)` (seam lobby). La couleur est une métadonnée d'attribution **serveur seulement** (non répliquée ce lot). Le roster est un **point d'extension N-factions** (fork F2), non généralisé en v1.

**Interest management par peer (fog-of-war serveur — `NET_FOG_OF_WAR.md`, livré)** : `build_snapshot_for(peer)` est désormais **filtré** — un peer ne reçoit que les entités dans le **rayon réseau** de ses propres viewers (plus ses propres entités, *auto-vision*). Deux rayons découplés, posés en stats de build via `define_components()` : `C_Vision` (révélation **client**, consommée par le lot rendu) et `C_Net_Vision` (interest **serveur**), avec l'**invariant `C_Net_Vision.range_cells > C_Vision.range_cells`** (marge bornée = fuite anti-triche assumée). Le serveur n'utilise **que** `C_Net_Vision`. Test de portée : Euclidien **au carré** en monde (`dist² ≤ (range_cells × CELL)²`, pas de `sqrt` — `EcsHelpers.within_range_world`). `ServerReplication` tient un **état par peer** `{known, ghosted, pending_despawn, ghost_pos}` : `register_entity` n'alloue plus que le handle (plus de broadcast global), et une **passe d'interest 10 Hz** (`tick_interest` / `update_interest_for`, appelée **avant** l'envoi des snapshots) pilote spawn/despawn par peer. Lifecycle : unité hors-rayon → `ENTITY_DESPAWN reason=FOG_EXIT` ; **bâtiment** déjà vu hors-rayon → reste répliqué **figé** (fantôme, `is_ghostable` = présence de `C_GridFootprint`), plus de snapshot ; destruction réelle (`unregister_entity`) → `ENTITY_DESPAWN reason=REMOVED` ciblé aux peers concernés (sauf fantôme détruit hors-vision → **despawn différé** au prochain regard d'un viewer en portée). Le paquet `ENTITY_DESPAWN` porte un champ `reason: u8` (`FOG_EXIT` / `REMOVED`) : côté client, `REMOVED` pose `C_Terminate` sur la réplique (rejoue le FX de mort via l'observer) tandis que `FOG_EXIT` est un retrait silencieux. **Hors périmètre** (lot rendu `FOG_OF_WAR_CLIENT`) : l'occultation visuelle (shroud, grisé des fantômes) — ce lot livre la **frontière de données** seule.

**Réplication delta + ack par peer (`NET_DELTA_ACK.md`, livré, lot 3)** : le canal `STATE_SNAPSHOT` (10 Hz, unreliable) n'envoie plus l'état complet à chaque tick mais un **delta par peer** — uniquement les champs ayant changé depuis le dernier tick **acquitté** par ce peer. Mécanisme dans `ServerReplication` : un **ring de changesets globaux par tick** + un cache `last_values` (détection de changement par **comparaison**, zéro intrusion sim — pas de `C_NetDirty`) + un pointeur `acked_tick` **par peer** ; le delta d'un peer = `(⋃ changesets depuis son ack) ∩ (known(P) \ ghosted)`, en **valeurs absolues courantes** (jamais un diff-de-diff). Le client acquitte chaque snapshot appliqué via un paquet **`ACK`** (C→S, unreliable) ; un snapshot perdu est **auto-réparé** (l'entité reste dans le gap tant qu'elle n'est pas acquittée → ré-émise au tick suivant). Au-delà de `RESYNC_THRESHOLD` ticks sans ack, **fallback resync complet reliable** (re-baseline, flag `resync` du format v2). Format `PStateSnapshot` **v2 par-champ** (`field_mask` bitmask, extensible HP/anim — lot suivant). Côté client, `drain_inbound` applique les valeurs absolues, **ignore les snapshots out-of-order** (sauf resync) et alimente `C_RenderInterp` (`snap=true` au resync). Détail : `docs/project/refactor/NET_DELTA_ACK.md`.

**Contenu de snapshot étendu (`NET_SNAPSHOT_CONTENT.md`, livré, lot 4)** : le snapshot ne porte plus que la position mais aussi **HP** et **état d'animation**, encodés par bits du `field_mask` v2 (POSITION `1<<0`, HP `1<<1` = `current_hp` absolu clampé `[0,max_hp]`, ANIM `1<<2` = action / facing / carry / depleted quantifiés sur u8 ; bits inconnus ≥3 ignorés, tolérance ascendante). Point d'architecture clé : l'**état d'animation est dérivé sim-side**, pas sur le rendu — extrait en SSOT `AnimResolver.resolve(entity)` (`res://shared/anim_resolver.gd`, sans `C_Display` ni `is_selected`) et calculé par `AnimResolveSystem` dans le **groupe LOGIC `capture`** (serveur + solo, jamais la réplique), qui le matérialise dans `C_ResolvedAnim`. `AnimationSystem` devient **consommateur uniforme** de `C_ResolvedAnim` (sans branche solo/netplay) ; sur la réplique, `C_ResolvedAnim` est rempli par l'**application de snapshot**. `ServerReplication` **lit** `C_ResolvedAnim` pour l'encoder (il n'appelle pas `AnimResolver`). Le `team` est **dérivé client** de `owner_peer_id` (jamais répliqué) ; `is_selected` reste **strictement local** ; `max_hp` / `faction_color` sont posés **au spawn** (`PEntitySpawn`), `faction_color` étant le **1er champ concret du seam skinning** (placeholder `BLUE` aujourd'hui — pas encore de SkinCatalog ni de sink display). Détail : `docs/project/refactor/NET_SNAPSHOT_CONTENT.md`.

---

## 8. Relations GECS — liens entité↔entité

Les liens **persistants** entité→entité portés jusqu'ici par un champ `var target: Entity` (non-`@export`, donc ni sérialisable ni réseau-able) migrent vers des **relations GECS**. Double bénéfice : sérialisation native pour le réseau (via `sync_relationship_handler`, cf. `docs/gecs/network/`) et requêtes paire-exacte **O(1)** qui remplacent les filtres ad hoc `for x … if order.target == y`. C'est le **Lot 6** (cf. §10). **Pilote `BuildsFor` : LIVRÉ** (`refs_validate_project` = 0) ; **`R_Attacks` : LIVRÉ (2026-06-08, §8.5)** — `R_BelongsTo` reste différé (décision §8.4).

### 8.1 Convention

- **Composants de relation préfixés `R_`** (pas `C_`), dans `res://ecs/relations/`. Simple marqueur (`extends Component`, sans données) sauf si le lien lui-même porte une donnée.
- **Factory statique unique** `res://shared/rels.gd` (`class_name Rels`) : un constructeur par lien + une variante wildcard. Centralise toutes les constructions de `Relationship`.
  ```gdscript
  class_name Rels

  static func builds_for(building: Entity) -> Relationship:
      return Relationship.new(R_BuildsFor.new(), building)

  static func builds_for_any() -> Relationship:
      return Relationship.new(R_BuildsFor.new(), ECS.wildcard)
  ```
- **Manipulation dans un système : toujours via le command buffer** — `cmd.add_relationship(entity, rel)` / `cmd.remove_relationship(entity, rel, limit := -1)` (`command_buffer.gd:91,99`). Jamais `entity.add_relationship(...)` direct pendant l'itération d'une query (même discipline de différé que `cmd.add_component`).
- **Lecture du lien** : `entity.get_relationship(Rels.x_any()).target` (il n'existe **pas** de `get_relationship_target`). `get_relationship` / `get_relationships` **auto-purgent** les relations dont la cible a été libérée (`rel.valid()` faux) : une relation vers un bâtiment détruit disparaît à la lecture suivante — **mais le marqueur côté source doit quand même être retiré explicitement**.
- **Crash-safety à la lecture (obligatoire)** : **ne jamais se reposer sur l'auto-purge** pour la sûreté. Il existe une fenêtre où une relation vers une cible **fraîchement libérée** subsiste (rien ne garantit qu'un système ait détaché la source avant qu'un autre — souvent au render, ex. `AnimationSystem` — ne la lise ; le pilote build détachait proactivement, l'attaque non). **Garder `is_instance_valid(rel.target)` AVANT tout déréférencement ET avant toute assignation à une locale typée `Entity`** : assigner une instance déjà libérée à une `var x: Entity` **plante** (`Trying to assign invalid previously freed instance`) — le garde sur la ligne suivante arrive trop tard. Patron sûr : `if rel != null and is_instance_valid(rel.target): var t := rel.target as Entity`. Le patron `var t: Entity = rel.target if rel else null` est **interdit** (assignation typée non gardée). *(Bug vécu sur `R_Attacks` §8.5 ; même risque latent partout — relire `s_build_order.gd` lors de la prochaine migration relationnelle.)*
- **Requête « qui est lié à X »** : `ECS.world.query.with_relationship([Rels.builds_for(X)])` → **O(1) paire-exacte**. La variante wildcard (`builds_for_any()`, cible `null`) est **O(N)** et doit toujours être combinée à un `with_all([...])` (cf. `docs/gecs/RELATIONSHIPS.md`, section perf).

### 8.2 Périmètre — liens persistants seulement

| Lien | Porté aujourd'hui par | Relation cible | Statut |
|---|---|---|---|
| peon → chantier | `C_BuildOrder.target` | `R_BuildsFor` | **livré (pilote, §8.3)** |
| attaquant → cible | `C_AttackOrder.target` | `R_Attacks` | **livré (2026-06-08, §8.5)** |
| unité → faction | `C_Faction` (unité + entité Faction) | `R_BelongsTo` | **livré (2026-06-08, §8.7) — lien structurel, dénormalisation assumée (≠ déduplication)** |
| events transients | `C_HitEvent` / `C_BuildHitEvent` / `C_CommandEvent` / `C_BuildingCancelRequest` / `C_GatherOrder` (`.source`/`.target`/`resource_target`/`dropoff_target`) | — | **hors scope** : cycle de vie < 1 tick, migration probablement non rentable (à débattre après le pilote) |

### 8.3 Pilote `R_BuildsFor` — design

- **`C_BuildOrder` perd son champ `target`** et devient un **marqueur pur** : sa présence signifie « ce peon est affecté à un chantier » (elle pilote l'état d'affichage BUILDING dans `AnimationSystem`, inchangé). Le lien vit désormais **uniquement** dans la relation `R_BuildsFor(peon → building)` — source unique de vérité du lien.
- **Producteur (attache)** — `s_placement.gd` `PlacementSystem.process`, boucle `req.builders` : remplacer `order.target = building` par `cmd.add_component(peon, C_BuildOrder.new())` **+** `cmd.add_relationship(peon, Rels.builds_for(building))`. C'est le **seul producteur vivant aujourd'hui** ; le chemin `AssignBuilders` documenté en §7.4 devra suivre la même convention quand il sera branché.
- **Lecteur** — `s_build_order.gd` `BuildOrderSystem._process_build_orders` : récupérer le chantier via `peon.get_relationship(Rels.builds_for_any()).target` au lieu de `order.target`. Le reste (validation `C_UnderConstruction` / footprint, approche dirigée spot-based, hit cadencé) est inchangé. Aux points où l'ordre est retiré (cible invalide / plus en chantier), retirer **aussi** la relation.
- **Les 3 filtres ad hoc → une requête relationnelle** (gain principal) :
  - `s_construction.gd` `_finalize_completed` : `ECS.world.query.with_relationship([Rels.builds_for(building)]).execute()` ; pour chaque peon → `cmd.remove_component(peon, C_BuildOrder)` + `cmd.remove_relationship(peon, Rels.builds_for(building))`. Supprime le `.duplicate()` + le test `order.target == building`.
  - `s_build_cancel.gd` : idem, cible = `target`.
  - `s_terminate.gd` : idem, cible = `entity`.
- **Détache sur ordre joueur** — `shared/behavior.gd` `emit_command` retire `C_BuildOrder` (et `C_GatherOrder` / `C_RepairOrder`) quand un ordre prioritaire (move/attack) interrompt une tâche → doit retirer **aussi** la relation via `entity.remove_relationship(Rels.builds_for_any())` (contexte statique, **hors `cmd`**). Site facile à oublier (il l'a été au 1er jet) : tout `remove_component(C_BuildOrder)` s'accompagne du retrait de la relation. Idem pour `R_Gathers`/`R_Repairs` si ces tâches migrent plus tard.
- **Discipline de cycle de vie (stricte)** : tout site qui pose `C_BuildOrder` pose la relation ; tout site qui retire `C_BuildOrder` retire la relation. Pas de dépendance sur l'auto-purge GECS (qui ne nettoie que la relation orpheline, jamais le marqueur).

### 8.4 Critères d'acceptation (pilote)

- `refs_validate_project` → 0 issue.
- `R_BuildsFor` (`res://ecs/relations/r_builds_for.gd`) et `Rels` (`res://shared/rels.gd`) existent ; `C_BuildOrder` n'a plus de champ `target`.
- Plus **aucune** occurrence de `order.target ==` ni de lecture de `C_BuildOrder.target` dans le code.
- `test_07` / `test_09` : pose de chantier, et — quand un peon est présent — construction, finalisation, annulation (Delete) et destruction se comportent à l'identique (refactor invisible en jeu). En particulier : détacher un peon, détruire un chantier en cours, annuler → peons libérés correctement.
- **Statut : LIVRÉ (2026-05-31).** Pilote implémenté + validé (`refs_validate_project` = 0, 409 fichiers). Sites migrés : `r_builds_for.gd`, `rels.gd`, `c_build_order.gd` (champ `target` supprimé), `s_placement`, `s_build_order`, `s_construction`, `s_build_cancel`, `s_terminate`, **+ `behavior.gd`** (détache sur ordre joueur, manqué au 1er jet et corrigé). **Go** pour étendre à `R_Attacks` / `R_BelongsTo` quand souhaité (réutiliser `Rels` + le pattern marqueur+relation). Reste : validation runtime en jeu (`test_07` / `test_09`) au prochain run.

### 8.5 `R_Attacks` — design (spec, à engager)

Migration de `C_AttackOrder.target` → relation `R_Attacks(attaquant → cible)`. Réutilise la convention §8.1 (factory `Rels`, manipulation via `cmd`, lecture via `get_relationship`). `C_AttackOrder` **conserve son champ natif `priority`** (lu pour blocage/dédup) et devient *marqueur + priorité* — analogue à `C_BuildOrder` devenu marqueur pur.

**Différence structurante avec le pilote (à acter) :** la cible d'attaque est **réécrite à chaque déclenchement** (retargeting au plus proche dans `AttackSystem._trigger_attack`) et à chaque pose d'ordre (`BehaviourSystem._handle_attack`), alors que `R_BuildsFor` était écrit **une seule fois** à l'attache. Deux conséquences :

1. **Pas de gain de requête inverse.** Aucun consommateur n'interroge « qui vise X » aujourd'hui — la simplification « 3 filtres ad hoc → 1 requête O(1) » du pilote **ne s'applique pas**. Le bénéfice de `R_Attacks` est **la sérialisation seule** (prep réseau via `sync_relationship_handler`), et n'est effectif qu'une fois l'identité wire `entity_id` en place (§10). En mémoire, `R_Attacks` existe sans en dépendre.
2. **Hazard d'accumulation** (vérifié `entity.gd:366` — `add_relationship` *append sans dédup*). Tout retarget DOIT faire `cmd.remove_relationship(e, Rels.attacks_any())` **avant** `cmd.add_relationship(e, Rels.attacks(t))`, sinon plusieurs `R_Attacks` s'empilent sur la même unité (`get_relationship` n'en renverrait que la première). Principe de réduction de churn : lire la cible courante **une fois** dans une locale en tête de `_trigger_attack`, opérer sur la locale, **committer la relation une seule fois** en fin de logique.

**Factory** (`shared/rels.gd`) :
```gdscript
static func attacks(target: Entity) -> Relationship:
    return Relationship.new(R_Attacks.new(), target)
static func attacks_any() -> Relationship:
    return Relationship.new(R_Attacks.new(), ECS.wildcard)
```
**Lecture** (crash-safe, cf. §8.1) : `var rel := e.get_relationship(Rels.attacks_any())` puis `if rel != null and is_instance_valid(rel.target): var t := rel.target as Entity`. **Jamais** `var t: Entity = rel.target if rel else null` (assignation typée non gardée → plante sur cible fraîchement libérée).
**Set / retarget** : `cmd.remove_relationship(e, Rels.attacks_any())` puis `cmd.add_relationship(e, Rels.attacks(t))`.

**Sites à migrer (exhaustif, grep validé) :**
- `c_attack_order.gd` : supprimer `var target`, garder `priority`, MAJ doc-comment.
- `s_attack.gd` `_trigger_attack` : lire la cible via relation (null-guard conservé) ; drop (cible introuvable) → `remove_relationship(attacks_any())` + `remove_component(C_AttackOrder)` ; retarget → remove+add committé une fois.
- `s_attack.gd` `_resolve_target_at_strike` : **lecture seule** via relation ; le fallback `_find_closest` reste une cible de frappe locale non persistée (inchangé).
- `s_behaviour.gd` `_handle_attack` : dédup en comparant `ev.target` à la cible courante lue via relation ; pose = `add_component(C_AttackOrder)` (priorité) + remove+add relation.
- `s_behaviour.gd` `_handle_move` / `_handle_flee` : à côté de `remove_component(C_AttackOrder)`, ajouter `remove_relationship(attacks_any())`.
- `s_animation.gd` (facing ATTACKING) : lecture cible via relation.

**3 sites de retrait** de `C_AttackOrder` (`s_attack`, `_handle_move`, `_handle_flee`), tous explicites. **`shared/behavior.gd` n'est PAS concerné** : `emit_command` ne retire jamais `C_AttackOrder` (le piège du pilote n'existe pas ici).

**Alternative écartée — purge centralisée dans `o_attack_order_removed`** : l'observer se déclenche sur tout retrait de `C_AttackOrder` et pourrait y purger la relation (robuste contre l'oubli). Écartée car `_handle_attack` *remplace* un `C_AttackOrder` existant tout en posant la nouvelle relation ; si le remplacement émet `component_removed`, l'observer (qui appelle `entity.remove_*` en direct, hors `cmd`) purgerait la relation de façon non ordonnée vs le `cmd.add_relationship` du même tick → race. On reste sur le retrait **explicite par site** (§8.3). L'observer reste *timer-purge only*, inchangé.

**Sécurité d'atterrissage** : les null-guards + `.duplicate()` déjà posés sur `AttackSystem` couvrent le churn de structure. **Attention — l'auto-purge ne suffit PAS** : quand la cible meurt, rien ne détache promptement la `R_Attacks` côté attaquant (contrairement au pilote build), et un lecteur (typiquement `AnimationSystem` au render) voit la relation vers la cible fraîchement libérée avant le prochain `_trigger_attack`. **Tout lecteur doit garder `is_instance_valid(rel.target)` avant déréf/assignation typée** (cf. §8.1). *(Bug effectivement rencontré au 1er run — `s_animation.gd` plantait sur l'assignation typée ; corrigé sur les 4 sites de lecture.)*

### 8.6 Critères d'acceptation (`R_Attacks`)

- `refs_validate_project` → 0 issue.
- `R_Attacks` (`res://ecs/relations/r_attacks.gd`) et `Rels.attacks` / `attacks_any` existent ; `C_AttackOrder` n'a plus de champ `target`.
- Plus **aucune** lecture/écriture de `.target` sur un `C_AttackOrder` dans le code (`order.target` / `existing.target` / `atk.target` = 0).
- **≤ 1** relation `R_Attacks` par unité à tout instant (pas d'accumulation après retargets répétés).
- Comportement runtime **identique** (refactor invisible) sur une scène de combat : aggro auto, clic-droit attaque, retargeting au plus proche, fin de windup/hit, contre-ordre move/flee annulant l'attaque, cible morte pendant le windup.
- `SPECS.md` **non modifié** (refactor pur, aucun impact fonctionnel).
- ARCHITECTURE : §8.2 passé à « livré (date) » à la livraison.
- **Statut : LIVRÉ (2026-06-08).** Implémenté + validé (`refs_validate_project` = 0, 417 fichiers). Sites migrés : `r_attacks.gd` (nouveau), `rels.gd` (`attacks` / `attacks_any`), `c_attack_order.gd` (champ `target` supprimé, marqueur + priorité), `s_attack` (`_trigger_attack` lecture+remove/add committé une fois, `_resolve_target_at_strike` lecture seule), `s_behaviour` (`_handle_attack` dédup+pose, `_handle_move` / `_handle_flee` retrait relation), `s_animation` (facing ATTACKING). `behavior.gd` et `o_attack_order_removed.gd` non touchés (conforme §8.5). **Validation runtime OK (`test_10b`, 2026-06-08)** après correction d'un crash freed-target sur les 4 sites de lecture (assignation typée non gardée — voir « Sécurité d'atterrissage » §8.5 et la règle crash-safety §8.1).

### 8.7 `R_BelongsTo` — design (spec, à engager)

**Cadrage — ce n'est PAS une migration de type Lot 6.** Le moteur de Lot 6 (§8 intro) est d'éliminer les pointeurs `var target: Entity` **non-sérialisables**. Or `C_Faction.team` est un `@export var team: Team` (enum int) **déjà sérialisable / réseau-able** : il n'y a pas de pointeur non-sérialisable à supprimer. La « duplication » du §8.2 est de la **donnée** (le camp stocké sur l'unité ET sur l'entité Faction), pas un pointeur.

**`C_Faction` porte deux rôles opposés**, qu'on sépare au lieu de les fusionner :
1. **Identité de camp** (enum) — lue dans le **hot-path ami/ennemi** (`EcsHelpers.find_closest_enemy` itère **tous** les candidats par scan ; `DetectionSystem`/`AttackSystem`/`event_router`). Doit rester une lecture locale O(1) triviale.
2. **Lien vers l'entité Faction** (porteuse du `C_ResourceStockpile`) — résolu aujourd'hui par `find_faction_entity(team)` (scan O(N) froid).

**Décision (Option « lien structurel » — dénormalisation assumée) :**
- **`C_Faction.team` RESTE sur chaque unité/bâtiment** — c'est un **cache de lecture rapide** de l'identité de camp pour le hot-path. **Aucune** lecture ami/ennemi ne passe par la relation (pas de régression perf, pas de garde freed-target sur la boucle chaude).
- **`R_BelongsTo(unité/bâtiment → entité Faction)` AJOUTÉE** comme lien structurel normalisé : sert à atteindre l'entité Faction en O(1) et prépare les besoins futurs (état par-faction, requêtes faction-scoped, structure d'ownership réseau).
- **Invariant de cohérence** (à documenter, car la donnée est dénormalisée) : `C_Faction.team` et `R_BelongsTo` sont posés **ensemble au spawn** ; le camp d'une entité **ne change jamais** après le spawn → pas de divergence possible. Source de vérité du *lien structurel* = la relation ; source de vérité de l'*identité de camp lue en hot-path* = l'enum (cache).
- **Bénéfice concret immédiat = mince** (un seul lecteur simplifié, cf. ci-dessous). La valeur réelle est **forward-looking** (infrastructure propre à coût quasi nul). Assumé.

**Nouveaux fichiers :**
- `res://ecs/relations/r_belongs_to.gd` : `class_name R_BelongsTo extends Component` (doc-comment précisant que `C_Faction.team` reste le cache hot-path).
- `res://shared/rels.gd` : `belongs_to(faction: Entity)` / `belongs_to_any()`.
- (Recommandé) `EcsHelpers.link_to_faction(entity, team)` : `find_faction_entity(team)` + `entity.add_relationship(Rels.belongs_to(faction_entity))` ; `push_warning` + no-op si l'entité Faction n'existe pas encore. Centralise la résolution + garde pour les producteurs **hors système**.

**Producteurs (poser `C_Faction` ⇒ poser `R_BelongsTo`)** — discipline marqueur+relation :
- `unit_factory.gd` : `spawn_prefab`, `spawn_prefab_at_cell`, `spawn_building` (et donc `spawn_building_from_recipe`) — **après `add_entity`**, appeler `EcsHelpers.link_to_faction(entity, team)` (contexte hors système → `entity.add_relationship` direct, comme `local_sequencer` pour `builds_for`).
- `s_placement.gd` `_spawn_building` / `process` : `faction_entity` est **déjà résolu** (L34) → `cmd.add_relationship(building, Rels.belongs_to(faction_entity))` après `add_entity` (contexte système → `cmd`).
- **Hors scope** : `unit_factory.spawn` (chemin OBSOLETE test_01/02) et `spawn_resource_source` (les sources n'ont pas de `C_Faction` — neutres). Le lecteur reste **régression-safe** via le fallback ci-dessous.
- **Dépendance d'ordre** : les entités Faction doivent être créées au setup de partie **avant** tout spawn d'unité/bâtiment (déjà le cas dans les tests). À documenter.

**Lecteur migré (le seul) :**
- `s_gather.gd` `_phase_dropoff` : remplacer `EcsHelpers.find_faction_entity(fac.team)` par une traversée crash-safe de la relation, **avec fallback** :
  ```gdscript
  var faction_entity: Entity = null
  var rel := peon.get_relationship(Rels.belongs_to_any())
  if rel != null and is_instance_valid(rel.target):   # crash-safety §8.1
      faction_entity = rel.target as Entity
  if faction_entity == null:                            # fallback régression-safe
      faction_entity = EcsHelpers.find_faction_entity(fac.team)
  if faction_entity == null:
      push_warning(...); return
  ```

**Explicitement INCHANGÉ (volontaire) :**
- Tous les lecteurs ami/ennemi hot-path lisent `C_Faction.team` (`find_closest_enemy`, `s_detection`, `s_attack`, `event_router._find_enemy_at_cell` / `_find_construction_site_at_cell`). **Aucune** traversée de relation ici.
- `find_dropoff` (cherche une entité **dropoff** = Castle, pas l'entité Faction) — non concerné.
- `find_faction_entity` partant d'un `req.faction: int` (`s_placement`, `s_build_cancel`) — pas d'unité d'où partir, restent en scan.

### 8.8 Critères d'acceptation (`R_BelongsTo`)

- `refs_validate_project` → 0 issue.
- `R_BelongsTo` (`res://ecs/relations/r_belongs_to.gd`) + `Rels.belongs_to` / `belongs_to_any` existent.
- **`C_Faction.team` toujours présent** sur unités et bâtiments (cache hot-path NON retiré) — vérifiable : les lecteurs ami/ennemi lisent encore `C_Faction.team` (grep inchangé sur `find_closest_enemy` etc.).
- Chaque unité/bâtiment spawné (hors chemins obsolètes) porte **exactement une** `R_BelongsTo` vers l'entité Faction de son camp.
- `s_gather` dépose via la relation (fallback `find_faction_entity` conservé) ; crédit du stockpile **identique** en jeu.
- Runtime : collecte → dépôt crédite bien le stockpile de la bonne faction (scène de gather / `test_10b`).
- `SPECS.md` **non modifié** (refactor pur, aucun impact fonctionnel).
- ARCHITECTURE : §8.2 passé à « livré (date) » à la livraison.
- **Statut : LIVRÉ (2026-06-08).** Implémenté + validé (`refs_validate_project` = 0, 418 fichiers). Fichiers : `r_belongs_to.gd` (nouveau), `rels.gd` (`belongs_to` / `belongs_to_any`), `ecs_helpers.gd` (helper `link_to_faction`), `unit_factory` (`spawn_prefab` / `spawn_prefab_at_cell` / `spawn_building` → `link_to_faction` après `add_entity`), `s_placement` (`cmd.add_relationship(building, …)`), `s_gather._phase_dropoff` (traversée crash-safe + fallback). `C_Faction.team` conservé partout (cache hot-path) ; lecteurs ami/ennemi inchangés. Reste : validation runtime du dépôt de ressources en jeu au prochain run.

### 8.9 Réplication wire des relations (LIVRÉ — lot NET_RELATIONS_WIRE)

Les relations existaient **en mémoire** (§8.1–8.8). Ce lot les réplique du serveur autoritaire vers les clients via un **canal technique reliable dédié, sur événement, distinct du snapshot d'état** (`NET_RELATIONS_WIRE.md`).

- **Format** : paquets maison `PRelationAdd` / `PRelationRemove` (types `RELATION_ADD = 0x30` / `RELATION_REMOVE = 0x31`), recette `{src, rt, tt, t}` : `src`/`t` = `entity.id` durables (clé de résolution différée, **non** handle — la cible peut ne pas être encore répliquée) ; `rt` = code u8 **interné** via `RelationWireCatalog` (ensemble **fermé** `R_Attacks=1` / `R_BuildsFor=2` ; **`R_BelongsTo` absent → `code_of==0` → jamais émis**, privacy de l'entité Faction) ; `tt` = `'E'` (cible Entity) / `'N'` (cible nulle). Décodage borné (`get_string(64)`).
- **Serveur — `RelationReplication`** (sœur de `ServerReplication`) : branchée sur `World.relationship_added/removed`. **Server-authoritative strict** (seul le serveur émet ; les clients passent par les `Intent`). **Owner-scoped** : une relation n'est émise qu'au peer **propriétaire de la SOURCE** (`EcsHelpers.owner_peer_of`, 0 = server-owned → personne) **et** seulement si la **cible ∈ `known(owner)`** (garde fog, `ServerReplication.peer_knows`). Zéro fuite cross-faction. **Bundle late-join** drainé après la 1re passe d'interest du peer (known peuplé), keyé `_pending` côté client pour l'ordre spawn↔relation.
- **Client — `ClientRelationApplier`** (sœur cliente dédiée, **possédée par `ClientGateway`**) : applique via `world.entity_id_registry`, avec **résolution différée** (file `_pending` rejouée sur `World.entity_added` — clé durable `entity.id`), **retrait** (fallback « cible libérée » = `Relationship.new(rel, null)`, cible nulle traitée en joker par `matches()`), et **purge des liens entrants** au despawn d'une cible (couvre `FOG_EXIT`/`REMOVED` sans réémission serveur).
- **Limite v1 assumée** : pas de **révélation dynamique** d'une relation quand sa cible (re)devient visible (transitions d'intérêt fog non exposées — item futur F-E/F4). **Seam allié** (vision partagée, D8) documenté mais **inactif**.

---

## 9. Index documentaire

| Domaine | Source de vérité |
|---|---|
| Fonctionnel (gameplay, choix de comportement) | `docs/project/SPECS.md` |
| Procédural (workflow agent, règles d'outillage) | `docs/project/AGENT_ONBOARDING.md` |
| Conventions + interfaces + API (ce document) | `docs/project/ARCHITECTURE.md` |
| Design consolidé par thème | `docs/project/design/` (SPATIAL_MODEL, SPATIAL_CLAIMS, MOVEMENT_PATHFINDING, …) |
| Migration spatiale cell+spot (livrée) | `docs/project/refactor/CELL_ROUTING_MIGRATION.md` + `SPATIAL_MIGRATION_BACKLOG.md` |
| Timers ECS (motivations) | `docs/project/refactor/archive/ARCHI_TIMERS.md` |
| Pipeline d'entrée (spec à exécuter) | `docs/project/refactor/archive/INPUT_PIPELINE.md` |
| Framework GECS (référence amont) | `docs/gecs/` (CORE_CONCEPTS, BEST_PRACTICES, OBSERVERS, RELATIONSHIPS, COMPONENT_QUERIES, SERIALIZATION, …) |
| **Couche réseau GECS (synthèse pour agent)** | `docs/project/NETWORK_GECS.md` — modèle de réplication, autorité, relations sur le wire, tensions avec la cible Tiny Warriors. Source amont : `docs/gecs/network/` ; code : `addons/gecs/network/` (read-only) |
| Plugin G.U.I.D.E (inputs) | https://godotneers.github.io/G.U.I.D.E/ |

### 9.1 Maintenance

- Quand une API ou une convention change, mettre à jour **ce document** dans la même livraison.
- Les détails de refactor (motivations, alternatives écartées, historique) restent dans `docs/project/design/<thème>.md` ou `docs/project/refactor/<feature>.md`.
- `SPECS.md` reste exclusivement fonctionnel — pas de noms de composants, systèmes ou chemins de fichiers.

---

## 10. Points en suspens identifiés

- **Squelette serveur autoritaire (M0–M2)** : **LIVRÉ** (`docs/project/refactor/SERVER_SKELETON.md`). Transport eNet maison (`res://net/`), handshake `HELLO`/`WELCOME`, handle compact de session (`NetHandleRegistry`), réplication spawn/despawn/snapshot, round-trip `MoveIntent` (client → serveur résout par `entity.id` → mouvement répliqué). Sequencers : `AuthoritativeSequencer` (serveur), `RemoteSequencer` (client), `SequencerTranslate` (traduction partagée extraite de `LocalSequencer`). Scènes bootstrap `res://net/server_main.tscn` + `res://net/client_main.tscn`. **Hors squelette (protocole conçu pour, non implémenté)** : quantification fine, réconciliation, prédiction client, anti-triche complète. (Le **delta + ack** et le **fog-of-war / interest management** sont désormais **livrés**, voir les lots dédiés ci-dessous.) *(Dette résolue au lot 0 : `SelectionSystem` est passé du groupe LOGIC `input` au groupe RENDER `selection` — la séparation « client = rendu + entrée / serveur = sim » est désormais propre, cf. §2.2.)*

- **Ownership + cycle de vie session (lot 1)** : **LIVRÉ** (`docs/project/refactor/NET_OWNERSHIP_SESSION.md`). Plus de spawn d'ownership au boot (`STARTER_OWNER_PEER` / `_spawn_starter` retirés) : le monde serveur est vide d'entités joueur tant qu'aucun peer n'est connecté. **Roster** de factions par peer (2 slots v1, `assign_faction(peer_id, choice := null)` = seam lobby) ; à la connexion (branche `HELLO`, après WELCOME, avant `replicate_all_to`) le peer reçoit une faction + ≥1 unité de départ taguée `CN_NetworkIdentity(peer_id)` répliquée ; à la déconnexion son slot est libéré et son entité `Faction` despawnée (fork F3). **Anti-triche v1** dans `AuthoritativeSequencer._apply` : garde de validité catalogue/cible **active** + hook d'ownership **permissif** (cf. §7.7). **Forks restants** : F1 (politique d'enforcement ownership — bloquant vs filtrage), F2 (roster N-factions vs enum `Team`), F4 (lobby). **Hors périmètre** : reconnexion-reprise, clamping timestamp / rate-limit, réplication couleur/skin.
- **Fog-of-war / interest management serveur (lot 2)** : **LIVRÉ** (`docs/project/refactor/NET_FOG_OF_WAR.md`). `build_snapshot_for(peer)` **filtré** par `C_Net_Vision` (interest serveur), découplé de `C_Vision` (révélation client) avec invariant `net > vision`. État par-peer `known`/`ghosted`/`pending_despawn` dans `ServerReplication` ; passe d'interest 10 Hz (spawn/despawn par rayon réseau, auto-vision, fantôme bâtiment figé, réconciliation différée du fantôme détruit). Distance Euclidienne au carré (pas de `sqrt`). `ENTITY_DESPAWN` porte `reason: u8` (`FOG_EXIT` silencieux / `REMOVED` → FX de mort client). **Hors périmètre** : rendu FoW client (shroud/grisé = lot `FOG_OF_WAR_CLIENT`), accélération spatiale du scan, hystérèse temporelle, delta+ack.
- **Fog-of-war / rendu client (lot 6)** : **LIVRÉ** (`docs/project/refactor/FOG_OF_WAR_CLIENT.md`, archi §6.1). Rendu tri-état 100 % client : `FogManager` (façade modèle + vue shroud) + `FogSystem` (groupe client-only `fog`, hors `RENDER_GROUPS`, tiqué par `RemoteSequencer`). Visibilité = union des disques `C_Vision` des répliques possédées (Euclidien²), mémoire d'exploration monotone, occultation des entités (unité hors-vue cachée, bâtiment exploré grisé). **⚠ À RETRAVAILLER en finitions** : le tileset shroud v1 est brut (construit au runtime) — dessiner des tuiles dédiées + revoir leur disposition ; la **vue** est isolée (`FogManager.repaint_shroud()`) → retouche sans toucher modèle ni occultation. **Hors périmètre** : shader (bords doux), transition douce, accélération spatiale, persistance disque de l'exploration.
- **Réplication delta + ack (lot 3)** : **LIVRÉ** (`docs/project/refactor/NET_DELTA_ACK.md`). Canal `STATE_SNAPSHOT` incrémental par peer : **ring de changesets** + `last_values` (détection par **comparaison**, pas de `C_NetDirty`) + `acked_tick` par peer ; delta = `(gap depuis l'ack) ∩ (known(P) \ ghosted)` en **valeurs absolues** ; nouveau paquet **`ACK`** (C→S, unreliable) ; **auto-réparation** par redondance bornée (l'entité reste dans le gap tant que non acquittée) ; **fallback resync complet reliable** au-delà de `RESYNC_THRESHOLD` (flag `resync`). Format `PStateSnapshot` **v2 par-champ** (bitmask `field_mask` + `resync:u8`), extensible (bits HP/anim = lot `NET_SNAPSHOT_CONTENT`). Client : applique les valeurs absolues, ignore l'out-of-order (sauf resync), alimente `C_RenderInterp` (`snap` au resync). **Hors périmètre** : bits HP/anim, quantification fine, compression. **Note connue** : sur lien **totalement inactif**, ENet cesse de délivrer les acks unreliable → resync reliable périodique (inoffensif, unités immobiles ; candidat d'optimisation = ack idle reliable).
- **Réplication des relations sur le wire (lot 5 — NET_RELATIONS_WIRE)** : **LIVRÉ** (`docs/project/refactor/NET_RELATIONS_WIRE.md`, design §8.9). Canal reliable dédié `PRelationAdd`/`PRelationRemove` `{src, rt, tt, t}` keyé `entity.id` ; `rt` interné u8 (`RelationWireCatalog`, périmètre `R_Attacks`+`R_BuildsFor`, `R_BelongsTo` exclu = privacy) ; **server-authoritative + owner-scoped** (émission au seul propriétaire de la source + garde fog cible, `RelationReplication`) ; client `ClientRelationApplier` (couche dédiée possédée par `ClientGateway`) avec résolution différée par `entity.id`, retrait, purge au despawn. **Hors périmètre v1** : révélation dynamique sur transition d'intérêt fog (item futur F-E), seam allié partagé (inactif), relations à propriétés, chemin client→serveur.
- **`C_Projectile.target_slot: Vector2i`** : nom trompeur (contient une cell, pas un slot index). Renommage cosmétique `target_cell` à planifier (3 sites : `c_projectile.gd`, `s_attack.gd`, `o_projectile_arrival.gd`). Aucun impact fonctionnel.
- **Décommissionnement `C_GridNode`** : encore peuplé (sans claim) pour l'infanterie car lu par certains lookups par cell (`DetectionSystem`/`AttackSystem` queries, `event_router`, `o_projectile_arrival`) ; son `node_id` n'est plus mis à jour pendant le mouvement. À migrer sur `world_to_cell(logical_world(entity))` / `C_GridSpot`. Cf. `SPATIAL_MIGRATION_BACKLOG.md` B-MIG-1.
- **Lot 6 GECS — Relations (préparation réseau)** : remplacement progressif des `var target: Entity` par des relations GECS. **Spec + pilote `R_BuildsFor` + `R_Attacks` : §8 (les deux LIVRÉS).** Reste à engager : `R_BelongsTo` (`C_Faction` dupliqué) — préalable au branchement réseau. La migration de l'identité wire `entity_id` (`instance_id` Godot → UUID GECS `entity.id`, type `String`) est **LIVRÉE** : cf. `docs/project/refactor/WIRE_ENTITY_ID_MIGRATION.md` (§1.3 et §7.4 à jour).
- **Fichiers morts à supprimer** : `res://map/OBSOLETE_pathfinder_graph.gd`, doublon racine `res://map_manager.gd` + scène orpheline `res://map/map_manager.tscn` (vestiges de l'ex-autoload), `res://shared/debug_renderer.gd` (réduit à un no-op, attaché par 6 scènes test). Cf. `SPATIAL_MIGRATION_BACKLOG.md`.
- **Scoping de l'état spatial : façade statique vs world-owned** *(question ouverte, non engagée)* : `MapManager` est aujourd'hui une **façade statique** (`extends Object`) → l'état spatial (topologie A\*, registre `_spot_claims`, cells désactivées par footprint) est **global au processus**, pas attaché au `World`. Conséquences : un seul état spatial par process (un serveur dédié hébergeant **plusieurs parties** dans un même process ne pourrait pas avoir deux maps indépendantes — cf. « une seule installation à la fois » §3.1.1), et état mutable global (piège de déterminisme / isolation de tests). Piste : scoper l'état spatial **au World** (entité singleton dans le world, ou membre du `World`) plutôt qu'au process. **À trancher seulement si** le multi-parties-par-process devient un objectif. Distinctions à garder en tête : la **topologie A\*** reste une donnée statique rebuild-able (jamais sur le wire, pas une entité) ; l'**occupation** est un **index dérivé** des composants `C_GridSpot` / `C_GridFootprint` (reconstruit côté client, pas sérialisé) ; une **entité par cell** ne se justifierait que si une case acquiert un état dynamique riche (brouillard de guerre, repousse de ressource…). **Orthogonal au Lot 6** (§8) — ne le bloque pas, ne l'attend pas.
