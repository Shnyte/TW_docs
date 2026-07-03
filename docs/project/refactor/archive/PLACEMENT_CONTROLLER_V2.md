# PlacementController V2 — refonte (preview via BuildingLayer)

> Refonte ciblée du `PlacementController` introduit dans `BUILD_FLOW.md`
> et intégré dans la scène par `INTEGRATION_SCENE.md`. Périmètre exclusif :
> changer **comment** se fait le rendu du fantôme et la lecture de la
> position du curseur, et passer à un mode **single-shot**. Aucune
> modification du flow gameplay (BuildIntent, PlacementSystem, ECS).

---

## 1. Objectif

Cinq changements coordonnés sur le `PlacementController` :

1. **Plus de `Node2D`** — devient un simple `Node`. Aucun rendu propre.
2. **Plus de ColorRect enfants** — le fantôme du footprint est dessiné sur le `TileMapLayer` existant `UILayers/BuildingLayer` (déjà dans la scène test_09).
3. **Plus de `get_global_mouse_position()`** — la position du curseur est lue via l'`InputManager` (qui détient déjà `action_pointer_position`).
4. **Visualisation cell-par-cell** — chaque cell du footprint affiche **sa propre validité** (verte si libre, rouge sinon), via les tuiles preview du tileset. Pas de pattern OK/KO global.
5. **Mode single-shot** — `try_commit` valide → émet `BuildIntent` → **`exit_mode()`** immédiatement. Plus de pose successive.

Aucun changement attendu sur `EventRouter`, `LocalSequencer`,
`PlacementSystem`, le `BuildIntent`, ou le bouton Castle de test_09.

---

## 2. État de référence

### 2.1 Acquis utilisables

- **`UILayers/BuildingLayer`** existe déjà dans `test_09.tscn` (`TileMapLayer` avec `tile_set = default_tileset.tres`). Aujourd'hui inutilisé.
- **Tuiles de preview** déjà dans `res://map/default_tileset.tres` :
  - **Source ID `2`** (texture `res://assets/Blank_Triple.png`, source `TileSetAtlasSource_yeq52`).
  - **Atlas `(1, 0)`** = tuile **OK** (terrain "Building", peering `top_left_corner`).
  - **Atlas `(2, 0)`** = tuile **KO** (terrain "Building", peering `right_side`).
