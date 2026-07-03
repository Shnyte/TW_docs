# Biais directionnel C&C-like sur la distribution des destinations — Spec technique

> **Statut : DRAFT — en attente de validation utilisateur.** Ce document
> propose un raffinement du comportement de redistribution des destinations
> de mouvement pour produire un rendu visuel plus proche de Command &
> Conquer (1995) — débordement en queue derrière la cible plutôt qu'en
> anneau autour. Le mécanisme s'applique aussi au choix du slot intra-cell
> quinconce et durcit l'expé `DROP_TRANSIT_CLAIMS_EXPERIMENT` en
> corrigeant son risque latent §4.1.
>
> Périmètre : décomposition du choix de slot en deux phases — *provisoire*
> au moment de la pose de l'ordre (`PathfindingSystem`, isotrope), *définitif*
> au moment de l'arrivée à proximité (`MovementSystem`, biais directionnel).
> Pas de nouveau composant majeur, pas de nouveau système. ~50 lignes nettes
> confinées à 6 fichiers existants.
>
> Complète :
> - `CLAIMS_REGISTRY.md` + `CLAIMS_REGISTRY_PHASE2.md` (claim destination par PathfindingSystem — fournit la primitive sur laquelle ce raffinement se branche).
> - `LAZY_PATH_INVALIDATION.md` V1.2 (tri par distance + replan paresseux — orthogonal, cohabite sans modification).
> - `DROP_TRANSIT_CLAIMS_EXPERIMENT.md` (branche `TW_0.4.0_exp` — la présente spec inclut le correctif §4.1 de cette expé).

---

## 1. Objectif

### 1.1 Pathologies visuelles identifiées

Trois écarts entre le rendu actuel de Tiny Warriors et le rendu Command &
Conquer visé :

**P1 — Débordement en anneau autour d'une cell pleine**
Quand un groupe d'unités cible une cell macro déjà occupée, `NodeQuery.find_free_near_node`
élargit le rayon de recherche en cercle isotrope autour du target.
Conséquence : les arrivants se distribuent en couronne (N/S/E/O équiprobables),
indépendamment de la direction d'où ils viennent. C&C produit au contraire
une **queue derrière la destination dans l'axe d'approche** — visuel
caractéristique du jeu (file de tanks alignée derrière la cible, pas un
cercle autour).

**P2 — Slot intra-cell quinconce choisi indépendamment de l'approche**
Quand `find_free_near_node` retourne un node parmi les 5 slots quinconce
d'une cell, le scorer `closest_world_to` choisit le slot le plus proche
du centre de la cell, qui peut être un slot perpendiculaire à l'axe
d'approche. Conséquence : une unité venant du sud peut se voir attribuer
le slot NE de la cell, et fait alors un dernier pas "à travers" la cell
pour s'y rendre. C&C résout ce cas via une astuce géométrique (cf.
analyse `INFANTRY.CPP::Closest_Free_Spot` et `Spot_Index`).

**P3 — Release fantôme de claims dans l'expé `DROP_TRANSIT_CLAIMS`**
Dans la branche `TW_0.4.0_exp`, `MovementSystem` ne pose plus de claim sur
le next-step ni sur le node de présence courant en transit. Conséquence :
`C_NodeReserved.target_node_id` devient un marqueur sans claim associé.
Les sites qui libèrent ce node à l'override (`s_pathfinding.gd` cleanup,
`s_behaviour.gd::_stop_movement`) peuvent alors libérer un claim
**revendiqué par une autre entité au repos** sur le même node. Bug latent
documenté §4.1 de l'expé, non corrigé à date.

### 1.2 Cible

**Décomposition en deux phases distinctes** :

- **Phase provisoire (PathfindingSystem, order time)** : choix d'un slot
  *neutre* dans la cell cible, sans biais directionnel. Sert à poser le
  claim Phase 2 (anti-superposition, distribution multi-unités via débordement
  isotrope vers cells voisines en cas de saturation).
- **Phase définitive (MovementSystem, à proximité)** : *refinement* du
  slot dans la cell cible avec biais directionnel basé sur la position
  *réelle* de l'unité au moment du refinement. Pas de débordement
  inter-cells à cette phase — le choix se restreint aux 5 slots de la
  cell cible.

Le refinement est déclenché **par seuil de distance** (≤ 3 cells de la cible,
mapping fonctionnel direct du seuil C&C `Distance(NavCom) > 0x0300`),
**one-shot** (un seul refinement par path via flag `C_Path.refined`),
et **désactivable** via `bias_weight = 0.0`.

Et **une garde minimale** sur deux call sites de release résout P3.

### 1.3 Non-objectifs

- **Pas de modification de l'API publique `MapManager`** (signatures `find_path_ids`, `claim_node`, etc. inchangées).
- **Pas de nouveau composant ECS majeur** (ajout de deux champs sur composants existants : `bias_weight` sur `C_MoveOrder`/`C_Path`, `refined` sur `C_Path`).
- **Pas de nouveau système** (le refinement vit inline dans `MovementSystem._advance`).
- **Pas de modification du wire**, du sequencer, du pipeline d'entrée, des claims, du registre.
- **Pas de tuning per-unit** du biais (constante globale dans `Constants`).
- **Pas de variation contextuelle automatique** du biais (le call site qui pose le `C_MoveOrder` choisit la valeur).
- **Pas de modification du choix de slot d'attaque** (BehaviourSystem._handle_attack continue de produire un anneau isotrope — désiré pour le combat).
- **Pas de débordement inter-cells au refinement** : la phase provisoire couvre déjà l'overflow de saturation via Phase 2 ; le refinement ne le rejoue pas.

---

## 2. État de référence

### 2.1 Acquis

| Brique | Statut | Source |
|---|---|---|
| `NodeQuery.closest_world_to(point)` — scorer isotrope | ✓ | `node_query.gd` |
| `NodeQuery.find_free_near_node(target_id, initial_radius, max_radius)` — boucle d'élargissement | ✓ | `node_query.gd` |
| Claim destination posé par `PathfindingSystem` (Phase 2) | ✓ | `CLAIMS_REGISTRY_PHASE2.md` |
| `LocalSequencer._translate_recruit` délègue à `PathfindingSystem` (pas de claim local) | ✓ | `CLAIMS_REGISTRY_PHASE2.md` §3 D1-D2 |
| Tri par distance croissante dans `PathfindingSystem` (V1.2) | ✓ | `LAZY_PATH_INVALIDATION.md` §3 D9 |
| `BehaviourSystem._handle_attack` pose un `C_MoveOrder` ciblant un node d'attaque trouvé via `find_best_node` | ✓ | `s_behaviour.gd` |
| `C_NodeReserved.target_node_id` libéré à l'override et au `_stop_movement` | ✓ (bug latent §4.1 expé) | `s_pathfinding.gd`, `s_behaviour.gd` |
| `MapManager.entity_at_node(id)` retourne l'entité qui revendique le node | ✓ | `CLAIMS_REGISTRY.md` §3 D6 |
| `MapManager.graph.cell_node_ids(cell)` retourne les 5 node ids d'une cell quinconce | ✓ | `pathfinder_graph.gd` |

### 2.2 Écart à combler

