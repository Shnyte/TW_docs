# Construction de bâtiments

> **Source de vérité architecturale** pour la pose et la construction d'un
> bâtiment dans Tiny Warriors. Consolide et tranche les anciennes notes
> `refactor/BUILD_FLOW.md` et `refactor/PLACEMENT_CONTROLLER_V2.md` (archivées).
> Applique strictement **D-CONSO-3** (cf. [README.md](README.md)) : fantôme de
> placement en design **V2** — `PlacementController` en `Node`, rendu par
> `TileMapLayer`, validité **par cell**, mode **single-shot**, pas d'état jaune.
>
> Complémentaire de [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) (réservations
> spatiales), [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) (pipeline
> entrée → Intent → Sequencer), [RECRUITMENT.md](RECRUITMENT.md) (production
> d'unités, geste UI distinct) et [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md)
> (approche des peons vers le chantier).

---

## Objet

Décrire le cycle complet d'un bâtiment, du geste joueur (sélection d'une
recette dans le HUD) jusqu'au bâtiment fonctionnel, en passant par la pose d'un
**chantier vide** et son achèvement par des peons. Couvre :

- la machine d'états ECS (déjà livrée côté simulation) ;
- le fantôme de placement client (`PlacementController` **V2**, à intégrer) ;
- le catalogue de recettes (`BuildingCatalog`, Resource injectée) ;
- l'annulation d'un chantier ;
- les critères d'acceptation testables.

Modèle d'interaction de référence : **Command & Conquer 1995**. Le joueur pose
d'abord un chantier vide, *puis* (geste séparé) ordonne à des peons de le
rejoindre. Les peons ne sont **pas** pré-sélectionnés ni attachés à la pose.

---

## État d'implémentation

| Couche | État |
|---|---|
| **Simulation ECS** (PlacementSystem, BuildOrderSystem, ConstructionSystem, BuildCancelSystem) | **Livrée et fonctionnelle.** Boucle complète opérationnelle. Non modifiée par la consolidation. |
| **Composants** (`C_BuildingPlacementRequest`, `C_BuildOrder`, `C_UnderConstruction`, `C_BuilderCapability`, `C_BuildHitEvent`, `C_BuildingCancelRequest`, `C_GridFootprint`, `C_Faction`, `C_Buildable`) | **Livrés.** Noms vérifiés en source (`res://ecs/components/`). |
| **Catalogue de recettes** (`BuildingCatalog` + recettes concrètes) | **Livré** : `recipes/building_catalog.gd`, `recipe_house.gd` (**non**-instant), `recipe_castle.gd` (`instant_complete = true`). |
| **Relation peon ↔ chantier** (`R_BuildsFor`, `Rels`) | **Livrée** (ARCHITECTURE §8) : `C_BuildOrder` est un marqueur, le lien vit dans `R_BuildsFor`. |
| **Branchement Sequencer** | `_translate_build` + `_translate_assign_builders` **livrés** (assignation peon→chantier testée sur test_10). `_translate_cancel` **stub** (`push_warning`). |
| **Fantôme & mode placement client** (`PlacementController` **V2**) | **À intégrer.** Design tranché (D-CONSO-3) ; remplace l'ancien `PlacementController` Node2D+ColorRect. |
| **HUD de production** (`BuildPanel`) | **À créer.** |

Résumé : la **simulation est livrée** ; le **client / fantôme V2 reste à
intégrer** par-dessus une boucle ECS qui fonctionne déjà.

---

## Delta à implémenter pour le test « construction par peon »

> **Objectif concret** : sélectionner un ou plusieurs peons → **clic droit sur
> un chantier ami** → ils s'y rendent et le montent jusqu'à complétion. Le moteur
> ECS et la relation `R_BuildsFor` sont **livrés** ; il manque uniquement le
> chaînon d'intention « rejoindre un chantier » et une scène qui réunit peon +
> chantier réel. Inventaire vérifié en source le 2026-05-31.

### Déjà en place (ne rien refaire)

