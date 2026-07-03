# Refactor — MapManager hors autoload

> **Statut** : exécuté le 2026-05-24, smoke runtime des 4 tests validé par l'utilisateur. En attente de stabilisation runtime avant archivage (cf. §12 et §13).
> **Cible** : un commit unique (aucune étape n'est livrable seule — l'autoload doit disparaître en même temps que sa façade de remplacement arrive).
> **Auteur de la spec** : architecte (session du 2026-05-24).
> **Document transitoire** : à archiver/supprimer après stabilisation, et à fondre dans `ARCHITECTURE.md §3.1` (l'API publique de la façade y devient la référence pérenne).

---

## 1. Résumé exécutif

`MapManager` est actuellement autoload — donc chargé au démarrage du process, présent même dans des contextes où il n'a rien à faire (menu principal, écrans de paramètres, futurs lobby). Sortir de l'autoload pour ne charger l'état spatial que pendant une partie.

**Approche retenue** : façade statique (`class_name MapManager extends Object`) qui délègue à une instance runtime (`class_name MapManagerCore extends RefCounted`) installée par la scène de jeu via `MapManager.install(layer)` et libérée par `MapManager.dispose()` au teardown. Les ~45 call sites existants restent **inchangés** : ils continuent d'écrire `MapManager.find_path_ids(...)` et `MapManager.graph.node_position(id)` exactement comme aujourd'hui.

---

## 2. Contexte et motivation

### 2.1 Problème

`MapManager` (`res://map/map_manager.gd`, `extends Node`) est déclaré autoload dans `project.godot:23`. Conséquences :

- Le script et son `PathfinderGraph` (vide) sont instanciés au boot du process, qu'on lance le jeu ou un menu.
- L'autoload force le pattern `MapManager.build_from_tilemaplayers(layer)` après-coup, sans signal clair que tout call site qui s'exécuterait avant cet appel utiliserait un graphe vide.
- À terme (architecture menu/lobby/partie/écran fin de partie), l'autoload deviendra du poids mort permanent en mémoire dans 3 contextes sur 4.

### 2.2 Pourquoi la façade statique

Trois options ont été comparées :

| Option | Diff aux call sites | Lifecycle | Verdict |
|---|---|---|---|
| **A — Façade statique + core RefCounted** (retenue) | 0 site touché | Lié à la scène de jeu via install/dispose | Optimal pour la cible mono-partie-par-process |
| **B — Service locator sur `ECS.world`** | ~45 sites réécrits en `ECS.world.map_manager.xxx` | Lié au World GECS | Lourd, et `ECS.world` reste un global muable de toute façon |
| **C — Lazy autoload** (no-op tant que `build` pas appelé) | 0 site touché | Inchangé | Rejeté — l'autoload subsiste, contraire à l'objectif |

Le seul cas où B serait préférable : **plusieurs parties simultanées dans le même process** (tests parallèles, serveur multi-match). Hors scope aujourd'hui — à acter avant le branchement réseau si pertinent (cf. §10).

### 2.3 Pourquoi `extends Object` et non `RefCounted` pour la façade

La façade n'est **jamais instanciée** — elle est un pur namespace de méthodes statiques + champs statiques. `extends Object` matérialise cette intention : tout `MapManager.new()` accidentel produit une instance non-managée (leak immédiat visible). À l'inverse, `RefCounted` rendrait l'instanciation accidentelle silencieuse.

---

## 3. Validation préalable

Le pattern `class_name extends Object` + `static var` réassignable + référence sur RefCounted nested a été validé empiriquement sur Godot 4.6.2-stable via le probe `tests/test_06/` (6 phases vertes, dont libération RefCounted après `dispose()` et persistance inter-scènes confirmée). Sortie de référence :

```
[test_06] phase 1 (état initial null): ✓
[test_06] phase 2 (install + délégation): ✓
[test_06] phase 3 (RefCounted libéré après dispose): ✓
[test_06] phase 4 (réinstall = nouvelle instance): ✓
[probe_menu] phase 5 (static var persiste entre scènes): ✓  [piège confirmé]
[probe_menu] phase 6 (dispose libère le core précédent): ✓
[probe_menu] all phases passed
```

Le probe est supprimable d'un seul `rm -rf tests/test_06/` après exécution du refactor (aucun couplage ailleurs).

---

## 4. État actuel détaillé

### 4.1 Surface des call sites

`MapManager.xxx` apparaît à **~45 sites dans 17 fichiers**, sous deux formes lexicales :

- **Méthode** : `MapManager.find_path_ids(...)`, `claim_node`, `release_*`, `find_best_node`, `world_to_cell`, `cell_to_world_center`, `is_node_free`, `entity_at_node`, `iter_occupied_nodes`, `claim_footprint`, `is_footprint_free`, `claim_cell_block`, `claim_quadrants`, `release_*`.
- **Champ** : `MapManager.graph.node_position(id)`, `graph.node_cell(id)`, `graph.closest_node_id(world)`, `graph.cell_node_ids(cell)`, `graph.has_node(id)`, `graph.is_node_disabled(id)`.

Répartition :

| Zone | Fichiers |
|---|---|
| Systèmes ECS (11) | `s_pathfinding`, `s_movement`, `s_terminate`, `s_placement`, `s_detection`, `s_behaviour`, `s_attack`, `s_gather`, `s_gather_hit_event`, `s_build_order`, `s_build_cancel` |
| Observers (1) | `o_projectile_arrival` |
| Helpers globaux (4) | `node_query`, `unit_factory`, `ecs_helpers`, `debug_renderer` |
| Pipeline d'entrée (2) | `event_router`, `sequencer` |
| Recettes (1) | `unit_recipe` |
| Bootstraps tests (4) | `test_01`, `test_02`, `test_03`, `test_04` |
| Commentaires/doc (résiduels) | `c_path`, `c_move_order`, `c_grid_node`, `c_gather_hit_event`, `c_building_cancel_request`, `constants` |

Tous ces sites continueront de fonctionner **à l'identique** après la migration grâce à la façade statique.

### 4.2 Lifecycle actuel

- **Boot process** : Godot instancie l'autoload `MapManager` (Node) avec un `PathfinderGraph` vide.
- **Démarrage de scène test** : appel à `MapManager.build_from_tilemaplayers(layer)` qui peuple le graphe et clear `_occupied_nodes`.
- **Sortie de scène** : aucun cleanup — l'autoload survit, graphe et occupation persistent jusqu'au prochain `build_from_tilemaplayers`.
- **Quit process** : Godot libère l'autoload.

Le fait que `_occupied_nodes.clear()` au début de `build_from_tilemaplayers` couvre **involontairement** le cas "rebuild" — mais aucun garde-fou n'existe pour le cas "lecture avant build" (graphe vide, occupation vide).

---

## 5. État cible

### 5.1 Topologie

```
res://map/
├── map_manager.gd        (réécrit)  class_name MapManager     extends Object       — façade statique
└── map_manager_core.gd   (nouveau)  class_name MapManagerCore extends RefCounted   — logique
```

`project.godot` : entrée autoload `MapManager=...` supprimée.

### 5.2 API publique de la façade `MapManager`

```gdscript
class_name MapManager
extends Object

# ── État ──────────────────────────────────────────────────────────────────
static var _current: MapManagerCore = null
static var graph: PathfinderGraph = null   # alias publique de _current.graph

# ── Lifecycle ─────────────────────────────────────────────────────────────
static func install(layer: TileMapLayer) -> void
static func dispose() -> void
static func is_installed() -> bool

# ── Délégation (signatures identiques à l'API actuelle de map_manager.gd) ─
static func find_path_ids(from_world: Vector2, to_world: Vector2) -> PackedInt64Array
static func claim_node(id: int, entity: Entity) -> bool
static func release_node(id: int) -> void
static func entity_at_node(id: int) -> Entity
static func is_node_free(id: int) -> bool
static func claim_cell_block(cell: Vector2i, entity: Entity) -> bool
static func release_cell_block(cell: Vector2i) -> void
static func claim_quadrants(cell: Vector2i, entity: Entity) -> bool
static func release_quadrants(cell: Vector2i) -> void
static func is_footprint_free(cells: Array[Vector2i]) -> bool
static func claim_footprint(cells: Array[Vector2i]) -> bool
static func release_footprint(cells: Array[Vector2i]) -> void
static func find_best_node(filter: Callable, scorer: Callable, center_cell: Vector2i, radius_cells: int) -> int
static func world_to_cell(pos: Vector2) -> Vector2i
static func cell_to_world_center(cell: Vector2i) -> Vector2
static func iter_occupied_nodes() -> Array
```

Chaque méthode déléguée a la forme :
```gdscript
static func find_path_ids(from_world: Vector2, to_world: Vector2) -> PackedInt64Array:
	return _current.find_path_ids(from_world, to_world)
```

Garde-fou recommandé en tête de chaque délégation (sauf hot path mesuré) :
```gdscript
if _current == null:
	push_error("MapManager.find_path_ids: not installed — appeler MapManager.install(layer) au démarrage de la scène de jeu")
	return PackedInt64Array()
```

### 5.3 Lifecycle install/dispose

```gdscript
# Scène de jeu (test_01..04, future Game.gd)
func _ready() -> void:
	MapManager.install($TileMapLayer)
	_setup_world()
	# (optionnel test_03) $PathfinderOverlay.pathfinder = MapManager.graph
	_setup_event_entity()

func _exit_tree() -> void:
	MapManager.dispose()
```

Ordre garanti par Godot : `_exit_tree` du root est appelé **après** celui de ses enfants. Au moment où `dispose()` s'exécute, World et systèmes ECS sont déjà sortis du tree — aucun system ne lira `MapManager` après `dispose()`.

### 5.4 `MapManagerCore`

Reprend **tel quel** le contenu actuel de `map_manager.gd`, avec deux changements :

1. `extends Node` → `extends RefCounted` (aucune méthode Node-spécifique utilisée : pas de `_ready`, pas de `_process`, pas de signal, pas de `add_child`).
2. `class_name MapManagerCore` ajouté.

Le reste — `graph: PathfinderGraph`, `_occupied_nodes: Dictionary`, et l'ensemble des méthodes — est strictement identique. Le passage `extends Node → extends RefCounted` est mécanique.

---

## 6. Plan d'exécution

### 6.1 Étape 1 — Créer `map_manager_core.gd`

Nouveau fichier `res://map/map_manager_core.gd` via `script_create` :
```
class_name MapManagerCore
extends RefCounted
```

Puis `script_patch full_source` pour y copier l'intégralité du contenu actuel de `map_manager.gd` (toutes les méthodes, `var graph`, `var _reference_layer`, `var _occupied_nodes`, les commentaires de tête réadaptés). Adapter le commentaire de tête pour refléter "instance runtime, plus autoload — voir façade MapManager".

### 6.2 Étape 2 — Réécrire `map_manager.gd` en façade statique

`script_patch full_source` sur `res://map/map_manager.gd` avec le contenu de §5.2. Vérifier que :

- Chaque méthode publique actuelle de `MapManagerCore` a un pendant statique sur `MapManager`.
- `static var graph` est mise à jour dans `install()` et `dispose()`.
- `install()` n'écrase pas silencieusement une installation existante — `push_warning` + `dispose()` implicite (comportement du probe).

### 6.3 Étape 3 — Retirer l'autoload

Édition de `res://project.godot` : supprimer la ligne `MapManager="*uid://cs8l8vg8y63vw"` dans la section `[autoload]`.

**Règle d'outillage** : `project.godot` est un fichier de config plat, pas un `.tres`/`.tscn` — `Edit` natif est acceptable (cf. AGENT_ONBOARDING §4 : "Edit/Write standard" pour autres fichiers).

### 6.4 Étape 4 — Migrer les 4 scènes de test

Pour chacun de `tests/test_01/test_01.gd`, `test_02.gd`, `test_03.gd`, `test_04.gd` :

1. Renommer `MapManager.build_from_tilemaplayers(tile_map_layer)` → `MapManager.install(tile_map_layer)`.
2. Ajouter (ou compléter) une fonction `_exit_tree` :
   ```gdscript
   func _exit_tree() -> void:
       MapManager.dispose()
   ```

Sites concernés (4) : `test_01.gd:50`, `test_02.gd:62`, `test_03.gd:65`, `test_04.gd:68`.

### 6.5 Étape 5 — (optionnel) Wirer `PathfinderOverlay` dans test_03

`test_03.tscn` contient un nœud `PathfinderOverlay` mais aucun code de test_03 ne lui assigne de `pathfinder` — l'overlay est en place mais inactif (early-return sur `pathfinder == null`). Profiter du refactor pour l'activer :

```gdscript
# dans test_03._setup_map(), après MapManager.install(...)
($PathfinderOverlay as PathfinderOverlay).pathfinder = MapManager.graph
```

Strictement indépendant du refactor — à inclure si le diff reste lisible, sinon laisser en tâche de suivi.

### 6.6 Étape 6 — Documentation et mémoire

#### 6.6.1 `docs/project/ARCHITECTURE.md` §3.1

- Retirer la mention "(autoload)" après "`MapManager`".
- Remplacer la phrase d'intro par : "Façade statique (`class_name MapManager extends Object`) déléguant à une instance runtime `MapManagerCore` (RefCounted) installée par la scène de jeu via `MapManager.install(layer)` et libérée via `MapManager.dispose()` au teardown."
- Ajouter en tête de la liste d'API : `MapManager.install(layer: TileMapLayer) -> void`, `MapManager.dispose() -> void`, `MapManager.is_installed() -> bool`.
- Ajouter une §3.1.* "Lifecycle" courte rappelant la règle "tout `_ready` qui builde le tilemap doit appeler `install`, tout `_exit_tree` correspondant doit appeler `dispose`".

#### 6.6.2 `docs/project/AGENT_ONBOARDING.md`

Pas de modification nécessaire — la doc onboarding ne mentionne pas MapManager comme autoload.

#### 6.6.3 Mémoire agent

- Mettre à jour `project_tiny_warriors.md` : retirer toute mention de `MapManager` comme autoload, ajouter une note sur le lifecycle install/dispose et le piège "dispose obligatoire au teardown".
- Aucun nouveau memory `feedback_*` à créer — la règle vit dans `ARCHITECTURE.md`.

### 6.7 Validation

1. `refs_validate_project` retourne **0 issue** (368 fichiers de baseline).
2. `grep "MapManager.build_from_tilemaplayers"` hors `docs/` et hors `tests/test_06/` retourne 0 résultat.
3. `grep "autoload" project.godot` ne mentionne plus `MapManager`.
4. Lancer `test_01` à `test_04` :
   - Démarrage sans erreur console.
   - Contrôles documentés en tête de fichier fonctionnels (spawn, ordres de mouvement, attaque, construction, collecte selon la scène).
   - test_03 spécifiquement (si étape 5 faite) : l'overlay PathfinderOverlay rend les nodes/arêtes du graphe au-dessus de la tilemap.
5. Quitter une scène test (Échap dans l'éditeur) → relancer une autre scène test → vérifier mentalement que l'occupation et le graphe sont bien repartis à zéro (pas de fantômes d'une partie précédente). Sous-entendu : `dispose()` s'est bien exécuté entre les deux.

### 6.8 Livrable

Un commit, message proposé :

```
refactor(map): move MapManager out of autoload via static façade + runtime core

- MapManagerCore (RefCounted) holds the actual graph + occupancy logic.
- MapManager (extends Object) becomes a static façade with install/dispose
  lifecycle, delegating all calls 1-for-1 to the current core.
- Remove MapManager autoload entry from project.godot.
- Game scenes (test_01..04) call install() in _ready and dispose() in
  _exit_tree.
- Call sites (~45 across systems/helpers/sequencer) unchanged — same
  MapManager.xxx ergonomics, no autoload at main-menu time.
```

---

## 7. Conventions finales (après refactor)

À refléter dans `docs/project/ARCHITECTURE.md` §3.1 :

1. **`MapManager` est une façade statique, pas un autoload.** Aucun état spatial n'est chargé tant que la scène de jeu n'appelle pas `install`.
2. **Toute scène de jeu (gameplay réel ou test ECS) doit appeler `MapManager.install(tilemap_layer)` dans `_ready`** avant tout setup ECS, et `MapManager.dispose()` dans `_exit_tree`.
3. **Les call sites n'ont aucune raison d'appeler `install` ou `dispose` directement.** Ces deux méthodes sont réservées au point d'entrée de la scène de jeu. Les systèmes, helpers, recettes consomment uniquement l'API métier (`MapManager.find_path_ids`, `MapManager.graph.node_position`, …).
4. **`MapManagerCore` n'est pas exposé publiquement.** Les call sites n'ont jamais à manipuler une `MapManagerCore` directement — toujours passer par la façade.
5. **Une seule installation à la fois.** `install()` sur un état déjà installé émet un `push_warning` et exécute un `dispose()` implicite. Cette tolérance ne doit pas être exploitée — un appel explicite à `dispose` avant `install` est plus clair.

---

## 8. Risques et mitigations

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| `_exit_tree → dispose()` oublié dans une scène → graphe d'une partie précédente fuit dans la suivante | Modérée (à chaque nouvelle scène de jeu) | Modéré (occupation fantôme, comportements aberrants) | Convention §7 documentée + checklist pré-merge. Tests d'enchaînement de scènes manuels. |
| Méthode oubliée dans la façade → call site `MapManager.xxx` casse à la compilation | Faible | Faible (le compilateur GDScript la voit immédiatement) | `refs_validate_project` post-refactor + smoke test runtime des 4 tests |
| Une méthode du core utilise discrètement une feature Node (signal, get_tree…) | Très faible (relecture déjà faite) | Modéré (bascule RefCounted casse) | Vérifier `grep -E "get_tree\\|emit_signal\\|add_child\\|_ready\\|_process" map_manager.gd` retourne vide avant le refactor |
| Static var persistante en édition (script reload dans l'éditeur garde l'ancien `_current`) | Modérée en dev | Faible (réimport corrige) | À mentionner en commentaire de tête de `map_manager.gd` — si comportement surprenant en édition, redémarrer la scène |
| Cible multi-match dans le même process arrive avant le branchement réseau | Faible | Élevé (bascule vers service locator World requise) | À acter explicitement dans §10 ; si pertinent, basculer vers option B avant le passage networked |
| Code tiers découvert tardivement qui appelle `MapManager.xxx` au boot (avant `install`) | Faible | Critique (NPE silencieux) | Garde-fou `push_error` dans chaque délégation §5.2 + journaliser l'incident en `refs_find_usages` final |

---

## 9. Hors scope

Volontairement exclus de ce refactor :

- **Multi-match dans le même process** (cf. §2.2). Bascule vers Option B (service locator sur `ECS.world`) si pertinent au branchement réseau — à acter séparément.
- **Renommage des consommateurs internes** (`PathfinderGraph.find_path_world` etc.) — l'API existante reste stable.
- **Suppression du probe `tests/test_06/`** — à faire dans un commit séparé après stabilisation runtime du refactor (§11.3).
- **Wiring de `PathfinderOverlay` dans test_01/test_02/test_04** — seul test_03 a le nœud overlay déjà placé. Pour les autres, ajout manuel hors scope.
- **Réorganisation de `map_manager.gd` en sous-modules** (par exemple `map_manager_occupation.gd`, `map_manager_footprint.gd`) — Core monolithique conservé, refactor structurel hors scope.

---

## 10. Pré-requis avant exécution

- [ ] Probe `tests/test_06/` exécuté avec succès (les 6 phases vertes — fait le 2026-05-24).
- [ ] Branche dédiée créée (suggérée : `refactor/map-manager-no-autoload`).
- [ ] Session Godot ouverte sur le projet, MCP `godot-agent-tools` disponible.
- [ ] `refs_validate_project` retourne 0 issue **avant** de commencer.
- [ ] Aucun travail en cours non commité sur `res://map/`, `res://tests/test_0[1-4]/`, `project.godot`, `docs/project/ARCHITECTURE.md`.

---

## 11. Critères de succès

Le refactor est considéré réussi quand :

1. `res://map/map_manager_core.gd` existe (`class_name MapManagerCore extends RefCounted`) et contient l'intégralité de la logique précédente.
2. `res://map/map_manager.gd` existe (`class_name MapManager extends Object`) avec `static var _current`, `static var graph`, `install`, `dispose`, `is_installed`, et la délégation 1-pour-1 de toute l'API métier.
3. `project.godot` ne contient plus de ligne autoload pour `MapManager`.
4. `grep "MapManager.build_from_tilemaplayers"` hors `docs/` et hors `tests/test_06/` retourne **0 résultat** (4 sites migrés vers `install`).
5. Les 4 scènes de test contiennent un `_exit_tree` qui appelle `MapManager.dispose()`.
6. `refs_validate_project` retourne **0 issue**.
7. test_01 à test_04 démarrent sans erreur console et leurs contrôles documentés fonctionnent.
8. Enchaîner deux lancements de scène test consécutifs ne reproduit pas d'état fantôme.
9. `docs/project/ARCHITECTURE.md` §3.1 reflète la façade statique et le lifecycle install/dispose.
10. Mémoire `project_tiny_warriors.md` ne mentionne plus `MapManager` comme autoload.

---

## 12. Suite post-validation

1. **Supprimer le probe** : `rm -rf tests/test_06/` (commit séparé, message : `chore(tests): remove test_06 static-var probe after MapManager migration validation`).
2. **Stabilisation runtime** : utiliser test_03 pendant quelques sessions de dev pour confirmer que rien de subtil ne s'est cassé (ordre d'_exit_tree, libération RefCounted en pratique).
3. **Fondre §5.2 dans `ARCHITECTURE.md`** : une fois la spec stabilisée, retirer la duplication API entre cette spec et `ARCHITECTURE.md §3.1` (l'architecture devient la référence pérenne) ; archiver/supprimer ce document transitoire (cf. statut §1).

---

## 13. Exécution — journal du 2026-05-24

Exécution conduite par agent Claude (Opus 4.7) sur session Godot 4.6.2-stable, MCP `godot-agent-tools` actif. Smoke runtime des 4 tests confirmé par l'utilisateur.

### 13.1 Travail effectué (conforme au plan §6)

- **Étape 1 — `map_manager_core.gd` créé** (`script_create` + `script_patch full_source`). `class_name MapManagerCore extends RefCounted`, contenu intégralement migré depuis l'ancien `map_manager.gd` ; commentaire de tête réadapté pour préciser "instance runtime, plus autoload — voir façade MapManager".
- **Étape 2 — `map_manager.gd` réécrit en façade statique** (`script_patch full_source`). `class_name MapManager extends Object`, `static var _current: MapManagerCore`, `static var graph: PathfinderGraph`, lifecycle `install` / `dispose` / `is_installed`, délégation 1-pour-1 de toute l'API métier. **Garde-fou `push_error` posé sur toutes les délégations** (pas d'exception faite pour les hot paths — option la plus défensive, à reconsidérer si une mesure profile montre un coût).
- **Étape 3 — Autoload retiré de `project.godot`** (`Edit` natif, conforme à la règle d'outillage §6.3 pour les fichiers de config plats).
- **Étape 4 — Tests `test_01` à `test_04` migrés** (`script_patch replacements`). `MapManager.build_from_tilemaplayers(layer)` → `MapManager.install(layer)` ; ajout d'un `_exit_tree() -> void: MapManager.dispose()` par fichier, inséré juste après `_setup_map`.
- **Étape 5 — Overlay `PathfinderOverlay` wiré dans `test_03`** (inclus dans le même patch que l'étape 4, le diff restait lisible). Ligne ajoutée : `($PathfinderOverlay as PathfinderOverlay).pathfinder = MapManager.graph`.
- **Étape 6.6.1 — `ARCHITECTURE.md` §3.1 réécrit** : titre `(autoload)` → `(façade statique)`, phrase d'intro remplacée, bloc lifecycle ajouté en tête de la liste d'API, nouvelle sous-section **§3.1.1 Lifecycle** créée pour formaliser la convention `install` en `_ready` / `dispose` en `_exit_tree`.
- **Étape 6.6.3 — Mémoire `project_tiny_warriors.md` mise à jour** : bullet ajoutée dans le bloc "Réflexes GECS" rappelant que `MapManager` n'est plus autoload, avec pointeur vers `ARCHITECTURE.md §3.1.1`.
- **Étape 6.7 — Validation finale** :
  - `refs_validate_project` → **0 issue** (369 fichiers).
  - `grep MapManager.build_from_tilemaplayers` hors `docs/` et `tests/test_06/` → **0 résultat**.
  - `grep MapManager` dans `project.godot` → aucun match.
  - Smoke runtime des 4 tests : **confirmé par l'utilisateur** ("Les tests sont faits, et sont concluants").

### 13.2 Incident à mémoriser pour les futurs refactors d'autoload

Le `script_patch` de l'étape 2 a d'abord échoué avec `parse error` sur `class_name MapManager extends Object`. Cause : le singleton autoload `MapManager` était encore vivant en mémoire dans l'éditeur Godot — modifier `project.godot` sur disque ne libère pas immédiatement le nom global. Tant que le singleton existe côté éditeur, déclarer un `class_name MapManager` collisionne au parse.

**Procédure correcte** : retirer l'autoload de `project.godot`, **redémarrer l'éditeur Godot**, puis appliquer la nouvelle façade. À garder en tête pour tout futur refactor du même type (autoload → façade statique avec rétention du nom).

### 13.3 Travail hors plan effectué dans la foulée

- **`PathfinderGraph` basculé en `RefCounted`** (par l'utilisateur, post-refactor). Conforme au plan implicitement — aucune ligne d'`ARCHITECTURE.md` ni d'`ARCHI_PATHFINDING.md` ne prescrivait `extends Resource`. Justification : objet purement runtime (détient un `AStar2D` + des `Dictionary` muables), aucun `.tres` ne pointait dessus, aucun `@export var pathfinder: PathfinderGraph`. Cohérent avec `MapManagerCore` (même cycle de vie, même catégorie). Note d'intention ajoutée en tête de `ARCHITECTURE.md §3.2` pour verrouiller l'intention et prévenir une bascule accidentelle vers Resource.

### 13.4 Non fait (volontairement, hors scope du plan)

- **Commit unique recommandé par §6.8** : le projet n'est pas détecté comme repo git dans l'environnement de l'agent ; le commit doit être fait côté utilisateur.
- **Suppression du probe `tests/test_06/`** (§12.1) : prévue en commit séparé, pas exécutée par l'agent (absence de demande explicite et règle de prudence sur les actions destructives non sollicitées).
- **Fonte de §5.2 dans `ARCHITECTURE.md`** (§12.3) : à faire après stabilisation runtime.
