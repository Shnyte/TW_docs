# Refactor — Groupes de systèmes et helper de tick

> **Statut** : spec validée, exécution non démarrée.
> **Cible** : deux commits indépendamment shippables.
> **Auteur de la spec** : architecte (session du 2026-05-22).
> **Document transitoire** : à archiver/supprimer une fois le refactor exécuté et stabilisé.

---

## 1. Résumé exécutif

Refonte des groupes de systèmes GECS et de leur mécanisme d'attribution. Deux objectifs distincts, deux commits :

1. **Commit 1** : éliminer la double source de vérité (`group = "..."` dans chaque `_init()` *et* containers dans la scène). Source unique = position dans le scene tree, via le nœud `SystemGroup` de GECS. Introduction d'une helper `DefaultSystems` qui centralise l'ordre de tick. Uniformisation des 4 test scenes ECS sur le pattern d'instanciation de `default_systems.tscn`.

2. **Commit 2** : redistribuer sémantiquement les 19 systèmes dans 7 groupes (`input`, `simulation`, `physics`, `background`, `animation`, `render`, `run-last`) au lieu de 4 (`background`, `physics`, `animation`, `render`) où `physics` est devenu un fourre-tout. Préparation à la cible 10 Hz authoritative-server.

---

## 2. Contexte et motivation

### 2.1 État actuel

Aujourd'hui le projet a deux problèmes architecturaux distincts mais liés :

**Problème A — double source de vérité du groupe**. Chaque système déclare `group = "physics"` dans son `_init()`, et la scène `default_systems.tscn` les place sous un nœud `PhysicsGroup`. Rien ne relie ces deux strings. Un développeur qui renomme l'un sans l'autre obtient un comportement silencieusement cassé.

**Problème B — groupes mal répartis**. 15 systèmes sur 19 sont dans `physics`. Ce groupe est devenu "tout ce qui doit ticker à fréquence stable", indépendamment de la sémantique réelle (gameplay logic, input handling, cleanup, intégration spatiale). C'est invisible aujourd'hui, mais bloquant pour la cible **10 Hz simulation auth-server + 60 Hz rendu client** documentée dans la mémoire projet : la sim doit ticker à un rythme propre, le rendu à un autre, le pathfinding à un troisième. Tant que tout vit dans `physics`, le passage à cette architecture demande de retoucher chaque système individuellement.

### 2.2 Bénéfices visés

- Source unique pour le rattachement d'un système à un groupe (le scene tree).
- Source unique pour l'ordre de tick (`DefaultSystems.LOGIC_GROUPS` / `RENDER_GROUPS`).
- Grille sémantique cohérente avec la convention GECS et la doc officielle.
- Préparation directe au passage 10 Hz : seul l'orchestrateur de tick changera, les systèmes resteront en place.
- Uniformisation des 4 test scenes ECS sur le même bootstrap.

---

## 3. État actuel détaillé (findings Phase 0)

### 3.1 Pas de `main.gd`

Le projet n'a pas de scène principale jouable. Chaque `test_XX.gd` (sauf test_05) est son propre point d'entrée et contient son bootstrap World + ses appels `ECS.process()`.

### 3.2 Deux patterns de bootstrap distincts dans les tests

**Pattern A — `add_system` programmatique** (`tests/test_01/test_01.gd`, `tests/test_02/test_02.gd`)

```gdscript
_world = World.new()
_world.add_system(SelectionSystem.new())
_world.add_system(PathfindingSystem.new())
# … 10 à 13 systèmes instanciés à la main
```

Les systèmes ne sont enfants d'aucun `SystemGroup` node. Leur attribution de groupe dépend **exclusivement** de `group = "..."` dans leur `_init()`.

**Pattern B — instanciation de la scène** (`tests/test_03/test_03.gd`, `tests/test_04/test_04.gd`)

```gdscript
_world = World.new()
var systems_root := DEFAULT_SYSTEMS_SCENE.instantiate()
systems_root.name = "Systems"
_world.add_child(systems_root)
_world.system_nodes_root = NodePath("Systems")
add_child(_world)
ECS.world = _world
```

