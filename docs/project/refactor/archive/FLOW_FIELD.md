# Flow Field pour mouvement de groupe — Spec technique

> Document de référence pour résoudre les blocages de mouvement multi-unités
> observés après livraison de `CLAIMS_REGISTRY` Phase 2. Périmètre exclusif :
> introduire un mécanisme de **flow field** (champ Dijkstra inverse) qui
> co-existe avec le pathfinding A* per-unit et est déclenché par le sequencer
> quand le joueur ordonne un déplacement à **≥ 3 unités** vers une même cible.
>
> Complète :
> - `CLAIMS_REGISTRY_PHASE2.md` (claim destination dans PathfindingSystem, reste actif pour les ordres single-unit et AUTO).
> - `ARCHI_PATHFINDING.md` (motivations historiques A*).
> - `SPECS.md §3` (déplacement — comportement de groupe affiné en §6 ci-dessous).

---

## 1. Objectif

Résoudre deux pathologies de mouvement de groupe identifiées en V2 :

1. **Interblocage de cluster (destination proche)** : un groupe d'unités groupées occupe le voisinage de la cible cliquée. Chaque unité veut un node revendiqué par une autre unité du groupe. Le step-by-step de `MovementSystem` ne sait pas démêler le cycle. **Aucun mouvement.**
2. **File indienne qui se fige après arrivées partielles (destination éloignée)** : les premières unités arrivent et revendiquent définitivement leurs cells de destination (Phase 2 claim destination). Ces cells bloquent le passage des suivantes, qui restent figées sur leur chemin.

Cause racine commune : le modèle **A* per-unit + step-by-step claim** sérialise le mouvement (file indienne) et ne sait pas redistribuer dynamiquement en cas de blocage.

**Cible** : pour les ordres groupés, calculer **un seul** champ vectoriel (Dijkstra inverse depuis la cible) que toutes les unités du groupe consultent à chaque tick pour choisir leur next-step. Les unités empruntent **des voisins équivalents** à coût égal — la divergence est naturelle, plus de file indienne. Les blocages locaux se résolvent par sélection d'un voisin alternatif de coût légèrement supérieur.

---

## 2. État de référence

### 2.1 Acquis (livré Phase 1 + Phase 2)

| Brique | Statut | Source |
|---|---|---|
| Registre `_node_claims` + `_entity_claims` + `release_all_claims` | ✓ | `CLAIMS_REGISTRY.md` |
| Claim destination dans `PathfindingSystem` | ✓ | `CLAIMS_REGISTRY_PHASE2.md` |
| `NodeQuery.find_free_near_node(target_id, ...)` | ✓ | `node_query.gd` |
| `MovementSystem` step-by-step claim avec `C_NodeReserved` / `C_NodeBlocked` | ✓ | `s_movement.gd` |
| Graphe A* quinconce (5 nodes/cell, voisinage configuré) | ✓ | `pathfinder_graph.gd` |
| `PathfinderGraph._astar.get_point_connections(id)` accessible via AStar2D | ✓ (interne) | Godot AStar2D |

### 2.2 Écart à combler

| Manque | Effort |
|---|---|
| `PathfinderGraph.get_neighbors(id) -> PackedInt32Array` (wrapper public de get_point_connections) | Faible |
| `PathfinderGraph.compute_flow_field_to(target_id) -> FlowField` (BFS inverse) | Moyen |
| `FlowField` Resource (table coûts + lookup voisins triés) | Moyen |
| `C_FlowFollower { field: FlowField }` (Component) | Faible |
| Branche `MovementSystem` selon `C_FlowFollower` vs `C_Path` | Moyen |
| Détection du cas "groupe" dans `LocalSequencer._translate_move` | Faible |
| Cycle de vie du `FlowField` (consumer counting + libération auto) | Moyen |

---

## 3. Décisions de design

### D1 — Déclenchement par seuil sur `MoveIntent`

Le `LocalSequencer._translate_move` détecte le cas "groupe" quand
`intent.entity_ids.size() >= FLOW_FIELD_THRESHOLD` (V1 = 3).

