# Flow joueur de création de bâtiments — Spec technique

> Document de référence pour l'implémentation. Lu en complément de
> `SPECS.md` §5 (fonctionnel) et `ARCHITECTURE.md` §7 (pipeline d'entrée).
> Couvre exclusivement le **flow joueur** : UI → placement → construction.
> La simulation côté ECS (PlacementSystem, BuildOrderSystem, ConstructionSystem,
> BuildCancelSystem) est déjà en place et **n'est pas modifiée** par ce doc.

---

## 1. État de référence et écart

### 1.1 Acquis (en place et fonctionnel)

Côté simulation, la boucle complète existe :

```
C_BuildingPlacementRequest ──► PlacementSystem ──► spawn building
                                  + C_BuildOrder sur peons (si listés)

C_BuildOrder ──► BuildOrderSystem ──► approche + C_BuildHitEvent

C_BuildHitEvent ──► ConstructionSystem._consume_hits ──► progress + HP lerp
                ──► _finalize_completed (à progress ≥ work_required)
                      ──► retire C_UnderConstruction
                      ──► ajoute on_complete_components (.duplicate())
                      ──► libère peons

C_BuildingCancelRequest ──► BuildCancelSystem ──► release footprint
                              + remboursement 100 % wood
                              + détache peons + remove entity
```

Les composants existants : `C_BuildingPlacementRequest`, `C_BuildingCancelRequest`,
`C_BuildOrder`, `C_BuilderCapability`, `C_UnderConstruction`, `C_Buildable`,
`C_GridFootprint`, `C_BuildHitEvent`.

`BuildingRecipe` (base, `var` simple — conforme convention `@export` réservé
aux Components) : `label`, `footprint_cells` (offsets relatifs),
`wood_cost`, `work_required`, `max_hp`, `prereqs: Array[StringName]`,
`on_complete_components`, `display_scene`.

Côté pipeline d'entrée :

- `Sequencer._translate_build(BuildIntent)` existe en stub (`push_warning`).
- `Sequencer._translate_cancel(CancelIntent)` existe en stub.
- `BuildIntent { recipe_id: StringName, target_cell: Vector2i, peon_ids: Array[int] }` est défini (`res://client/intent/build_intent.gd`).
- `ClientGateway.submit_intent(intent)` est en place.
- `InputManager` émet 5 signaux purs (`click`, `right_click`, `drag_completed`, `hotkey_pressed`, `camera_axis`).
- `EventRouter` est posé comme node de scène dans `test_02` mais reste inerte (les scènes test appellent encore `ClientGateway.submit_intent` directement).

### 1.2 Écart à combler

Tout ce qui suit est **manquant** :

1. **Catalogue de recettes concrètes** : aucune `.tres` ni sous-classe de `BuildingRecipe` ne définit un bâtiment constructible. `e_castle` est posé directement à l'init de partie, sans passer par `PlacementSystem`.
2. **Catalogue de recettes** : `BuildIntent` porte une `recipe_id: StringName`, mais aucune table `StringName → BuildingRecipe` n'existe côté serveur (le `_translate_build` est un stub).
3. **HUD de production** : aucun panneau ne liste les recettes disponibles. `res://ui/` n'existe pas.
4. **Mode placement client** : aucun fantôme, aucun feedback de validité, aucune machine d'état UI.
5. **Sortie via clic** : aucun chemin entre le clic gauche et l'émission d'un `BuildIntent`.
6. **Attachement post-pose** : la spec SPECS §5 mentionne « clic rejoindre » comme prévu mais non implémenté. Pas d'Intent dédié, pas de mode UI dans l'EventRouter.
7. **Annulation côté joueur** : `C_BuildingCancelRequest` existe, aucun déclencheur joueur.
8. **Branchement effectif** : le `_translate_build` doit poser `C_BuildingPlacementRequest`, le `_translate_cancel` doit poser `C_BuildingCancelRequest` quand la cible est un chantier.
9. **Visuel chantier** : les recettes n'ont pas de display_scene branchée ; aucune scène de bâtiment construite côté display sauf `display_castle` (qui n'utilise pas l'animation "construction"/"idle").

---

## 2. Décisions de design (this doc)

### 2.1 D1 — Désignation des peons après la pose, pas pendant

**Décision** : le joueur **pose un chantier vide**, puis ordonne à des peons
de le rejoindre via clic droit. Modèle Command & Conquer 1995.

**Pourquoi** :

- Découple les deux gestes joueur (« je décide où poser » vs « j'affecte de la main-d'œuvre ») — chacun est un acte indépendant et compréhensible.
- Le `BuildIntent` reste minimal (`recipe_id`, `target_cell`), sans payload lourd `peon_ids` à valider côté serveur.
- Permet trivialement « rejoindre un chantier existant » plus tard — c'est le **même** geste joueur, pas une feature séparée.
- Permet la stratégie « poser maintenant, affecter quand un peon se libère » sans introduire de mécanique d'attente sur le placement.

**Conséquences directes** :

- `BuildIntent.peon_ids` devient **vide** dans le flow nominal (champ conservé pour compatibilité avec INPUT_PIPELINE §3.1, mais ignoré par `_translate_build`).
- `C_BuildingPlacementRequest.builders` reste vide à la pose.
- Un **nouvel Intent** est nécessaire pour l'attachement post-pose (cf. §5).

### 2.2 D2 — Mode placement piloté par un `PlacementController` côté scène, pas par l'EventRouter

**Décision** : le mode placement vit dans un **node de scène dédié** (`PlacementController`), pas dans `EventRouter`. L'EventRouter délègue le traitement des events au PlacementController quand le mode est actif.

**Pourquoi** :

- Le mode placement a un état riche (recette sélectionnée, position fantôme, validité courante, faction du joueur) et un rendu Node2D (le fantôme). L'EventRouter doit rester un **routeur stateless** (cf. INPUT_PIPELINE §2.2 — sa responsabilité est l'interprétation par contexte, pas la gestion de modes complexes).
- INPUT_PIPELINE §8 liste explicitement « modes UI multiples (placement de bâtiment, rally point, menu radial) » comme **hors scope du périmètre minimal EventRouter**. Ce doc lève cette restriction pour le mode placement uniquement.
- Le PlacementController est un controller MVC classique côté client : View = fantôme Node2D, Model = recette sélectionnée + état de validité, Controller = lui-même.

