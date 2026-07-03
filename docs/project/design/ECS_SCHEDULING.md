# Cadencement ECS & cycle de scène

> Source de vérité par thème — voir [README.md](README.md). Consolide et tranche
> les anciennes notes `refactor/REFACTOR_SYSTEM_GROUPS.md`,
> `refactor/INTEGRATION_SCENE.md`, `refactor/ARCHI_TIMERS.md` (archivées,
> non maintenues).
>
> Complémentaire de :
> - [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) — pipeline d'entrée → Intent → Sequencer.
> - [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md) — `PlacementController`, flux de pose.
> - [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) — A* quinconce, claims-aware.

---

## Objet

Trois aspects du **temps** dans le moteur :

- **A. Cadencement ECS** — comment les systèmes sont répartis en groupes
  sémantiques (LOGIC / RENDER / BACKGROUND) et dans quel ordre ils ticent
  (logique vs rendu vs calcul lourd), via l'unique orchestrateur `DefaultSystems`.
- **B. Cycle de scène** — comment une scène de jeu (`test_09`) assemble le World,
  les factions, les controllers de mode, et route les inputs via `EventRouter`.
- **C. Pattern timers** — comment modéliser un délai temporel dans l'ECS sans
  `SceneTreeTimer`, avec le refactor combat à venir.

Fil rouge : la **simulation tourne au fil de l'eau** (temps réel, ~60 Hz au
rythme de `_physics_process`) — **il n'y a pas de tick de sim à 10 Hz**, ni en
local ni côté serveur. Le **10 Hz** désigne uniquement la **fréquence de
réplication (egress) des snapshots réseau** (serveur → clients), **gatée par un
accumulateur de temps côté serveur** après chaque `tick_logic` complet — pas une
cadence de sim. Côté client réseau, le mouvement des entités distantes est lissé
par **interpolation entre snapshots** (composant `C_RenderInterp`) ; la sim de
mouvement, elle, reste autoritaire et fil-de-l'eau (serveur).

---

## État d'implémentation

| Sous-partie | État |
|---|---|
| A. Groupes de systèmes | **Livré** (refactor `SYSTEM_GROUPS_CADENCE_RENDER`, lot 0). Pipeline de domaine LOGIC + groupe `capture`, RENDER avec `selection` sur l'horloge de rendu, BACKGROUND séparé, `DefaultSystems` 3 clocks. Rendu interpolé `C_RenderInterp` en place. |
| B. Intégration de scène (`test_09`) | **Planifié** (spec validée, 5 étapes + doc). Dépend de la livraison des groupes. |
| C. Pattern timers | **Note d'archi** (pattern figé). Refactor combat (`C_AttackTimer`) **planifié, non livré**. |

**Dépendance d'ordonnancement** : l'intégration scène (B) dépend de la livraison
des groupes (A — `default_systems.tscn` + `tick_logic`/`tick_render`/`tick_background`).
Le refactor combat des timers (C) dépend des groupes `combat` et `run-last`
(A — `AttackSystem`/`DamageSystem` en `combat`, `TerminateSystem` en `run-last`,
observer de purge). Ordre : **A → B**, puis **A → C**.

---

## A. Groupes de systèmes & ordre de tick

### A.1 Les groupes sémantiques (figés) — trois clocks

Trois familles de groupes, chacune tiquée par une méthode distincte de
`DefaultSystems`. L'ancien fourre-tout `simulation` a été **dissous** en pipeline
de domaine ; les anciens groupes `input` et `simulation` n'existent plus.

**LOGIC_GROUPS** — `tick_logic(delta)` en `_physics_process`, sim fil-de-l'eau
(~60 Hz solo + serveur) :