| Manque | Effort estimé |
|---|---|
| Paramètre `requester: Entity = null` sur `NodeQuery.free_node` et `find_free_near_node` (auto-claim awareness) | Faible (~6 lignes) |
| Paramètres `approach_origin` + `bias_weight` sur `NodeQuery.closest_world_to` (déclassé en composite, défaut isotrope préservé) | Faible (~8 lignes) |
| Champ `bias_weight: float = -1.0` (sentinel) sur `C_MoveOrder` et `C_Path` | Trivial (~2 lignes) |
| Champ `refined: bool = false` sur `C_Path` | Trivial (1 ligne) |
| Override explicite `bias_weight = 0.0` dans `BehaviourSystem._handle_attack` | Trivial (1 ligne) |
| Constante `Constants.APPROACH_BIAS_WEIGHT` | Trivial (1 ligne) |
| Constante `Constants.REFINEMENT_DISTANCE_THRESHOLD_SQ` | Trivial (1 ligne) |
| Bloc de refinement inline dans `MovementSystem._advance` | Modéré (~25 lignes) |
| Garde `entity_at_node(id) == entity` avant les 2 release fantômes (§4.1 expé) | Trivial (~4 lignes) |
| Propagation `bias_weight` lors du replan dans `MovementSystem._try_replan_if_permanently_blocked` | Trivial (1 ligne) |

---

## 3. Décisions de design

### D1 — Scorer composite directionnel intégré à `closest_world_to`

`NodeQuery.closest_world_to(point)` devient :

```gdscript
static func closest_world_to(
    point: Vector2,
    approach_origin: Vector2 = Vector2.ZERO,
    bias_weight: float = 0.0
) -> Callable
```

**Sémantique du score** (plus bas = meilleur) :

```
si bias_weight == 0.0 ou approach_origin.is_equal_approx(point) :
    score = node_world.distance_squared_to(point)
sinon :
    approach_dir = (point - approach_origin).normalized()
    to_node     = (node_world - point).normalized()
    base = node_world.distance_squared_to(point)
    bias = bias_weight * (1.0 - approach_dir.dot(-to_node))
    score = base + bias
```