**Modèle d'interaction** :

```
EventRouter._on_click(world_pos, modifiers):
    if PlacementController.is_active():
        PlacementController.try_commit(world_pos)   # pose ou ignore
    else:
        # logique normale : sélection, ordre, etc.

EventRouter._on_right_click(world_pos, modifiers):
    if PlacementController.is_active():
        PlacementController.cancel_mode()           # sort du mode
    else:
        # logique normale : right-click intelligent

EventRouter._on_hotkey_pressed("escape"):
    if PlacementController.is_active():
        PlacementController.cancel_mode()
```

L'EventRouter ne sait rien des recettes ni du fantôme — il sait seulement si
le mode placement est actif et délègue.

### 2.3 D3 — Origin du fantôme = cell sous la souris

**Décision** : la cell sous le curseur de la souris est `origin_cell` de la
requête (coin haut-gauche logique du footprint). Le fantôme affiche le
footprint complet à partir de ce coin.

**Pourquoi** :

- Cohérent avec `PlacementSystem._spawn_building` qui calcule `cells = req.origin_cell + offset`.
- Déterministe et simple — pas de barycentre à calculer, pas d'arrondi.
- Le joueur voit directement les cells du footprint colorées : la cell de la souris est la cell « ancre », les autres s'étalent vers le bas/droite selon les offsets de la recette.

**Évolution future possible** : ajouter un `anchor_offset: Vector2i` à la
recette pour centrer visuellement le footprint sous la souris pour les
formes non rectangulaires (L, T, U). Hors scope du V1.

### 2.4 D4 — Validation visuelle temps réel à 60 Hz côté client

**Décision** : pendant le mode placement, le fantôme se met à jour à chaque
frame (`_process`) avec sa couleur reflétant la validité courante.

États visuels du fantôme :

| État | Couleur | Condition |
|---|---|---|
| Valide | vert translucide (`Color(0.4, 1.0, 0.4, 0.4)`) | toutes les cells dans le graphe A* libres + wood suffisant + prereqs satisfaits |
| Footprint invalide | rouge translucide (`Color(1.0, 0.3, 0.3, 0.4)`) | au moins une cell hors graphe ou occupée |
| Ressources insuffisantes | jaune translucide (`Color(1.0, 0.9, 0.3, 0.4)`) | footprint libre mais wood insuffisant |
| Prérequis manquants | jaune translucide identique | footprint libre, wood OK, mais un prereq manque |

**Pourquoi pas une simple binaire vert/rouge** : l'utilisateur a besoin de
savoir si l'invalidité vient du terrain (déplacer la souris) ou d'autre
chose (rentrer chez soi farmer). La distinction footprint vs ressources est
le minimum vital.

**Validation finale au clic** : revalidée par `PlacementSystem` côté serveur
(la sécurité ne repose pas sur la lecture client — si l'état change entre
le hover et le clic, le système rejette silencieusement, conforme à SPECS §5).

### 2.5 D5 — Annulation déclenchée par sélection du chantier + hotkey