```gdscript
const FLOW_FIELD_THRESHOLD: int = 3

func _translate_move(intent: MoveIntent) -> void:
    # ...
    if intent.entity_ids.size() >= FLOW_FIELD_THRESHOLD:
        _translate_move_flow_field(intent)
    else:
        _translate_move_single(intent)   # branche A* existante, inchangée
```

**Pourquoi ce seuil et pas plus haut** : 3 unités est déjà suffisant pour
qu'un cluster apparaisse et que les goulots se forment. En dessous (1-2),
le step-by-step suffit. Le seuil reste constant côté code, ajustable
ultérieurement.

**Pourquoi pas un flag client** : transparent pour le joueur. La logique
de "quand utiliser flow field" est une décision serveur (sequencer), pas
une option client.

### D2 — Algorithme : BFS uniforme inverse

`PathfinderGraph.compute_flow_field_to(target_id)` fait un **BFS** (et
pas un vrai Dijkstra) — les arêtes du graphe quinconce ont des longueurs
légèrement différentes (centre↔NW vs NW↔NE), mais V1 considère le coût
en **nombre de steps** uniformément. Bien suffisant pour le cas d'usage
(éviter les goulots, choisir des voisins équivalents en niveaux de coût).

```gdscript
# Dans PathfinderGraph :
func compute_flow_field_to(target_id: int) -> Dictionary:
    ## Retourne un Dictionary[node_id, step_cost: int] depuis target_id
    ## par BFS uniforme inverse. Les nodes disabled sont exclus.
    var costs := {}
    if not _astar.has_point(target_id) or _astar.is_point_disabled(target_id):
        return costs
    costs[target_id] = 0
    var queue := [target_id]
    while not queue.is_empty():
        var current: int = queue.pop_front()
        var current_cost: int = costs[current]
        for neighbor in _astar.get_point_connections(current):
            if costs.has(neighbor):
                continue
            if _astar.is_point_disabled(neighbor):
                continue
            costs[neighbor] = current_cost + 1
            queue.append(neighbor)
    return costs
```

**Coût** : O(V + E) avec V ≈ 1500-3000 nodes pour une carte test_09. Quelques
ms par calcul. Acceptable à 10 Hz si le joueur émet rarement des ordres
groupés (1-2 par seconde max en gameplay normal).

**Évolution V2 possible** : si on a besoin de coûts variables (terrain
difficile), bascule vers Dijkstra avec heap. Aucune autre modification
nécessaire — `FlowField.get_cost(id)` retourne déjà un int.

### D3 — `FlowField` Resource avec consumer counting

```gdscript
class_name FlowField
extends Resource

## Champ vectoriel partagé par un groupe d'unités vers une cible commune.
## Calculé une fois par `PathfinderGraph.compute_flow_field_to`, partagé
## par référence entre les C_FlowFollower du groupe.
## Voir docs/project/refactor/FLOW_FIELD.md.

var target_node_id: int = -1
var costs: Dictionary = {}              # node_id → step_cost
var _consumer_count: int = 0            # ref count pour cleanup
var _graph: PathfinderGraph = null      # pour résoudre les voisins

func attach() -> void:
    _consumer_count += 1

func detach() -> void:
    _consumer_count -= 1
    if _consumer_count < 0:
        push_warning("FlowField.detach: consumer_count négatif")

func is_unused() -> bool:
    return _consumer_count <= 0

func get_cost(node_id: int) -> int:
    return costs.get(node_id, -1)   # -1 = inatteignable

func get_target() -> int:
    return target_node_id

func get_neighbors_sorted(from_id: int) -> Array:
    ## Retourne les voisins de from_id triés par coût croissant.
    ## Permet à MovementSystem d'essayer le voisin idéal puis les
    ## suivants si bloqués (cf. D6).
    var pairs := []
    for n in _graph.get_neighbors(from_id):
        if _graph.is_node_disabled(n):
            continue
        var c: int = get_cost(n)
        if c == -1:
            continue
        pairs.append([n, c])
    pairs.sort_custom(func(a, b): return a[1] < b[1])
    var out := []
    for p in pairs:
        out.append(p[0])
    return out
```

**Possession** : la Resource vit sous la responsabilité du sequencer (V1)
ou d'un FlowFieldRegistry plus tard. Cleanup quand `is_unused()` devient
true.

### D4 — `C_FlowFollower { field: FlowField }`