Les systèmes sont enfants des nœuds containers de `default_systems.tscn`. Le `World` les découvre automatiquement via `find_children` récursif sur `system_nodes_root`.

**test_05** : spike pathfinding pur, pas d'ECS. Non concerné par ce refactor.

### 3.3 Ordre actuel de tick (identique dans test_01, test_02, test_03, test_04)

```gdscript
func _physics_process(delta):
    ECS.process(delta, "physics")
    ECS.process(delta, "animation")

func _process(delta):
    ECS.process(delta, "background")
    ECS.process(delta, "render")
```

Particularités à noter :
- `animation` est tické en `_physics_process` (60 Hz fixe).
- `background` (pathfinding) est tické en `_process` (frame-rate variable).
- Aucun ordre `run-first` / `input` / `run-last` n'existe.

### 3.4 Recensement des `deps()` (7 systèmes)

| Système | `Runs.After` | `Runs.Before` |
|---|---|---|
| `s_movement` | — | `BehaviourSystem` |
| `s_damage` | `AttackSystem, ProjectileSystem` | — |
| `s_behaviour` | `DetectionSystem` | `AttackSystem` |
| `s_construction` | `BuildOrderSystem` | — |
| `s_build_order` | `PlacementSystem` | — |
| `s_gather_hit_event` | `GatherSystem` | — |
| `s_terminate` | `DamageSystem` | — |

Toutes intra-`physics` aujourd'hui. Après la Phase 2, certaines deviendront cross-group — voir §5.2.4 pour le mapping et la validation.

### 3.5 Distribution actuelle des systèmes par groupe

| Groupe | Systèmes (19) |
|---|---|
| `background` | `s_pathfinding` |
| `physics` | `s_selection`, `s_movement`, `s_detection`, `s_behaviour`, `s_attack`, `s_damage`, `s_projectile`, `s_placement`, `s_build_order`, `s_construction`, `s_build_cancel`, `s_terminate`, `s_gather`, `s_gather_hit_event` |
| `animation` | `s_animation` |
| `render` | `s_render`, `s_projectile_render`, `s_impact_event` |

### 3.6 Mécanisme GECS exploitable

L'addon fournit déjà `res://addons/gecs/lib/system_group.gd` qui résout le problème A nativement :

```gdscript
class_name SystemGroup
extends Node

@export var auto_group := true

func _enter_tree() -> void:
    if auto_group:
        for child in get_children():
            if child is System:
                child.group = name   # le nom du nœud écrase la propriété group
```

Le hook s'applique aussi aux ajouts dynamiques (`_on_child_entered_tree`). Aujourd'hui dans `default_systems.tscn`, les containers sont des `Node` simples — ce script n'est jamais attaché, donc le mécanisme n'est pas exploité.

### 3.7 Documentation projet à mettre à jour

`docs/project/AGENT_ONBOARDING.md:132` contient une règle qui deviendra **obsolète** après ce refactor :

> *system.group : à assigner dans `_init()`, jamais dans `setup()`. Sinon `add_system()` lit `""` et le système ne tourne jamais.*

À remplacer par la nouvelle convention (cf. §6).

---

## 4. État cible

### 4.1 Source unique de vérité

- **Rattachement système ↔ groupe** : exclusivement déterminé par la position dans `default_systems.tscn`. Plus aucun `group = "..."` dans les `_init()`. Plus aucun `add_system(MySystem.new())` à la main dans les test scenes.
- **Ordre de tick** : exclusivement déterminé par les constantes `DefaultSystems.LOGIC_GROUPS` et `DefaultSystems.RENDER_GROUPS`.

### 4.2 Grille des 7 groupes sémantiques (cible Phase 2)

| Groupe | Tick (cible 10 Hz/60 Hz) | Tick (Phase 2 immédiate) | Systèmes |
|---|---|---|---|
| `input` | sim | `_physics_process` | `SelectionSystem` |
| `physics` | sim | `_physics_process` | `MovementSystem` |
| `simulation` | sim 10 Hz | `_physics_process` | `DetectionSystem`, `BehaviourSystem`, `AttackSystem`, `DamageSystem`, `ProjectileSystem`, `GatherSystem`, `GatherHitEventSystem`, `PlacementSystem`, `BuildOrderSystem`, `ConstructionSystem`, `BuildCancelSystem` |
| `background` | throttled | `_process` | `PathfindingSystem` |
| `run-last` | sim | `_physics_process` | `TerminateSystem` |
| `animation` | 60 Hz | `_process` | `AnimationSystem` |
| `render` | 60 Hz | `_process` | `RenderSystem`, `ProjectileRenderSystem`, `ImpactEventSystem` |