| Groupe | Rôle |
|---|---|
| `physics` | Intégration spatiale (positions, transitions de nodes). |
| `perception` | Scan de l'environnement (détection). |
| `decision` | Dispatch des ordres concrets depuis le comportement. |
| `combat` | Chaîne d'attaque → projectile → dégâts. |
| `construction` | Pose, ordre de chantier, construction, annulation. |
| `gathering` | Récolte de ressources. |
| `capture` | Dérivation d'état rendu en fin de tick (`C_RenderInterp`). |
| `run-last` | Cleanup en fin de tick (suppression d'entités terminées). |

**RENDER_GROUPS** — `tick_render(delta)` en `_process`, à la fréquence
d'affichage :

| Groupe | Rôle |
|---|---|
| `selection` | Sélection joueur (client-pur, déplacée sur l'horloge de rendu). |
| `animation` | Calcul du `DisplayState` pré-rendu. |
| `render` | Push interpolé des positions + animations + projectiles/impacts vers les Views. |

**BACKGROUND_GROUPS** — `tick_background(delta)`, calcul lourd hors du tick
60 Hz :

| Groupe | Rôle |
|---|---|
| `background` | Calcul A* lourd (pathfinding). Tiqué par le driver solo/serveur, **pas** par la réplique cliente. Non throttlé aujourd'hui (raffinement futur). |

> **Pas de tick de simulation à 10 Hz.** La logique est fil-de-l'eau à la cadence
> de `_physics_process`. Le 10 Hz est exclusivement la fréquence d'egress des
> snapshots réseau, gatée par accumulateur côté serveur (voir A.6).

Convention : noms de nœuds en **lowercase**, alignés sur les strings passées à
`ECS.process(delta, "...")`.

### A.2 Mapping des systèmes → groupes

| Groupe | Systèmes |
|---|---|
| `physics` | `MovementSystem` |
| `perception` | `DetectionSystem` |
| `decision` | `BehaviourSystem` |
| `combat` | `AttackSystem`, `ProjectileSystem`, `DamageSystem` |
| `construction` | `PlacementSystem`, `BuildOrderSystem`, `ConstructionSystem`, `BuildCancelSystem` |
| `gathering` | `GatherSystem`, `GatherHitEventSystem` |
| `capture` | `PositionCapture` *(producteur solo de `C_RenderInterp` ; `AnimResolveSystem` viendra au lot 4)* |
| `run-last` | `TerminateSystem` |
| `selection` | `SelectionSystem` |
| `animation` | `AnimationSystem` |
| `render` | `RenderSystem`, `ProjectileRenderSystem`, `ImpactEventSystem` |
| `background` | `PathfindingSystem` |

Source : `res://ecs/default_systems.gd`. Le pipeline LOGIC ordonne
`physics → perception → decision → combat → construction → gathering → capture →
run-last` ; `selection` (anciennement dans `input`) est passé sur l'horloge de
rendu ; `background` est sorti du tick logique sur sa propre clock.

### A.3 Source unique de vérité

**Rattachement système ↔ groupe** : déterminé **exclusivement** par la position
dans le scene tree de `default_systems.tscn`. Chaque groupe est un nœud
`SystemGroup` (script `res://addons/gecs/lib/system_group.gd`, `auto_group =
true`) dont le `_enter_tree` écrase la propriété `group` de chaque `System`
enfant par son propre nom de nœud.

- **INTERDIT** : déclarer `group = "..."` dans `_init()` d'un système (ancienne
  double source de vérité, supprimée des 19 systèmes).
- **INTERDIT** : `add_system(MySystem.new())` à la main, et `ECS.process(delta,
  "...")` direct dans une scène. La propriété `group` n'est plus initialisée que
  par `SystemGroup` au parentage → un `add_system` programmatique casse
  silencieusement.
- **Pour déplacer un système** : drag & drop dans la scène, point.

**Ordre de tick** : porté par les trois constantes de `DefaultSystems`
(`res://ecs/default_systems.gd`, attaché au nœud racine `Systems`) :

```gdscript
const LOGIC_GROUPS: Array[StringName] = [
    &"physics",       # MovementSystem — intégration spatiale, avant decision
    &"perception",    # DetectionSystem — scan, avant decision
    &"decision",      # BehaviourSystem — dispatche les ordres concrets
    &"combat",        # AttackSystem, ProjectileSystem, DamageSystem
    &"construction",  # Placement → BuildOrder → Construction, BuildCancel
    &"gathering",     # GatherSystem, GatherHitEventSystem
    &"capture",       # PositionCapture — dérivation rendu, fin de tick
    &"run-last",      # TerminateSystem — cleanup
]

const RENDER_GROUPS: Array[StringName] = [
    &"selection",     # SelectionSystem — client-pur, sur la clock de rendu
    &"animation",
    &"render",        # RenderSystem interpolé + projectiles + impacts
]

const BACKGROUND_GROUPS: Array[StringName] = [
    &"background",    # PathfindingSystem — burst A* événementiel
]
```

- `LOGIC_GROUPS` ticé en `_physics_process` via `tick_logic(delta)`.
- `RENDER_GROUPS` ticé en `_process` via `tick_render(delta)`.
- `BACKGROUND_GROUPS` ticé via `tick_background(delta)` par le **driver
  solo/serveur** en `_physics_process` — **jamais par la réplique cliente** (la
  sim est distante). Non throttlé aujourd'hui (raffinement futur, spec §6).

**Bootstrap obligatoire** : instancier `default_systems.tscn`, le rattacher au
World (`system_nodes_root`), puis appeler `_systems.tick_logic(delta)` +
`_systems.tick_background(delta)` en `_physics_process` (driver solo/serveur) et
`_systems.tick_render(delta)` en `_process`. Les trois helpers no-op si
`ECS.world == null`.

### A.4 Ordre intra-groupe et `deps()`

L'ordre des enfants dans un `SystemGroup` détermine l'ordre d'exécution
intra-groupe. **GECS ne résout `deps()` (`Runs.After` / `Runs.Before`)
qu'INTRA-groupe.** Les dépendances **inter-groupes** ne reposent donc **pas** sur
`deps()` mais sur l'**ordre des tableaux** `LOGIC_GROUPS` / `RENDER_GROUPS` —
c'est une règle structurante depuis la dissolution de `simulation` en pipeline de
domaine :

- `MovementSystem.Before(BehaviourSystem)` : `physics` avant `decision` ✓ (ordre LOGIC).
- `DetectionSystem.Before(BehaviourSystem)` : `perception` avant `decision` ✓ (ordre LOGIC).
- `DamageSystem.After(AttackSystem)` : intra-`combat`, résolu par GECS.
- `TerminateSystem.After(DamageSystem)` : `combat` avant `run-last` ✓ (ordre LOGIC).

> **Conséquence** : déplacer un système d'un groupe à l'autre ou réordonner
> `LOGIC_GROUPS` peut casser une dépendance inter-groupes sans que GECS ne le
> signale (il n'arbitre que l'intra-groupe). L'ordre des tableaux **est** le
> contrat.

### A.5 Bascules actées

| Système | Avant | Après | Justification |
|---|---|---|---|
| `AnimationSystem` | `_physics_process` (60 Hz fixe) | `_process` (frame-rate, groupe `animation`) | Animation = pré-rendu, doit suivre le rythme du rendu. |
| `SelectionSystem` | groupe `input` (`_physics_process`) | groupe `selection` (`_process`) | Sélection = interaction client-pure, légitime sur l'horloge de rendu. |
| `PathfindingSystem` | `_process` puis `_physics_process` | clock `BACKGROUND` dédiée (`tick_background`) | Calcul A* lourd sorti du tick 60 Hz ; tiqué solo/serveur, jamais sur la réplique. Non throttlé aujourd'hui. |

### A.6 Modèle réseau : sim fil-de-l'eau + egress snapshots 10 Hz par accumulateur

Modèle canonique acté (cf. travail réseau livré M0–M2 + lot 0) : **la sim tourne
au fil de l'eau** (~60 Hz `_physics_process`) sur le serveur **comme** sur le
client. Il n'y a **pas** de tick de simulation à 10 Hz. Le **10 Hz est la
fréquence d'egress des snapshots** (serveur → clients) — une cadence réseau, pas
une cadence de sim.

- **Egress gaté par accumulateur de temps côté serveur** : la sim tique à 60 Hz ;
  un accumulateur déclenche la construction + l'envoi d'un snapshot **après un
  `tick_logic` complet**, ~10 fois par seconde. `Engine.max_fps` est cappé en
  headless (serveur) pour ne pas brûler le CPU.
- Aucun groupe logique n'a besoin d'être « évacué » vers une horloge 10 Hz : la
  logique reste légitimement sur `_physics_process` (ordering stable).

**Rendu interpolé uniforme (LIVRÉ, lot 0).** `RenderSystem` interpole **toujours**,
en solo comme en client, via le composant `C_RenderInterp {p0,t0,p1,t1,snap}` :

- `C_RenderInterp` est **100 % rendu, dérivé** ; `C_Locatable` reste la **vérité
  autoritaire**. `RenderSystem` est le **seul** à écrire `global_position` et ne
  lit **jamais** `C_Locatable`.
- Échantillonnage par timestamps : `alpha = clamp((now - t1) / (t1 - t0))` ;
  `snap = true` = discontinuité (affiche `p1` net, pas de trajet).
- **Producteur solo** : `PositionCapture` (groupe LOGIC `capture`, fin de tick).
- **Producteur client réseau** (pont 0b) : la réplique ne tique pas
  `PositionCapture` → `ClientGateway.drain_inbound` est le producteur unique
  client. `_spawn_replica` arme `C_RenderInterp` avec `snap=true` au spawn ;
  `_apply_snapshot` pousse l'échantillon `snap=false` (glissement) à chaque
  update, tout en conservant l'écriture autoritaire de `C_Locatable`. Version
  minimale : pas encore de snap resync (lot 3).
- Bénéfice solo réel sur écrans > 60 Hz (lisse le battement `_physics_process` /
  `_process`). Le contrat complet (flag `snap`, profondeur de buffer réseau) est
  dans
  [refactor/SYSTEM_GROUPS_CADENCE_RENDER.md §3](../refactor/SYSTEM_GROUPS_CADENCE_RENDER.md).

Comme la réplication transmet de l'**état** (pas du lockstep), **l'intégration du
mouvement n'a pas besoin d'être déterministe** : seul le serveur fait autorité, le
client affiche. C'est pourquoi l'ancienne cible « sim 10 Hz déterministe » a été
abandonnée.

---

## B. Intégration de scène (assemblage, EventRouter, controllers de mode)

Première étape d'intégration des 4 fonctionnalités déjà validées isolément
(placement bâtiment, spawn d'unités debug, sélection, mouvement/attaque) dans une
scène commune `test_09`. **Aucune nouvelle mécanique de gameplay, aucun système
ECS modifié.**

### B.1 Bootstrap `test_09`

Séquence `_ready` :

1. Activer le mapping context G.U.I.D.E.
2. `_setup_world` : instancier `default_systems.tscn` sous le World,
   `system_nodes_root = "Systems"`, résoudre `_systems: DefaultSystems`.
3. `_setup_map` : `MapManager.install(tile_map_layer)`, brancher le
   `PathfinderOverlay`.
4. `_setup_catalog_and_sequencer` : `BuildingCatalog.build_default()`,
   `LocalSequencer` + `set_catalog`, `ClientGateway.connect_loopback`.
5. `_setup_factions` : créer **2 Factions** PLAYER et ENEMY, fixer
   `C_Faction.team`.
6. `_setup_controllers` : injecter `PlacementController.catalog` et
   `UnitSpawnController.factory`.
7. `_wire_buttons` : connecter les `pressed` des 3 boutons (Castle/Warrior/Torch)
   aux callbacks qui appellent `enter_mode()` sur le bon controller.

Tick : `_physics_process` → `_systems.tick_logic(delta)`, `_process` →
`_systems.tick_render(delta)`. `_input` ne traite plus que l'Escape (sort des
modes actifs). `_exit_tree` désactive le mapping context et `MapManager.dispose()`.

### B.2 EventRouter délègue aux controllers « mode actif »

L'`EventRouter` reste un routeur stateless. Il détient des références nullables
vers `placement_controller` et `unit_spawn_controller`, et **consulte chaque
controller en tête de ses 5 hooks** :

| Hook | Si un mode est actif | Sinon |
|---|---|---|
| `_on_select_started` | `return` (ne pas vider la sélection) | `SelectionAction.CLEAR` |
| `_on_select` | `controller.try_commit(world_pos)` puis `return` | `SelectionAction.CLICK_SINGLE` |
| `_on_select_additive` | ignorer (`return`) | logique additive existante |
| `_on_select_box` | ignorer (`return`) | logique box existante |
| `_on_command` (clic droit) | `controller.cancel_mode()` puis `return` | `MoveIntent` / `AttackIntent` contextuel |

Helper `_is_mode_active()` agrège l'état des deux controllers.
**Compatibilité ascendante** : exports nullables → `test_08` (qui ne les pointe
pas) reste régression-safe.

**Pas d'interface `SceneMode` formelle au V1** : duck typing sur les méthodes
`is_active()`, `enter_mode()`, `exit_mode()`, `try_commit()`, `cancel_mode()`.
Un protocole formel n'est introduit qu'au-delà de deux modes (YAGNI).

**Exclusivité des modes** : gérée côté scène (les callbacks des boutons appellent
`exit_mode()` sur l'autre controller), pas côté controllers qui restent autonomes.

### B.3 UnitSpawnController dédié

`res://client/spawn/unit_spawn_controller.gd` — `Node` (pas `Node2D`, pas de
rendu propre), API **symétrique** à `PlacementController`. **N'étend pas**
`PlacementController` : pas de footprint, pas de `BuildIntent`. C'est un outil de
scène debug qui appelle directement `UnitFactory.spawn_prefab(scene, ctx)` — ni
fantôme, ni Intent réseau-able. Reste en mode après chaque spawn (pose
successive). Substitut debug aux Ctrl+clic / Shift+clic, **pas** une
préfiguration du recrutement depuis bâtiment (SPECS §8).

### B.4 Décisions D1–D7 (résumé)

- **D1** — Modes portés par des controllers ; EventRouter délègue en tête de
  chaque hook. Pas d'interface `SceneMode` formelle au V1.
- **D2** — `UnitSpawnController` parallèle à `PlacementController` (pas
  d'extension). Le HUD ne capture jamais l'input du viewport.
- **D3** — **Boutons HUD signal-only** : émettent leur `pressed` natif, ne
  portent aucun état de mode, ne court-circuitent pas le pipeline G.U.I.D.E. Tout
  input gameplay transite par InputManager → EventRouter.
- **D4** — `RecipeCastle` minimaliste : `wood_cost = 0`, `prereqs = []`,
  `on_complete_components = []`, footprint 2×2, `work_required = 300.0`,
  `max_hp = 800.0`.
- **D5** — Le chantier **reste à 1 HP** indéfiniment (pas de peon dans la scène
  V1). `BuildOrderSystem` / `ConstructionSystem` ne sont pas exercés ; le
  footprint claim désactive bien les cells du graphe A* (testable au
  pathfinding).
- **D6** — Factions **PLAYER + ENEMY** au bootstrap (team valide sur les unités,
  query ennemi par cell, lecture future du stockpile PLAYER).
- **D7** — `_translate_cancel` reste un **stub** (annulation de chantier hors
  scope V1).

Surfaces : `recipe_castle.gd` (nouveau), `building_catalog.gd` (register Castle),
`unit_spawn_controller.gd/.tscn` (nouveau), `event_router.gd` (exports + gardes),
`test_09.gd` (réécriture), `test_09.tscn` (câblage via MCP scene_*).

Pour le détail du pipeline EventRouter, voir [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md).
Pour le `PlacementController` et le flux de pose, voir
[BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md).

---

## C. Pattern timers (+ refactor combat futur)

### C.1 Principe

Un timer modélise une attente entre deux actions d'un cycle de vie (windup
pré-hit, status effect, respawn…).

**Choix d'archi : composants timer dédiés par cycle de vie + helper de tick
partagé.** Pas de système central de timers ; chaque système métier tick le sien
(rationale et variantes écartées : **C.6**).
**Présence du composant = état actif** ; à l'expiration, on **retire** le
composant (pas de `remaining = 0` qui traîne).

`SceneTreeTimer` est **interdit pour le gameplay** (non déterministe, non
sérialisable, ignore `Engine.time_scale`). Réservé aux VFX/UI purement client —
cas légitime existant : `s_impact_event.gd`.

### C.2 `TimerComponent` (abstrait)

`res://shared/timer_component.gd`, `extends Component`. Champs `@export`
`remaining: float` et `duration: float` (`duration` sert au `progress_ratio`).
`_init()` fait `push_error` si `get_script() == TimerComponent` (instanciation
directe interdite).

**Héritage NON polymorphe en query GECS** : GECS indexe par
`get_script().resource_path` exact. `with_all([TimerComponent])` ne matche **pas**
`C_AttackTimer`. La superclasse ne sert qu'à factoriser l'interface pour l'helper
et le typage statique. **Toujours query la classe concrète** (`C_AttackTimer`,
`C_BurningTimer`…).

### C.3 `TimerUtils`

`res://shared/timer_utils.gd` (`class_name TimerUtils`) :

- `tick(comp, delta) -> bool` : décrémente `remaining` (clampé à 0), renvoie
  `true` **uniquement** au tick où il franchit 0 (idempotent ensuite). Toute
  décrémentation passe par ici, jamais `remaining -= delta` à la main.
- `start(comp, duration)` : pose `remaining` et `duration` ensemble (cohérence du
  ratio). À utiliser dès qu'on (ré)arme un timer.
- `progress_ratio(comp) -> float` : `1.0` = vient de démarrer, `0.0` = fini (UI).

### C.4 Cycle de vie standard

```
1. Déclenchement : cmd.add_component(entity, C_XxxTimer.new()) + TimerUtils.start(timer, duration)
2. Chaque tick, sub-system query [C_XxxOrder, C_XxxTimer, ...] :
     if TimerUtils.tick(timer, delta):
         vérifier conditions (cible, validité…)
         appliquer l'effet (hit, spawn…)
         cmd.remove_component(entity, C_XxxTimer)
```

**INVARIANT — « un timer ne survit jamais à l'ordre porteur »** : si l'ordre
disparaît, le timer doit disparaître aussi. Garanti par un **observer dédié** par
couple ordre↔timer, qui purge le timer si l'ordre est retiré.

Manipulation du temps : `Engine.time_scale` module le `delta` → tous les timers
delta-cumul accélèrent automatiquement (raison de fond de l'interdiction du
`SceneTreeTimer`).

### C.5 Refactor combat (PLANIFIÉ, non livré)

Inversion de la sémantique d'attaque : le timer devient un **délai pré-hit
(windup)** au lieu d'un cooldown post-attaque.

- `C_AttackTimer extends TimerComponent` (nouveau, `ecs/components/c_attack_timer.gd`).
- **Supprimer** `C_AttackCapability.cooldown_remaining` (état porté par la
  présence de `C_AttackTimer`).
- **Renommer** `C_AttackCapability.cooldown_duration` → `windup_duration`.
- `_trigger_attack` (sub-system `with_none([C_AttackTimer])`) : pose le timer avec
  `duration = cap.windup_duration`. **Pas de hit immédiat.** Pendant le windup,
  pas de re-scrutation de l'environnement.
- `_tick_attack_timer` (sub-system `with_all([C_AttackTimer, ...])`) : `tick` ;
  à zéro, **vérification unique** → cible d'origine à portée → hit ; sinon
  retargeting (ennemi le plus proche à portée) → hit ; personne → pas de hit. Dans
  tous les cas, retirer `C_AttackTimer` ; si `C_AttackOrder` persiste, le tick
  suivant repose un nouveau timer.
- Observer `o_attack_order_removed` (`res://ecs/observers/o_attack_order_removed.gd`) :
  déclenché au retrait de `C_AttackOrder`, purge `C_AttackTimer` si présent
  (applique l'invariant C.4).

Ce refactor dépend des groupes `combat` (AttackSystem/DamageSystem) et
`run-last` (TerminateSystem) livrés au lot 0.

### C.6 Pourquoi pas de système central de timers (variantes écartées)

L'idée d'un **`TimerSystem` dédié, ticé en début de frame, qui décrémenterait
tous les timers pour alimenter les autres systèmes** a été examinée (discussion
2026-06-29) afin de supprimer le « boilerplate » de décrément répété. Deux formes
envisagées :

- **(a) une entité unique portant N composants** (un par timer suivi) ;
- **(b) une entité par timer**.

**Décision : écartées toutes les deux — on garde le timer comme composant porté
par l'entité concernée (C.1).** Raisons :

1. **La sémantique de tick est déjà centralisée** dans `TimerUtils`
   (décrément cohérent `remaining`/`duration`, détection du franchissement de 0,
   idempotence). Le `if TimerUtils.tick(timer, delta):` par système n'est pas du
   bruit : c'est l'endroit **explicite** où le temps avance pour ce domaine.
2. **Le code qui compte vraiment n'est pas le décrément, c'est la réaction à
   l'expiration** (revalider la cible, appliquer le hit, retirer le composant) —
   intrinsèquement **métier**, donc elle reste dans le système propriétaire. Un
   décrément central n'enlève qu'~1 ligne par système, au prix de scinder une
   opération cohérente en deux, d'ajouter une **dépendance d'ordre** (le
   `TimerSystem` doit précéder chaque consommateur) et un risque de latence d'un
   tick.
3. **Perte de localité entité↔timer.** Un `C_AttackTimer` *est* l'état « cette
   unité est en windup ». Le détacher (variante a ou b) impose une back-ref
   `timer → propriétaire` et la **gestion des orphelins** (le propriétaire meurt →
   qui libère le timer ?) — précisément la classe de bugs de référence pendante
   que cette base blinde partout (`is_instance_valid`, purge au despawn). Le
   modèle actuel est **auto-nettoyant** : l'entité freed emporte son timer.
4. **Ça lutte contre GECS.** `with_all([C_AttackTimer, …])` sélectionne déjà
   *exactement* les entités à timer actif, façon data-oriented. La variante (a)
   crée un point chaud mono-entité + une table de dispatch manuelle ; la (b) un
   churn de micro-entités + une jointure vers le propriétaire.

**Coût réel du « boilerplate » aujourd'hui** : **un seul** type de timer
(`C_AttackTimer`) et **un seul** appelant de `TimerUtils.tick`. Le remède serait
plus lourd que le mal.

**Exception future légitime** : des timers **non possédés par une entité de
gameplay** — compte à rebours de manche, spawn de vague à T+n, cooldowns globaux
de faction. Là, pas de propriétaire naturel → un registre/entité de timers dédiée
a du sens et **pourrait coexister** sans toucher aux timers per-entity ci-dessus.
C'est un besoin distinct, à traiter le jour où il se présente.

**Si un jour beaucoup de systèmes à timer apparaissent** et que la ligne pèse, la
mitigation **dans** le pattern (sans déplacer la propriété) serait un petit helper
de `sub_system` renvoyant « les entités de type T dont le timer a expiré ce
tick » : on factorise l'itération, on garde la localité.

---

## Critères d'acceptation testables

**A. Groupes**
- [ ] `default_systems.tscn` contient les nœuds `SystemGroup` des trois familles
  (LOGIC : `physics`, `perception`, `decision`, `combat`, `construction`,
  `gathering`, `capture`, `run-last` ; RENDER : `selection`, `animation`,
  `render` ; BACKGROUND : `background`), chacun avec le script `SystemGroup` attaché.
- [ ] `grep "^\s*group = " ecs/systems/` retourne 0 résultat.
- [ ] Aucun `add_system(...)` hors `addons/`, aucun `ECS.process(delta, "...")`
  direct hors `default_systems.gd`.
- [ ] `default_systems.gd` attaché à la racine `Systems`, 3 constantes + 3 méthodes
  (`tick_logic` / `tick_render` / `tick_background`).
- [ ] `refs_validate_project` = 0 issue.
- [ ] Debugger GECS affiche les groupes au contenu attendu (runtime).
- [ ] test_01–test_04 démarrent ; animation fluide en `_process`, rendu interpolé
  (`C_RenderInterp`) sans saut, pas de CPU spike pathfinding (runtime).

**B. Intégration scène** (`test_09`, voir INTEGRATION_SCENE §7 pour le détail)
- [ ] Clic Castle → fantôme 2×2 vert/rouge ; clic gauche valide → chantier (reste
  à 1 HP), pose successive ; clic droit / Escape → sort du mode.
- [ ] Clic Warrior/Torch → spawn à la cell, mode persistant ; cell occupée →
  rejet silencieux.
- [ ] Exclusivité : entrer un mode sort l'autre.
- [ ] Régression test_08 : sélection (clic/shift/drag), mouvement, attaque OK ;
  pendant un mode actif le clic est consommé par `try_commit`.
- [ ] Sortie/relance de scène sans warning (MapManager disposé, context désactivé).

**C. Timers**
- [ ] `TimerComponent` instancié directement → `push_error`.
- [ ] Query par classe concrète uniquement (jamais `TimerComponent`).
- [ ] Toute décrémentation via `TimerUtils.tick` ; timer retiré au passage à zéro.
- [ ] (Futur) `C_AttackOrder` retiré → `C_AttackTimer` purgé par l'observer.

---

## Points ouverts / à valider runtime

- **A — tearing animation** : `AnimationSystem` en `_process` peut introduire du
  tearing. À observer (test_03) ; rollback ciblé = remettre `animation` dans
  `LOGIC_GROUPS`.
- **A — throttle pathfinding** : `background` (PathfindingSystem) est sorti du
  tick logique sur sa propre clock mais reste **non throttlé** (cadence identique
  au tick logique). Le throttle à la demande (burst A* événementiel) est un
  raffinement futur (spec §6).
- **A — runtime non vérifié** : refactor groupes/cadence/rendu exécuté, smoke test
  (groupes au debugger, rendu interpolé sans saut, gameplay) à valider par
  l'utilisateur.
- **B — drag-select pendant mode actif** : le rectangle du SelectionPanel
  s'affiche (écoute directe de l'InputManager) mais le `select_box` est ignoré
  par l'EventRouter. Non bloquant, à raffiner V2.
- **C — retargeting si l'ordre persiste mais la cible disparaît** (tuée par une
  autre unité pendant le windup) : comportement de re-ciblage à **clarifier** au
  moment du dev du refactor combat.

---

## Pointeurs

- [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) — pipeline EventRouter → Intent →
  Sequencer, horloges, conventions G.U.I.D.E.
- [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md) — `PlacementController`,
  flux de pose et construction.
- [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) — A* quinconce, claims-aware,
  `PathfindingSystem`.
- Fichiers clés : `res://ecs/default_systems.gd` / `.tscn`,
  `res://addons/gecs/lib/system_group.gd`, `res://input/event_router.gd`,
  `res://client/spawn/unit_spawn_controller.gd`, `res://shared/timer_component.gd`,
  `res://shared/timer_utils.gd`.
- **Historique (archivé, non maintenu)** : `refactor/archive/REFACTOR_SYSTEM_GROUPS.md`,
  `refactor/archive/INTEGRATION_SCENE.md`, `refactor/archive/ARCHI_TIMERS.md`.