Composant ECS qui remplace `C_Path` pour les unités d'un groupe flow field.

```gdscript
class_name C_FlowFollower
extends Component

## Référence vers le FlowField que cette unité doit suivre.
## Posé par LocalSequencer._translate_move pour les groupes ≥ FLOW_FIELD_THRESHOLD.
## Retiré par MovementSystem quand l'unité atteint le target ou subit un
## nouvel ordre.

@export var field: FlowField = null
@export var priority: int = 0   # propagée depuis MoveOrder.priority pour BehaviourSystem
```

**Invariant** : une unité a `C_FlowFollower` **OU** `C_Path`, **jamais
les deux**. Les deux contiennent l'information "vers où je vais", mais
sous des formes incompatibles.

**Conséquence sur Phase 2 claim destination** : quand le sequencer crée
le flow field, il claim **également** la destination cible pour la 1ère
unité. Les unités suivantes du groupe ne re-claim pas — elles claim leur
node final au step-by-step, à l'arrivée. La pre-distribution Phase 2 ne
s'applique pas dans ce cas (toutes les unités ciblent la même `target_node_id`
logiquement ; la dispersion finale émerge du step-by-step).

### D5 — `MovementSystem` branché

```gdscript
func _advance(entity: Entity, delta: float) -> void:
    if entity.has_component(C_FlowFollower):
        _advance_flow_follower(entity, delta)
    elif entity.has_component(C_Path):
        # logique actuelle (Path-based)
        ...
```

Le code existant pour `C_Path` est **inchangé**. Une nouvelle branche
`_advance_flow_follower` gère le cas flow field.

```gdscript
func _advance_flow_follower(entity: Entity, delta: float) -> void:
    if entity.has_component(C_NodeReserved):
        _advance_to_node_flow(entity, delta)
    else:
        _try_claim_next_flow(entity)
```