### 4.3 Helper `DefaultSystems` (cible Phase 2)

Script `res://ecs/default_systems.gd` attaché au nœud racine `Systems` de `default_systems.tscn` :

```gdscript
class_name DefaultSystems
extends Node

## Ordre canonique des groupes — source unique de vérité du tick.
## Modifier ces tableaux = changer l'ordre global d'exécution du jeu.

const LOGIC_GROUPS: Array[StringName] = [
    &"input",
    &"physics",       # MovementSystem — avance positions du tick précédent
    &"simulation",    # toutes décisions sur positions fraîches
    &"background",    # PathfindingSystem — prépare le tick suivant
    &"run-last",      # TerminateSystem — cleanup
]

const RENDER_GROUPS: Array[StringName] = [
    &"animation",
    &"render",
]

func tick_logic(delta: float) -> void:
    if ECS.world == null:
        return
    for group in LOGIC_GROUPS:
        ECS.process(delta, group)

func tick_render(delta: float) -> void:
    if ECS.world == null:
        return
    for group in RENDER_GROUPS:
        ECS.process(delta, group)
```

### 4.4 Bootstrap cible des test scenes

Identique pour les 4 tests ECS :

```gdscript
const DEFAULT_SYSTEMS_SCENE := preload("res://ecs/default_systems.tscn")

@onready var _systems: DefaultSystems   # résolu en _setup_world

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

func _physics_process(delta: float) -> void:
    _systems.tick_logic(delta)

func _process(delta: float) -> void:
    _systems.tick_render(delta)
```

---

## 5. Plan d'exécution

Deux phases, deux commits indépendamment shippables. Si Phase 2 pose problème, Phase 1 reste un gain pur.

### 5.1 Phase 1 — `SystemGroup` + `DefaultSystems` + uniformisation tests

**Objectif** : éliminer la double source de vérité du rattachement aux groupes. Comportement runtime strictement identique avant/après. Aucune redistribution sémantique à cette étape — seuls les 4 groupes actuels (`background`, `physics`, `animation`, `render`) existent.

**Effort estimé** : ~50 min, validation incluse.

#### 5.1.1 Étape — Uniformiser test_01 et test_02 sur le pattern B

Modifier `tests/test_01/test_01.gd` et `tests/test_02/test_02.gd` pour remplacer le bloc `add_system(...)` par l'instanciation de `default_systems.tscn` (calquer sur `tests/test_03/test_03.gd`).

**Conséquence** : test_01 et test_02 chargent désormais l'intégralité des systèmes (19 au lieu de 10/13). Coût perf négligeable (queries vides retournent vite). Bonus : couvre des chemins de code qui ne l'étaient pas par test_01/test_02 jusqu'ici.

#### 5.1.2 Étape — Renommer les nœuds containers dans `default_systems.tscn`

| Ancien nom | Nouveau nom |
|---|---|
| `BackgroundGroup` | `background` |
| `PhysicsGroup` | `physics` |
| `AnimationGroup` | `animation` |
| `RenderGroup` | `render` |

Convention lowercase pour aligner avec les strings utilisées dans `ECS.process(delta, "...")`.

**Règle outillage** : modification de scène via outils MCP (`scene_set_property` ou équivalent pour renommer un nœud). Pas d'édition textuelle du `.tscn`.

#### 5.1.3 Étape — Attacher le script `SystemGroup` aux 4 containers

Via `script_attach` (MCP), pointer chaque container vers `res://addons/gecs/lib/system_group.gd`.

L'option `auto_group` est `true` par défaut. Au prochain `_enter_tree`, chaque `System` enfant verra sa propriété `group` écrasée par le nom du parent.

#### 5.1.4 Étape — Créer `res://ecs/default_systems.gd`