- `Peon` (`ecs/entities/e_peon.gd`) porte `C_BuilderCapability` (`work_per_second = 1.0`). Spawn de peon contrôlable déjà éprouvé (test_04).
- Boucle ECS complète : `PlacementSystem`, `BuildOrderSystem`, `ConstructionSystem`, `BuildCancelSystem`.
- `C_BuildOrder` (marqueur) + relation `R_BuildsFor` + factory `Rels` (ARCHITECTURE §8).
- `recipe_house.gd` : recette **non** `instant_complete` → passe par le vrai pipeline (contrairement à `recipe_castle.gd`).

### Cœur — sans ça, aucun peon ne peut construire

1. **`AssignBuildersIntent`** — *à créer* (n'existe qu'en doc aujourd'hui). `RefCounted`, champs `builder_ids: Array[String]`, `target_id: String`, `to_dict()` / `from_dict()`. À placer aux côtés des autres Intent (même dossier que `MoveIntent` / `BuildIntent`).

2. **`LocalSequencer._translate_assign_builders(intent)`** — *à créer*, et l'ajouter au dispatch `_translate()`. Logique :
   - résoudre `building = EcsHelpers.resolve_id(intent.target_id)` ; ignorer si null ou sans `C_UnderConstruction` ;
   - pour chaque `builder_id` : résoudre le peon, ignorer s'il n'a pas `C_BuilderCapability` ;
   - poser `peon.add_component(C_BuildOrder.new())` **+** `peon.add_relationship(Rels.builds_for(building))`.
   - Contexte **hors système** → API directe `entity.add_component` / `add_relationship` (comme `_translate_gather`), **pas** de `cmd`.

3. **`EventRouter._on_command` — branche « chantier ami »** *(à ajouter)*. Aujourd'hui : ennemi sur la cell → `AttackIntent`, sinon → `MoveIntent`. Insérer, **avant** le fallback move : si la cell sous le curseur contient un bâtiment **de la faction PLAYER** portant `C_UnderConstruction`, **et** la sélection contient au moins un builder → émettre `AssignBuildersIntent{builder_ids = builders sélectionnés, target_id = chantier}`.
   - Nouveau helper `_find_construction_site_at_cell(cell)` : query `with_all([C_UnderConstruction, C_GridFootprint, C_Faction])`, retourne le premier dont `cell in footprint.cells` et `faction.team == PLAYER`. (Un chantier porte `C_GridFootprint`, **pas** `C_GridSpot` — donc distinct de `_find_enemy_at_cell`.)
   - Filtrer la sélection sur les builders (a `C_BuilderCapability`) avant d'émettre. Si aucun builder dans la sélection, laisser passer le `MoveIntent` normal (les non-builders se déplacent quand même vers le chantier).

4. **Scène de test dédiée** *(à créer, calquée sur test_09)*. test_09 câble déjà `InputManager → EventRouter → ClientGateway → LocalSequencer` + `PlacementController`. À ajouter : (a) spawn d'un `Peon` contrôlable (mécanique de test_04, ex. Ctrl+clic gauche) ; (b) mode placement sur **`recipe_house`** (non-instant) plutôt que Castle ; (c) la branche EventRouter ci-dessus. **Pourquoi pas réutiliser tel quel** : test_07 pose en `_input` direct (hors pipeline G.U.I.D.E) et sans peon ; test_09 utilise le pipeline mais en Castle `instant_complete` et sans peon.

### Secondaire — séparable du « build-to-completion »

5. **`_translate_cancel`** est un **stub** (`push_warning`). Pour tester l'annulation Delete → remboursement (le `BuildCancelSystem` attend juste son `C_BuildingCancelRequest`) : implémenter selon la section **Annulation** ci-dessous + router une touche Delete (InputManager + `EventRouter`). Comportement déjà spécifié plus bas.

6. **Rendu du chantier** : vérifier `recipe_house.display_scene`. Si null, la construction marche **logiquement** (HP, progression, finalisation observables au debug / barre de vie) mais reste invisible. Une scène display House avec états `construction` → `idle` est nécessaire pour un test **visuel** propre ; pas pour valider la logique.

### Note réseau

`AssignBuildersIntent.builder_ids` / `target_id` portent l'`entity.id` GECS (UUID String), cohérent avec `MoveIntent` / `AttackIntent`, résolus côté Sequencer via `EcsHelpers.resolve_id`. Migration de l'identité wire livrée — cf. `docs/project/refactor/WIRE_ENTITY_ID_MIGRATION.md` (ARCHITECTURE §1.3 / §10).

---

## Flux complet (machine d'états)

```
[Joueur] sélectionne recette (HUD ou hotkey)
   → PlacementController.enter_mode(recipe)        (mode placement actif)

[Joueur] clic gauche sur zone valide
   → PlacementController.try_commit(world_pos)
        cells = recipe.footprint_cells translatés par origin_cell
        si MapManager.is_footprint_free(cells) :
            ClientGateway.submit_intent(BuildIntent{recipe_id, target_cell, []})
            exit_mode()                            (SINGLE-SHOT, D-CONSO-3)

   → LocalSequencer._translate_build(BuildIntent)  (tuyau pur, aucune validation)
        recipe = catalog.get(intent.recipe_id)
        pose C_BuildingPlacementRequest{recipe, origin_cell, faction, builders=[]}
        sur une entité-event jetable

   → PlacementSystem (tick suivant — AUTORITÉ)
        revalide footprint + graphe A* + wood + prereqs
        MapManager.claim_footprint(cells)          (atomique)
        débite wood
        spawn building : C_UnderConstruction{progress=0, work_required},
                         HP=1, builders=[]          (chantier VIDE)
        builders vide → AUCUN C_BuildOrder posé

[Joueur] sélectionne des peons puis clic droit sur le chantier   (geste SÉPARÉ)
   → AssignBuildersIntent{builder_ids, target_id}
   → _translate_assign_builders                         (À CRÉER — cf. § Delta)
        pour chaque peon avec C_BuilderCapability :
            add_component    C_BuildOrder.new()          (marqueur)
            add_relationship Rels.builds_for(chantier)   (le lien — ARCHITECTURE §8)

   → BuildOrderSystem
        si distance Chebyshev > 1 : pose C_MoveOrder vers cell adjacente libre
        si adjacent et cooldown == 0 : émet C_BuildHitEvent

   → ConstructionSystem._consume_hits
        progress += contribution ; HP lerp 1 → max_hp
        à progress >= work_required → _finalize_completed :
            retire C_UnderConstruction
            ajoute on_complete_components (Resource.duplicate())
            libère les peons (retire C_BuildOrder + relation R_BuildsFor)
            animation display passe "construction" → "idle"
```

Points clés de la machine d'états :

- **Chantier posé vide** (`builders = []`, `HP = 1`, `progress = 0`). Le peon
  rejoint **après** la pose (modèle C&C95, décision D1 historique). Le champ
  `BuildIntent.peon_ids` est conservé pour compatibilité mais **ignoré** par
  `_translate_build` dans le flow nominal.
- **`_translate_build` ne valide rien** : c'est un tuyau. Toute la cohérence
  (atomicité du claim, débit wood, vérif graphe) est portée par
  `PlacementSystem` — c'est de la simulation, toujours active.
- L'attachement post-pose (`AssignBuildersIntent`) est le **même geste** que
  « rejoindre un chantier existant » — pas une feature séparée. Voir
  [RECRUITMENT.md](RECRUITMENT.md) pour le rapprochement avec la production.
- L'approche des peons vers le footprint (distance Chebyshev, cell adjacente
  libre) relève de [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md).