**Décision** : pour annuler un chantier, le joueur sélectionne le chantier
puis presse une hotkey (par défaut **Delete**). Pas de bouton UI au V1 (UI
de panneau d'inspection hors scope).

**Pourquoi cette voie** :

- La sélection des bâtiments doit exister de toute façon (pour afficher leur état, pour les cibler à la réparation, etc.). On la consomme ici sans introduire de nouveau geste.
- Hotkey Delete est universel et évite le « clic droit sur chantier qui pourrait dire autre chose ».
- Pas de risque d'annulation accidentelle par clic mal placé.

**Conditions d'annulation** (SPECS §5 inchangée) : uniquement si le chantier
est en `C_UnderConstruction` ; un bâtiment terminé ne peut pas être annulé.

**Intent utilisé** : `CancelIntent { entity_ids: [chantier_id] }`. Le
`_translate_cancel` doit reconnaître le contexte « entity_id est un chantier »
et poser un `C_BuildingCancelRequest`. Cf. §5.4.

### 2.6 D6 — `BuildingCatalog` est une Resource possédée par la scène, pas un autoload

**Décision** : le catalogue de recettes est une `Resource` instanciée et peuplée par le bootstrap de la scène de partie. Il est ensuite injecté par référence dans les sites consommateurs (`PlacementController`, `Sequencer`). **Pas autoload.**

**Pourquoi pas autoload** :

- Le catalogue n'a **aucun état trans-scène** à préserver (contrairement au `ClientGateway` qui justifie son statut autoload par la connexion réseau qui survit aux scènes — cf. INPUT_PIPELINE §2.3).
- Hors partie (menu, lobby, écran titre), le catalogue est inutile. Son cycle de vie est naturellement aligné sur la scène de partie. Même raisonnement que `EventRouter` (cf. INPUT_PIPELINE §2.2).
- Le set de recettes peut varier par mode de jeu, par faction, par version serveur, par mod. Un singleton global rend cette variabilité plus pénible à exprimer.
- **Anti-couplage caché** : un autoload encourage les call sites à appeler `BuildingCatalog.get(&"house")` partout sans poser la question « est-ce le catalogue client ou serveur ? ». L'injection explicite force la clarté.

**Séparation conceptuelle client / serveur** :

| Vue | Contient | Lecteur |
|---|---|---|
| **Catalogue client** | recette complète (footprint + sprite + icon + nom localisé + coûts) | `PlacementController` (fantôme, validation visuelle), futur HUD |
| **Catalogue serveur** | sous-ensemble strict « règles » : footprint + costs + prereqs + max_hp + work_required + on_complete_components. **PAS `display_scene`.** | `Sequencer._translate_build` (résolution + validation autoritaire) |

**En V1 mono-process (loopback)** : une seule instance `BuildingCatalog` partagée par référence entre client et serveur-en-loopback. Aucune divergence possible. Le bootstrap fait :

```
var catalog := BuildingCatalog.build_default()
_placement_controller.catalog = catalog
_sequencer.set_catalog(catalog)
```

**À terme (networked)** : deux instances distinctes, une par process. Chaque process bootstrape sa Resource depuis un manifeste partagé (versioning explicite, anti-triche par construction). La scène cliente ne passe rien au serveur — elle ne fait pas autorité.

### 2.7 D7 — Deux sequencers distincts : `LocalSequencer` (solo, tuyau pur) et `AuthoritativeSequencer` (multi, futur)

**Décision** : la séparation solo / multijoueur se matérialise par **deux fichiers distincts**, deux classes distinctes. Pas de flag dans un fichier unique, pas de code de validation inerte.

| Mode | Fichier instancié | Rôle |
|---|---|---|
| **Solo (loopback)** | `local_sequencer.gd` — `LocalSequencer` (renommé depuis `sequencer.gd` actuel) | Tuyau pur : `submit(intent)` → buffer → `tick()` → `_translate_*` → ECS. **Aucune validation, aucun clamping, aucun log.** |
| **Multi (serveur dédié, futur)** | `authoritative_sequencer.gd` — `AuthoritativeSequencer` (à créer) | Filtre : clamping timestamp + ownership + check catalogue serveur + tri déterministe + log append-only + injection ECS serveur + broadcast snapshots. |

Le `ClientGateway` choisit selon le mode :

- `connect_loopback(local_sequencer: LocalSequencer)` → possède un `LocalSequencer` dans le process client.
- `connect_networked(transport)` → **pas de Sequencer côté client**. Le Gateway envoie au transport, l'`AuthoritativeSequencer` vit ailleurs.

**Pourquoi pas un fichier unique avec checks inertes en loopback** :

- Le code de validation aurait été du **code mort** en solo : il ne fait rien, mais il alourdit le fichier client et brouille son intention.
- Les checks anti-triche sont **conceptuellement orthogonaux** au rôle « tuyau ». Les coller dans le même fichier mélange deux responsabilités.
- Quand le serveur dédié arrivera, il aura **son propre catalogue serveur**, son propre log, sa propre gestion d'horloge — pas la peine de partager un fichier avec le client qui n'en a pas besoin.
- Anti-triche en solo = aucun sens (le client est sa propre source d'Intents, aucun incentive à se protéger contre soi-même). Si le joueur veut tricher dans sa partie, c'est sa partie, c'est son droit.

**Conséquence sur `_translate_build`** : il vit dans le `LocalSequencer` en solo. Il fait strictement résolution catalogue + pose de `C_BuildingPlacementRequest`. Aucune vérification. La cohérence ECS (atomicité claim, débit wood) reste portée par `PlacementSystem` — c'est de la **simulation**, toujours active. La distinction est explicitée en `ARCHITECTURE.md` §7.7 et `INPUT_PIPELINE.md` §2.4.A / §2.4.B.

---

## 3. Flow joueur (cas nominal)

```
État initial : aucune sélection, aucun mode UI actif.

1. Le joueur clique sur l'icône d'une recette dans le HUD de production
   (ou presse une hotkey de production, ex: B pour House).
       → HUD.on_recipe_button_pressed(recipe_id)
       → PlacementController.enter_mode(recipe)

2. Le mode placement est actif. Le curseur est remplacé par un fantôme
   du footprint de la recette, mis à jour à chaque frame :
   - position : suit la cell sous la souris (origin_cell = mouse_cell)
   - couleur : vert / rouge / jaune selon §2.4

3a. Clic gauche sur cell valide :
       → PlacementController.try_commit(world_pos)
           cell = MapManager.world_to_cell(world_pos)
           ClientGateway.submit_intent(BuildIntent.new(recipe_id, cell, []))
       → PlacementController.exit_mode()
       → Sequencer.submit -> _translate_build
           → pose C_BuildingPlacementRequest sur entity-event
       → PlacementSystem (tick suivant) :
           → revalide (footprint, wood, prereqs, graphe A*)
           → claim footprint, débite wood
           → spawn building avec C_UnderConstruction (HP=1, progress=0)
           → builders vide → aucun C_BuildOrder posé

3b. Clic gauche sur cell invalide :
       → PlacementController.try_commit ignore (push_warning silencieux)
       → reste en mode placement.

3c. Clic droit OU Escape :
       → PlacementController.cancel_mode()
       → reste en état initial, rien posé.

4. Le chantier apparaît sur la carte (display avec animation
   "construction"). HP visuel monte au fur et à mesure (1 → max_hp linéaire).

5. Le joueur sélectionne un ou plusieurs peons (clic ou box) — flow
   sélection normal, non modifié.

6. Le joueur clique droit sur le chantier.
       → EventRouter détecte qu'une entité est sous le curseur et
         qu'elle a C_UnderConstruction → fabrique un AssignBuildersIntent
       → ClientGateway.submit_intent(AssignBuildersIntent.new(
             builder_ids=selection, target_id=chantier.id))
       → Sequencer.submit -> _translate_assign_builders
           → pour chaque peon : si C_BuilderCapability présente,
             cmd.add_component(peon, C_BuildOrder.new(target=chantier))
       → BuildOrderSystem prend le relais : approche + hits.

7. Construction progresse, peons libérés à finalize, animation passe en
   "idle". Le bâtiment est fonctionnel (composants on_complete ajoutés).

8. Annulation pendant la construction :
       → joueur sélectionne le chantier (clic), presse Delete
       → EventRouter._on_hotkey_pressed("cancel_selection")
           → si sélection contient au moins un chantier :
             ClientGateway.submit_intent(CancelIntent.new(
                 entity_ids=[chantier_id pour chaque chantier sélectionné]))
       → Sequencer._translate_cancel
           → pour chaque id : si entité a C_UnderConstruction,
             pose C_BuildingCancelRequest
       → BuildCancelSystem : release footprint + rembours 100 % + détache
         peons + remove entity.
```

---

## 4. Surfaces nouvelles côté client

### 4.1 `PlacementController` (node de scène)

**Fichier** : `res://client/placement/placement_controller.gd`.
**Type** : `Node2D` (besoin du `_draw` ou de child Sprite2D pour le fantôme).

**API publique** :

```gdscript
class_name PlacementController extends Node2D

signal mode_entered(recipe: BuildingRecipe)
signal mode_exited

func enter_mode(recipe: BuildingRecipe) -> void
func exit_mode() -> void                    # alias cancel_mode pour clarté API
func cancel_mode() -> void                  # = exit_mode (nommé pour les callsites)
func is_active() -> bool
func try_commit(world_pos: Vector2) -> bool  # true si BuildIntent émis

# Lecture (pour HUD éventuel)
func current_recipe() -> BuildingRecipe
func current_validity() -> Validity         # enum interne
```

**État interne** :

- `_recipe: BuildingRecipe` (null si inactif)
- `_ghost: Node2D` (instance child créée à `enter_mode`, free à `exit_mode`)
- `_last_validity: Validity` (cache pour éviter de recalculer la couleur si rien n'a changé)
- `_faction: C_Faction.Team` (lu depuis un autoload `PlayerContext` ou injecté, cf. §6)

**`_process(delta)`** :

```
1. mouse_world = get_global_mouse_position()
2. cell = MapManager.world_to_cell(mouse_world)
3. mettre à jour position du _ghost (snap à cell_to_world_center)
4. recalculer validity (footprint libre ? wood ? prereqs ?)
5. si validity != _last_validity : changer couleur du _ghost
```

**Rendu du `_ghost`** : un `Node2D` parent + un `ColorRect` (ou Sprite tinted)
par cell du footprint, positionné via `cell_to_world_center(origin + offset)`.
Le fantôme peut afficher la silhouette du bâtiment par-dessus pour le confort
visuel (utiliser `recipe.display_scene` en mode preview translucide), mais
**ce n'est pas requis au V1** — un quadrillage coloré suffit pour valider
le flow.

**Cycle de vie** : instancié par la scène de partie en même temps que
`InputManager` et `EventRouter`. Injecté dans `EventRouter` via `@export`.

### 4.2 HUD de production (squelette minimal)

**Fichier** : `res://ui/hud/build_panel.gd` + `build_panel.tscn`.
**Type** : `Control` (panneau d'UI).

**Périmètre V1** :

- Une rangée de boutons en bas-droite de l'écran, un par recette du catalogue (cf. §7).
- Chaque bouton : icône (issue des assets) + nom + coût wood.
- Click → `PlacementController.enter_mode(recipe)`.
- Grisé si `wood < cost` OU si un `prereq` manque (lecture du stockpile et de la liste des bâtiments terminés de la faction).
- Refresh à chaque tick (lecture passive, pas de signal — simple et suffisant pour le V1).

**Hors scope V1** : panneau de production d'unités (depuis bâtiments),
panneau d'inspection (HP, info), boutons d'annulation côté UI.

### 4.3 `EventRouter` — ajouts

**Modifications minimales** (le squelette existe déjà selon INPUT_PIPELINE §11) :

```gdscript
# Champs nouveaux
@export var placement_controller: PlacementController

# Connexions signaux InputManager
func _on_click(world_pos, modifiers):
    if placement_controller.is_active():
        placement_controller.try_commit(world_pos)
        return
    # ... logique sélection existante

func _on_right_click(world_pos, modifiers):
    if placement_controller.is_active():
        placement_controller.cancel_mode()
        return
    # Détection contexte : entité sous le curseur ?
    var target := _find_entity_at(world_pos)
    if target and target.has_component(C_UnderConstruction):
        var builders := _selection_with_builder_capability()
        if not builders.is_empty():
            gateway.submit_intent(AssignBuildersIntent.new(
                builder_ids=builders, target_id=target.get_instance_id()))
            return
    # ... fallback move/attack/gather

func _on_hotkey_pressed(action_name):
    if placement_controller.is_active() and action_name in ["cancel_placement"]:
        placement_controller.cancel_mode()
        return
    if action_name == "cancel_selection":
        var construction_sites := _selection_filter_under_construction()
        if not construction_sites.is_empty():
            gateway.submit_intent(CancelIntent.new(
                entity_ids=construction_sites.map(func(e): return e.get_instance_id())))
        return
```

`_find_entity_at(world_pos)` : nouvelle méthode utilitaire — résout la cell,
trouve l'entité au footprint courant via `MapManager.entity_at_node(node_id)`
en élargissant aux 4 quadrants si nécessaire.

### 4.4 `PlayerContext` (nouvel autoload ou injection)

Le `PlacementController` a besoin de connaître la faction du joueur local
(pour valider wood + prereqs). Deux options :

- **Autoload `PlayerContext`** avec `var local_team: C_Faction.Team = C_Faction.Team.PLAYER` (simple, suffisant pour solo, à étendre quand le réseau attribuera l'équipe).
- **Injection** dans la scène de partie via `@export var local_team`.

**Décision V1** : injection via `@export` sur `PlacementController` et sur
`BuildPanel`. Pas d'autoload pour ne pas multiplier les singletons.
Bascule vers autoload si trois sites ou plus dupliquent l'injection.

---

## 5. Intents

### 5.1 `BuildIntent` (existant, comportement précisé)

```gdscript
class_name BuildIntent extends Intent
var recipe_id: StringName
var target_cell: Vector2i
var peon_ids: Array[int] = []   # conservé pour compat INPUT_PIPELINE,
                                 # toujours vide dans le flow nominal
```

**Note Intent** : seule la `recipe_id: StringName` traverse le pipeline. La recette elle-même n'est jamais transmise — chaque côté la résout via son propre catalogue (cf. D6, séparation client/serveur). C'est aussi ce qui garantira l'anti-triche en networked : le serveur ne fait confiance qu'à **son** catalogue.

`LocalSequencer._translate_build(intent)` — tuyau pur, aucune validation (cf. D7) :

```
1. recipe = _catalog.get(intent.recipe_id)         # _catalog injecté au bootstrap
2. si recipe == null : push_warning, return        # robustesse, pas anti-triche
3. fabriquer entity-event avec C_BuildingPlacementRequest :
     recipe = recipe
     origin_cell = intent.target_cell
     faction = C_Faction.Team.PLAYER               (V1 solo)
     builders = []                                  (intent.peon_ids ignoré, D1)
4. cmd.add_entity(event)
```

**Pas de revalidation.** La cohérence ECS (atomicité `claim_footprint`, débit wood, vérification graphe A*) reste entièrement portée par `PlacementSystem` au tick suivant — c'est la simulation elle-même, toujours active.

L'`AuthoritativeSequencer._translate_build` futur (serveur dédié) aura une logique distincte : vérifier que le peer_id émetteur a le droit de poser, que `recipe_id` existe dans **son** catalogue serveur, etc. Mais c'est un autre fichier, à écrire au moment du branchement réseau.

### 5.2 `AssignBuildersIntent` (nouveau)

```gdscript
class_name AssignBuildersIntent extends Intent
var builder_ids: Array[int]   # peons qui doivent rejoindre
var target_id: int            # chantier (entité avec C_UnderConstruction)
```

**Sérialisation** : `to_dict() = {peer_id, client_ts, builder_ids, target_id}`.

**Translate** :

```
1. target = instance_from_id(intent.target_id) as Entity
2. si target == null ou not has_component(C_UnderConstruction) : return
3. pour chaque peon_id :
     peon = instance_from_id(peon_id)
     si peon == null ou not has_component(C_BuilderCapability) : continue
     si peon a déjà C_BuildOrder pointant sur target : continue (idempotent)
     order = C_BuildOrder.new()
     order.target = target
     peon.add_component(order)
```

**Remarque ownership/anti-triche** : version V1 ne vérifie pas que le peon
appartient à la même faction que le chantier. À blinder côté serveur quand
le réseau sera branché (rejeter si `peon.faction != target.faction`).

### 5.3 `CancelIntent` (existant, comportement précisé)

```gdscript
class_name CancelIntent extends Intent
var entity_ids: Array[int]
```

`Sequencer._translate_cancel(intent)` (V1) :

```
1. pour chaque entity_id :
     entity = instance_from_id(entity_id)
     si entity == null : continue
     si entity.has_component(C_UnderConstruction) :
         # cas chantier : fabrique C_BuildingCancelRequest
         event = Entity.new()
         req = C_BuildingCancelRequest.new()
         req.target = entity
         req.faction = entity.get_component(C_Faction).team
         event.add_component(req)
         add_entity(event)
     elif entity.has_component(C_MoveOrder) or ... :
         # cas annulation d'ordres en cours sur unités — hors scope build flow,
         # à spécifier séparément.
         push_warning("CancelIntent: annulation d'ordres non-build non implémentée")
```

Le champ `faction` posé sur `C_BuildingCancelRequest` provient de l'entité
elle-même (anti-triche : le serveur ne fait confiance qu'à la faction du
chantier, pas à une valeur transmise par le client).

### 5.4 `BuildingCatalog` (Resource possédée par la scène — D6)

**Fichier** : `res://recipes/building_catalog.gd`.
**Type** : `Resource` (cohérent avec `BuildingRecipe` qui est déjà une Resource).
**Pas autoload.** Construit et peuplé par le bootstrap de la scène de partie, injecté par référence dans les sites consommateurs (`PlacementController`, `Sequencer`).

**Rôle** : table `StringName → BuildingRecipe`.

**API** :

```gdscript
class_name BuildingCatalog extends Resource
var _recipes: Dictionary[StringName, BuildingRecipe] = {}

func register(recipe: BuildingRecipe) -> void
func get(recipe_id: StringName) -> BuildingRecipe   # null si inconnu
func list() -> Array[BuildingRecipe]                 # pour le HUD

# Helper bootstrap V1 — instancie le catalogue par défaut programmatiquement.
# À terme : chargement depuis manifeste / .tres / mod.
static func build_default() -> BuildingCatalog
```

**Bootstrap (scène de partie)** :

```gdscript
func _ready() -> void:
    var catalog := BuildingCatalog.build_default()
    _placement_controller.catalog = catalog
    _sequencer.set_catalog(catalog)
    # ...reste du bootstrap ECS
```

**Population V1** : `build_default()` instancie programmatiquement les recettes du catalogue (cf. §6). Quand un éditeur de recettes existera, on basculera vers un chargement de `.tres` ou un manifeste.

**Séparation client / serveur** (cf. D6 §2.6) :

- **V1 mono-process (loopback)** : une seule instance partagée par référence. `PlacementController.catalog` et `Sequencer._catalog` pointent vers la même Resource. Aucune divergence possible.
- **Futur networked** : deux Resources distinctes, une par process. Chacune chargée depuis le **même manifeste** (versioning explicite). La Resource serveur n'a pas besoin du champ `display_scene` (le serveur ne sait pas afficher).

**Pourquoi pas autoload** : pas d'état trans-scène à préserver, set de recettes potentiellement variable par mode / faction / mod, et l'injection explicite force à clarifier quel catalogue (client ou serveur) est consommé sur chaque site. Cf. décision détaillée en §2.6.

---

## 6. Catalogue de recettes initial (V1)

Périmètre minimal pour valider le flow joueur de bout en bout. Trois
recettes côté Knights (faction PLAYER), pas de Goblins pour l'instant
(les Goblins n'ont pas de besoin de construction tant que l'IA ennemie
n'existe pas).

| Recette | `label` | Footprint (offsets) | `wood_cost` | `work_required` | `max_hp` | `prereqs` | `on_complete_components` | Asset |
|---|---|---|---|---|---|---|---|---|
| House | `&"house"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 50 | 80 | 300 | `[]` | `[]` (cosmétique au V1, futur : `C_PopulationCap`) | `Knights/Buildings/House/` |
| Tower | `&"tower"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 100 | 120 | 400 | `[&"house"]` | `[C_AttackCapability + C_Detection (configurés en garde)]` | `Knights/Buildings/Tower/` |
| Castle | `&"castle"` | `[(0,0),(1,0),(0,1),(1,1)]` (2×2) | 200 | 300 | 800 | `[&"tower"]` | `[C_ResourceDropoff{wood,food,gold}]` | `Knights/Buildings/Castle/` |

**Notes** :

- **Castle constructible** : actuellement `e_castle` est posé directement à
  l'init. Avec le V1 du flow, on garde ce spawn initial **+** on rend Castle
  constructible aussi (deux Castle dans la partie, c'est OK pour le proto).
  À terme, on retire le spawn initial et on impose au joueur de construire son
  premier Castle.
- **Tower constructible mais inerte** : la Tower au V1 ne tire pas (`C_AttackCapability` côté bâtiments n'a jamais été testé). On peut au V1 livrer Tower sans capability (deviendra fonctionnelle plus tard). Le but au V1 = valider que **le flow place un bâtiment**, pas que **la Tower attaque**.
- **House cosmétique** : pas d'effet gameplay au V1, juste un bâtiment poseur.
  Permet de tester le flow le plus simple (pas de prereq, peu cher).
- **`display_scene`** : à créer côté `res://rendering/buildings/knights/`
  (display_house, display_tower, déjà display_castle). Doit gérer au moins
  une animation `"construction"` (sprite `*_Construction.png`) et une
  animation `"idle"` (sprite couleur faction). Les frames `*_Destroyed.png`
  sont consommées par l'animation de mort (`C_TerminateAnimation`, ARCHITECTURE §5.3).

---

## 7. Catalogage d'inputs (G.U.I.D.E)

Trois actions G.U.I.D.E nouvelles à configurer dans le projet :

| Action | Trigger | Usage |
|---|---|---|
| `action_hotkey_build_house` | Press B | Raccourci pose House (entrée mode placement) |
| `action_hotkey_build_tower` | Press T | Raccourci pose Tower |
| `action_hotkey_cancel_selection` | Press Delete | Annule le(s) chantier(s) sélectionné(s) |

Le `InputManager` les expose via `hotkey_pressed(action_name)` (déjà
existant comme signal). Le `EventRouter` les route vers `BuildPanel`
(pour entrée mode placement) ou directement vers `gateway.submit_intent`
(pour Cancel).

**Hors scope V1** : remapping joueur, hotkeys pour Castle (rare, accessible
via le HUD), hotkeys de production d'unités.

---

## 8. Plan d'implémentation séquencé

Chaque étape laisse le projet jouable. Critère de fin = scènes test
encore jouables + `refs_validate_project` = 0 issue.

### Étape 1 — `BuildingCatalog` Resource + recettes catalogue

- Créer `res://recipes/building_catalog.gd` (Resource, pas autoload — cf. D6).
- Créer trois sous-classes ou trois `.tres` : `recipe_house.gd`, `recipe_tower.gd`, `recipe_castle.gd`. Choix : sous-classes (cohérent avec `recipe_warrior.gd`, `recipe_torch.gd` existants).
- Implémenter `BuildingCatalog.build_default()` qui instancie et enregistre les trois recettes.
- **Critère de fin** : `BuildingCatalog.build_default().get(&"house") != null` exécutable depuis console de debug.

### Étape 2 — Brancher `Sequencer._translate_build`

- Remplacer le `push_warning` par la logique §5.1.
- Résoudre la faction depuis `peer_id` (V1 : tous les peers → PLAYER tant que le réseau n'est pas branché).
- **Critère de fin** : un test ad-hoc qui appelle `ClientGateway.submit_intent(BuildIntent.new(&"house", Vector2i(5,5), []))` doit poser un chantier House visible à la cell (5,5).

### Étape 3 — `PlacementController` minimal

- Créer `res://client/placement/placement_controller.gd` (Node2D).
- Fantôme : grille de `ColorRect` un par cell du footprint, coloration vert/rouge/jaune selon §2.4.
- API `enter_mode`, `exit_mode`, `try_commit`, `is_active`.
- Pas encore branché dans une scène — testable via appel direct depuis console ou un harness.
- **Critère de fin** : depuis une scène de test, `enter_mode(recipe_house)` affiche un fantôme 2×2 qui suit la souris, et `try_commit(mouse_world)` émet un `BuildIntent` puis sort du mode.

### Étape 4 — `AssignBuildersIntent` + `_translate_assign_builders`

- Créer `res://client/intent/assign_builders_intent.gd` (RefCounted, hérite `Intent`).
- Implémenter `_translate_assign_builders` dans `Sequencer` selon §5.2.
- **Critère de fin** : `ClientGateway.submit_intent(AssignBuildersIntent.new([peon_id], chantier_id))` attache le peon, qui commence à construire (visible via les hits émis et la progression).

### Étape 5 — `_translate_cancel` côté chantier

- Remplacer le `push_warning` du `_translate_cancel` par la logique §5.3 (cas chantier uniquement).
- **Critère de fin** : `ClientGateway.submit_intent(CancelIntent.new([chantier_id]))` libère le footprint, rembourse le wood et retire le chantier.

### Étape 6 — `BuildPanel` HUD minimal

- Créer `res://ui/hud/build_panel.tscn` (Control + HBoxContainer + 3 boutons).
- Refresh à `_process` : griser bouton si wood insuffisant ou prereq manquant.
- Click → `PlacementController.enter_mode(recipe)`.
- **Critère de fin** : le panneau s'affiche, les boutons se grisent dynamiquement, cliquer un bouton actif lance le mode placement.

### Étape 7 — Câblage `EventRouter`

- Brancher `placement_controller` en `@export`.
- Implémenter les hooks click/right-click/hotkey selon §4.3.
- Ajouter `_find_entity_at(world_pos)`.
- **Critère de fin** : sur une scène test dédiée, le flow complet du §3 est jouable.

### Étape 8 — Scène de test `test_07/test_07.tscn`

- Nouvelle scène inspirée de `test_04` (peons, wood, Castle dépôt initial).
- Ajoute `BuildPanel` + `PlacementController` + `EventRouter` branchés.
- Démarrage : faction PLAYER avec stockpile wood = 500, 3 peons contrôlables, Castle dépôt initial, arbres.
- **Critère de fin** : le scénario §3 est jouable de bout en bout sur cette scène.

### Étape 9 — Display scenes des bâtiments

- Créer `res://rendering/buildings/knights/display_house.tscn`, `display_tower.tscn`.
- Au moins deux animations : `"construction"` (sprite `*_Construction.png`), `"idle"` (sprite couleur faction).
- Brancher dans les recettes (`display_scene` champ).
- **Critère de fin** : les chantiers affichent leur sprite de construction, puis transitent vers `"idle"` à la fin.

### Étape 10 — Documentation : SPECS §5 + ARCHITECTURE §7

- Mettre à jour SPECS §5 (cf. tâche #3).
- Mettre à jour ARCHITECTURE §7.4 (cf. tâche #4).
- Retirer « clic rejoindre prévu » et « UI de jeu : boutons de production » de la liste « Fonctionnalités prévues mais non implémentées » de SPECS.

---

## 9. Critères d'acceptation testables

Vérifications à effectuer sur `test_07` (ou équivalent) une fois toutes
les étapes livrées.

### 9.1 Pose nominale

- [ ] Lancer la scène. Le `BuildPanel` est visible.
- [ ] Le bouton House est actif (wood 500 ≥ cost 50, pas de prereq).
- [ ] Le bouton Tower est grisé (prereq House manquant).
- [ ] Le bouton Castle est grisé (prereq Tower manquant).
- [ ] Cliquer House. Le curseur est remplacé par un fantôme 2×2 qui suit la souris.
- [ ] Survoler une zone libre. Le fantôme est vert.
- [ ] Survoler un arbre (zone occupée). Le fantôme est rouge.
- [ ] Survoler la zone du Castle dépôt initial. Le fantôme est rouge.
- [ ] Clic gauche sur zone valide. Le mode placement se ferme. Un chantier House apparaît, HP=1/300, animation "construction".
- [ ] Le stockpile wood passe de 500 à 450.

### 9.2 Sortie du mode placement

- [ ] Entrer en mode placement. Clic droit → mode se ferme, pas de pose, wood inchangé.
- [ ] Entrer en mode placement. Escape → mode se ferme, pas de pose, wood inchangé.
- [ ] Entrer en mode placement. Cliquer sur cell invalide (rouge) → reste en mode, pas de pose, pas de message d'erreur intrusif.

### 9.3 Validation visuelle dynamique

- [ ] Sélectionner Tower (en bouton grisé : forcer via debug ou attendre prereq). Si wood = 50 et tower coûte 100, le fantôme est jaune (footprint libre, ressources insuffisantes).
- [ ] Sur zone occupée, le fantôme reste rouge même si wood OK.

### 9.4 Attachement post-pose

- [ ] Poser un chantier House. Le chantier ne progresse pas (HP=1, progress=0).
- [ ] Sélectionner 2 peons. Clic droit sur le chantier. Les peons s'approchent et commencent à construire (HP monte).
- [ ] Sélectionner 1 peon supplémentaire. Clic droit sur le chantier. Il rejoint, la progression accélère.

### 9.5 Annulation

- [ ] Pendant la construction d'un House à HP=150/300 (50 %), sélectionner le chantier (clic). Presser Delete.
- [ ] Le chantier disparaît, le footprint est libéré, le stockpile wood remonte à valeur_avant + 50.
- [ ] Les peons qui construisaient n'ont plus de `C_BuildOrder` (visible : ils deviennent idle).
- [ ] Tenter d'annuler un bâtiment terminé : Delete n'a aucun effet (un bâtiment terminé n'est pas dans `C_UnderConstruction`).

### 9.6 Prérequis

- [ ] Construire un House et attendre sa finalisation. Le bouton Tower passe d'actif → grisé → actif (selon wood) une fois House terminé.
- [ ] Le bouton Tower reste grisé tant que le House est en chantier (prereq = House **terminé**, pas en cours).

### 9.7 Concurrence (anti-double-pose)

- [ ] Lancer le mode placement House (vert sur cell X). Au même tick (pratiquement : très rapidement), poser un autre chantier qui occuperait X.
- [ ] Le second clic émet un `BuildIntent`. `PlacementSystem` revalide et trouve le footprint pris → rejette silencieusement. Aucun débit wood.
- [ ] Acceptable au V1 : un message « cell occupée » dans le HUD est un nice-to-have, pas requis.

### 9.8 Détermination du serveur

- [ ] Émettre un `BuildIntent.target_cell` hors carte. `PlacementSystem` rejette (cells hors graphe → `claim_footprint` échoue). Aucun débit, aucun spawn.
- [ ] Émettre un `BuildIntent` avec `recipe_id` inconnue. `_translate_build` log un warning, aucun composant posé.

---

## 10. Mises à jour documentaires à effectuer

### 10.1 `SPECS.md` §5 (Construction)

Ajouter sous-sections après la liste actuelle, **sans noms techniques** (rappel
SPECS = fonctionnel pur, AGENT_ONBOARDING §10) :

- **Sélection de recette** : panneau de production permanent (3 boutons au V1 : House, Tower, Castle). Grisé selon ressources et prérequis.
- **Mode placement** : curseur fantôme du footprint, suit la cell sous la souris. Couleur reflète la validité : vert (OK), rouge (footprint invalide), jaune (ressources insuffisantes ou prérequis manquant).
- **Pose** : clic gauche sur zone valide → pose le chantier vide, sort du mode. Clic droit ou Escape → sort du mode sans poser.
- **Attachement des peons** : retire le wording « peons attachés à la création ». Remplacer par : *Le chantier est posé vide. Le joueur sélectionne ses peons et clique droit sur le chantier pour leur ordonner de rejoindre. N'importe quel peon avec capacité de construction peut rejoindre n'importe quel chantier, à n'importe quel moment.*
- **Annulation côté UI** : sélectionner le chantier + presser Delete. Tant que le chantier est en construction.

Retirer de la liste « Fonctionnalités prévues mais non implémentées » :

- « clic "rejoindre" » (devient implémenté V1).
- « Boutons de production » (devient implémenté V1 pour les bâtiments ; les unités restent prévues).

### 10.2 `ARCHITECTURE.md`

§7.4 — Intents : préciser le comportement du `BuildIntent` (peon_ids ignoré
au V1) et ajouter `AssignBuildersIntent { builder_ids, target_id }` à la
table. Pointer ce document `BUILD_FLOW.md` pour le détail. **[livré]**

§7.7 — Solo vs multi : nouvelle sous-section qui acte la neutralité du
Sequencer vis-à-vis du mode, et précise que l'anti-triche est activée par
le contexte d'exécution (serveur dédié), pas par un flag. Référence
transverse, indépendante de la construction. **[livré]**

§8 (Index documentaire) — ajouter une ligne :

| Flow joueur construction (motivations + plan) | `docs/project/refactor/BUILD_FLOW.md` |

**[livré]**

---

## 11. Hors scope

- **Réparation** : `C_BuildOrder` peut être étendu à un futur `C_RepairOrder` (même schéma, cible = bâtiment endommagé fonctionnel). Pas couvert ici.
- **Production d'unités depuis bâtiments** (Barracks → Warrior, Castle → Peon) : flow distinct, pas la même surface UI (panneau d'inspection du bâtiment sélectionné). Spec séparée.
- **Panneau d'inspection du bâtiment sélectionné** (HP, info, file de production) : V2.
- **Indicateurs de ressources dans le HUD** (stockpile wood/food/gold) : V2, indépendant de ce flow.
- **Remapping des hotkeys** par le joueur : G.U.I.D.E le supporte (cf. doc `reference_guide_docs.md` en mémoire), à brancher dans un menu d'options ultérieurement.
- **Fantôme « silhouette du bâtiment » translucide** : confort visuel V2. V1 = quadrillage coloré suffit.
- **Anti-triche ownership** sur `AssignBuildersIntent` : peon.faction == target.faction à vérifier serveur quand le réseau sera branché.
- **Migration `e_castle` vers la voie PlacementSystem standard** : au V1, on garde le Castle initial posé directement. À migrer quand le start-of-game se voudra plus configurable.
- **Annulation d'ordres en cours sur unités** via `CancelIntent` (différent de l'annulation de chantier) : à spécifier à part.

---

## 12. Récap des décisions intégrées

- **D1** : peons rejoignent ensuite (modèle C&C95), pas attachés à la pose.
- **D2** : `PlacementController` (node de scène), pas dans `EventRouter`.
- **D3** : origin du footprint = cell sous la souris (coin haut-gauche).
- **D4** : validation visuelle 3 états (vert/rouge/jaune), revalidée côté serveur en networked uniquement.
- **D5** : annulation via sélection du chantier + Delete (pas de bouton UI au V1).
- **D6** : `BuildingCatalog` est une `Resource` possédée par la scène, **pas un autoload** ; séparation conceptuelle catalogue client / serveur (V1 mono-process partage l'instance).
- **D7** : deux sequencers distincts — `LocalSequencer` (tuyau pur, solo / loopback) et `AuthoritativeSequencer` (futur, multi / serveur dédié, validation + log + broadcast). Pas de fichier unique avec checks inertes. Switch porté par `ClientGateway` via `connect_loopback` vs `connect_networked`. En multi côté client, aucun Sequencer.
- Format : doc dédié + mises à jour SPECS §5 + ARCHITECTURE §7.4/§7.7/§8.
- Catalogue V1 : House, Tower, Castle (Knights uniquement).
- Nouvel Intent : `AssignBuildersIntent { builder_ids, target_id }`.
- Nouvelle Resource : `BuildingCatalog` (table StringName → BuildingRecipe).
- Plan d'implémentation : 10 étapes, scènes test = critère témoin.