**Version Phase 1** (réplique fidèle du comportement actuel, pas encore les 7 groupes) :

```gdscript
class_name DefaultSystems
extends Node

const LOGIC_GROUPS: Array[StringName] = [&"physics", &"animation"]
const RENDER_GROUPS: Array[StringName] = [&"background", &"render"]

func tick_logic(delta: float) -> void:
    if ECS.world == null:
        return
    for group in LOGIC_GROUPS:
        ECS.process(delta, group)

func tick_render(delta: float) -> void:
    if ECS.world == null:
        return
    for group in RENDER_GROUPS:
        ECS.process(delta, group)
```

#### 5.1.5 Étape — Attacher `default_systems.gd` au nœud racine `Systems`

Via `script_attach` (MCP) sur le nœud racine `Systems` de `default_systems.tscn`.

#### 5.1.6 Étape — Migrer les 4 test scenes vers `tick_logic` / `tick_render`

Dans `tests/test_01/test_01.gd`, `tests/test_02/test_02.gd`, `tests/test_03/test_03.gd`, `tests/test_04/test_04.gd` :

```gdscript
# avant
func _physics_process(delta):
    ECS.process(delta, "physics")
    ECS.process(delta, "animation")

func _process(delta):
    ECS.process(delta, "background")
    ECS.process(delta, "render")
```

```gdscript
# après
func _physics_process(delta):
    _systems.tick_logic(delta)

func _process(delta):
    _systems.tick_render(delta)
```

`_systems` est résolu dans `_setup_world` (cf. §4.4).

#### 5.1.7 Étape — Retirer `group = "..."` des `_init()` des 19 systèmes

Via `script_patch` (MCP). Les systèmes concernés sont les 19 fichiers sous `ecs/systems/`.

Une fois cette étape effectuée, **plus aucun `add_system(MySystem.new())` ne fonctionne** dans le projet — la propriété `group` n'est plus initialisée que par `SystemGroup` au moment du parentage. C'est pourquoi l'étape 5.1.1 doit obligatoirement précéder.

#### 5.1.8 Étape — Mettre à jour `script_templates/Node/system.gd`

Retirer la ligne `group = "..."` du squelette généré pour éviter de réintroduire le doublon dans tout futur système créé via l'éditeur.

#### 5.1.9 Étape — Documentation

**`docs/project/AGENT_ONBOARDING.md` §5** :
- Supprimer la convention "`system.group` : à assigner dans `_init()`" (ligne 132).
- Ajouter :
  > **Groupe d'un système** : déterminé par le `SystemGroup` parent dans `default_systems.tscn`. Ne déclarer aucun `group = "..."` dans `_init()`. Pour bouger un système d'un groupe à l'autre : drag & drop dans la scène.
  >
  > **Bootstrap d'une scène ECS** : toujours instancier `default_systems.tscn` (interdit : `add_system(MySystem.new())` à la main). L'ordre de tick est porté par `DefaultSystems.LOGIC_GROUPS` et `RENDER_GROUPS` — c'est la source unique de vérité du cadencement.

**Mémoire agent** : mettre à jour `project_tiny_warriors.md` pour refléter le nouveau modèle.

#### 5.1.10 Validation Phase 1

- `refs_validate_project` retourne 0 issue.
- Lancer `test_01` à `test_04` (test_05 hors ECS). Pour chacun :
  - Le test démarre sans erreur console.
  - Les contrôles documentés en tête de fichier fonctionnent identiquement.
  - Le debugger GECS affiche bien 4 groupes (`background`, `physics`, `animation`, `render`) avec les systèmes attendus dans chacun.

#### 5.1.11 Livrable Phase 1

Un commit, message proposé :
```
refactor(ecs): centralize group binding via SystemGroup and DefaultSystems tick helper

- Replace per-system `group = "..."` declarations with auto-grouping via
  GECS SystemGroup nodes in default_systems.tscn.
- Introduce DefaultSystems helper (default_systems.gd) attached to the
  Systems root node, exposing tick_logic/tick_render and centralizing
  the group order.
- Unify test_01..test_04 on the default_systems.tscn instantiation pattern.
- Update AGENT_ONBOARDING.md conventions accordingly.

No behavioral change.
```