### Composants (vérifiés en source — `res://ecs/components/`)

| Composant | Rôle | Champs notables |
|---|---|---|
| `C_BuildingPlacementRequest` | Intention de pose, sur entité-event jetable | `recipe` (non `@export`), `origin_cell: Vector2i`, `faction: C_Faction.Team`, `builders: Array[Entity]` (vide au nominal) |
| `C_UnderConstruction` | Marqueur « chantier en cours » ; bloque l'ajout des `on_complete_components` | `progress: float`, `work_required: float` |
| `C_BuildOrder` | **Marqueur** « peon affecté à un chantier » (pilote l'état d'affichage BUILDING) | plus de champ `target` — le lien vit dans la relation `R_BuildsFor` (ARCHITECTURE §8) |
| `C_BuilderCapability` | Marque un peon capable de construire | — |
| `C_BuildHitEvent` | Coup de construction émis par un peon adjacent | — |
| `C_BuildingCancelRequest` | Demande d'annulation d'un chantier | `target`, `faction` (lue sur l'entité, anti-triche) |
| `C_GridFootprint` | Empreinte spatiale du bâtiment sur la grille | cells du footprint |
| `C_Faction` | Équipe propriétaire | `team: C_Faction.Team` |
| `C_Buildable` | Marqueur constructible | — |

Pipeline d'entrée et choix du Sequencer : voir
[INPUT_SEQUENCING.md](INPUT_SEQUENCING.md).

---

## Pose & fantôme — PlacementController V2

> **D-CONSO-3 appliquée.** L'ancien `BUILD_FLOW §2.4` (3 couleurs
> vert/rouge/jaune) et `BUILD_FLOW §4.1` (`Node2D` + `ColorRect`, validité
> **globale**) sont **OBSOLÈTES**. Ne pas s'y référer pour l'implémentation.

