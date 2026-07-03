# Brouillon d'issue upstream — GodotTools v0.3.0

> Destinataire : [BlakeBukowsky/GodotTools](https://github.com/BlakeBukowsky/GodotTools)
> À ouvrir comme issue GitHub. Le format ci-dessous est prêt à coller.

---

## Titre proposé

`scene_set_property silently drops two property categories: unique_name_in_owner and exports typed by Node-derived class`

---

## Body

### Environment

- Addon version: **0.3.0** (`plugin.cfg`)
- Godot version: **4.6.2-stable**
- OS: Windows 10 (also relevant on all platforms — root cause is in GDScript dispatch / `PackedScene::pack` semantics, not OS-bound)
- MCP client: Claude Code

### Summary

Two distinct property categories are silently dropped by `scene_set_property`. Both return success (`{value: ...}`), the addon's safety net at `scene_tools.gd:128-135` doesn't fire, and on `scene_save` the property is **absent** from the resulting `.tscn` file. Agents proceed believing the wiring is in place, then debug runtime failures back to the missing assignment.

### Repro 1: `unique_name_in_owner = true`

Steps:

```text
scene_new(res://tmp/repro.tscn, root_type=Node2D, root_name=Repro)
scene_add_node(type=Node, name=Target, parent_path=".")
scene_set_property(node_path="Target", property="unique_name_in_owner", value=true)
  → tool returns: {"value": false}     ← the echoed value is already false!
scene_save
fs_read_text(res://tmp/repro.tscn)
  → no `unique_name_in_owner = true` line under Target
```

Owner is correctly set (verified via `scene_get_property("Target", "owner")` → `Node2D` aka root).

Workaround that works through the MCP today:

```text
scene_call_method(node_path="Target", method="set_unique_name_in_owner", args=[true])
  → property is set in memory AND serialized at save time
```

### Repro 2: `@export var foo: SomeNodeClass`

Script:

```gdscript
class_name ReproHolder
extends Node

@export var typed_target: Node2D
@export var path_target: NodePath
```

Steps:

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

The native Godot editor, when wiring the same export via inspector drag-drop, produces:

```
[node name="Holder" type="Node" parent="." node_paths=PackedStringArray("typed_target")]
script = ExtResource("...")
typed_target = NodePath("../PossibleTarget")
path_target = NodePath("../PossibleTarget")
```

Note the `node_paths=PackedStringArray("typed_target")` metadata on the `[node]` line — this is what `PackedScene::pack` reads at save time to know the Object-typed slot is serializable as a NodePath. Without it, the property is omitted.

No MCP-level workaround currently exists for this case. Agents resort to programmatic injection in `_ready()`, which works but bypasses the inspector-style wiring the tool advertises.

### Root cause analysis

**Bug 1 — `unique_name_in_owner`**

`scene_tools.gd::set_property` calls `node.set(property_name, coerced)`. The `unique_name_in_owner` property is registered with `PROPERTY_USAGE_NO_EDITOR`:

```cpp
ADD_PROPERTY(PropertyInfo(Variant::BOOL, "unique_name_in_owner",
    PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR),
    "set_unique_name_in_owner", "is_unique_name_in_owner");
```

Empirically, `node.set("unique_name_in_owner", true)` does **not** dispatch to `Node::set_unique_name_in_owner` in this code path (the readback immediately after returns `false`), whereas the explicit `node.set_unique_name_in_owner(true)` (reachable via `scene_call_method`) works. This may be a Godot quirk specific to NO_EDITOR-flagged properties; regardless, the addon's generic `node.set()` route is unreliable here.

**Bug 2 — exports typed by Node-derived class**

`scene_tools.gd::set_property` writes the value via `node.set(...)`, which stores it on the GDScript instance. But the `node_paths` PackedStringArray metadata on the scene's `SceneState` data — the bridge between an Object slot and its NodePath serialization — is set by Godot's editor pipelines (UndoRedoManager + EditorInterface) when wiring via inspector drag-drop. A bare `node.set()` doesn't trigger that pipeline, so `PackedScene::pack` has no record of this slot being NodePath-serializable.

### Suggested fix directions

Caveat: I haven't tested patches in your code base yet — these are the directions I'd explore.

**Bug 1 — route through explicit setter when one exists**

In `set_property`, when the property's PropertyInfo has a registered setter, prefer calling `node.call(setter_name, value)` over `node.set(name, value)`. Or special-case `unique_name_in_owner` (it's the most common pitfall). Alternatively, harden the safety net at lines 128-135 to also fire for non-OBJECT type mismatches:

```gdscript
var stored = node.get(property_name)
if stored != coerced and prop_info.type != TYPE_OBJECT:
    # primitive mismatch — likely a silently-rejected set
    return _err(-32001, "property '%s' on %s was not accepted (set silently dropped: requested %s, stored %s)" % [...])
```

This wouldn't fix Bug 1 but at least it would surface the failure to the agent instead of returning a misleading `{value: false}`.

**Bug 2 — emit the node_paths metadata**

When a property is `TYPE_OBJECT` with a `hint_string` referring to a Node-derived class, treat a NodePath-shaped string value as a Node reference and:

1. Resolve the node via `root.get_node_or_null(value)`.
2. Assign the resolved Node to the property.
3. **Also** update the scene's `SceneState` `node_paths` array for that node (this is the part missing today). The relevant API is `Node._set_property_pinned_in_scene` / `SceneState.set_node_property_paths` — the exact entry point in the editor side is via `EditorNode::get_editor_data().get_undo_redo().add_do_property` + `add_do_method` on the scene state, but a direct equivalent should be reachable through `EditorInterface.get_resource_filesystem()` / `EditorSelection`. Worth a deeper dive into how `EditorSceneTabs` wires inspector drag-drops.

A simpler-but-narrower variant: when detecting this case, write the property via NodePath setter (`node.set(name, NodePath(value))`), and use `EditorInterface.mark_scene_as_unsaved()` plus an explicit `inst.set_meta("_node_paths", existing + [name])` — though I'd need to verify Godot reads back that metadata.

### Why this matters

These two cases are the classic « `.tscn` câblage » steps in any non-trivial scene: marking nodes as accessible via `%UniqueName`, and pointing typed exports at sibling controllers. They're routinely advertised in specs as «  via MCP » and routinely silently fail today. The « scene_set_property succeeded → assume done » trap leads agents to debug runtime null-deref hours later.

Happy to test patch candidates if useful — the project these were reproduced against is a small RTS where the integration scene wires two typed-by-class controllers into an EventRouter (test_09 in [Tiny_Warriors](https://github.com/—)). The repro scenes above are also self-contained.

---

## Notes pour soumission

- L'auteur s'appelle Blake Bukowsky. Repo : https://github.com/BlakeBukowsky/GodotTools.
- Avant submit, retirer le placeholder `https://github.com/—` (mettre URL réel du projet si tu veux la communiquer) ou supprimer la mention « in Tiny_Warriors ».
- Mentionner la version exacte de l'addon vue côté projet (`plugin.cfg` v0.3.0).