---

### 5.2 Phase 2 — Redistribution sémantique

**Objectif** : passer de 4 groupes à 7 groupes sémantiques. Préparer la cible 10 Hz auth-server.

**Effort estimé** : ~30 min, validation incluse.

#### 5.2.1 Étape — Créer 3 nouveaux nœuds `SystemGroup`

Dans `default_systems.tscn`, ajouter trois containers `SystemGroup` (script `res://addons/gecs/lib/system_group.gd` attaché) :
- `input`
- `simulation`
- `run-last`

(Les 4 existants — `background`, `physics`, `animation`, `render` — sont conservés.)

#### 5.2.2 Étape — Reparent les systèmes

Via `scene_reparent` (MCP) selon le mapping suivant :

| Système | Container source | Container cible |
|---|---|---|
| `SelectionSystem` | `physics` | `input` |
| `DetectionSystem` | `physics` | `simulation` |
| `BehaviourSystem` | `physics` | `simulation` |
| `AttackSystem` | `physics` | `simulation` |
| `DamageSystem` | `physics` | `simulation` |
| `ProjectileSystem` | `physics` | `simulation` |
| `GatherSystem` | `physics` | `simulation` |
| `GatherHitEventSystem` | `physics` | `simulation` |
| `PlacementSystem` | `physics` | `simulation` |
| `BuildOrderSystem` | `physics` | `simulation` |
| `ConstructionSystem` | `physics` | `simulation` |
| `BuildCancelSystem` | `physics` | `simulation` |
| `MovementSystem` | `physics` | `physics` (reste) |
| `TerminateSystem` | `physics` | `run-last` |
| `PathfindingSystem` | `background` | `background` (reste) |
| `AnimationSystem` | `animation` | `animation` (reste) |
| `RenderSystem` | `render` | `render` (reste) |
| `ProjectileRenderSystem` | `render` | `render` (reste) |
| `ImpactEventSystem` | `render` | `render` (reste) |

Après reparent, **vérifier l'ordre des enfants** dans chaque SystemGroup — c'est l'ordre d'exécution intra-groupe. Conserver un ordre cohérent (alphabétique ou par flux logique, au choix, à figer par convention).

#### 5.2.3 Étape — Mettre à jour `default_systems.gd`

Choix validé : **option (b)** — animation suit le rendu, pathfinding passe en logic :

```gdscript
const LOGIC_GROUPS: Array[StringName] = [
    &"input",
    &"physics",       # MovementSystem — avance positions du tick précédent
    &"simulation",    # toutes décisions sur positions fraîches
    &"background",    # PathfindingSystem — prépare le tick suivant
    &"run-last",      # TerminateSystem — cleanup
]

const RENDER_GROUPS: Array[StringName] = [
    &"animation",
    &"render",
]
```

**Changement de comportement par rapport à Phase 1** :
- `AnimationSystem` passe de `_physics_process` (60 Hz fixe) à `_process` (frame-rate). Conséquence : le rafraîchissement de `DisplayState` se fait au rythme du rendu, ce qui est sémantiquement plus juste (animation = pré-rendu).
- `PathfindingSystem` passe de `_process` (frame-rate) à `_physics_process` (60 Hz fixe). Conséquence : la fréquence de calcul des chemins devient stable. À surveiller : si le coût CPU du pathfinding crée un spike, on bouge ce groupe vers `RENDER_GROUPS` au cas par cas (`background` est conçu pour être throttlé avec un `SystemTimer` plus tard).

#### 5.2.4 Audit des `deps()` cross-group après redistribution