**Pourquoi `1.0 - dot(approach_dir, -to_node)`** : `to_node` pointe depuis
la cible vers le node candidat. `-approach_dir` pointe depuis la cible
vers l'origine de l'approche. Le `dot` est maximal (+1) quand les deux
sont alignés (node "derrière" la cible, dans la queue) et minimal (-1)
quand opposés (node "devant" la cible, à l'opposé de la queue). Le
`1.0 - dot` produit donc 0 dans le cas idéal et 2 dans le pire — toujours
positif, somme aux scores valides.

**Compatibilité ascendante intégrale** : le défaut `bias_weight = 0.0`
fait disparaître le terme directionnel et l'appelant qui ne fournit pas
les nouveaux paramètres conserve strictement l'ancien comportement.
Aucun call site n'est obligé de migrer ; ceux qui le font, le font pour
opter dans le biais.

### D2 — Propagation des paramètres par `find_free_near_node`

`NodeQuery.find_free_near_node` devient :

```gdscript
static func find_free_near_node(
    target_id: int,
    initial_radius: int = DEFAULT_INITIAL_RADIUS,
    max_radius: int = DEFAULT_MAX_RADIUS,
    approach_origin: Vector2 = Vector2.ZERO,
    bias_weight: float = 0.0,
    requester: Entity = null,
) -> int
```

La boucle d'élargissement est inchangée. Elle passe les paramètres
directionnels au scorer (D1) et le `requester` au filtre `free_node` (D11).
Comme pour D1, l'appelant qui ne fournit pas les nouveaux paramètres
conserve l'ancien comportement.

**Court-circuit conservé** : si `target_id` lui-même est libre (du point
de vue du requester si fourni), retour immédiat — le scorer n'est jamais
évalué. Ce court-circuit garantit que le biais n'a aucun effet dans le
cas nominal.

### D3 — Champ `bias_weight` sur `C_MoveOrder`

```gdscript
class_name C_MoveOrder
extends Component

@export var destination: Vector2
@export var priority: int = 0
@export var replan_count: int = 0       # cf. LAZY_PATH_INVALIDATION
@export var bias_weight: float = -1.0   # sentinel : utilisera Constants.APPROACH_BIAS_WEIGHT
```

**Convention sentinel `-1.0`** : permet à `PathfindingSystem`/`MovementSystem`
de distinguer "non spécifié → applique la constante globale" de "spécifié
à 0.0 → désactive explicitement le biais". Conséquences :

- Le sequencer (`_translate_move`, etc.) pose `C_MoveOrder` sans toucher
  `bias_weight` → traité comme `APPROACH_BIAS_WEIGHT` par défaut → biais
  actif pour les ordres joueur.
- `BehaviourSystem._handle_attack` pose `bias_weight = 0.0` explicite →
  biais désactivé → anneau d'engagement préservé pour l'approche
  d'attaque.
- Le replan dans `MovementSystem._try_replan_if_permanently_blocked`
  propage la valeur du `C_Path` source (lui-même propagé du
  `C_MoveOrder` parent) → cohérence sur la chaîne replan.

**Pourquoi un champ sur `C_MoveOrder` plutôt qu'une inspection
contextuelle** : ni `PathfindingSystem` ni `MovementSystem` ne savent si
le `C_MoveOrder` qu'ils traitent vient du sequencer (joueur) ou de
`BehaviourSystem` (approche d'attaque). Le champ porte la sémantique
explicitement, posée par le call site qui *connaît* l'intention.

### D4 — Propagation du `bias_weight` jusqu'à `MovementSystem`

Ajout d'un champ `bias_weight: float = -1.0` sur `C_Path` également (même
sémantique sentinel). Chaîne de propagation :

1. **Sequencer ou `BehaviourSystem`** posent `C_MoveOrder` avec `bias_weight` (sentinel ou explicite).
2. **`PathfindingSystem`** lit `order.bias_weight`. Pose `path.bias_weight = order.bias_weight` (sentinel transmis tel quel).
3. **`MovementSystem`** lit `path.bias_weight` au moment du refinement (D9). Résout via `Constants.APPROACH_BIAS_WEIGHT` si sentinel.
4. **Replan** : `MovementSystem._try_replan_if_permanently_blocked` pose `replan.bias_weight = path.bias_weight`. Garantit l'héritage déterministe sur la chaîne replan.

**`PathfindingSystem` ne consomme pas `bias_weight`** — il ne fait que le
transmettre. Le scorer biaisé est appelé uniquement par MovementSystem au
refinement. Au moment du choix initial de slot par PathfindingSystem, le
scorer est strictement isotrope (`bias_weight = 0.0` passé explicitement
à `find_free_near_node`).

### D5 — `BehaviourSystem._handle_attack` désactive le biais

Site unique à modifier — pose explicite `bias_weight = 0.0` sur le
`C_MoveOrder` produit par `_handle_attack` lorsqu'il ordonne une
approche vers un node d'attaque.

```gdscript
var order := C_MoveOrder.new()
order.destination = attack_node_world
order.priority = C_MoveOrder.PRIORITY_AUTO
order.bias_weight = 0.0  # anneau d'engagement isotrope, refinement inactif
cmd.add_component(entity, order)
```

**Justification** : `_handle_attack` choisit déjà un node d'attaque
*optimal* via `find_best_node`. Une approche en queue derrière la cible
serait inappropriée pour le combat — l'anneau autour de l'ennemi est le
comportement désiré. Le `bias_weight = 0.0` court-circuite le refinement
(D10) : `MovementSystem` ne fait pas de modification du slot final, l'unité
attaque exactement où `_handle_attack` l'a positionnée.

Les autres ordres `AUTO` posés par `BehaviourSystem` (gather, build —
via `_emit_approach`) **ne sont pas modifiés** en V1. Le sentinel par
défaut s'applique → biais actif. À ajuster ultérieurement si l'anneau
est désiré pour ces cas aussi.

### D6 — Constante `Constants.APPROACH_BIAS_WEIGHT`

```gdscript
const APPROACH_BIAS_WEIGHT: float = 4096.0
```

**Valeur de départ** : `CELL_SIZE.x² = 64² = 4096`. Justification : à
distance équivalente à une cell carrée perpendiculaire à l'axe, le terme
biaisé vaut `~4096`, soit le même ordre de grandeur que la distance
carrée vers un node directement dans l'axe à `~64` px. Le scorer devrait
préférer le node "axe + 64px" plutôt que le node "perpendiculaire + 64px"
quand les deux distances brutes sont égales.

**À calibrer empiriquement.** Méthode détaillée en §7.

### D7 — Cas dégénéré `approach_origin == target_world`

Une unité dont la position courante coïncide avec la cible (cas rare —
spawn-sur-place, ou refinement déclenché alors que l'unité est
exactement au centre de la cell cible) produit
`approach_dir = Vector2.ZERO` (normalisation d'un vecteur nul). Le scorer
biaisé donnerait alors `dot(ZERO, -to_node) = 0`, donc `bias = bias_weight`
constant pour tous les nodes — neutre relativement, mais coût constant
sans information utile.

**Option retenue (a) : early-return vers le scorer isotrope strict.**

Garde appliquée dans `closest_world_to` (D1) ET dans le code de
refinement de `MovementSystem` (au moment du calcul de `approach_origin`).
Si la garde déclenche au refinement, le slot courant est conservé et
`path.refined = true` est posé — comportement "no-op" propre.

**Options écartées (documentées pour traçabilité)** :

- **(b) Direction fallback déterministe `Vector2(1, 0)`** : produirait un biais constant vers l'ouest pour tous les ordres dégénérés, créant une régularité visuelle artificielle si plusieurs unités tombent dans ce cas (ex. spawn groupé). Pas de bénéfice par rapport à (a).
- **(c) Direction fallback dérivée du `entity_id`** : ex. `Vector2.from_angle(2π * (entity_id % 8) / 8.0)`. Répartit déterministiquement les cas de spawn-sur-place sur 8 directions. Plus complexe que (a) sans cas d'usage réel — le scénario "spawn de 8 unités sur la même cell" est exclu par construction (Phase 2 distribue déjà via `find_free_near_node` au moment de la pose du MoveOrder).

### D8 — Garde anti-release-fantôme dans `s_pathfinding.gd` et `s_behaviour.gd`

Deux sites à durcir, identifiés par §4.1 de `DROP_TRANSIT_CLAIMS_EXPERIMENT.md` :

**`s_pathfinding.gd` — cleanup `C_NodeReserved` à l'override** :

```gdscript
# Après :
var reserved := entity.get_component(C_NodeReserved) as C_NodeReserved
if reserved != null:
    if MapManager.entity_at_node(reserved.target_node_id) == entity:
        MapManager.release_node(reserved.target_node_id)
    cmd.remove_component(entity, C_NodeReserved)
```

**`s_behaviour.gd::_stop_movement` — même pattern.**

**Sémantique** : le release ne s'effectue que si l'entité courante est
effectivement l'owner du claim. Dans le modèle Phase 2 standard (claim
transit posé par `MovementSystem`), la garde est toujours vraie — pas
d'impact. Dans le modèle `DROP_TRANSIT_CLAIMS`, la garde évite le release
d'un claim étranger (unité au repos sur le node visé).

**`release_all_claims(entity)`** (appelé par `TerminateSystem`) **n'a pas
besoin de cette garde** : par construction, il ne libère que les nodes
présents dans `_entity_claims[entity]`, donc forcément claim par `entity`.
Idempotent et safe.

### D9 — Refinement du slot par `MovementSystem` à l'approche (Solution C)

**Principe central de la spec.** Le choix du slot final est *différé*
depuis `PathfindingSystem` (order time) vers `MovementSystem` (à
proximité de la cible). Justification : à proximité, la position de
l'unité reflète sa trajectoire réelle (y compris les contournements
d'obstacles), donc l'axe d'approche utilisé pour le biais est
sémantiquement correct.

**`PathfindingSystem` choisit un slot provisoire isotrope** au moment de
poser le `C_MoveOrder` :

```gdscript
# Dans s_pathfinding.gd, au lieu de passer le bias_weight au scorer :
var target_node_id := MapManager.graph.closest_node_id(order.destination)
var resolved := NodeQuery.find_free_near_node(
    target_node_id,
    initial_radius = ...,
    max_radius = ...,
    approach_origin = Vector2.ZERO,   # provisoire, isotrope
    bias_weight = 0.0,                # provisoire, isotrope
    requester = entity,               # tolérance auto-claim sur replan
)
MapManager.claim_node(resolved, entity)
var path := ... # build C_Path
path.bias_weight = order.bias_weight   # propagation pour refinement ultérieur
path.refined = false                    # refinement encore à faire
```

**`MovementSystem._advance` exécute le refinement** quand l'unité entre
dans la zone d'approche :

```gdscript
func _advance(entity, path, ...):
    if not path.refined:
        _try_refine_slot(entity, path)
    # ... reste de _advance (avancement physique inchangé)

func _try_refine_slot(entity, path):
    var target_world: Vector2 = path.world_positions[path.world_positions.size() - 1]
    var loc := entity.get_component(C_Locatable) as C_Locatable
    var dist_sq: float = loc.position.distance_squared_to(target_world)
    if dist_sq > Constants.REFINEMENT_DISTANCE_THRESHOLD_SQ:
        return  # pas encore dans la zone

    # Résout le bias effectif via sentinel
    var effective_weight: float = path.bias_weight
    if effective_weight < 0.0:
        effective_weight = Constants.APPROACH_BIAS_WEIGHT

    # Court-circuit attaque ou cas dégénéré → no-op
    if effective_weight == 0.0 or loc.position.is_equal_approx(target_world):
        path.refined = true
        return

    var current_slot: int = path.node_ids[path.node_ids.size() - 1]
    var target_cell: Vector2i = MapManager.graph.node_cell(current_slot)

    # Évalue les 5 slots de la cell cible (pas d'overflow inter-cells)
    var cell_node_ids: PackedInt32Array = MapManager.graph.cell_node_ids(target_cell)
    var approach_dir: Vector2 = (target_world - loc.position).normalized()
    var best_slot: int = current_slot
    var best_score: float = INF

    for slot_id in cell_node_ids:
        # Filtre : libre OU claim par soi-même
        if not MapManager.is_node_free(slot_id) and MapManager.entity_at_node(slot_id) != entity:
            continue
        # Score directionnel
        var slot_world: Vector2 = MapManager.graph.node_position(slot_id)
        var to_slot: Vector2 = (slot_world - target_world).normalized()
        var base: float = slot_world.distance_squared_to(target_world)
        var bias: float = effective_weight * (1.0 - approach_dir.dot(-to_slot))
        var score: float = base + bias
        if score < best_score:
            best_score = score
            best_slot = slot_id

    # Swap si meilleur slot trouvé (dans la même cell)
    if best_slot != current_slot:
        MapManager.release_node(current_slot)
        if MapManager.claim_node(best_slot, entity):
            path.node_ids[path.node_ids.size() - 1] = best_slot
            path.world_positions[path.world_positions.size() - 1] = MapManager.graph.node_position(best_slot)
        else:
            # Race théorique : re-claim original
            MapManager.claim_node(current_slot, entity)

    path.refined = true
```

**Caractéristiques** :

- **Refinement dans la cell cible uniquement.** Pas d'overflow inter-cells
  au refinement (déjà géré par Phase 2 à l'order time). Si tous les autres
  slots sont claim par d'autres entités, le slot courant (toujours
  disponible pour l'unité elle-même) reste sélectionné — comportement
  *Cas C/D* décrit en §3 D10.
- **Évaluation directe des 5 slots quinconce** au lieu de
  `find_free_near_node` (qui élargirait à un rayon de cells voisines).
  Plus simple, plus prédictible.
- **`approach_origin = loc.position`** au moment du refinement —
  sémantiquement correct quelle que soit la trajectoire passée.
- **Pas de réécriture de path A***. Le swap ne touche que le dernier
  waypoint. Le path A* en amont reste valide parce qu'on reste dans la
  même cell que la cible originale.

### D10 — Trigger distance ≤ 3 cells + flag `refined` one-shot

**Trigger** : `loc.position.distance_squared_to(target_world) <= Constants.REFINEMENT_DISTANCE_THRESHOLD_SQ`.

Valeur retenue : `(3 * CELL_SIZE.x)² = 36864.0` (mapping fonctionnel
direct du seuil C&C `Distance(NavCom) > 0x0300`).

**Sémantique "à partir de"** : la condition reste vraie pendant plusieurs
ticks consécutifs (jusqu'à arrivée). Sans garde, le refinement
s'exécuterait à chaque tick.

**Flag `refined: bool = false` sur `C_Path`** :

```gdscript
class_name C_Path
extends Component

@export var node_ids: PackedInt64Array
@export var world_positions: PackedVector2Array
@export var current_index: int = 0
@export var priority: int = 0
@export var replan_count: int = 0
@export var bias_weight: float = -1.0
@export var refined: bool = false       # NOUVEAU
```

**Posé inconditionnellement à `true`** à la fin du passage dans la zone,
**même dans les cas no-op** (cas A/C/D ci-dessous). Garantit one-shot et
court-circuite les évaluations subséquentes.

**Quatre cas couverts** :

| Cas | Situation | Action |
|---|---|---|
| **A** | Approche fidèle à l'estimation, slot courant déjà optimal | `best_slot == current_slot` → no-op. `path.refined = true`. |
| **B** | Approche modifiée par contournement, autre slot de la même cell plus aligné et libre | Swap. `path.refined = true`. |
| **C** | Approche modifiée mais tous les autres slots sont claim par d'autres | `best_slot == current_slot` (auto-claim toléré) → no-op. `path.refined = true`. |
| **D** | Saturation totale post-order-time (très rare) | Idem C : slot courant conservé (auto-claim valide). Pas de débordement vers cells voisines au refinement. `path.refined = true`. |

**Réinitialisation à `false`** : uniquement à la création d'un nouveau
`C_Path` par `PathfindingSystem` (ordre initial ou replan). Si replan
déclenché par `LAZY_PATH_INVALIDATION`, le nouveau path aura
`refined = false`, et son propre refinement se déclenchera à l'entrée dans
sa zone de proximité. Garantie de progression maintenue à travers les
replans.

### D11 — Auto-claim awareness via paramètre `requester`

`NodeQuery.free_node` et `find_free_near_node` acceptent un paramètre
`requester: Entity = null` qui tolère les claims du requester lui-même
comme "libres" :

```gdscript
static func free_node(requester: Entity = null) -> Callable:
    return func(id):
        if MapManager.is_node_free(id):
            return true
        if requester != null and MapManager.entity_at_node(id) == requester:
            return true  # auto-claim toléré
        return false
```

**Justification** : sans cela, `find_free_near_node` à l'arrivée
(ou à un replan, ou au refinement) refuserait le slot courant de
l'unité elle-même comme candidat — alors qu'il est sémantiquement
disponible. Le pattern est identique à celui de `find_path_ids`
(cf. `ARCHITECTURE.md §3.1`).

**Compatibilité ascendante intégrale** : défaut `null` produit
l'ancien comportement (claims auto inclus dans "occupé"). Les call
sites existants ne sont pas obligés de migrer.

**Sites qui opt-in** (V1) :
- `PathfindingSystem` : passe `entity` comme requester lors de l'évaluation provisoire (gère le cas où l'unité avait déjà un claim sur un replan d'ordre — défense en profondeur, le cleanup en amont a normalement déjà libéré).
- **Pas appliqué directement dans le refinement** : D9 utilise une boucle manuelle sur les 5 slots avec son propre filtre auto-claim inline (pour éviter les frais d'élargissement de rayon inutile).

---

## 4. Surfaces nouvelles et modifiées

### 4.1 Nouveaux fichiers

**Aucun.**

### 4.2 Modifications

#### `res://shared/node_query.gd`

- `free_node(requester: Entity = null) -> Callable` — signature étendue (D11). ~4 lignes ajoutées dans la closure.
- `closest_world_to(point, approach_origin = Vector2.ZERO, bias_weight = 0.0) -> Callable` — signature étendue (D1). ~10 lignes ajoutées (branche conditionnelle + calcul composite).
- `find_free_near_node(target_id, initial_radius, max_radius, approach_origin = Vector2.ZERO, bias_weight = 0.0, requester = null) -> int` — signature étendue (D2). ~4 lignes modifiées (passage paramètres au scorer et au filtre).

#### `res://ecs/components/c_move_order.gd`

- `@export var bias_weight: float = -1.0` (D3).
- +1 ligne.

#### `res://ecs/components/c_path.gd`

- `@export var bias_weight: float = -1.0` (D4).
- `@export var refined: bool = false` (D10).
- +2 lignes.

#### `res://shared/constants.gd`

- `const APPROACH_BIAS_WEIGHT: float = 4096.0` (D6).
- `const REFINEMENT_DISTANCE_THRESHOLD_SQ: float = 36864.0  ## (3 * CELL_SIZE.x)²` (D10).
- +2 lignes.

#### `res://ecs/systems/s_pathfinding.gd`

- Passe `bias_weight = 0.0` et `requester = entity` à `find_free_near_node` (choix provisoire isotrope avec tolérance auto-claim).
- Propage `path.bias_weight = order.bias_weight` (sentinel transmis tel quel).
- Initialise `path.refined = false` à la création du `C_Path`.
- **D8** : garde `entity_at_node == entity` avant `release_node(reserved.target_node_id)` dans le cleanup `C_NodeReserved` à l'override.
- ~6 lignes modifiées (au lieu des 7+15 de la spec précédente — `PathfindingSystem` est désormais plus simple, pas plus complexe).

#### `res://ecs/systems/s_movement.gd`

- Méthode privée `_try_refine_slot(entity, path)` — bloc D9 inline.
- Appel depuis `_advance` au tout début si `not path.refined`.
- `_try_replan_if_permanently_blocked` propage `replan.bias_weight = path.bias_weight`.
- ~28 lignes ajoutées.

#### `res://ecs/systems/s_behaviour.gd`

- `_handle_attack` : pose `order.bias_weight = 0.0` sur le `C_MoveOrder` d'approche d'attaque (D5).
- **D8** : garde `entity_at_node == entity` avant `release_node` dans `_stop_movement`.
- ~3 lignes modifiées.

### 4.3 Non-modifiés (confirmation)

- `res://map/map_manager.gd`, `res://map/map_manager_core.gd`, `res://map/pathfinder_graph.gd` — l'API publique reste identique.
- `res://sequencer/local_sequencer.gd` — `_translate_*` posent `C_MoveOrder` sans toucher `bias_weight` → sentinel par défaut → biais actif au refinement.
- `res://input/event_router.gd`, `res://input/input_manager.gd` — wire inchangé.
- `res://client/intent/*.gd` — wire inchangé (`bias_weight` n'apparaît jamais sur le wire — il est dérivé côté serveur via la constante par défaut ou les call sites internes).
- Tous les autres systèmes ECS (`s_attack`, `s_detection`, `s_gather`, `s_build_order`, etc.) — non touchés.
- Composants spatiaux (`C_GridNode`, `C_NodeReserved`, `C_NodeBlocked`) — non touchés.

**Total : ~50 lignes nouvelles + ~13 lignes modifiées dans 7 fichiers existants. Aucun nouveau fichier.**

---

## 5. Plan d'implémentation séquencé

Toutes les étapes via MCP `godot-agent-tools`. `refs_validate_project = 0`
après chaque étape.

### Étape 1 — Couche `NodeQuery` paramétrée

- Patcher `node_query.gd` : étendre `free_node`, `closest_world_to`,
  `find_free_near_node` avec les nouveaux paramètres optionnels (D1, D2, D11).
- Implémenter les branches conditionnelles (D1 + D7 dans le scorer).
- **Critère** : `refs_validate_project = 0`. Tous les call sites
  existants compilent sans modification (paramètres optionnels).
  Régression nulle attendue sur test_02 / test_04 / test_07.

### Étape 2 — Constantes

- `Constants.APPROACH_BIAS_WEIGHT = 4096.0` (D6).
- `Constants.REFINEMENT_DISTANCE_THRESHOLD_SQ = 36864.0` (D10).
- **Critère** : compile OK.

### Étape 3 — Champs sur composants

- `c_move_order.gd` : `bias_weight: float = -1.0` (D3).
- `c_path.gd` : `bias_weight: float = -1.0` + `refined: bool = false` (D4, D10).
- **Critère** : compile OK, comportement inchangé.

### Étape 4 — `PathfindingSystem` provisoire + propagation

- Patcher `s_pathfinding.gd` :
  - Passe `bias_weight = 0.0`, `requester = entity` à `find_free_near_node`.
  - Propage `path.bias_weight = order.bias_weight`, `path.refined = false`.
- **Critère** : test manuel test_02 / test_09 — comportement inchangé
  (pas encore de refinement actif). Phase 2 fonctionne comme avant.

### Étape 5 — `MovementSystem._try_refine_slot` inline

- Patcher `s_movement.gd` : ajouter `_try_refine_slot(entity, path)`
  selon D9, appel depuis `_advance` au début si `not path.refined`.
- **Critère** : test manuel test_09 — recruter 10 Warriors vers une cell
  éloignée occupée par 5 unités au repos → débordement intra-cell
  visible (slots SW/SE pris en priorité par les arrivants venant du sud,
  pas NE/NW), pas d'erreur. Validation visuelle.

### Étape 6 — `BehaviourSystem._handle_attack` désactive le biais

- Patcher `s_behaviour.gd::_handle_attack` : `order.bias_weight = 0.0`.
- **Critère** : test_02 — 5 Warriors attaquent un Torch → anneau préservé.

### Étape 7 — Propagation du `bias_weight` sur replan

- Patcher `s_movement.gd::_try_replan_if_permanently_blocked` :
  `replan.bias_weight = path.bias_weight`.
- **Critère** : test manuel — replan déclenché par blocker statique →
  nouvelle direction d'approche cohérente, refinement re-déclenché au
  nouveau path.

### Étape 8 — Garde anti-release-fantôme (D8)

- Patcher `s_pathfinding.gd` (cleanup `C_NodeReserved`) et
  `s_behaviour.gd::_stop_movement` : garde `entity_at_node == entity`.
- **Critère** : scénario §6.7 (5 unités au repos, override mid-transit)
  — claims des 5 préservés.

### Étape 9 — Calibration empirique

- Cf. §7. Tester `APPROACH_BIAS_WEIGHT` initial `4096.0` et
  `REFINEMENT_DISTANCE_THRESHOLD_SQ` initial `36864.0` sur les scénarios
  §6.3, ajuster.
- **Critère** : valeurs finales ajustées et commitées dans `Constants`.

### Étape 10 — Documentation

- Mise à jour `ARCHITECTURE.md §3.1` : note sur les signatures étendues
  de `NodeQuery`.
- Mise à jour `ARCHITECTURE.md §3.4` : ajout `bias_weight` et `refined` à
  la table des composants spatiaux.
- Mise à jour `SPECS.md §3 Déplacement` : phrase fonctionnelle sur le
  débordement biaisé par l'axe d'approche (sans terme technique).
- Mise à jour `DROP_TRANSIT_CLAIMS_EXPERIMENT.md §4.1` : marquer le
  risque latent comme couvert par D8.

---

## 6. Critères d'acceptation testables

### 6.1 Régression single-unit

- [ ] **test_02** : 1 Warrior ordonné vers cell libre éloignée → arrive
      sur le slot le plus proche du centre (no refinement, pas de cell
      voisine occupée). Path identique à avant patch.
- [ ] **test_07** : placement bâtiment → footprint refusé sur cell
      occupée. Aucune régression.
- [ ] **test_04** : peon va vers un arbre, attaque, retourne au Castle,
      vide, repart. Cycle complet inchangé.

### 6.2 Régression 2 unités même cible

- [ ] 2 unités cliquant même cell libre : Phase 2 distribue en D1/D2 à
      l'order time. Le refinement peut faire swap intra-cell selon
      l'approche réelle, mais pas de superposition.

### 6.3 Débordement directionnel — cas cible principal

- [ ] **test_09** : positionner 5 Warriors au repos sur une cell C.
      Recruter 10 Warriors depuis Castle situé au sud-ouest de C.
      Ordonner les 10 vers C.
- [ ] **Vérification visuelle** : à l'order time, Phase 2 a déjà
      distribué les 10 sur les cells autour de C (anneau initial). Au
      refinement, chaque arrivant *à l'intérieur de sa cell finale* prend
      le slot du côté de son approche (SW pour ceux venant du SW, etc.).
- [ ] **Limitation V1 documentée** : l'anneau de débordement Phase 2
      reste isotrope au niveau **inter-cells**. Le biais ne s'applique
      qu'**intra-cell** au refinement. Pour un débordement *inter-cells*
      biaisé (queue), il faudrait étendre le scorer Phase 2 — hors scope
      V1, cf. §8.6.

### 6.4 Slot intra-cell directionnel — cas P2 résolu

- [ ] **test_09** : 1 Warrior arrivant strictement du sud sur une cell
      C vide → au refinement (entrée dans la zone ≤ 3 cells), prend le
      slot SW ou SE de la quinconce, jamais NW ou NE strictement.
- [ ] **Vérification** : `MapManager.iter_occupied_nodes()` et lecture
      du `node_position(id)`. La coordonnée Y du slot pris doit être ≥
      centre de la cell.

### 6.5 Anneau préservé pour attaque

- [ ] **test_02** : 5 Warriors initialement groupés à 5 cells au sud d'un
      Torch ennemi. Tous reçoivent un ordre d'attaque sur le Torch.
- [ ] **Vérification visuelle** : les 5 Warriors se distribuent en
      anneau autour du Torch. Pas tous alignés au sud (anneau préservé
      car `_handle_attack` pose `bias_weight = 0.0` → refinement no-op).

### 6.6 Recrutement directionnel

- [ ] **test_09** : recrutement spam 10 Warriors depuis Castle. Rally
      point posé à 5 cells au sud du Castle.
- [ ] **Vérification visuelle** : à l'arrivée près du rally, chaque
      Warrior prend le slot du côté nord (côté Castle) de sa cell finale.

### 6.7 Risque latent §4.1 — release fantôme corrigé

- [ ] **test_09** : positionner 5 Warriors au repos sur 5 nodes
      adjacents.
- [ ] Ordonner à un 6e Warrior un mouvement qui traverse cette zone.
- [ ] Pendant qu'il traverse, lui donner un override d'ordre vers une
      autre cible.
- [ ] **Vérification** : `MapManager.iter_occupied_nodes()` contient
      toujours les 5 nodes claim par les 5 Warriors au repos. Aucun de
      leurs claims n'a disparu.

### 6.8 Régression LAZY_PATH_INVALIDATION V1.2

- [ ] **test_09** : 20+ Warriors groupés vers cible courte distance →
      tri par distance reste actif. Pas d'explosion de formation, pas de
      croisements visibles. Refinement intra-cell s'applique en plus.

### 6.9 Cas dégénéré `approach_origin == target`

- [ ] Ordonner à 1 Warrior un déplacement vers sa position actuelle
      (clic sur sa propre cell). Pas d'erreur, pas de division par zéro,
      `path.refined = true` posé immédiatement (early-return en D7).
- [ ] Unité ne bouge pas significativement.

### 6.10 Replan préserve le biais

- [ ] Configurer un scénario où une unité doit replan via
      `LAZY_PATH_INVALIDATION` : blocker statique sur le path initial.
- [ ] Le replan posé par `MovementSystem._try_replan_if_permanently_blocked`
      hérite de `bias_weight` du path source. Le nouveau path créé a
      `refined = false` et son propre refinement se déclenche à l'entrée
      dans la zone.

### 6.11 Contournement d'obstacle (nouveau — cas critique de Solution C)

- [ ] **test_09** : placer un mur (bâtiment ou cell désactivée) entre
      l'unité source au sud et la cell cible C.
- [ ] Ordonner l'unité vers C. L'A* contourne par l'est, l'unité arrive
      en réalité par l'est de C.
- [ ] **Vérification** : au refinement (distance ≤ 3 de C), le scorer
      utilise `loc.position` qui est à ce moment à l'est de C → choisit
      un slot NE ou SE de C, pas un slot SW (qui aurait été le choix
      naïf basé sur l'orientation initiale).
- [ ] **Validation** : c'est exactement le bug que Solution C corrige
      par rapport à Solution A (D9 figé à `loc.position` à l'order time).

### 6.12 Definitiveness du slot post-refinement

- [ ] **test_09** : 1 Warrior reçoit un ordre, entre dans la zone ≤ 3
      cells, refinement s'exécute (no-op ou swap).
- [ ] **Vérification** : `path.refined == true` après le passage.
- [ ] **Vérification** : sur les ticks suivants jusqu'à arrivée,
      `_try_refine_slot` est appelé mais court-circuité par le flag
      (vérifiable via log temporaire ou pas de mutation de `path.node_ids[-1]`).
- [ ] **Vérification** : le claim de `path.node_ids[-1]` reste posé sur
      l'unité jusqu'à arrivée physique (`iter_occupied_nodes()` le
      contient sans interruption).

### 6.13 Cas A (approche fidèle, no-op)

- [ ] **test_09** : 1 Warrior ordonné vers cell C vide, terrain libre
      entre source et C. Approche réelle = approche estimée.
- [ ] **Vérification** : au refinement, `best_slot == current_slot` →
      aucune mutation de `path.node_ids[-1]`. `path.refined = true`.
- [ ] Pas de release/claim parasite (lecture log ou compteur dédié).

### 6.14 Cas D (saturation post-order-time)

- [ ] **test_09** : configurer 5 unités provisoires sur les 5 slots de
      cell C (via spawn manuel). Ordonner une 6e unité vers C. Phase 2
      la redirige vers cell voisine (Cas Phase 2 normal).
- [ ] Pendant le trajet de la 6e, une 7e unité reçoit un ordre vers C.
      Phase 2 redirige vers une autre cell voisine.
- [ ] Au refinement de la 6e : tous les autres slots de sa cell
      d'arrivée sont peut-être pris par d'autres arrivants → `best_slot
      == current_slot` (auto-claim toléré, slot courant disponible) →
      no-op.
- [ ] **Vérification** : pas de mutation parasite, pas d'overflow vers
      cells voisines au refinement (limitation V1 documentée).

---

## 7. Méthode de calibration

Deux constantes à calibrer : `APPROACH_BIAS_WEIGHT` (intensité du biais)
et `REFINEMENT_DISTANCE_THRESHOLD_SQ` (zone d'activation du refinement).
La calibration se fait à l'étape 9 du plan §5.

### 7.1 Scénario de référence (intensité de biais)

Sur `test_09` :
1. Spawn un Castle PLAYER au centre de la map.
2. Spawn 5 Warriors PLAYER au repos sur une cell C située à 8 cells à
   l'est du Castle.
3. Recruter 15 Warriors depuis le Castle (spam).
4. Sélectionner les 15 nouvellement recrutés. Ordonner vers C.

### 7.2 Observation cible

**Visuellement** :
- Phase 2 a distribué les 15 arrivants sur les cells autour de C (anneau initial isotrope, cf. §6.3 limitation V1).
- À l'arrivée de chacun, le refinement (intra-cell uniquement) prend le slot du côté ouest (axe Castle → C) de la cell d'atterrissage.
- Les 5 cells autour de C contenant chacune ≤ 5 unités quinconce, biais visible sur le slot occupé dans chaque cell.

### 7.3 Gradient de test — `APPROACH_BIAS_WEIGHT`

| Valeur | Comportement attendu | Observation |
|---|---|---|
| `0.0` | Isotrope strict (baseline) — slot intra-cell aléatoire | _à remplir_ |
| `1024.0` | Biais léger — préférence faible pour le côté approche | _à remplir_ |
| `4096.0` | **Valeur de départ.** Slot du côté approche systématique sur cell vide | _à remplir_ |
| `16384.0` | Biais fort — domine la distance, peut produire des paths sous-optimaux | _à remplir_ |

### 7.4 Critère de sélection

La bonne valeur produit, à l'œil :
- **Cas intra-cell vide** : 100 % des unités venant d'une direction donnée prennent le slot correspondant (SW si venant du SW, etc.).
- **Cas intra-cell partiellement occupé** : préférence vers le slot le plus aligné parmi ceux disponibles.
- **Pas de comportement pathologique** : pas de choix absurdement éloigné.

### 7.5 Scénario de référence — seuil de refinement

Sur `test_09` :
1. Spawn un Warrior au sud d'une cell C distante de 5 cells.
2. Ordonner vers C.
3. Observer à quel moment du trajet `path.refined` passe à `true`
   (via log temporaire ou debug overlay).

### 7.6 Gradient de test — `REFINEMENT_DISTANCE_THRESHOLD_SQ`

| Cells | Valeur SQ | Comportement attendu | Observation |
|---|---|---|---|
| 1 | `4096.0` | Refinement très tardif — l'unité est à 1 cell de la cible. Visuel : "indécision" possible si contournement local | _à remplir_ |
| 2 | `16384.0` | Refinement intermédiaire | _à remplir_ |
| 3 | `36864.0` | **Valeur de départ (C&C-aligned).** Refinement à 3 cells | _à remplir_ |
| 4 | `65536.0` | Refinement précoce — risque que l'approche réelle ne soit pas encore fidèle (contournement à venir) | _à remplir_ |

### 7.7 Critère de sélection — seuil

Cible : le refinement doit se déclencher **suffisamment tard** pour que
`loc.position` reflète la trajectoire réelle (post-contournement
éventuel), et **suffisamment tôt** pour qu'il y ait encore plusieurs
slots à considérer si saturation se produit.

Valeur initiale C&C-aligned `3 cells` est un point de départ
géométriquement motivé.

### 7.8 Validation finale

Commit dans `constants.gd` avec commentaires :

```gdscript
## Poids du terme directionnel dans le scorer biaisé de refinement.
## Calibré empiriquement sur test_09 (cf. CNC_DIRECTIONAL_BIAS §7).
## 0.0 = isotrope. Augmenter pour des préférences directionnelles plus marquées.
const APPROACH_BIAS_WEIGHT: float = <valeur>

## Distance² à la cible en dessous de laquelle MovementSystem déclenche
## le refinement du slot final. Mapping fonctionnel du seuil C&C 0x0300 (~3 cells).
## Cf. CNC_DIRECTIONAL_BIAS §7.5-7.7.
const REFINEMENT_DISTANCE_THRESHOLD_SQ: float = <valeur>
```

---

## 8. Hors scope / V2+

### 8.1 Biais sur gather / build approach

`BehaviourSystem._emit_approach` (gather, build) conserve l'isotrope par
défaut en V1 (sentinel → biais actif au refinement, mais l'effet visuel
sur ces cas est probablement peu perceptible). Si l'anneau devient
gênant, override `bias_weight = 0.0` sur ces sites.

### 8.2 Tuning per-unit du biais

Constante globale en V1. Pour différencier infanterie / véhicule plus
tard, poser `order.bias_weight` à une valeur fonction du type d'unité.
Hors scope V1.

### 8.3 Variation de biais pendant le trajet

Le biais est figé à la pose du `C_MoveOrder` (sauf replan où il est
hérité) et appliqué une seule fois au refinement (one-shot). Hors scope V1.

### 8.4 Refinement avec overflow inter-cells

V1 confine le refinement à la cell cible originale. Si la cell devient
saturée post-order-time (très rare), pas de débordement vers cells
voisines au refinement — le slot courant (auto-claim) reste sélectionné.
V2+ pourrait déclencher un mini-replan à ce moment, mais la complexité
n'est pas justifiée tant qu'on n'observe pas le cas.

### 8.5 Re-évaluation sur changement d'approche significatif

V1 : one-shot. Si l'unité est bloquée à mi-zone et détoure brutalement,
le slot refiné peut devenir suboptimal. V2+ pourrait re-évaluer si
`angle(approach_actuel, approach_at_refinement) > threshold`. Hors scope V1.

### 8.6 Biais inter-cells au débordement Phase 2

V1 : Phase 2 (PathfindingSystem) distribue isotropement en cas de
saturation de la cell cible. Le biais ne s'applique qu'intra-cell au
refinement. Pour une queue *inter-cells* (vraie queue à la C&C avec
plusieurs cells alignées dans l'axe d'approche), il faudrait étendre le
scorer Phase 2 — mais cela requiert que PathfindingSystem connaisse
l'approche, ce qui réintroduit le problème "approche estimée vs réelle"
résolu par Solution C. Possibilités pour V2+ :
- Refinement *itératif* (continuer à raffiner pendant le trajet, pas
  one-shot).
- Mini-replan au refinement si tous les autres slots de la cell sont
  pris (cas D), avec biais cette fois.

### 8.7 Conventions à ne pas violer après cette livraison

- **`bias_weight = -1.0` est un sentinel "non spécifié"**, pas une valeur métier. Toute consommation doit résoudre via `Constants.APPROACH_BIAS_WEIGHT`.
- **Le biais ne s'applique JAMAIS dans `PathfindingSystem`.** Le choix provisoire reste strictement isotrope.
- **`path.refined` est posé inconditionnellement** à la fin du passage dans la zone d'approche, même dans les cas no-op. C'est la garantie one-shot.
- **`approach_origin` est dérivé au moment du refinement** (`loc.position` courant), jamais stocké.
- **Le refinement ne mute jamais la cell cible** — seulement le slot intra-cell. Pas de cross-cell swap.
- **La garde `entity_at_node == entity`** (D8) ne se relâche pas. Tout site qui libère un `C_NodeReserved.target_node_id` doit la conserver.

---

## 9. Récap des décisions intégrées

- **D1** : `NodeQuery.closest_world_to` devient un scorer composite paramétré, défaut isotrope préservé.
- **D2** : `NodeQuery.find_free_near_node` propage les paramètres directionnels au scorer et `requester` au filtre. Court-circuit "target libre" conservé.
- **D3** : Champ `bias_weight: float = -1.0` (sentinel) sur `C_MoveOrder`.
- **D4** : Propagation du `bias_weight` jusqu'à `MovementSystem` via `C_Path`. **`PathfindingSystem` ne consomme pas le biais — il le transmet.**
- **D5** : `BehaviourSystem._handle_attack` pose explicitement `bias_weight = 0.0` → refinement no-op → anneau d'engagement préservé.
- **D6** : `Constants.APPROACH_BIAS_WEIGHT = 4096.0` valeur initiale.
- **D7** : Cas dégénéré `approach_origin == target` → no-op + flag refined posé. Options (b) et (c) documentées.
- **D8** : Garde `entity_at_node == entity` avant `release_node(reserved.target_node_id)` dans `s_pathfinding.gd` (cleanup override) et `s_behaviour.gd::_stop_movement`. Couvre le risque latent §4.1 de `DROP_TRANSIT_CLAIMS_EXPERIMENT`.
- **D9 (Solution C)** : Refinement du slot par `MovementSystem` à l'approche, *pas* par `PathfindingSystem`. Évaluation directe des 5 slots quinconce de la cell cible, pas d'overflow inter-cells. Approche calculée à partir de `loc.position` au moment du refinement → sémantiquement correct quelle que soit la trajectoire (y compris contournement d'obstacle).
- **D10** : Trigger distance `≤ 3 cells` (mapping C&C `0x0300`) + flag `refined: bool = false` sur `C_Path` posé one-shot à la fin du passage dans la zone, même dans les cas no-op. Quatre cas A/B/C/D documentés.
- **D11** : Paramètre `requester: Entity = null` sur `NodeQuery.free_node` et `find_free_near_node` (auto-claim awareness). Mirror du pattern `find_path_ids`.

**Conséquences fonctionnelles** :

- **P1 partiellement résolu** : la queue inter-cells reste isotrope au débordement Phase 2 (limitation V1, §8.6). Le biais s'applique intra-cell au refinement.
- **P2 résolu** : slot intra-cell choisi du côté de l'approche réelle (post-contournement).
- **P3 résolu** : plus de release fantôme de claims d'unités au repos.
- **Combat préservé** : anneau d'engagement intact (opt-out explicite).
- **Régression nulle** sur single-unit et sur tous les call sites qui ne migrent pas vers le biais.
- **Cas contournement d'obstacle correct** : Solution C garantit que `approach_origin` reflète la trajectoire réelle.

**Conséquences techniques** :

- ~50 lignes nettes (37 ajoutées + 13 modifiées) dans 7 fichiers existants.
- 0 nouveau fichier, 0 nouveau composant, 0 nouveau système, 0 nouvelle Resource.
- API publique `MapManager` strictement inchangée.
- Wire, sequencer, pipeline d'entrée, claims registry, observers : intacts.
- Cohabite sans modification avec `LAZY_PATH_INVALIDATION` V1.2 et `DROP_TRANSIT_CLAIMS_EXPERIMENT`.
- `PathfindingSystem` plus simple qu'avant (passe `bias_weight = 0.0` explicitement, pas de logique conditionnelle).
- `MovementSystem` enrichi de `_try_refine_slot` (~28 lignes inline).

**Conséquences documentaires** :

- `ARCHITECTURE.md §3.3` à mettre à jour (signatures étendues NodeQuery).
- `ARCHITECTURE.md §3.4` à mettre à jour (champs `bias_weight` et `refined`).
- `SPECS.md §3 Déplacement` à mettre à jour (phrase fonctionnelle sur le slot biaisé).
- `DROP_TRANSIT_CLAIMS_EXPERIMENT.md §4.1` à mettre à jour (risque latent couvert par D8).

---

## 10. Questions ouvertes pour la décision finale

À résoudre avant de basculer DRAFT → ACTIVE :

1. **Valeurs initiales correctes ?**
   `APPROACH_BIAS_WEIGHT = 4096.0` et `REFINEMENT_DISTANCE_THRESHOLD_SQ = 36864.0` à calibrer (§7). La spec verrouille les mécanismes ; les valeurs restent des nombres à ajuster.

2. **D5 — Désactiver le biais pour `_handle_attack` correct ?**
   Justifié par "préserver l'anneau d'engagement". Mais une approche d'attaque à 5 unités venant du même côté pourrait visuellement bénéficier d'une queue d'approche puis se redéployer en anneau au contact. Hors scope V1.

3. **D8 — Garde appliquée aux 2 sites suffisante ?**
   Audit grep `release_node(reserved.target_node_id)` à exécuter à l'étape 1 pour confirmer qu'aucun autre site ne fait ce release sans garde. Si d'autres sites apparaissent, étendre D8.

4. **D9/D10 — Limitation "pas d'overflow inter-cells au refinement" acceptable en V1 ?**
   Cas D (saturation post-order-time) traité par no-op. En jeu, observer si ça produit des comportements visuellement gênants (unité qui ne bouge plus, ou qui termine sur un slot pris si auto-claim ne suffit pas). Si oui, V2 = mini-replan ou refinement avec overflow.

5. **Conflit potentiel avec `LAZY_PATH_INVALIDATION` V1.2 D9 (tri par distance) ?**
   Le tri D9 décide de l'**ordre** de traitement des `C_MoveOrder`. Le biais directionnel décide du **slot intra-cell** au refinement. Sémantiquement orthogonaux. Cohabitation à vérifier sur 6.8.

6. **Calendrier vs `DROP_TRANSIT_CLAIMS_EXPERIMENT` ?**
   La spec inclut D8 qui durcit l'expé. À livrer après ou pendant la validation de l'expé. Si l'expé est abandonnée, D8 reste un no-op bénin sur `master`.

7. **Limitation V1 "queue inter-cells isotrope" acceptable ?**
   Cf. §6.3 et §8.6. Visuellement, le débordement entre cells reste un anneau initial. Si le rendu C&C "queue de tanks alignés sur plusieurs cells" est crucial, V2 nécessitera refonte de Phase 2 pour intégrer le biais — soit via refinement itératif, soit via biais à l'order time avec une heuristique d'approche.

---

**Auteur** : agent Claude, rôle Architecte, sessions du 2026-05-28 et 2026-05-29 (révision Solution C).
**Statut** : DRAFT — en attente de validation utilisateur.
**Lectures suivantes recommandées** :
- `DROP_TRANSIT_CLAIMS_EXPERIMENT.md` (contexte de l'expé sur laquelle ce raffinement se branche).
- `LAZY_PATH_INVALIDATION.md` V1.2 (mécanisme orthogonal cohabitant).
- `CLAIMS_REGISTRY_PHASE2.md` (claim destination par `PathfindingSystem`, fournit la primitive provisoire).

---

## Annexe : historique des révisions internes

- **Révision 1 (2026-05-28)** : Solution A — biais appliqué dans `PathfindingSystem` avec `approach_origin = loc.position` au moment du traitement de l'ordre.
- **Révision 2 (2026-05-29, matin)** : Solution B — 2-pass A* dans `PathfindingSystem` avec refinement sur seuil d'angle après calcul du path. Évaluée puis écartée — trop de complexité dans `PathfindingSystem`.
- **Révision 3 (2026-05-29, après-midi)** : Solution C — refinement différé à `MovementSystem` à l'approche. Approche utilisée = `loc.position` au moment du refinement, sémantiquement correct quelle que soit la trajectoire. Architecture finale.
- **Révision 4 (2026-05-29, soir)** : précisions sur les cas A/B/C/D, auto-claim awareness via paramètre `requester`, trigger distance ≤ 3 cells one-shot avec flag `refined` posé inconditionnellement, limitation inter-cells documentée (§8.6).