### Type & rendu

- `PlacementController` est un **`Node`** (pas `Node2D`). Il ne porte **aucun
  rendu propre**, aucun enfant `Ghost`/`ColorRect`. C'est un sibling neutre dans
  l'arbre, au même titre que `InputManager` ou `EventRouter`.
- Le fantôme est dessiné sur le `TileMapLayer` existant
  **`UILayers/BuildingLayer`** (référencé via `@export var building_layer`),
  cell par cell, avec `set_cell` / `erase_cell` ciblés (pas de `clear()` global,
  pas de `TileMapPattern`, pas de `self_modulate`).

Constantes de preview (sur `BuildingRecipe`, tileset `res://map/default_tileset.tres`) :

| Constante | Valeur | Sens |
|---|---|---|
| `PREVIEW_TILE_SOURCE_ID` | `2` | source atlas (`Blank_Triple.png`) |
| `PREVIEW_TILE_OK_ATLAS` | `Vector2i(1, 0)` | tuile **verte** = cell libre (OK) |
| `PREVIEW_TILE_KO_ATLAS` | `Vector2i(2, 0)` | tuile **rouge** = cell occupée / hors carte (KO) |

`_painted_cells: Array[Vector2i]` mémorise les cells peintes pour un effacement
ciblé (cleanup à chaque déplacement et à `exit_mode`).

### Validité PAR CELL