**`_advance_to_node_flow`** : identique à `_advance_to_node` actuel, mais
à l'arrivée :
- Si `grid_node.node_id == field.target_node_id` (ou si le voisin idéal n'a plus de coût strictement inférieur) → **arrivée**. Retire `C_FlowFollower`, libère le flow field, garde `C_GridNode` (claim de présence).
- Sinon : enchaîne sur le next-step (suivant tick).

### D6 — Sélection du next-step (multi-voisins)

```gdscript
func _try_claim_next_flow(entity: Entity) -> void:
    var follower := entity.get_component(C_FlowFollower) as C_FlowFollower
    var grid_node := entity.get_component(C_GridNode) as C_GridNode
    var field := follower.field
    var current_cost: int = field.get_cost(grid_node.node_id)
    if current_cost <= 0:
        # Arrivée (sur le target ou voisin équivalent immédiat).
        _arrive_flow(entity, follower)
        return

    ## Essaye chaque voisin par coût croissant. Premier libre → claim.
    ## Le voisin idéal (coût strictement inférieur) est privilégié.
    for next_id in field.get_neighbors_sorted(grid_node.node_id):
        var next_cost: int = field.get_cost(next_id)
        if next_cost >= current_cost:
            ## Aucun progrès possible — on est dans une cuvette locale.
            break
        if MapManager.claim_node(next_id, entity):
            var reserved := C_NodeReserved.new()
            reserved.target_node_id = next_id
            cmd.add_component(entity, reserved)
            if entity.has_component(C_NodeBlocked):
                cmd.remove_component(entity, C_NodeBlocked)
            MapManager.release_node(grid_node.node_id)
            return
        # voisin idéal occupé → essaie le suivant

    ## Aucun voisin libre n'apporte de progrès. Attente.
    if not entity.has_component(C_NodeBlocked):
        cmd.add_component(entity, C_NodeBlocked.new())
```

**Différence clé avec C_Path** : la file indienne devient impossible —
si le voisin idéal est claim, l'unité essaie le voisin suivant à coût
**équivalent ou immédiatement supérieur** (dans la même cell ou un
voisin de cell). Plusieurs unités du groupe peuvent simultanément avancer
par des voisins différents.

**Cuvette locale** : si tous les voisins de l'unité ont un coût ≥ au sien,
elle est arrivée à proximité du target (le step-by-step peut prendre le
relais via Phase 2) ou bloquée dans un cul-de-sac topologique (rare,
fallback C_NodeBlocked).

### D7 — Cycle de vie du `FlowField`

**Création** : par `LocalSequencer._translate_move_flow_field` à la
détection d'un groupe ≥ seuil :

```gdscript
func _translate_move_flow_field(intent: MoveIntent) -> void:
    var target_id: int = intent.destination_node_id
    var field: FlowField = MapManager.graph.compute_flow_field_to(target_id)
    if field == null or field.is_empty():
        # Cible inatteignable — fallback A* per-unit
        _translate_move_single(intent)
        return
    for entity_id in intent.entity_ids:
        var entity := instance_from_id(entity_id) as Entity
        if entity == null:
            continue
        ## Annule l'ordre précédent (libère C_Path destination ou C_FlowFollower)
        _release_movement_state(entity)
        ## Pose C_FlowFollower
        var follower := C_FlowFollower.new()
        follower.field = field
        follower.priority = Constants.ORDER_PRIORITY_PLAYER
        cmd.add_component(entity, follower)
        field.attach()
```

`_release_movement_state(entity)` : helper qui libère C_Path destination
(Phase 2), C_NodeReserved, C_FlowFollower si présent (et detach du field).

**Libération** : quand l'unité arrive ou reçoit un nouvel ordre :
- Retire `C_FlowFollower`.
- Appelle `field.detach()`.
- Si `field.is_unused()` → le FlowField est éligible pour GC. V1 simple :
  Resource RefCounted naturellement libérée par GDScript quand plus
  référencée. Pas de registre nécessaire au V1.

**Pas de cache** au V1 : si l'utilisateur clique 3 fois au même endroit,
3 flow fields sont calculés (BFS 3 fois). Coût acceptable. Cache LRU
possible en V2 si profilage le justifie.

### D8 — Cohabitation avec Phase 2 claim destination

Phase 2 (claim destination par PathfindingSystem) reste actif pour :
- Ordres single-unit (`entity_ids.size() < FLOW_FIELD_THRESHOLD`).
- Ordres AUTO (DetectionSystem → BehaviourSystem → MoveOrder).
- Approach d'attaque (`BehaviourSystem._handle_attack`).
- Recrutement (`_translate_recruit` pose un MOVE simple, traité par PathfindingSystem).

Pour les ordres groupés flow field :
- PathfindingSystem n'est **pas** déclenché — pas de C_MoveOrder posé.
- La distribution autour de la cible émerge du step-by-step (D6 — voisins
  alternatifs).
- Pas de claim destination préalable. L'unité claim sa cell d'arrivée à
  l'arrivée (step-by-step idempotent sur `C_GridNode.node_id`).

**Conséquence** : pas de pre-distribution déterministe pour les groupes —
on accepte que la cell finale précise de chaque unité dépende de l'ordre
de traitement. SPECS §3 mise à jour (§6 ci-dessous).

### D9 — Périmètre V1 : ordres joueur uniquement

`_handle_move` et `_handle_attack` de `BehaviourSystem` continuent de
poser des `C_MoveOrder` un par un — pas de bascule flow field automatique
pour les ordres AUTO. Ces ordres sont rarement groupés (chaque unité
détecte indépendamment), donc le bénéfice est faible.

L'ordre groupé "approach d'attaque" (cas où plusieurs unités attaquent
simultanément le même target) n'est pas encore couvert au V1. Si ça
devient un problème, V2 étendra la bascule.

---

## 4. Surfaces nouvelles et modifiées

### 4.1 Nouveaux fichiers

#### `res://ecs/components/c_flow_follower.gd`

Code complet en D4 (~10 lignes utiles).

#### `res://map/flow_field.gd`

`class_name FlowField extends Resource`. Code complet en D3 (~50 lignes).

### 4.2 Modifications

#### `res://map/pathfinder_graph.gd`

- **Ajout** : `func get_neighbors(id: int) -> PackedInt32Array` (wrapper public sur `_astar.get_point_connections`).
- **Ajout** : `func compute_flow_field_to(target_id: int) -> FlowField` (BFS inverse, instancie FlowField, peuple costs, retourne).

#### `res://map/map_manager.gd` (façade)

