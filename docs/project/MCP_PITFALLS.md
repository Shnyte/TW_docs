# Pièges connus du MCP `godot-agent-tools`

> Référence technique sur les opérations qui **échouent silencieusement** via
> certains outils du MCP `godot-agent-tools` (Blake Bukowsky / GodotTools v0.3.0,
> embarqué sous `res://addons/agent_tools/`), accompagnée du contournement
> officiel pour chaque cas.
>
> Pointé depuis `AGENT_ONBOARDING.md §4` (outillage). À consulter dès qu'un
> appel MCP « semble réussir mais n'écrit rien dans le `.tscn` ».

---

## 1. Contexte

Les addons sous `res://addons/` sont **read-only** dans le projet (cf.
`AGENT_ONBOARDING.md §4`). Toute modification locale serait écrasée à la
prochaine MAJ. Donc :

- Les bugs constatés ne sont **pas patchés en local**.
- Le contournement officiel est documenté ici et appliqué via le MCP existant.
- Un brouillon d'issue upstream (prêt à soumettre) est conservé en
  [annexe de cette page](#annexe-issue-upstream) pour remontée à l'auteur.

Constat empirique : `scene_set_property` réussit silencieusement (retour `ok`)
mais la valeur n'est pas écrite au `.tscn` sur deux familles de propriétés.
Reproduit le 2026-05-27 sur Godot 4.6.2 / addon v0.3.0.

---

## 2. Bug 1 — `unique_name_in_owner` silencieusement rejeté

### 2.1 Symptôme

```
scene_set_property(node_path="X", property="unique_name_in_owner", value=true)
→ retour: {value: false}  # déjà l'aveu : la valeur lue immédiatement après est false
scene_save → succès
fs_read_text(.tscn) → aucune ligne `unique_name_in_owner = true` sur X
```

### 2.2 Repro minimal

```text
scene_new(res://tmp/repro.tscn, Node2D Root)
scene_add_node(Node, name=Target, parent_path=".")
scene_get_property(Target, "owner") → Object Node2D (= Root, OK : owner posé)
scene_set_property(Target, "unique_name_in_owner", true)
  → returns {value: false}  (silently dropped)
scene_save → .tscn n'a pas le flag
```

### 2.3 Cause

`scene_set_property` route via `node.set("unique_name_in_owner", true)`. La
propriété `unique_name_in_owner` est exposée côté C++ avec
`PROPERTY_USAGE_NO_EDITOR` (visible uniquement via le SceneTree dock UI, pas
l'inspecteur). Le routage générique `set()` ne dispatche **pas** vers le
setter typé `Node::set_unique_name_in_owner`, contrairement à un appel direct.

Effet : la valeur n'est jamais réellement appliquée, la lecture suivante
retourne `false`, et le scene_save ne sérialise pas la propriété (valeur =
default).

La safety net de `scene_set_property` (cf. `addons/agent_tools/tools/scene_tools.gd`
lignes 128-135) ne détecte pas ce drop : son check `stored == null && type
== TYPE_OBJECT` ne couvre que le cas Resource-typed. Les divergences
`coerced != stored` sur des TYPE_BOOL / TYPE_INT / etc. ne sont pas
remontées.

### 2.4 Contournement officiel

```text
scene_call_method(Target, "set_unique_name_in_owner", [true])
```

Confirmé : la valeur est posée en mémoire **et** sérialisée au scene_save
(`unique_name_in_owner = true` apparaît dans le `.tscn`).

**Règle agent** : pour `unique_name_in_owner = true` sur un nœud via MCP,
**toujours passer par `scene_call_method`**, jamais `scene_set_property`.

---

## 3. Bug 2 — Exports `@export var foo: SomeNodeClass` non sérialisés

### 3.1 Symptôme

```
# script : @export var typed_target: Node2D
scene_set_property(Holder, "typed_target", "../OtherNode")
  → returns {value: "../OtherNode"}  (in-memory OK)
scene_get_property(Holder, "typed_target")
  → {type: "Object", value: "../OtherNode"}  (lecture confirme)
scene_save → .tscn n'a aucune ligne `typed_target = ...`
```

Pendant ce temps, sur le même Holder, une propriété typée `NodePath`
(`@export var path_target: NodePath`) **est** persistée correctement.

### 3.2 Repro minimal

Script `holder.gd` :

```gdscript
class_name MCPReproHolder
extends Node

@export var typed_target: Node2D
@export var path_target: NodePath
```

Scène :

```text
scene_new(res://tmp/repro.tscn, Node2D Root)
scene_add_node(Node, name=Holder, parent_path=".")
scene_add_node(Node2D, name=PossibleTarget, parent_path=".")
script_attach(Holder, res://tmp/holder.gd)
scene_set_property(Holder, "typed_target", "../PossibleTarget")
scene_set_property(Holder, "path_target", "../PossibleTarget")
scene_save
fs_read_text(.tscn)
  → path_target = NodePath("../PossibleTarget")   ← OK
  → (aucune ligne typed_target)                    ← DROP silencieux
```

### 3.3 Cause

Pour `@export var foo: SomeNodeClass` (typé par une classe-Node, custom ou
built-in), le format `.tscn` exige **deux** choses sur la ligne `[node]` du
nœud porteur :

1. Une métadonnée `node_paths=PackedStringArray("foo")` qui signale à
   `PackedScene::pack` que cette propriété est une référence Object résolue
   au runtime via un NodePath.
2. La ligne de propriété `foo = NodePath("...")`.

Exemple correct (généré par l'éditeur Godot natif) :

```
[node name="EventRouter" type="Node" parent="Control" node_paths=PackedStringArray("input_manager")]
script = ExtResource("...")
input_manager = NodePath("../InputManager")
```

`scene_set_property("foo", "...")` fait `node.set("foo", "...")` :

- En mémoire, Godot stocke la valeur (lue back par `scene_get_property`).
- Mais **la métadonnée `node_paths` sur le nœud n'est pas posée**. Cette
  métadonnée n'est pas une propriété script — elle est gérée par les
  pipelines d'édition (UndoRedo + EditorInterface) lors d'un drag-drop de
  nœud dans l'inspecteur.
- À `scene_save`, `PackedScene::pack` n'a pas connaissance que cette
  propriété doit être sérialisée comme NodePath. Elle est omise.

### 3.4 Contournement officiel

**Aucun contournement MCP propre n'existe à ce jour.** Le câblage doit se
faire **programmatiquement dans `_ready()`** du script de scène :

```gdscript
@onready var _event_router: EventRouter = %EventRouter
@onready var _placement_controller: PlacementController = %PlacementController
@onready var _unit_spawn_controller: UnitSpawnController = %UnitSpawnController

func _setup_controllers() -> void:
    # Injection programmatique : les exports typés par classe-Node ne sont
    # pas câblables via le MCP (cf. docs/project/MCP_PITFALLS.md §3).
    _event_router.placement_controller = _placement_controller
    _event_router.unit_spawn_controller = _unit_spawn_controller
```

**Règle agent** : si une étape de spec dit « pointer l'export `X` (typé par
classe-Node) vers le nœud `Y` via la `.tscn` », **traduire en injection
programmatique** dans `_ready()` ou équivalent. Le contrat reste équivalent
tant que les exports sont nullables (régression-safe).

**Alternatives non retenues** :

- Édition manuelle du `.tscn` dans Godot Editor (drag-drop dans l'inspecteur,
  puis save). Marche mais sort du périmètre MCP, et le diff ne sera pas
  reproductible par l'agent.
- Patcher l'addon localement pour poser le `node_paths` metadata. Interdit
  par `AGENT_ONBOARDING.md §4` (addons read-only).

---

## 4. Pourquoi pas patcher l'addon en local

Cf. `feedback_no_addon_modification` en mémoire auto et
`AGENT_ONBOARDING.md §4`. Toute correction sous `res://addons/agent_tools/`
serait écrasée à la prochaine MAJ. La remédiation propre est :

1. **Pour le projet** : utiliser les contournements documentés ci-dessus
   (`scene_call_method` pour `unique_name_in_owner`, injection
   programmatique pour les exports typés).
2. **Pour la communauté** : remonter à l'auteur via une issue GitHub —
   brouillon prêt en [annexe](#annexe-issue-upstream).

---

## 5. Récap rapide (table de référence)

| Cas | `scene_set_property` | Contournement |
|---|---|---|
| Propriétés primitives (bool, int, float, String, Vector*, Color…) | ✓ marche | — |
| NodePath | ✓ marche | — |
| Resource (Resource-typed export) | ✓ marche (auto-load depuis `res://`/`uid://`) | — |
| `unique_name_in_owner` | ✗ silencieusement rejeté | `scene_call_method("set_unique_name_in_owner", [true])` |
| `@export var foo: NodeClass` | ✗ stocké en mémoire mais non sérialisé au save | Injection programmatique dans `_ready()` |

---

## 6. Détection préventive

Au moindre doute après un appel `scene_set_property`, **vérifier** :

1. `scene_get_property` immédiat : si la valeur lue ≠ celle écrite → drop
   silencieux. Basculer sur contournement.
2. `scene_save` puis `fs_read_text` du `.tscn` : si la ligne attendue est
   absente → drop à la sérialisation (cas 2 ci-dessus, où le get peut
   pourtant retourner la valeur en mémoire). Basculer sur injection
   programmatique.

L'étape (2) est la **seule** qui couvre le bug 2, car le get-après-set
trompe l'agent. Suite à un câblage critique via MCP, valider par lecture
du `.tscn` reste une bonne hygiène.

---

## 7. Annexe — brouillon d'issue upstream {#annexe-issue-upstream}

Brouillon prêt à coller comme issue GitHub sur
[BlakeBukowsky/GodotTools](https://github.com/BlakeBukowsky/GodotTools)
(addon v0.3.0). Reprend les deux mêmes bugs avec repros et analyse de cause
racine, rédigé en anglais pour l'upstream.

!!! info "Avant soumission"
    Renseigner la version exacte de l'addon (`plugin.cfg` v0.3.0), et retirer ou
    remplacer tout placeholder d'URL de projet dans le corps ci-dessous.

??? note "Corps de l'issue (anglais, prêt à coller)"

    **Title** — `scene_set_property silently drops two property categories: unique_name_in_owner and exports typed by Node-derived class`

    ### Environment

    - Addon version: **0.3.0** (`plugin.cfg`)
    - Godot version: **4.6.2-stable**
    - OS: Windows 10 (also relevant on all platforms — root cause is in GDScript dispatch / `PackedScene::pack` semantics, not OS-bound)
    - MCP client: Claude Code

    ### Summary

    Two distinct property categories are silently dropped by `scene_set_property`. Both return success (`{value: ...}`), the addon's safety net at `scene_tools.gd:128-135` doesn't fire, and on `scene_save` the property is **absent** from the resulting `.tscn` file. Agents proceed believing the wiring is in place, then debug runtime failures back to the missing assignment.

    ### Repro 1: `unique_name_in_owner = true`

    ```text
    scene_new(res://tmp/repro.tscn, root_type=Node2D, root_name=Repro)
    scene_add_node(type=Node, name=Target, parent_path=".")
    scene_set_property(node_path="Target", property="unique_name_in_owner", value=true)
      → tool returns: {"value": false}     ← the echoed value is already false!
    scene_save
    fs_read_text(res://tmp/repro.tscn)
      → no `unique_name_in_owner = true` line under Target
    ```

    Owner is correctly set (verified via `scene_get_property("Target", "owner")` → `Node2D` aka root). Workaround through the MCP today:

    ```text
    scene_call_method(node_path="Target", method="set_unique_name_in_owner", args=[true])
      → property is set in memory AND serialized at save time
    ```

    ### Repro 2: `@export var foo: SomeNodeClass`

    ```gdscript
    class_name ReproHolder
    extends Node

    @export var typed_target: Node2D
    @export var path_target: NodePath
    ```

    ```text
    scene_new(res://tmp/repro2.tscn, root_type=Node2D)
    scene_add_node(Node, name=Holder, parent_path=".")
    scene_add_node(Node2D, name=PossibleTarget, parent_path=".")
    script_attach(Holder, res://tmp/holder.gd)
    scene_set_property(Holder, "typed_target", "../PossibleTarget")  → returns ok
    scene_set_property(Holder, "path_target", "../PossibleTarget")   → returns ok
    scene_get_property(Holder, "typed_target")
      → {type: "Object", value: "../PossibleTarget"}   ← appears to be set in memory
    scene_save
    fs_read_text(res://tmp/repro2.tscn)
      → path_target = NodePath("../PossibleTarget")   ← serialized correctly
      → no `typed_target = ...` line                  ← silently dropped on save
    ```

    The native Godot editor, wiring the same export via inspector drag-drop, produces a `node_paths=PackedStringArray("typed_target")` metadata on the `[node]` line — this is what `PackedScene::pack` reads at save time to know the Object-typed slot is serializable as a NodePath. Without it, the property is omitted. No MCP-level workaround currently exists for this case; agents resort to programmatic injection in `_ready()`.

    ### Root cause analysis

    **Bug 1 — `unique_name_in_owner`** — `scene_tools.gd::set_property` calls `node.set(property_name, coerced)`. The property is registered with `PROPERTY_USAGE_NO_EDITOR`; empirically `node.set("unique_name_in_owner", true)` does not dispatch to `Node::set_unique_name_in_owner` (readback returns `false`), whereas the explicit setter (reachable via `scene_call_method`) works.

    **Bug 2 — exports typed by Node-derived class** — `node.set(...)` stores the value on the GDScript instance, but the `node_paths` PackedStringArray metadata on the scene's `SceneState` (the bridge between an Object slot and its NodePath serialization) is set by Godot's editor pipelines when wiring via inspector drag-drop. A bare `node.set()` doesn't trigger that pipeline, so `PackedScene::pack` has no record of the slot being NodePath-serializable.

    ### Suggested fix directions

    - **Bug 1**: in `set_property`, when the property's PropertyInfo has a registered setter, prefer `node.call(setter_name, value)` over `node.set(name, value)`; and/or harden the safety net (lines 128-135) to also fire on non-OBJECT type mismatches so the failure surfaces instead of returning a misleading `{value: false}`.
    - **Bug 2**: when a property is `TYPE_OBJECT` with a `hint_string` referring to a Node-derived class, resolve the node, assign it, **and** update the scene's `SceneState` `node_paths` array for that node (the missing part today).

    ### Why this matters

    These two cases are the classic `.tscn` wiring steps in any non-trivial scene: marking nodes accessible via `%UniqueName`, and pointing typed exports at sibling controllers. They're routinely advertised in specs as « via MCP » and routinely fail silently today.