Chaque cell du footprint affiche **sa propre** validité, indépendamment des
autres : un Castle 2×2 à cheval sur un arbre montre 3 cells vertes + 1 rouge
(et non 4 rouges comme dans l'ancienne validité globale).

| Condition (par cell) | Tuile |
|---|---|
| `MapManager.is_footprint_free([cell])` → `true` | `(1, 0)` vert OK |
| sinon (occupée ou hors graphe) | `(2, 0)` rouge KO |

Une cell hors carte / désactivée fait échouer `is_footprint_free([cell])` →
rouge, sans cas particulier à coder. Le footprint qui déborde est donc visible.

### Position du curseur

Lue via **`InputManager.get_pointer_world_position()`** (getter **pull-based**
renvoyant `action_pointer_position.value_axis_2d`), **jamais**
`get_global_mouse_position()`. Pull-based car le `PlacementController` lit la
valeur à 60 Hz dans son propre `_process` ; un signal par frame n'apporterait
rien et pourrait manquer un rafraîchissement quand la souris est immobile mais
que l'état du graphe change par effet de bord.

### Origin du footprint

`origin_cell = MapManager.world_to_cell(world_pos)` = **cell sous la souris** =
**coin haut-gauche logique** du footprint. Les `recipe.footprint_cells`
(offsets relatifs) sont translatés par `origin_cell` pour obtenir les cells
absolues. Cohérent avec `PlacementSystem` qui calcule `cells = origin_cell + offset`.

### Boucle `_process`

```
1. world_pos  = input_manager.get_pointer_world_position()
2. origin_cell = MapManager.world_to_cell(world_pos)
3. si origin_cell == _last_origin_cell : return        (pas de repaint inutile)
4. _erase_painted()                                    (efface l'ancien rendu)
5. pour chaque offset de recipe.footprint_cells :
       cell  = origin_cell + offset
       atlas = OK si is_footprint_free([cell]) sinon KO
       building_layer.set_cell(cell, SOURCE_ID, atlas)
       _painted_cells.append(cell)
6. _last_origin_cell = origin_cell
```

### Mode SINGLE-SHOT

`try_commit(world_pos)` :

```
1. si _recipe == null : return false
2. cells = footprint absolu depuis origin_cell
3. si NOT MapManager.is_footprint_free(cells) : return false   (revalidation
       globale fraîche, indépendante du cache de rendu — pas de race)
4. émettre BuildIntent{recipe_id = _recipe.label, target_cell = origin_cell, peon_ids = []}
   via ClientGateway.submit_intent
5. exit_mode()                                                  (sortie immédiate)
6. return true
```

Une pose valide **ferme immédiatement** le mode. Pour reposer, le joueur
reclique le bouton de la recette. (La pose successive de l'ancien test_07 était
une commodité de scène, pas un choix de gameplay.)

### Validation client = cosmétique

La coloration et le rejet du clic invalide sont **purement cosmétiques** : ils
évitent d'émettre un Intent inutile. **L'autorité reste serveur** :
`PlacementSystem` **revalide** tout au tick suivant (footprint, graphe A*, wood,
prereqs) et rejette silencieusement si l'état a changé entre le hover et le clic
(conforme SPECS §5 « si une condition échoue, rien ne se passe »). **Aucun
anti-triche côté client.** Le claim du footprint reste un canal séparé des
claims de node — voir [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md).

### Sortie de mode

`cancel_mode()` = `exit_mode()` : efface `_painted_cells` du `BuildingLayer` et
remet `_recipe = null`. Déclenché par clic droit ou Escape (routés par
`EventRouter`). Aucune trace ne doit rester sur le `BuildingLayer`.

---

## Catalogue & recettes

### `BuildingRecipe`

Resource de base (`var` simple ; `@export` réservé aux Components par
convention). Champs : `label: StringName`, `footprint_cells` (offsets relatifs
`Vector2i`), `wood_cost`, `work_required`, `max_hp`, `prereqs: Array[StringName]`,
`on_complete_components`, `display_scene`.

`display_scene` n'existe que **côté client** (le serveur ne sait pas afficher).
Les constantes `PREVIEW_TILE_*` (cf. section précédente) vivent sur cette classe.
Les sous-classes (`RecipeHouse`, `RecipeTower`, `RecipeCastle`) ne portent que
les données ; `footprint_cells` reste la **source unique** du footprint, le
`PlacementController` itère lui-même sur les offsets.

### `BuildingCatalog`

- **`Resource`**, **PAS autoload.** Instanciée et peuplée par le bootstrap de la
  scène de partie, puis **injectée par référence** dans les sites consommateurs
  (`PlacementController`, `LocalSequencer`).
- API : `register(recipe)`, `get(recipe_id) -> BuildingRecipe`,
  `list() -> Array[BuildingRecipe]`, helper `static build_default()`.
- **Pourquoi pas autoload** : aucun état trans-scène à préserver ; set de
  recettes potentiellement variable par mode / faction / mod ; l'injection
  explicite force à clarifier *quel* catalogue (client ou serveur) est consommé
  sur chaque site.

**Séparation client / serveur** :

| Vue | Contient | Lecteur |
|---|---|---|
| **Catalogue client** | recette complète (footprint + `display_scene` + icône + nom + coûts) | `PlacementController`, futur HUD |
| **Catalogue serveur** | règles pures : footprint + costs + prereqs + max_hp + work_required + on_complete_components. **PAS `display_scene`.** | `_translate_build` (résolution autoritaire) |

- **V1 loopback (mono-process)** : une seule instance partagée par référence
  entre client et serveur-en-loopback. Aucune divergence possible.
- **Networked (futur)** : deux instances distinctes, une par process, chargées
  depuis le même manifeste (versioning explicite, anti-triche par construction).
  La scène cliente ne transmet rien au serveur.

### Catalogue initial (Knights / faction PLAYER) — valeurs de BUILD_FLOW §6

| Recette | `label` | Footprint (offsets) | `wood_cost` | `work_required` | `max_hp` | `prereqs` | `on_complete_components` | Asset |
|---|---|---|---|---|---|---|---|---|
| House | `&"house"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 50 | 80 | 300 | `[]` | `[]` (cosmétique V1 ; futur `C_PopulationCap`) | `Knights/Buildings/House/` |
| Tower | `&"tower"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 100 | 120 | 400 | `[&"house"]` | `[C_AttackCapability + C_Detection]` (inerte V1) | `Knights/Buildings/Tower/` |
| Castle | `&"castle"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 200 | 300 | 800 | `[&"tower"]` | `[C_ResourceDropoff{wood,food,gold}]` | `Knights/Buildings/Castle/` |

Notes : House cosmétique (aucun prereq, test du flow le plus simple) ; Tower
constructible mais ne tire pas en V1 ; Castle reste aussi posé directement à
l'init en V1 (`e_castle`) — migration vers la voie `PlacementSystem` standard
hors scope. **Important pour l'intégration V2** : ces recettes sont intégrées à
**`wood_cost = 0`** tant que l'état jaune n'existe pas (voir Hors scope).

### Claim du footprint

`PlacementSystem` réserve le footprint via **`MapManager.claim_footprint(cells)`**
(façade statique → `MapManagerCore`). Opération **atomique** : si une seule cell
échoue, rien n'est claimé et la pose est rejetée. Le claim pose un
`set_node_disabled` **permanent** sur les nodes des cells (le bâtiment occupe
l'espace tant qu'il existe). Le **footprint est un canal séparé** des claims de
node d'unité — voir [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md). Libération par
`MapManager.release_footprint(cells)` à l'annulation ou à la destruction.

---

## Annulation

- **Déclencheur** : le joueur **sélectionne le chantier** (clic) puis presse la
  **hotkey Delete**. **Pas de bouton UI en V1** (panneau d'inspection hors
  scope).
- **Routage** : `EventRouter._on_hotkey_pressed("cancel_selection")` → si la
  sélection contient au moins un chantier, émet
  `CancelIntent{entity_ids = [chantiers sélectionnés]}`.
- **`_translate_cancel`** : pour chaque `entity_id`, si l'entité a
  `C_UnderConstruction`, fabrique une entité-event portant
  `C_BuildingCancelRequest{target = entité, faction = entité.C_Faction.team}`.
  La `faction` est **lue sur l'entité elle-même** (anti-triche : on ne fait pas
  confiance à une valeur transmise par le client).
- **`BuildCancelSystem`** : `release_footprint` + remboursement **100 % du wood**
  + détache les peons (retire `C_BuildOrder` + relation `R_BuildsFor`) + retire l'entité chantier.
- **Condition** : uniquement si le chantier est en `C_UnderConstruction`. Un
  **bâtiment terminé ne peut pas être annulé** (Delete sans effet).

---

## Critères d'acceptation testables

À vérifier sur la scène d'intégration (test_09 ou équivalent) une fois la V2 livrée.

### Fantôme cell-par-cell

- [ ] Clic sur une recette → footprint 2×2 dessiné sur `BuildingLayer` à la cell sous la souris.
- [ ] Déplacement souris → le footprint suit ; la cell précédente est **complètement effacée** (pas de traînée).
- [ ] Zone entièrement libre → les 4 tuiles **vertes** (`(1,0)`).
- [ ] Zone entièrement occupée → les 4 tuiles **rouges** (`(2,0)`).
- [ ] Survol **partiel** (à cheval libre / arbre) → certaines vertes, d'autres rouges, selon la disponibilité réelle de chaque cell.
- [ ] Survol **en bordure** (footprint qui déborde) → cells hors graphe en rouge ; cells dans la map selon leur disponibilité propre.
- [ ] Après `exit_mode` (clic droit / Escape) → `BuildingLayer` vide, aucune trace.

### Single-shot

- [ ] Clic gauche sur zone **entièrement valide** → chantier apparaît **et le mode se ferme immédiatement** (preview disparaît).
- [ ] Pour reposer, il faut recliquer le bouton de la recette.
- [ ] Clic gauche sur zone avec **au moins une cell rouge** → mode reste actif, aucune pose, rendu inchangé.

### Pipeline G.U.I.D.E

- [ ] Le `PlacementController` ne fait **aucun** appel à `get_global_mouse_position()` (grep source).
- [ ] La position du curseur transite par `InputManager.get_pointer_world_position()`.

### Machine d'états ECS

- [ ] Pose nominale : un chantier vide apparaît (`HP=1`, `progress=0`, `builders=[]`), aucun peon ne s'y rend tant que `AssignBuildersIntent` n'est pas émis.
- [ ] Sélectionner des peons + clic droit sur le chantier → ils s'approchent et la progression / HP montent.
- [ ] Ajouter un peon supplémentaire en cours de route → la progression accélère.
- [ ] À finalisation : `C_UnderConstruction` retiré, `on_complete_components` ajoutés, peons libérés, animation `idle`.

### Claim & pathfinding

- [ ] Pose d'un bâtiment → les nodes des cells du footprint sont désactivés (claim atomique permanent).
- [ ] Une unité traversant la zone contourne le chantier.

### Annulation

- [ ] Chantier à ~50 % sélectionné + Delete → disparaît, footprint libéré, wood remboursé à 100 %, peons redeviennent idle.
- [ ] Delete sur un bâtiment **terminé** → aucun effet.

### Autorité serveur

- [ ] `BuildIntent.target_cell` hors carte → `claim_footprint` échoue, aucun débit, aucun spawn.
- [ ] `BuildIntent` avec `recipe_id` inconnue → `_translate_build` log un warning, aucun composant posé.
- [ ] Double pose concurrente sur la même cell → le 2ᵉ `BuildIntent` est rejeté silencieusement par `PlacementSystem`, aucun débit wood.

---

## Évolution planifiée — bâtiment en entity-prefab (D-CONSO-6, non engagé)

> **Statut : PLANIFIÉ, non engagé.** Cible décidée (D-CONSO-6, cf.
> [README.md](README.md)). **N'est PAS implémentée** : le flow actuel
> (`PlacementSystem` assemble l'`Entity` à la main + `on_complete_components`
> ajoutés au finalize) reste en vigueur. À exécuter par étapes après go.

### Pourquoi

Deux chemins de spawn divergent aujourd'hui :
- **chantier** : `PlacementSystem._spawn_building` assemble l'`Entity` à la main et attache le display **hors** du pattern entity-prefab §5.2 (y-sort) ;
- **instant / bootstrap** : `UnitFactory.spawn_building_from_recipe` instancie le prefab `e_castle.tscn`.

Et le jeu de composants du bâtiment **fini** est **éclaté** (Castle : `C_ResourceDropoff` dans `e_castle.gd::define_components()`, `C_ProductionCapability` dans `recipe_castle.on_complete_components`). L'en-tête de `e_castle.gd` annonce déjà la cible : « quand la construction entrera, ajouter `C_Buildable` + `C_UnderConstruction` via PlacementSystem ».

### Distinction clé : bâtiment ≠ unité

Un bâtiment a une **pré-phase placement + construction** qui a besoin de données (footprint, coût, `work_required`, prérequis, fantôme) **avant que l'entité existe**. Une unité spawn déjà formée. → Les bâtiments **gardent une recette** même après migration prefab ; ils ne se réduisent pas à « juste un prefab » comme les unités.

### Cible

- **Recette = donnée de placement seule** : footprint, `wood_cost`, `work_required`, `prereqs`, + référence au prefab.
- **Entité finie = entity-prefab** `e_<bât>.tscn` + `define_components()` (composants fonctionnels + display). Remplace `on_complete_components`.
- **Construction par gating** : `PlacementSystem` instancie le prefab et superpose `C_Buildable` + `C_UnderConstruction` + HP→1 ; `ConstructionSystem._finalize_completed` ne fait plus qu'**enlever `C_UnderConstruction`**. Composants fonctionnels **présents mais inertes** pendant le chantier (`with_none([C_UnderConstruction])` sur chaque système fonctionnel).

### Travail (par étapes)

1. **Correction `@export`** (ARCHITECTURE §1.2) — *fait* : débloque recette→`.tres`.
2. **Audit de gating** : ajouter `with_none([C_UnderConstruction])` aux systèmes fonctionnels de bâtiment (recrutement / `C_ProductionCapability`, dépôt / `C_ResourceDropoff`, futur tower / `C_AttackCapability`). **Risque principal** : un garde oublié = un chantier 1 HP fonctionnel.
3. **Créer `e_house.tscn` + `e_house.gd`** (n'existent pas ; seul `display_house` existe) — `define_components()` finis (vide pour House V1).
4. **`PlacementSystem`** : instancier le prefab (réf. recette) + overlay chantier au lieu d'assembler à la main ; supprimer l'attache display ad hoc (le prefab gère §5.2). Unifie avec le chemin instant.
5. **Supprimer `on_complete_components`** de `BuildingRecipe` + le `.duplicate()` au finalize.
6. **Migrer `recipe_house` → `.tres`** (cas trivial), valider sur **test_10**, puis Castle.

### Points d'attention

- **Identité d'entité préservée** : chantier et bâtiment fini = **la même entité** (pas de swap — sinon casse sélection, `R_BuildsFor`, identité réseau). Le gating respecte ça.
- **HP** : `define_components` pose `current_hp = max_hp` ; l'overlay chantier force `current_hp = 1` au spawn (puis `ConstructionSystem` interpole).
- **`instant_complete`** devient simplement « instancier le prefab sans overlay chantier » — le raccourci actuel disparaît naturellement.

---

## Hors scope / V2

- **3ᵉ état « ressources insuffisantes » (jaune)** : **HORS SCOPE V2.** Pas de
  tuile `(3, 0)` dans le tileset ; les recettes d'intégration sont à
  `wood_cost = 0` en attendant. Le check stockpile reste exécuté par
  `PlacementSystem` côté serveur (rejet silencieux). À ajouter quand
  `wood_cost > 0` deviendra pertinent : tuile `(3, 0)` source `2` + nouvelle
  branche dans le choix d'atlas du `_repaint`. *(L'ancien `BUILD_FLOW §2.4`
  décrivait un 3ᵉ état jaune : obsolète.)*
- **Animation du fantôme** (pulse, fade) : statique en V2.
- **Affichage du nom / coût de la recette** sous le curseur : porté par un HUD
  canonique ultérieur, pas par le `PlacementController`.
- **Preview du `display_scene`** (silhouette translucide du bâtiment par-dessus
  le quadrillage) : V3 si le quadrillage seul s'avère insuffisamment lisible.
- **Multi-pose** (poser en série sans recliquer) : exclu par D5 (single-shot) ;
  réintroductible via un modifier Shift+clic qui empêche `exit_mode`.
- **Panneau d'inspection du bâtiment** (HP, file de production), **bouton UI
  d'annulation**, **indicateurs de stockpile** : V2.
- **Production d'unités depuis bâtiments** : flow distinct, voir
  [RECRUITMENT.md](RECRUITMENT.md).
- **Réparation** (`C_RepairOrder` sur bâtiment endommagé) : non couvert.
- **Anti-triche ownership** sur `AssignBuildersIntent` (peon.faction ==
  target.faction) : à blinder côté serveur au branchement réseau, voir
  [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md).
- **`AuthoritativeSequencer`** (validation timestamp/ownership, catalogue
  serveur, log append-only, broadcast) : futur. En V1, `LocalSequencer`
  (loopback, tuyau pur, aucune validation). Pipeline et bascule
  `connect_loopback` / `connect_networked` détaillés dans
  [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md).
- **Migration `e_castle`** vers la voie `PlacementSystem` standard : en V1, le
  Castle initial reste posé directement.

---

## Pointeurs

- [SPATIAL_CLAIMS.md](SPATIAL_CLAIMS.md) — `claim_footprint` / `release_footprint`, canal footprint vs claims de node.
- [INPUT_SEQUENCING.md](INPUT_SEQUENCING.md) — pipeline entrée → Intent → `LocalSequencer` / `AuthoritativeSequencer`, horloges, G.U.I.D.E.
- [RECRUITMENT.md](RECRUITMENT.md) — production d'unités (geste UI distinct), parenté avec l'attachement post-pose.
- [MOVEMENT_PATHFINDING.md](MOVEMENT_PATHFINDING.md) — approche des peons vers le footprint (Chebyshev, cell adjacente).
- Sources vérifiées : `res://ecs/components/` (composants `C_Build*`, `C_UnderConstruction`, `C_GridFootprint`, `C_Faction`), `res://map/map_manager.gd` / `map_manager_core.gd` (footprint API).
- **Historique (non maintenu)** : `refactor/archive/BUILD_FLOW.md`, `refactor/archive/PLACEMENT_CONTROLLER_V2.md`.