- **Ajout** : `static func compute_flow_field_to(target_id: int) -> FlowField` (passe-plat vers `graph.compute_flow_field_to`).

#### `res://sequencer/local_sequencer.gd`

- **Constante** : `FLOW_FIELD_THRESHOLD: int = 3`.
- **`_translate_move`** : branche selon `entity_ids.size()` → `_translate_move_flow_field` ou `_translate_move_single`.
- **Nouveau** : `_translate_move_flow_field` (cf. D7).
- **Nouveau** : `_translate_move_single` (extrait de l'actuel `_translate_move`, comportement inchangé).
- **Nouveau helper** : `_release_movement_state(entity)` (libère C_Path destination + C_NodeReserved + C_FlowFollower si présent).

#### `res://ecs/systems/s_movement.gd`

- **Branche** : `_advance` regarde `C_FlowFollower` avant `C_Path`.
- **Ajout** : `_advance_flow_follower`, `_try_claim_next_flow`, `_advance_to_node_flow`, `_arrive_flow` (cf. D5, D6).
- **Inchangé** : toute la logique `C_Path` actuelle.

#### `res://ecs/systems/s_pathfinding.gd`

Aucun changement direct. Comme `_translate_move_flow_field` ne pose pas
de C_MoveOrder pour les flow followers, PathfindingSystem n'est jamais
déclenché sur ces unités. Sa logique Phase 2 reste intacte pour les
ordres single-unit.

**Optionnel** : PathfindingSystem peut détecter `C_FlowFollower` au début
de son `process` et **skip** l'entité (garde-fou si un MoveOrder est
posé par erreur sur une unité déjà flow-follower). Sécurité défensive.

#### `res://ecs/systems/s_behaviour.gd`

- **`_stop_movement`** doit aussi libérer `C_FlowFollower` (en plus de `C_Path` destination + `C_NodeReserved`) :
  ```gdscript
  if entity.has_component(C_FlowFollower):
      var follower := entity.get_component(C_FlowFollower) as C_FlowFollower
      if follower.field != null:
          follower.field.detach()
      cmd.remove_component(entity, C_FlowFollower)
  ```

#### `res://ecs/systems/s_terminate.gd`

- Doit aussi détacher du flow field si présent :
  ```gdscript
  if entity.has_component(C_FlowFollower):
      var follower := entity.get_component(C_FlowFollower) as C_FlowFollower
      if follower.field != null:
          follower.field.detach()
  ```
  (En complément de `release_all_claims` déjà fait.)

#### `res://docs/project/SPECS.md` §3

Cf. §6 ci-dessous.

---

## 5. Plan d'implémentation séquencé

### Étape 1 — `PathfinderGraph` : `get_neighbors` + `compute_flow_field_to`

- Patcher `pathfinder_graph.gd` : ajouter les deux méthodes (BFS uniforme).
- **Critère** : test ad-hoc — `compute_flow_field_to(some_id)` retourne un Dictionary non vide, avec `costs[some_id] == 0` et les voisins à 1, 2, etc.

### Étape 2 — `FlowField` Resource

- Créer `res://map/flow_field.gd`.
- **Critère** : `FlowField.new()` + `attach() / detach()` + `is_unused()` + `get_neighbors_sorted()` fonctionnels via tests ad-hoc.

### Étape 3 — `C_FlowFollower` Component

- Créer `res://ecs/components/c_flow_follower.gd`.
- **Critère** : compile OK, `refs_validate_project = 0`.

### Étape 4 — `MovementSystem` : branche flow follower

- Patcher `s_movement.gd` selon §4 D5/D6.
- **Critère** : `refs_validate_project = 0`. test_02 (combat, mouvement single-unit) toujours jouable — aucune régression.

### Étape 5 — `LocalSequencer` : détection groupe + génération flow field

- Patcher `local_sequencer.gd` : constante FLOW_FIELD_THRESHOLD, branche `_translate_move`, méthodes `_translate_move_flow_field` et `_translate_move_single`, helper `_release_movement_state`.
- **Critère** : `refs_validate_project = 0`.

### Étape 6 — `MapManager` façade

- Patcher `map_manager.gd` : passe-plat `compute_flow_field_to`.
- **Critère** : compile OK.

### Étape 7 — Cleanup latéraux