- **`InputManager.action_pointer_position`** (GUIDEAction) déjà câblé dans `test_09.tscn`. Son `value_axis_2d` donne la position du curseur (cohérent avec le reste du pipeline d'entrée).
- **`MapManager.is_footprint_free(cells)`** : primitive existante, fonctionne aussi sur un singleton `[cell]` (sémantique "cette cell est intégralement disponible pour bâtir"). Pas besoin d'API nouvelle.

### 2.2 Ce qui disparaît

- Le sous-arbre `Ghost` créé dans `_build_ghost()` (un `Node2D` + N `ColorRect`).
- Les constantes `COLOR_VALID`, `COLOR_TERRAIN_INVALID`, `COLOR_COST_INVALID`, `CELL_SIZE` (le rendu et la taille des cases sont du ressort du TileMapLayer maintenant).
- L'enum `Validity` (rendu cell-par-cell sans état global cached).
- L'appel à `get_global_mouse_position()`.

---

## 3. Décisions de design

### D1 — `Node`, pas `Node2D`

Le controller ne porte plus aucun rendu — `Node` suffit. Il devient un
sibling neutre dans l'arbre, comme `InputManager` ou `EventRouter`.

**Conséquence sur `test_09.tscn`** : le nœud `PlacementController`
existant (actuellement `Node2D` instancié depuis `placement_controller.tscn`)
doit être remplacé par une nouvelle instance basée sur la `.tscn` V2.
Voir §6 étape 4.

### D2 — Rendu via `set_cell` / `erase_cell` ciblé

Le `BuildingLayer` est piloté cell par cell :

- **Pose** : `building_layer.set_cell(cell, source_id, atlas_coord)` pour chaque cell du footprint, avec l'atlas choisi selon la validité **de cette cell** (`(1,0)` si libre, `(2,0)` sinon).
- **Effacement** : `building_layer.erase_cell(cell)` pour chaque cell précédemment peinte. On garde la liste des cells peintes (`_painted_cells: Array[Vector2i]`) pour l'effacement ciblé — pas de `clear()` global, le BuildingLayer pourrait à terme servir à d'autres overlays.

**Pourquoi pas `TileMapPattern`** : un pattern impose une décision globale (toutes les cells avec la même atlas_coord). On a besoin d'un choix **par cell** (cf. D3). `set_cell` direct est aussi la primitive la plus simple — un seul appel par cell, pas de surcouche pattern à construire.

**Pourquoi pas `self_modulate` sur le BuildingLayer** : la couleur est
déjà portée par les tuiles `(1, 0)` (vert "OK") et `(2, 0)` (rouge "KO")
du tileset. Modulating ferait double emploi et compliquerait l'ajout
futur d'autres overlays sur ce même layer.

### D3 — Validité par cell, pas globale

Chaque cell du footprint affiche **sa propre validité**. Pour un Castle
2×2 qui chevauche partiellement un arbre, l'utilisateur voit 3 cells
vertes + 1 rouge — pas 4 rouges.

| Condition | Tuile posée |
|---|---|
| `MapManager.is_footprint_free([cell])` retourne `true` | Atlas `(1, 0)` (vert OK) |
| sinon | Atlas `(2, 0)` (rouge KO) |

**Validité globale au commit** : `try_commit` ne dépend pas d'un cache.
Il appelle `MapManager.is_footprint_free(absolute_cells)` au moment de la
validation, pour ne pas se baser sur un état potentiellement obsolète
entre le dernier `_process` et le clic.

**Disparition du jaune (`COST_INVALID`)** : pas de 3e tuile dédiée dans
le tileset, et au V1 d'intégration `wood_cost = 0` partout. Le check
stockpile reste exécuté par `PlacementSystem` au moment de la pose côté
serveur — il refusera silencieusement (cohérent SPECS §5 "Si une
condition échoue, rien ne se passe").

**Cas "cell hors carte"** : `is_footprint_free` sur une cell qui sort du
graphe (au-delà des bordures ou sur une cell désactivée) retourne
`false` → tuile KO. Le joueur voit visuellement la portion de footprint
qui déborde. Pas de cas particulier à coder.

Évolution future : ajouter une tuile `(3, 0)` au tileset pour un état
"ressources insuffisantes" (jaune par cell entière du footprint quand
wood global est insuffisant). Hors scope V2.

### D4 — Position du curseur via `InputManager.get_pointer_world_position()`

Nouveau getter sur `InputManager` :

```gdscript
func get_pointer_world_position() -> Vector2:
    if action_pointer_position == null:
        return Vector2.ZERO
    return action_pointer_position.value_axis_2d
```

**Pull-based, pas signal** : le PlacementController a besoin de la
valeur à 60 Hz (son propre `_process`). Un signal émis à chaque frame
n'apporte rien et risque même de manquer des frames si la souris ne
bouge pas — alors que le contexte (validité, cell sous le curseur) peut
changer par effet de bord (pose d'une autre entité par exemple).

**Cohérence avec le pipeline existant** : EventRouter consomme déjà
cette position via les signaux `select(world_pos)`, `command(world_pos)`.
Le getter expose exactement la même primitive pour les consommateurs
continus.

### D5 — Mode single-shot après pose

`try_commit(world_pos)` valide ⇒ émet `BuildIntent` ⇒ **`exit_mode()`**
immédiatement.

**Pourquoi** : aligne le comportement sur `BUILD_FLOW.md §3` flow
nominal ("PlacementController.exit_mode()" après pose). La pose
successive de test_07 était une commodité de scène de test, pas un
choix de gameplay.

**Conséquence UX** : pour reposer un Castle, le joueur reclique le
bouton Castle. Cohérent avec le pattern usuel des RTS C&C95.

### D6 — Le BuildingLayer reste sous `UILayers`

Aucun changement de hiérarchie sur `test_09.tscn`. Le `BuildingLayer`
est référencé par `@export var building_layer: TileMapLayer` sur le
`PlacementController`.

**Position du PlacementController dans l'arbre** : sibling root,
inchangé. (Pas de raison de le bouger.)

---

## 4. Surfaces modifiées

### 4.1 `res://input/input_manager.gd`

Ajouter un getter public :

```gdscript
func get_pointer_world_position() -> Vector2:
    if action_pointer_position == null:
        return Vector2.ZERO
    return action_pointer_position.value_axis_2d
```

Aucune autre modification. Les signaux existants sont inchangés.

### 4.2 `res://recipes/building_recipe.gd`

Ajouter en haut de la classe **uniquement les constantes** consommées
par le `PlacementController` :

```gdscript
const PREVIEW_TILE_SOURCE_ID := 2
const PREVIEW_TILE_OK_ATLAS  := Vector2i(1, 0)
const PREVIEW_TILE_KO_ATLAS  := Vector2i(2, 0)
```

Pas de nouveau champ, pas de helper. Les sous-classes `RecipeHouse` et
`RecipeCastle` ne sont **pas modifiées** — `footprint_cells` reste la
source unique de vérité, le `PlacementController` lit la recette et
itère lui-même sur les offsets.

### 4.3 `res://client/placement/placement_controller.gd` — réécriture

Esquisse complète :

```gdscript
class_name PlacementController
extends Node

## Voir docs/project/refactor/PLACEMENT_CONTROLLER_V2.md.
##
## Cycle :
##   enter_mode(recipe) → mode actif (premier paint au prochain _process)
##   _process(_delta)   → polle input_manager.get_pointer_world_position()
##                        repaint cell par cell si la cell d'origine a changé
##   try_commit(world)  → si toutes les cells sont libres, émet BuildIntent
##                        et appelle exit_mode() (single-shot)
##   exit_mode()        → efface les cells peintes, reset le state

signal mode_entered(recipe: BuildingRecipe)
signal mode_exited

@export var input_manager: InputManager
@export var building_layer: TileMapLayer
var catalog: BuildingCatalog = null

var _recipe: BuildingRecipe = null
var _last_origin_cell := Vector2i(-2147483648, -2147483648)   # sentinelle
var _painted_cells: Array[Vector2i] = []

# ── API publique ──────────────────────────────────────────────────────────────

func is_active() -> bool:
    return _recipe != null

func current_recipe() -> BuildingRecipe:
    return _recipe

func enter_mode(recipe: BuildingRecipe) -> void:
    if recipe == null:
        push_error("PlacementController.enter_mode: recipe null")
        return
    if _recipe != null:
        exit_mode()
    _recipe = recipe
    _last_origin_cell = Vector2i(-2147483648, -2147483648)
    mode_entered.emit(recipe)
    # Le premier paint se fait au prochain _process.

func exit_mode() -> void:
    if _recipe == null:
        return
    _erase_painted()
    _recipe = null
    mode_exited.emit()

func cancel_mode() -> void:
    exit_mode()

func try_commit(world_pos: Vector2) -> bool:
    ## Single-shot : revalidation globale, émission Intent, sortie de mode.
    if _recipe == null:
        return false
    var origin_cell := MapManager.world_to_cell(world_pos)
    var cells := _absolute_cells(origin_cell)
    if not MapManager.is_footprint_free(cells):
        return false
    var intent := BuildIntent.new()
    intent.recipe_id = _recipe.label
    intent.target_cell = origin_cell
    intent.peon_ids = []
    ClientGateway.submit_intent(intent)
    exit_mode()
    return true

# ── Cycle Node ────────────────────────────────────────────────────────────────

func _process(_delta: float) -> void:
    if _recipe == null or input_manager == null or building_layer == null:
        return
    var world_pos := input_manager.get_pointer_world_position()
    var origin_cell := MapManager.world_to_cell(world_pos)
    if origin_cell == _last_origin_cell:
        return
    _repaint(origin_cell)
    _last_origin_cell = origin_cell

# ── Internals ─────────────────────────────────────────────────────────────────

func _absolute_cells(origin_cell: Vector2i) -> Array[Vector2i]:
    var out: Array[Vector2i] = []
    for offset in _recipe.footprint_cells:
        out.append(origin_cell + offset)
    return out

func _repaint(origin_cell: Vector2i) -> void:
    ## Efface l'ancien rendu et repeint cell par cell, chaque cell
    ## prenant la tuile OK ou KO selon SA propre disponibilité.
    _erase_painted()
    for offset in _recipe.footprint_cells:
        var cell := origin_cell + offset
        var atlas: Vector2i = (
            BuildingRecipe.PREVIEW_TILE_OK_ATLAS
            if MapManager.is_footprint_free([cell])
            else BuildingRecipe.PREVIEW_TILE_KO_ATLAS
        )
        building_layer.set_cell(cell, BuildingRecipe.PREVIEW_TILE_SOURCE_ID, atlas)
        _painted_cells.append(cell)

func _erase_painted() -> void:
    for cell in _painted_cells:
        building_layer.erase_cell(cell)
    _painted_cells.clear()
```

**Points d'attention** :
- L'effacement avant repaint est nécessaire dès que la cell change (sinon les anciennes cells restent peintes en cas de mouvement de souris).
- `_erase_painted()` est aussi appelé par `exit_mode()`.
- Le `_process` ne repaint que si **l'origin_cell a changé** — pas besoin de revérifier la validité tant que la souris reste sur la même cell d'origine. Si l'état du graphe change pendant le hover (peu probable côté gameplay), un mouvement de souris suffira à rafraîchir.
- La revalidation `try_commit` est **indépendante** du rendu — on ne se base pas sur l'état des `_painted_cells` mais on rappelle `is_footprint_free` au moment du commit. Garantit l'absence de race condition rendu/commit.

### 4.4 `res://client/placement/placement_controller.tscn`

Refonte simple :

- Root passe de `Node2D` → `Node`, script `placement_controller.gd` réattaché.
- Aucun enfant.

À reconstruire **via MCP** (`scene_remove_node` + `scene_add_node` ou
recréation complète) — l'édition textuelle d'un `.tscn` reste interdite
(AGENT_ONBOARDING §4).

### 4.5 `res://tests/test_09/test_09.tscn`

Le nœud `PlacementController` existant (instance Node2D) doit être
remplacé par une instance de la `.tscn` V2 (Node).

Nouveaux exports à pointer :
- `input_manager` → `InputManager`
- `building_layer` → `UILayers/BuildingLayer`

Si le MCP n'arrive pas à persister ces exports (régression connue
INTEGRATION_SCENE §9, limitation MCP), repli identique : injection
programmatique dans `test_09.gd::_setup_controllers()` :

```gdscript
_placement_controller.input_manager = $InputManager
_placement_controller.building_layer = $UILayers/BuildingLayer
```

### 4.6 `res://tests/test_09/test_09.gd`

Modifications :

1. `@onready var _placement_controller: PlacementController = ...` : le type reste, le nœud devient `Node` au lieu de `Node2D` — vérifier que l'`@onready` charge bien la nouvelle instance après refonte de la .tscn.
2. Si fallback nécessaire (cf. 4.5) : ajouter l'injection `input_manager` et `building_layer` dans `_setup_controllers()`.
3. **Aucune autre modification** : le bouton Castle, l'exclusivité avec UnitSpawnController, et le câblage EventRouter restent identiques.

---

## 5. Hors scope (V2)

- **3e état "ressources insuffisantes"** (jaune) : pas de tuile dédiée
  dans le tileset actuel. À ajouter quand `wood_cost > 0` deviendra
  pertinent. Demande une tuile `(3, 0)` source `2` et un nouveau branche
  dans le choix d'atlas du `_repaint`.
- **Animation du fantôme** (pulse, fade) : statique au V2.
- **Affichage du nom de la recette ou du coût** sous le curseur :
  affichage texte hors scope, sera porté par un HUD canonique
  (`BUILD_FLOW.md §4.2`).
- **Preview du display_scene** du bâtiment en surimpression (silhouette
  semi-translucide) : envisagé en V3 si le pattern seul s'avère
  insuffisamment lisible.
- **Multi-pose** (poser plusieurs bâtiments en série sans recliquer le
  bouton) : décision de design D5 = single-shot. Si on veut le pattern
  inverse (pose successive comme test_07), réintroduire un modifier
  Shift+clic gauche qui empêche `exit_mode` après commit.

---

## 6. Plan d'implémentation séquencé

Chaque étape laisse le projet jouable. `refs_validate_project = 0 issue`
après chaque étape de code. Toutes les modifications passent par MCP
(`script_create`, `script_patch`, `scene_*` — cf. AGENT_ONBOARDING §4).

### Étape 1 — `InputManager.get_pointer_world_position`

- Patcher `res://input/input_manager.gd` : ajouter le getter (cf. §4.1).
- **Critère** : depuis un harness, `InputManager.get_pointer_world_position()` retourne la même valeur que `action_pointer_position.value_axis_2d`.

### Étape 2 — Constantes sur `BuildingRecipe`

- Patcher `res://recipes/building_recipe.gd` : ajouter `PREVIEW_TILE_SOURCE_ID`, `PREVIEW_TILE_OK_ATLAS`, `PREVIEW_TILE_KO_ATLAS` (cf. §4.2).
- **Critère** : `BuildingRecipe.PREVIEW_TILE_SOURCE_ID == 2` et atlas OK / KO conformes.

### Étape 3 — Réécrire `PlacementController.gd`

- Réécrire `res://client/placement/placement_controller.gd` selon §4.3.
- **Critère** : `refs_validate_project = 0 issue`.

### Étape 4 — Refondre `placement_controller.tscn`

- Via MCP : supprimer le root Node2D, recréer en `Node`, réattacher le script.
- **Critère** : la `.tscn` parse, le script est bien attaché, root de type `Node`.

### Étape 5 — Recâbler `test_09.tscn`

- Via MCP : remplacer l'instance `PlacementController` actuelle par une instance basée sur la `.tscn` V2.
- Pointer les nouveaux exports (`input_manager`, `building_layer`) — ou fallback programmatique si le MCP ne persiste pas.
- **Critère** : la scène se lance sans erreur console, le PlacementController est instancié comme `Node` (vérifiable via `scene_inspect`).

### Étape 6 — Test manuel d'intégration

- Lancer test_09. Cliquer Castle. Vérifier les critères §7 ci-dessous.

### Étape 7 — Documentation

- Pas d'impact sur `SPECS.md` (le comportement gameplay est identique — seul le rendu et la transition single-shot changent ; "single-shot" était déjà la spec implicite de `BUILD_FLOW.md §3`).
- Marquer ce doc comme livré dans le résumé final.

---

## 7. Critères d'acceptation testables

Vérifications à effectuer sur `test_09` une fois la V2 livrée.

### 7.1 Affichage du fantôme cell-par-cell

- [ ] Clic sur Castle → un footprint 2×2 dessiné sur la grille (tuiles preview) apparaît à la cell sous la souris.
- [ ] Bouger la souris → le footprint suit, la cell d'avant est **complètement effacée** (pas de trainée).
- [ ] Survol zone entièrement libre → **les 4 tuiles sont vertes** (atlas `(1, 0)`).
- [ ] Survol zone entièrement occupée → **les 4 tuiles sont rouges** (atlas `(2, 0)`).
- [ ] **Survol partiel** (footprint à cheval entre zone libre et arbre/bâtiment) → certaines tuiles vertes, d'autres rouges, selon la disponibilité réelle de chaque cell.
- [ ] **Survol en bordure de carte** (footprint qui déborde) → les cells hors graphe affichent en rouge ; les cells dans la map affichent vert/rouge selon leur disponibilité propre.
- [ ] Aucune trace visuelle ne reste après `exit_mode` (clic droit ou Escape) : le BuildingLayer est vide.

### 7.2 Single-shot

- [ ] Clic gauche sur zone **entièrement valide** (toutes vertes) → chantier Castle apparaît **et le mode placement se ferme immédiatement** (le footprint preview disparaît).
- [ ] Pour reposer un Castle, il faut recliquer le bouton Castle.
- [ ] Clic gauche sur zone **partiellement ou totalement invalide** (au moins une rouge) → mode reste actif, aucune pose, le rendu reste tel quel.

### 7.3 Pipeline G.U.I.D.E.

- [ ] Le PlacementController ne fait **plus aucun appel** à `get_global_mouse_position()` (grep du code source pour confirmer).
- [ ] La position du curseur transite par `InputManager.get_pointer_world_position()`.

### 7.4 Régression test_08

- [ ] `test_08.tscn` toujours jouable : pas d'export `building_layer` à pointer (l'EventRouter n'a pas de PlacementController dans test_08), le getter `get_pointer_world_position` est un ajout pur (signaux existants intacts).

### 7.5 Régression placements antérieurs

- [ ] Pose d'un Castle → footprint 2×2 effectivement claim côté ECS (visible via `PathfinderOverlay` : les 4 nodes des cells sous le chantier sont désactivés).
- [ ] Une unité naviguant à travers la zone contourne le chantier.

### 7.6 Cleanup

- [ ] Quitter la scène → aucun warning. Le BuildingLayer est laissé vide (pas de leak de tuiles preview).

---

## 8. Récap des décisions intégrées

- **D1** : `Node`, plus `Node2D`.
- **D2** : rendu via `building_layer.set_cell` + `erase_cell` ciblé, pas de `TileMapPattern`, pas de `self_modulate`.
- **D3** : validité **par cell** — chaque tuile du footprint affiche sa propre disponibilité (vert OK / rouge KO).
- **D4** : position curseur via getter sur `InputManager` (pull-based).
- **D5** : single-shot — `exit_mode` après commit valide.
- **D6** : hiérarchie de scène inchangée, exports pour `input_manager` et `building_layer`.