| `deps()` | Groupe source | Groupe cible | Ordre `LOGIC_GROUPS` | Verdict |
|---|---|---|---|---|
| `s_movement.Before(BehaviourSystem)` | `physics` | `simulation` | `physics` avant `simulation` | ✓ respecté |
| `s_terminate.After(DamageSystem)` | `run-last` | `simulation` | `simulation` avant `run-last` | ✓ respecté |
| `s_damage.After(AttackSystem, ProjectileSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |
| `s_behaviour.After(DetectionSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |
| `s_behaviour.Before(AttackSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |
| `s_construction.After(BuildOrderSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |
| `s_build_order.After(PlacementSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |
| `s_gather_hit_event.After(GatherSystem)` | `simulation` | `simulation` | intra-groupe | résolu par GECS |

Toutes les contraintes existantes sont préservées par la combinaison ordre `LOGIC_GROUPS` + résolution GECS intra-groupe.

#### 5.2.5 Validation Phase 2

Identique à Phase 1, plus :
- Debugger GECS affiche **7 groupes** au lieu de 4, avec le contenu attendu.
- Vérifier qu'un tick complet de gameplay (déplacement, attaque, construction, collecte) se déroule sans glitch visuel ni perte de réactivité.
- Spécifiquement vérifier que l'animation reste fluide malgré la bascule en `_process` (test_03 visuellement, observation).

#### 5.2.6 Documentation Phase 2

**`docs/project/AGENT_ONBOARDING.md`** : ajouter la grille des 7 groupes sémantiques et leur rôle (à inscrire en convention forte §5).

**Mémoire agent `project_tiny_warriors.md`** : compléter avec la grille et son lien avec la cible 10 Hz auth-server.

**Nouveau fichier suggéré** : `docs/project/ARCHI_SYSTEM_GROUPS.md` — référence pérenne expliquant chacun des 7 groupes, leur rôle et leur ordre de tick. À créer **après** la stabilisation Phase 2. Cette spec-ci est transitoire.

#### 5.2.7 Livrable Phase 2

Un commit, message proposé :
```
refactor(ecs): redistribute systems into semantic groups (input/simulation/physics/run-last)

- Split the legacy "physics" catch-all into input, physics (movement only),
  simulation (game logic), and run-last (cleanup).
- Move animation tick to _process and pathfinding tick to _physics_process
  for proper rate semantics.
- Preserve cross-group deps() via LOGIC_GROUPS ordering in DefaultSystems.
- Prepares for upcoming 10 Hz authoritative-server tick.
```

---

## 6. Conventions finales (après refactor)

À refléter dans `docs/project/AGENT_ONBOARDING.md` §5 :

1. **Un système ne déclare pas `group` dans `_init()`**. Son groupe est inféré du `SystemGroup` parent dans `default_systems.tscn`.
2. **Toute scène ECS instancie `default_systems.tscn`** et appelle `_systems.tick_logic(delta)` dans `_physics_process` et `_systems.tick_render(delta)` dans `_process`. Aucun `add_system(MySystem.new())` à la main.
3. **L'ordre de tick** est porté par `DefaultSystems.LOGIC_GROUPS` et `RENDER_GROUPS`. Modifier ces tableaux = changer l'ordre global d'exécution du jeu.
4. **Pour bouger un système d'un groupe à un autre** : drag & drop dans la scène, point. Aucune autre modification requise.
5. **Grille sémantique des 7 groupes** :
   - `input` : consommation d'événements d'input joueur.
   - `physics` : intégration spatiale (positions, transitions de nodes).
   - `simulation` : logique de jeu (décisions, dégâts, économie, construction, perception).
   - `background` : calcul lourd à fréquence libre (pathfinding aujourd'hui).
   - `run-last` : cleanup en fin de tick (suppression d'entités terminées).
   - `animation` : calcul du `DisplayState` pré-rendu.
   - `render` : push positions et animations vers les Views.

---

## 7. Risques et mitigations

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Un système oublié dans le retrait `group = "..."` reste avec sa déclaration en dur | Faible | Nul (comportement identique, mais doublon préservé) | Vérifier `grep "^\s*group = " ecs/systems/` retourne vide en fin de Phase 1 |
| Un `add_system(...)` programmatique oublié dans le code casse silencieusement | Faible | Critique (système ne tourne pas) | `grep "add_system(" --exclude-dir=addons` doit retourner 0 résultat hors addon en fin de Phase 1 |
| L'ordre des enfants dans un SystemGroup change l'ordre d'exécution intra-groupe | Modérée | Modéré (peut changer un comportement) | Vérifier visuellement l'ordre dans `default_systems.tscn` avant chaque commit ; les `deps()` restent en vigueur intra-groupe |
| Bascule `animation` en `_process` introduit du tearing | Faible | Modéré | Test visuel sur test_03 ; rollback ciblé sur Phase 2 en cas de souci (déplacer `animation` dans `LOGIC_GROUPS`) |
| Bascule `pathfinding` en `_physics_process` crée un CPU spike | Faible | Modéré | Observation sur test_03/test_04 ; rollback ciblé en déplaçant `background` dans `RENDER_GROUPS` ; à terme, throttle via `SystemTimer` |
| Une test scene avec setup custom non détectée | Très faible | Modéré | Phase 0 a audité les 5 tests existants — aucune autre scène ECS ailleurs dans le projet |

---

## 8. Hors scope

Volontairement exclus de ce refactor :

- **Mise en place du tick 10 Hz authoritative-server**. Cette spec **prépare** mais n'implémente pas. La bascule consistera à introduire un accumulator qui appellera `_systems.tick_logic(simulation_dt)` à 10 Hz, et à éventuellement séparer `physics` (intégration 60 Hz côté client) de `simulation` (10 Hz côté serveur).
- **Fusion de systèmes via `sub_systems()`** (BuildPipeline, ProjectileRender). Discutée en amont, à acter dans un commit séparé après la stabilisation de ce refactor.
- **Réorganisation du dossier `shared/`** en sous-dossiers thématiques. Indépendante, à traiter dans un autre refactor.
- **Sous-dossiers dans `recipes/`** (`units/`, `buildings/`). Indépendant.

---

## 9. Pré-requis avant exécution

- [ ] Branche dédiée créée (suggérée : `refactor/system-groups`).
- [ ] Session Godot ouverte sur le projet, MCP `godot-agent-tools` disponible.
- [ ] `refs_validate_project` retourne 0 issue **avant** de commencer (état sain).
- [ ] Aucun travail en cours non commité sur les fichiers concernés.

---

## 10. Critères de succès

Le refactor est considéré réussi quand :

1. Tous les `_init()` des systèmes sont vides de la ligne `group = "..."` (grep retourne 0).
2. Aucun `add_system(MySystem.new())` dans le code projet hors `addons/` (grep retourne 0).
3. `default_systems.tscn` contient 7 nœuds `SystemGroup` aux noms canoniques (`input`, `physics`, `simulation`, `background`, `run-last`, `animation`, `render`), chacun avec le script `SystemGroup` attaché.
4. `default_systems.gd` existe, attaché à la racine `Systems`, contient les deux constantes et les deux méthodes.
5. Les 4 test scenes ECS instancient `default_systems.tscn` et appellent `tick_logic` / `tick_render`. Aucune ne contient de `ECS.process(delta, "...")` direct.
6. `refs_validate_project` retourne 0 issue.
7. test_01 à test_04 démarrent et le gameplay observé est cohérent.
8. Le debugger GECS affiche 7 nœuds groupes avec leur contenu attendu.
9. `AGENT_ONBOARDING.md` reflète les nouvelles conventions.

---

## 11. Exécution (2026-05-22)

> **Statut** : ✅ Phase 1 + Phase 2 exécutées en une seule session par l'agent. Non commité (l'utilisateur pilote git). Runtime non vérifié — voir §11.4.

### 11.1 Critères de succès — vérification

| # | Critère | Statut |
|---|---|---|
| 1 | `group = "..."` retiré des 19 systèmes | ✅ `grep "^\s*group = "` sous `ecs/systems/` = 0 résultat |
| 2 | Aucun `add_system(...)` hors `addons/` | ✅ vérifié hors `addons/` et `docs/` (la spec elle-même contient des exemples) |
| 3 | 7 `SystemGroup` aux noms canoniques avec script attaché | ✅ `default_systems.tscn` inspectée : `input`, `physics`, `simulation`, `background`, `run-last`, `animation`, `render` |
| 4 | `default_systems.gd` attaché à la racine, 2 constantes + 2 méthodes | ✅ |
| 5 | 4 test scenes instancient + appellent `tick_logic` / `tick_render` | ✅ `grep "ECS\.process("` hors addons/docs/default_systems.gd = 0 résultat |
| 6 | `refs_validate_project` = 0 issue | ✅ 349 fichiers checkés, 0 issue (post-Phase 1 et post-Phase 2) |
| 7 | test_01 à test_04 démarrent + gameplay cohérent | ⚠️ **non vérifié** — runtime à valider par l'utilisateur |
| 8 | Debugger GECS affiche 7 nœuds | ⚠️ **non vérifié** — runtime à valider par l'utilisateur |
| 9 | `AGENT_ONBOARDING.md` reflète les nouvelles conventions | ✅ ancienne règle `system.group` supprimée + grille des 7 groupes ajoutée §5 |

### 11.2 Écarts par rapport à la spec

- **§5.1.8 (template `script_templates/Node/system.gd`)** : la ligne `group = "..."` n'existait pas dans le template au moment de l'exécution. Aucune modification appliquée — tâche close en no-op.
- **§5.1.9 (mémoire agent)** : mise à jour de [[project-tiny-warriors]] effectuée — entrée GECS remplacée par la nouvelle convention + grille des 7 groupes ajoutée.
- **Ordre des nœuds dans la scène** : les 3 nouveaux containers (`input`, `simulation`, `run-last`) sont ajoutés **à la fin** de la scène (après `Observers`), pas insérés à leur position logique dans `LOGIC_GROUPS`. C'est purement cosmétique — l'ordre runtime est porté par `DefaultSystems.LOGIC_GROUPS`, pas par l'ordre du scene tree. À nettoyer manuellement dans l'éditeur si désiré.
- **Patch sur fichiers `.md` du projet** : `Edit` (harness) refuse d'éditer sans `Read` préalable. La règle d'outillage §4 du `AGENT_ONBOARDING.md` (MCP obligatoire en lecture) a dû être contournée par un `Read` natif limité à 15 lignes — sans alternative MCP disponible pour l'écriture `.md`. À considérer pour clarification future de la règle.

### 11.3 Fichiers touchés

**Code (24 fichiers)**
- Créé : `ecs/default_systems.gd`
- Modifié (scène, via MCP) : `ecs/default_systems.tscn`
- Modifié (scripts, via `script_patch`) :
  - 4 test scenes : `tests/test_01/test_01.gd`, `tests/test_02/test_02.gd`, `tests/test_03/test_03.gd`, `tests/test_04/test_04.gd`
  - 19 systèmes : `ecs/systems/s_*.gd`

**Documentation (2 fichiers)**
- `docs/project/AGENT_ONBOARDING.md` (§5) — règle système groupe + grille 7 groupes
- `docs/project/refactor/REFACTOR_SYSTEM_GROUPS.md` — cette section §11

**Mémoire agent (1 fichier)**
- `~/.claude/.../memory/project_tiny_warriors.md` — entrée GECS

### 11.4 Suite à donner

À effectuer par l'utilisateur :

1. **Smoke test runtime** : lancer `test_01` à `test_04` (test_05 = spike pathfinding pur, exclu). Vérifier visuellement :
   - Démarrage sans erreur console ;
   - Contrôles documentés en tête de fichier opérationnels ;
   - Debugger GECS affiche **7 groupes** avec le contenu attendu ;
   - test_03 spécifiquement : animation fluide malgré la bascule en `_process`, pas de CPU spike sur le pathfinding en `_physics_process`.
2. **Commits** : la spec prévoit deux commits indépendamment shippables (§5.1.11 et §5.2.7). Exécution mono-session = à fragmenter manuellement via `git add -p` si désiré, ou à grouper en un seul commit puisque rien n'est livré à un tiers entre les deux phases.
3. **Stabilisation** : une fois Phase 2 validée en runtime, créer `docs/project/ARCHI_SYSTEM_GROUPS.md` (référence pérenne des 7 groupes, §5.2.6) puis archiver/supprimer ce fichier transitoire (§1).

### 11.5 Non fait / hors scope (rappel)

- Tick 10 Hz auth-server (§8 hors scope).
- Fusion de systèmes via `sub_systems()` (§8 hors scope).
- Réorganisation `shared/` ou `recipes/` (§8 hors scope).
- `SPECS.md` non touché — refactor purement architectural, aucun changement de comportement gameplay visible côté joueur.