- `s_behaviour.gd::_stop_movement` : détacher C_FlowFollower.
- `s_terminate.gd` : détacher C_FlowFollower.
- (Optionnel) `s_pathfinding.gd` : skip si C_FlowFollower présent.
- **Critère** : `refs_validate_project = 0`. Régression test_02 (mort en transit) OK.

### Étape 8 — Test manuel

- Régressions Phase 1 + Phase 2 (cf. critères ci-dessous).
- Nouveau cas "groupe 10 unités vers cible proche" : plus d'interblocage.
- Nouveau cas "groupe 10 unités vers cible éloignée" : convoi ne se fige plus en file indienne.

### Étape 9 — Documentation

- Mise à jour `SPECS.md §3` selon §6.
- Mise à jour `ARCHITECTURE.md §3` : ajout d'une sous-section "flow field" pointant vers ce document. Table API : `MapManager.compute_flow_field_to`, `PathfinderGraph.get_neighbors`, `PathfinderGraph.compute_flow_field_to`.

---

## 6. Mise à jour SPECS §3 — texte fonctionnel

Texte à substituer à la sous-section "Multi-unités" introduite en
Phase 2 :

> **Mouvement de groupe** : quand le joueur ordonne à un nombre suffisant
> d'unités (typiquement ≥ 3) d'aller à la même cell, le moteur calcule un
> champ de direction depuis la cible. Toutes les unités du groupe lisent
> ce champ pour choisir leur prochaine cell à chaque pas — chacune
> empruntant un voisin de coût équivalent. Les unités progressent **en
> front** plutôt qu'en file indienne. Les blocages locaux (cell occupée
> par un voisin) se résolvent en prenant un voisin alternatif.
>
> Quand le joueur ordonne à 1 ou 2 unités, le moteur revient au modèle
> A* per-unit + claim de destination (cf. Phase 2).
>
> La cell finale précise de chaque unité du groupe émerge du step-by-step
> — la première arrivée prend la cell cible, les suivantes prennent des
> voisins libres. **La superposition reste impossible** (le claim
> step-by-step rejette toute revendication multiple).
>
> Si la cible est entièrement inatteignable (cell désactivée ou hors
> graphe), l'ordre groupé retombe sur le modèle A* per-unit qui rejettera
> individuellement chaque unité.

---

## 7. Critères d'acceptation testables

### 7.1 Interblocage de cluster (le bug observé)

- [ ] test_09 : recruter 10 Warriors → ils restent groupés autour du Castle.
- [ ] Cliquer sur une cell **proche** du cluster (dans/au bord du groupe). Les 10 Warriors doivent **tous bouger** et se redistribuer autour de la cell cliquée.
- [ ] Avant cette spec, ils restaient figés. Après, le front se forme et progresse.

### 7.2 File indienne résorbée (le 2e bug observé)

- [ ] test_09 : sélectionner 10 Warriors, cliquer sur une cell **éloignée**. Tous bougent.
- [ ] Le convoi ne se fige plus une fois les premiers arrivés — les suivants contournent les arrivés via des voisins libres.
- [ ] Toutes les unités finissent par converger autour de la cible (étalement naturel, pas de superposition).

### 7.3 Régression single-unit

- [ ] test_02 / test_08 : mouvement à 1 unité. Comportement Phase 2 inchangé (claim destination + redirection automatique).
- [ ] 2 unités cliquant → comportement Phase 2 (en dessous du seuil 3).

### 7.4 Régression Phase 1 (recrutement)

- [ ] Spam Warrior 10× → distribution autour du rally. `_translate_recruit` pose des MoveOrder single — chaque unité prend son chemin A* avec claim destination. **Pas de flow field** pour le recrutement V1.

### 7.5 Mort en transit

- [ ] Tuer un Warrior dans un groupe flow-following. Les autres continuent leur trajet sans hic. Le flow field est libéré quand le `consumer_count` retombe à 0 (toutes les autres unités arrivées ou rétractées).

### 7.6 Override d'ordre groupé

- [ ] Donner un ordre groupé. Pendant qu'ils marchent, donner un nouvel ordre vers une autre cible.
- [ ] Le 1er flow field est libéré (detach par chaque unité), un nouveau est calculé et attaché. Le nouvel ordre prend effet immédiatement.

### 7.7 Override individuel pendant un mouvement groupé

- [ ] Donner un ordre groupé. Sélectionner **une** unité du groupe et cliquer ailleurs.
- [ ] Cette unité quitte le flow field (detach), prend un C_Path A* personnel via Phase 2.
- [ ] Les autres unités du groupe continuent sur le flow field d'origine.

### 7.8 Saturation totale (cas limite)

- [ ] Toutes les cells d'une zone enclavée occupées + ordre groupé vers une cell hors zone → les unités restent en `C_NodeBlocked` jusqu'à libération. Pas de crash.

### 7.9 Cible inatteignable

- [ ] Cliquer sur une cell dans un bâtiment / hors graphe avec un groupe sélectionné. Fallback A* per-unit (chaque unité reçoit un MoveOrder Phase 2 et est rejetée individuellement). Pas de crash, pas de freeze.

---

## 8. Hors scope V2+

### Court terme — extensions naturelles

- **Cache LRU des FlowField** : si plusieurs ordres groupés ciblent la même cell dans un court laps de temps, réutiliser le champ déjà calculé. À implémenter quand le profilage montrera des recalculs redondants.
- **Bascule flow field pour ordres AUTO groupés** : extension de D9 si on observe un cas de groupe AUTO (approach d'attaque coordonnée de plusieurs unités). Mécanisme identique.
- **Invalidation à la pose d'un bâtiment** : un flow field actif devient potentiellement obsolète si un bâtiment apparaît sur son trajet. V1 accepte des paths sous-optimaux temporaires ; V2 invalide.
- **Coûts variables** (terrain difficile, route, etc.) : remplacer le BFS par un vrai Dijkstra avec coûts par arête. Aucun impact sur le reste du système.

### Moyen terme

- **Formation déterministe** : SPECS §3 mentionne déjà "prévu plus tard". Le flow field couvre la **convergence**, pas la **forme** d'arrivée. Une formation imposerait des destinations spécifiques par unité — réintroduit la pre-distribution.
- **Steering behaviors / local avoidance** : pour un mouvement continu plus fluide, intégrer des comportements de séparation/alignement entre unités voisines. Plus avancé.
- **Pathfinding hiérarchique** : si la carte grossit (50×50+), introduire un graphe abstrait pour le pathfinding longue portée. Le flow field reste valide localement.

### Conventions à ne pas violer

- `C_FlowFollower` et `C_Path` **mutuellement exclusifs** sur une entité.
- Toute libération de mouvement (`_release_movement_state`, `_stop_movement`, `TerminateSystem`) doit gérer **les deux** composants.
- Le step-by-step claim reste **la source de vérité** sur l'occupation effective. Le flow field ne fait que suggérer le next-step — c'est `MapManager.claim_node` qui décide.

---

## 9. Récap des décisions intégrées

- **D1** : déclenchement par seuil `FLOW_FIELD_THRESHOLD = 3` sur `MoveIntent.entity_ids.size()`.
- **D2** : BFS uniforme inverse (pas de Dijkstra à coûts variables au V1).
- **D3** : `FlowField` Resource avec consumer counting pour cleanup auto.
- **D4** : `C_FlowFollower { field, priority }` remplace `C_Path` pour les unités d'un groupe.
- **D5** : `MovementSystem` branché — flow follower vs path, logique step-by-step inchangée par ailleurs.
- **D6** : sélection du next-step par voisin de coût croissant, fallback sur voisins alternatifs si bloqué — **pas de file indienne**.
- **D7** : cycle de vie du FlowField via reference counting, libération auto par GC GDScript.
- **D8** : Phase 2 reste actif pour single-unit, AUTO, attack, recrutement. Flow field uniquement pour ordres joueur ≥ 3 unités.
- **D9** : périmètre V1 = joueur uniquement.

**Conséquences fonctionnelles** :
- SPECS §3 mis à jour : mouvement de groupe par flow field.
- Plus d'interblocage de cluster, plus de file indienne figée.
- Anti-superposition conservée (step-by-step claim toujours autoritaire).
- Performance acceptable (1 BFS de ~3000 nodes par ordre groupé, négligeable à 10 Hz).
