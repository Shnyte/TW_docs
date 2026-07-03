# Invalidation paresseuse de path + pathfinding claims-aware — Spec technique

> **Statut : ACTIVE — en cours d'implémentation.** Ce document décrit une réponse
> incrémentale à la pathologie "file indienne qui se fige après arrivées
> partielles" observée sur le mouvement de groupe. Approche minimaliste,
> sans nouveau système ni nouveau cycle de vie de Resource, en alternative
> à `FLOW_FIELD.md` pour les cas que celui-ci couvre par sur-investissement.
>
> Périmètre : (1) rendre `MapManager.find_path_ids` claims-aware par défaut
> pour que les paths calculés évitent d'emblée les cells occupées par les
> autres entités ; (2) déclencher un recalcul de path lorsqu'une unité en
> transit bute sur un allié "définitivement arrivé". Aucun nouveau
> Component majeur, aucun nouveau System, aucune nouvelle Resource — juste
> un compteur `replan_count` propagé entre `C_MoveOrder` et `C_Path`, et
> ~30 lignes dans `MovementSystem`.
>
> Complète :
> - `CLAIMS_REGISTRY.md` + `CLAIMS_REGISTRY_PHASE2.md` (claims runtime sur lesquels ce mécanisme se branche).
> - `FLOW_FIELD.md` (réponse alternative plus lourde aux mêmes pathologies — cf. §8).
> - `ARCHI_ISO_SLOT_GRID.md` (refactor orthogonal — voir §8 pour interactions).

---

## 1. Objectif

### 1.1 Pathologies identifiées

`FLOW_FIELD.md §1` identifie deux pathologies du mouvement de groupe :

1. **Interblocage de cluster (cible proche)** : groupe d'unités dont les
   destinations sont toutes claim mutuellement, formant un cycle dans le
   graphe d'attente. `MovementSystem` step-by-step ne sait pas démêler.
   **Aucun mouvement.**
2. **File indienne qui se fige après arrivées partielles (cible éloignée)** :
   les premières unités arrivent et claim leurs cells de destination
   (CLAIMS_REGISTRY_PHASE2). Ces cells bloquent le passage des suivantes,
   dont les `C_Path` ont été calculés sans tenir compte des claims runtime
   et passent par ces cells.

### 1.2 Périmètre — pathologies 1 et 2 (post V1.1)

Ce document traite la **pathologie 2** (file indienne) à l'origine ;
l'assouplissement de D3 en V1.1 (cf. §3 D3) couvre par effet de bord la
**pathologie 1** (cluster bloqué, chaîne d'attente). Aucune détection de
cycle dédiée n'a été nécessaire — l'assouplissement + le budget de
replan borné suffisent.

Périmètre initial V1 (pathologie 2 uniquement) conservé pour traçabilité
dans §3 D3 « Évolution V1 → V1.1 ».

### 1.3 Cible

Deux modifications interdépendantes :

**Modification A — Pathfinding claims-aware** : `MapManager.find_path_ids`
gagne un paramètre `requester: Entity` obligatoire. L'A* sous-jacent
exclut les nodes claim par d'autres entités via toggle/restore de
`set_node_disabled`. Conséquence : les paths calculés évitent d'emblée
les obstacles connus, et la cascade séquentielle de `PathfindingSystem`
fait diverger naturellement les paths d'un groupe (la 1ère entité claim
D1 → la 2e voit D1 → son A* contourne).

**Modification B — Invalidation paresseuse** : quand
`MovementSystem._try_claim_next` échoue parce que la cell next-step est
occupée par une entité **définitivement arrivée** (sans `C_Path`, sans
`C_NodeReserved`, sans `C_MoveOrder`), l'unité retire son `C_Path` et
pose un nouveau `C_MoveOrder` vers sa destination finale. `PathfindingSystem`
recalcule un path claims-aware qui contourne l'obstacle. Compteur
`replan_count` borné par `REPLAN_BUDGET` pour anti-thrashing.

### 1.4 Non-objectifs

- **Aucune détection de cycle** entre unités mutuellement bloquées (cf. §8.1).
- **Aucun flow field**, aucun champ vectoriel partagé (cf. §8.2).
- **Aucune modification du wire**, du sequencer, du pipeline d'entrée,
  des composants spatiaux (`C_GridNode`, `C_NodeReserved`, `C_NodeBlocked`)
  ni de leur sémantique.
- **Aucune modification de l'API d'occupation** (`claim_node`, `release_node`,
  `find_free_near_node`, etc.).

---

## 2. État de référence

### 2.1 Acquis

| Brique | Statut | Source |
|---|---|---|
| Registre `_node_claims` + `_entity_claims` | ✓ | `CLAIMS_REGISTRY.md` |
| Claim destination dans `PathfindingSystem` | ✓ | `CLAIMS_REGISTRY_PHASE2.md` §3 D1 |
| `NodeQuery.find_free_near_node` redirection si destination claim | ✓ | `node_query.gd` |
| `MovementSystem` step-by-step avec `C_NodeReserved` / `C_NodeBlocked` | ✓ | `s_movement.gd` |
| `C_Path` porte `node_ids` + `world_positions` synchronisés ; dernière entrée = destination finale | ✓ | `c_path.gd` |
| `C_MoveOrder` consommé par `PathfindingSystem`, annule l'état précédent | ✓ | `c_move_order.gd`, `s_pathfinding.gd` |

### 2.2 Écart à combler

| Manque | Effort estimé |
|---|---|
| `MapManager.find_path_ids` claims-aware (toggle/restore `set_node_disabled`) | Faible (~15 lignes) |
| Migration des call sites pour passer `requester` | Faible (3-4 sites identifiés) |
| Champ `replan_count` sur `C_MoveOrder` et `C_Path` + helper `is_replan()` | Trivial |
| Détection "blocker définitivement arrivé" dans `MovementSystem._try_claim_next` | Faible (~25 lignes) |
| Propagation `replan_count` de `C_MoveOrder` vers `C_Path` dans `PathfindingSystem` | Trivial |
| Constante `REPLAN_BUDGET` | Trivial |

---

## 3. Décisions de design

### D1 — `find_path_ids` claims-aware par défaut, `requester` obligatoire

L'API gameplay `MapManager.find_path_ids(from, to, requester: Entity)`
exige systématiquement un `requester` non-null et applique
toggle/restore de `set_node_disabled` autour de l'appel A* pour exclure
les claims tiers. Pas de paramètre optionnel, pas de "mode legacy" caché.

**Justification** : la "1ère entité d'un tick" n'a pas de signification
fonctionnelle particulière — `_node_claims` contient toujours déjà des
claims (présence courante des unités sur la map, claims de transit du
tick précédent, destinations Phase 2 du tick précédent, claims véhicule,
claims quadrants d'arbre). Conserver un mode legacy pour économiser un
coût marginal serait une dette de design sans bénéfice.

**Pour les usages debug/test** qui n'ont pas d'entité (ex:
`pathfinder_overlay.gd`, harness `test_05`) : appeler directement la
couche bas niveau `MapManager.graph.find_path_ids(from, to)` qui reste
claims-unaware. Pas de pollution de l'API gameplay.

### D2 — Cascade séquentielle naturelle dans `PathfindingSystem`

`PathfindingSystem.process` itère ses entités séquentiellement (cf.
`s_pathfinding.gd:31-87`) et appelle `MapManager.claim_node` **avant**
`find_path_ids` (l. 60-62). Conséquence directe de D1 : pour un groupe
de N unités cliquant la même cible dans le même tick, les N paths
divergent naturellement.

```
Tick T, sequencer pose N C_MoveOrder vers cell C :
  Entité 1 : find_free_near_node(C) → D1 libre → claim D1 → A* vers D1
              (claims tiers vus dans l'A* : aucun de ce groupe)
  Entité 2 : find_free_near_node(C) → D1 claim par 1 → redirige sur D2
              → claim D2 → A* vers D2 (claims tiers vus : D1)
              → path contourne D1
  Entité 3 : find_free_near_node(C) → D1 et D2 claim → redirige sur D3
              → claim D3 → A* vers D3 (claims tiers vus : D1, D2)
              → path contourne D1 et D2
  ...
```

Le mécanisme `find_free_near_node` (Phase 2) ne fait que choisir la
**destination** ; D1 complète l'autre moitié de l'histoire en choisissant
le **chemin**. Les deux ensemble suppriment la cause "paths qui passent
tous par les mêmes cells avant d'arriver à des destinations distinctes".

### D3 — Critère "blocker non en transit" (V1.1)

Une entité `blocker` justifie un replan dès qu'elle **n'est pas en
transit physique** :

- `not blocker.has_component(C_NodeReserved)` — pas en transit (un
  blocker en transit va libérer son ancien node dans 1–2 ticks, le
  step-by-step suffit, inutile de replan).

Si vrai → `blocker` ne bougera pas dans le tick courant ou se trouve dans
une chaîne d'attente → déclencher un replan. `PathfindingSystem`
recalcule un path claims-aware qui contourne ; le `replan_count` borné
par `REPLAN_BUDGET` évite le thrashing.

**Cas couvert par ce critère** :
- Unité au repos / idle / en attaque / en gather / en garde (sans `C_Path`).
- Unité en chaîne d'attente (`C_NodeBlocked` avec `C_Path` non encore
  consommé) — **pathologie 1 désormais couverte**.
- Unité en attente de path (`C_MoveOrder` posé, pas encore traité).

**Cas non-couvert (volontairement)** : unité en transit (`C_NodeReserved`
présent). Elle progresse physiquement, son blocage est temporaire — le
step-by-step de `MovementSystem` gère l'attente classique.

#### Évolution V1 → V1.1

Le critère V1 initial était plus strict : `blocker` considéré comme
obstacle uniquement si **ni `C_Path`, ni `C_NodeReserved`, ni `C_MoveOrder`**
n'étaient présents (= "définitivement arrivé"). Diagnostic post-livraison
de `test_09` (20 unités, cible éloignée) : dans une file en formation,
**tous** les blockers ont `C_Path` (ils ne sont juste pas encore arrivés
à leur destination revendiquée), donc D3 V1 refusait systématiquement le
replan. Le mécanisme ne se déclenchait jamais en pratique sauf cas
exceptionnel où la tête de file était strictement immobile.

V1.1 assouplit en n'excluant **que** `C_NodeReserved`. Conséquences :
- Pathologie 2 (file indienne après arrivées partielles) — toujours couverte.
- Pathologie 1 (cluster bloqué, chaîne d'attente) — désormais couverte
  par effet de bord. Le doc §7.1 prévoyait une détection de cycle V2 ;
  l'expérience montre que l'assouplissement de D3 + `REPLAN_BUDGET = 3`
  + pathfinding claims-aware suffit à débloquer ces situations sans
  algorithme dédié.
- Anti-thrashing : le `replan_count` borné reste le garde-fou. Une
  unité dans un encerclement total fera ≤ 3 replans inutiles puis se
  posera proprement en `C_NodeBlocked`.

### D4 — `replan_count` comme unique source de vérité

Ajout sur `C_MoveOrder` ET `C_Path` :

```gdscript
@export var replan_count: int = 0

func is_replan() -> bool:
    return replan_count > 0
```

**Propagation** :
- `MovementSystem._try_replan_if_permanently_blocked` lit
  `path.replan_count`, pose un `C_MoveOrder` avec
  `replan_count = path.replan_count + 1`.
- `PathfindingSystem` lit `order.replan_count`, le propage sur le
  nouveau `C_Path.replan_count`.

**Anti-thrashing** : `MovementSystem` n'invoque pas le mécanisme si
`path.replan_count >= REPLAN_BUDGET`. L'entité reste en `C_NodeBlocked`
classique, ce qui est le comportement actuel — pas de régression dans
les cas extrêmes.

**`is_replan()` comme helper calculé** : pas de stockage redondant, une
seule source de vérité (`replan_count`), pas de risque de désync.
Utilisable par d'éventuels call sites (debug, BehaviourSystem) qui
voudraient distinguer un path replanifié d'un path initial.

### D5 — `REPLAN_BUDGET = 3`

Constante dans `Constants.gd`. Justification :
- 0 retentative = pas de mécanisme.
- 1 retentative = couvre 95 % des cas (blocker arrivé sur la 1ère cell
  problématique du path).
- 3 retentatives = couvre les chaînes de blockers (jusqu'à 3 obstacles
  successifs sur le chemin).
- Au-delà = on est probablement dans un cas extrême (couloir saturé),
  l'unité finit en `C_NodeBlocked` classique et attend qu'un voisin
  bouge ou qu'un nouvel ordre joueur arrive.

Constante ajustable sans changer le code.

### D6 — Toggle/restore vs override `_compute_cost`

V1 utilise toggle/restore sur `set_point_disabled` :

```gdscript
func find_path_ids(from, to, requester: Entity) -> PackedInt64Array:
    var temp_disabled: Array[int] = []
    for id in _node_claims.keys():
        if _node_claims[id] != requester and not graph.is_node_disabled(id):
            graph.set_node_disabled(id, true)
            temp_disabled.append(id)
    var ids := graph.find_path_ids(from, to)
    for id in temp_disabled:
        graph.set_node_disabled(id, false)
    return ids
```

**Justification** : simple, safe en single-thread (`PathfindingSystem`
est synchrone), pas de classe customisée. Coût O(k) avec k = nombre de
claims tiers, négligeable face à l'A* O(N log N).

**Alternative écartée V1** : override `AStar2D._compute_cost(from_id, to_id)`
qui retourne `INF` pour les claims tiers. Plus propre conceptuellement
mais demande un `AStar2D` customisé (sous-classe + remplacement de
l'instance dans `PathfinderGraph`). À considérer si on parallélise un
jour le pathfinding sur plusieurs threads.

### D7 — Fallback claims-unaware en cas de path vide

Si `find_path_ids(from, to, requester)` retourne `PackedInt64Array()`
vide alors que le requester est valide, c'est qu'aucun chemin libre
n'existe en évitant les claims tiers. `PathfindingSystem` peut alors
**retenter avec la méthode bas niveau** `MapManager.graph.find_path_ids(from, to)`
qui ignore les claims runtime, avant d'abandonner et de pousser un
warning.

**Justification** : préserve la robustesse dans les cas saturés
(couloir étroit avec 5 alliés en file) où l'A* claims-aware échoue mais
où un path "à travers" les claims existait dans l'implémentation
historique — le step-by-step gérera l'attente.

Ce fallback est interne à `PathfindingSystem`, pas exposé aux call sites.

### D8 — Aucun nouveau composant, aucun nouveau système

Les modifications vivent toutes dans des fichiers existants. Aucune
nouvelle structure ECS, aucune Resource partagée, aucun cycle de vie
attach/detach. C'est le critère qui distingue cette approche de
`FLOW_FIELD.md`.

### D9 — Tri par distance croissante dans `PathfindingSystem` (V1.2)

`PathfindingSystem.process` trie les entités à traiter par distance
croissante à leur destination respective **avant** la boucle de calcul
de path. Tie-breaker stable via `get_instance_id()` pour le déterminisme
local.

**Justification** : sans tri, l'ordre arbitraire d'itération
(`entity_id` croissant de la query GECS) attribue le slot central de
`find_free_near_node` à une unité potentiellement loin de la cible.
Conséquence : les unités plus proches voient ce slot occupé, sont
redirigées vers des slots redistribués plus loin, et leurs paths
traversent le groupe en sens inverse de l'intuition. Sur longues
distances, les croisements se dissipent pendant le trajet. Sur courtes
distances, ils produisent une « explosion » visuelle de la formation
juste avant l'arrivée.

Trier par distance croissante donne le slot central à l'unité déjà la
plus proche, puis les slots redistribués aux unités progressivement
plus éloignées. Les paths résultants minimisent les croisements —
chaque unité prend une cell relativement adjacente à sa position
actuelle.

**Coût** : O(N log N) sur N = entités avec `C_MoveOrder` au tick courant
(typiquement N < 50), négligeable face aux N appels A* qui suivent.
`distance_squared_to` au lieu de `distance_to` (économie de la sqrt).

**Tie-breaker** : `get_instance_id()` croissant. Déterministe au sein
d'une session, suffisant pour le solo. En auth-server à venir, le tri
restera déterministe côté serveur — les clients répliquent les snapshots
sans rejouer ce tri.

**GECS-wise** : la `QueryBuilder` ne fournit pas de primitive de tri
(seulement filtres `with_all`/`with_any`/`without`). Le tri se fait en
post-query via `sort_custom` standard de GDScript. Pas besoin de
`.duplicate()` (le tri mute l'Array mais pas les composants ; le
`cmd.remove_component` reste déferré).

#### Évolution V1.1 → V1.2

V1.1 résolvait les pathologies 1 et 2 (file indienne, cluster bloqué)
mais laissait subsister un artefact visuel d'« explosion » de
formation sur les courtes distances avec gros groupes (>20 unités,
cible 2-3 cells du clic). Cause diagnostiquée post-livraison : l'ordre
d'itération arbitraire de la query GECS interagissait défavorablement
avec la cascade D2 (redistribution `find_free_near_node`).

V1.2 ajoute ~15 lignes de tri dans `PathfindingSystem.process`. Pas de
nouveau composant, pas de nouveau système, pas de changement d'API.
Compatible avec V1.1 sans modification d'autres systèmes.

---

## 4. Surfaces nouvelles et modifiées

### 4.1 Nouveaux fichiers

**Aucun.** L'ensemble du mécanisme tient dans des modifications de
fichiers existants.

### 4.2 Modifications

#### `res://map/map_manager_core.gd`

- `find_path_ids(from_world: Vector2, to_world: Vector2, requester: Entity) -> PackedInt64Array`
  - Signature étendue (3e paramètre obligatoire).
  - Implémentation : toggle/restore sur `_node_claims.keys()` autour de
    `graph.find_path_ids`.
  - ~12 lignes ajoutées.

#### `res://map/map_manager.gd` (façade statique)

- Passe-plat avec le nouveau paramètre `requester`.
- ~2 lignes modifiées.

#### `res://ecs/components/c_move_order.gd`

- `@export var replan_count: int = 0`.
- `func is_replan() -> bool: return replan_count > 0`.
- ~4 lignes ajoutées.

#### `res://ecs/components/c_path.gd`

- `@export var replan_count: int = 0`.
- `func is_replan() -> bool: return replan_count > 0`.
- ~4 lignes ajoutées.

#### `res://ecs/systems/s_pathfinding.gd`

- Passe `entity` comme `requester` à `MapManager.find_path_ids`.
- Propage `order.replan_count` vers `path.replan_count` lors de la
  création du nouveau `C_Path`.
- Optionnel — fallback (cf. D7) : si `ids.is_empty()`, retenter via
  `MapManager.graph.find_path_ids(loc.position, dest_world)` avant
  d'abandonner.
- ~3-8 lignes modifiées.

#### `res://ecs/systems/s_movement.gd`

- Méthode privée `_try_replan_if_permanently_blocked(entity, path, blocked_node_id)`.
- Appel depuis `_try_claim_next` à la branche d'échec, après pose de
  `C_NodeBlocked`.
- ~25 lignes ajoutées.

```gdscript
func _try_replan_if_permanently_blocked(
    entity: Entity, path: C_Path, blocked_node_id: int
) -> void:
    if path.replan_count >= Constants.REPLAN_BUDGET:
        return
    var blocker := MapManager.entity_at_node(blocked_node_id)
    if blocker == null or blocker == entity:
        return
    # Critère "définitivement arrivé" V1 (D3).
    if blocker.has_component(C_Path) \
        or blocker.has_component(C_NodeReserved) \
        or blocker.has_component(C_MoveOrder):
        return
    # Capture la destination finale AVANT de retirer C_Path.
    var final_world: Vector2 = path.world_positions[path.world_positions.size() - 1]
    var new_count := path.replan_count + 1
    # Libère la destination de l'ancien path (cohérence Phase 2 §3 D5).
    MapManager.release_node(path.node_ids[path.node_ids.size() - 1])
    cmd.remove_component(entity, C_Path)
    cmd.remove_component(entity, C_NodeBlocked)
    # Pose un MoveOrder de replan.
    var replan := C_MoveOrder.new()
    replan.destination = final_world
    replan.priority = path.priority
    replan.replan_count = new_count
    cmd.add_component(entity, replan)
```

#### `res://shared/constants.gd`

- `const REPLAN_BUDGET: int = 3`.
- +1 ligne.

#### `res://debug/pathfinder_overlay.gd` (si concerné)

- Migrer les appels `MapManager.find_path_ids` (s'il y en a) vers
  `MapManager.graph.find_path_ids` (couche bas niveau, sans requester).
- À vérifier au moment du patch.

#### `res://tests/test_05/test_05.gd` (si concerné)

- Idem.

### 4.3 Non-modifiés (confirmation)

- `res://ecs/components/c_grid_node.gd`, `c_node_reserved.gd`, `c_node_blocked.gd` — composants spatiaux.
- `res://ecs/systems/s_behaviour.gd`, `s_attack.gd`, `s_detection.gd`, `s_gather.gd`, etc.
- `res://input/event_router.gd`, `res://input/input_manager.gd`.
- `res://sequencer/local_sequencer.gd` — sequencer non-impacté (le replan se déclenche au tick suivant, pas dans la chaîne sequencer).
- `res://client/intent/*.gd` — wire inchangé.
- `res://shared/node_query.gd` — `find_free_near_node` inchangé.

---

## 5. Plan d'implémentation séquencé

### Étape 1 — Couche pathfinding claims-aware

- Patcher `MapManagerCore.find_path_ids` : ajout du paramètre `requester`
  obligatoire, implémentation toggle/restore.
- Patcher `MapManager.find_path_ids` (façade) : passe-plat.
- Migrer les call sites :
  - `s_pathfinding.gd:62` → passer `entity`.
  - `pathfinder_overlay.gd` → utiliser `MapManager.graph.find_path_ids` si concerné.
  - `test_05` → idem.
- **Critère** : `refs_validate_project = 0`. test_02 (mouvement single-unit)
  joué sans régression — les paths d'une unité isolée doivent être
  identiques à ceux d'avant (`_node_claims` ne contient que le claim
  destination de l'entité elle-même, donc le toggle n'a aucun effet
  visible).

### Étape 2 — Composants `replan_count`

- Patcher `c_move_order.gd` : `replan_count` + `is_replan()`.
- Patcher `c_path.gd` : idem.
- Constante `Constants.REPLAN_BUDGET`.
- **Critère** : compile OK, `refs_validate_project = 0`. Aucun changement
  comportemental (les nouveaux champs sont à 0 par défaut).

### Étape 3 — Propagation `replan_count` dans `PathfindingSystem`

- Patcher `s_pathfinding.gd` : `path.replan_count = order.replan_count`
  lors de la création du nouveau `C_Path`.
- **Critère** : pour un MoveOrder de sequencer (replan_count = 0), le
  path créé a aussi replan_count = 0. Inchangé fonctionnellement.

### Étape 4 — Détection et déclenchement dans `MovementSystem`

- Patcher `s_movement.gd::_try_claim_next` : appel à
  `_try_replan_if_permanently_blocked` après pose de `C_NodeBlocked`.
- Implémenter `_try_replan_if_permanently_blocked` selon §4.2.
- **Critère** : test manuel test_09 selon §7.

### Étape 5 — (Optionnel) Fallback claims-unaware

- Patcher `s_pathfinding.gd` : si `find_path_ids` claims-aware retourne
  empty, retenter via `MapManager.graph.find_path_ids` avant warning.
- **Critère** : test_01 (stress 100 unités) doit toujours produire des
  paths même dans les configurations saturées.

### Étape 6 — Documentation

- Mise à jour `ARCHITECTURE.md §3.1` : signature `find_path_ids` étendue,
  ajout de `replan_count` dans la table des composants spatiaux (§3.4).
- Note dans `CLAIMS_REGISTRY_PHASE2.md` : référence au présent doc pour
  le mécanisme complémentaire.

---

## 6. Critères d'acceptation testables

### 6.1 Régression single-unit

- [ ] test_02 / test_08 : ordre de mouvement à 1 unité. Path identique
      au comportement avant patch (claims tiers absents ou = à l'entité
      elle-même, donc toggle sans effet).
- [ ] Mort en transit : `release_all_claims` libère bien les claims, pas
      de fuite.

### 6.2 Régression 2 unités même cible

- [ ] 2 unités cliquant même cell : Phase 2 distribue déjà en D1/D2 →
      pas de blocage → pas de replan déclenché. Comportement inchangé.

### 6.3 Cas cible — pathologie 2 (file indienne)

- [ ] test_09 : recruter 10 Warriors, cliquer cell éloignée. Les premiers
      arrivent et claim leurs cells de destination. Les suivants, en
      transit, devraient buter sur les arrivés.
- [ ] **Vérifier sans patch** : observer le freeze caractéristique.
- [ ] **Vérifier avec patch** : les unités butant sur un blocker arrivé
      poussent un `C_MoveOrder` de replan. `PathfindingSystem` recalcule
      claims-aware → path contourne l'obstacle. Plus de freeze.
- [ ] Tous les Warriors finissent par converger autour de la cible
      (étalement naturel via `find_free_near_node`).

### 6.4 Cas désormais couvert (V1.1) — pathologie 1 (cluster)

- [ ] test_09 : recruter 10 Warriors, cliquer **dans le cluster** (cible
      proche du groupe). Les blockers ont eux-mêmes des `C_Path` (chaîne
      d'attente).
- [ ] Critère D3 V1.1 satisfait dès que le blocker n'est pas en transit
      → replan déclenché → `PathfindingSystem` recalcule claims-aware →
      contournement.
- [ ] **Évolution post-livraison** : V1 attendait un blocker
      « définitivement arrivé » et laissait ce cas figé (cf. §3 D3
      « Évolution V1 → V1.1 »). V1.1 le couvre par effet de bord.

### 6.5 Budget de replan

- [ ] Configuration pathologique manuelle : aligner 5 unités en file
      indienne arrivée, ordonner à une 6e unité de passer à travers.
      Compteur `replan_count` doit s'incrémenter de 0 à 3, puis l'unité
      reste en `C_NodeBlocked` proprement (pas de boucle infinie de
      replans).
- [ ] Vérifier que les replans intermédiaires donnent bien des paths
      différents (sinon le mécanisme tourne pour rien).

### 6.6 Cascade séquentielle (effet de D2)

- [ ] test_09 : sélectionner 5 Warriors espacés, cliquer cible commune.
      Les 5 paths calculés dans le même tick par `PathfindingSystem`
      doivent diverger d'emblée (vérification visuelle via
      `PathfinderOverlay`). Plus de paths superposés qui force le
      step-by-step à sérialiser.

### 6.7 Cas saturation totale

- [ ] Couloir étroit fermé, unité ordonnée vers une cell hors couloir.
      `find_path_ids` claims-aware retourne empty → fallback claims-unaware
      → trouve un path "à travers" → step-by-step gère l'attente classique.
      Pas de crash, pas de freeze permanent.

### 6.8 Spawn / recrutement groupé

- [ ] Spam Warrior 10× depuis un Castle : `_translate_recruit` pose 10
      MoveOrder successifs. Chaque PathfindingSystem itération voit les
      claims des précédentes → distribution naturelle autour du rally
      sans collisions de paths.

### 6.9 Mort pendant replan

- [ ] Unité reçoit un replan, est tuée pendant le calcul du nouveau path
      ou avant la consommation du `C_MoveOrder`. `release_all_claims`
      libère tout proprement, pas de fuite.

### 6.10 Cas désormais couvert (V1.2) — explosion de formation courte distance

- [ ] test_09 : sélectionner 20+ Warriors groupés, cliquer 2-3 cells
      plus loin que le bord du groupe. Vérifier visuellement que les
      unités convergent **sans croisements** ni « explosion » de la
      formation à l'arrivée.
- [ ] **Évolution post-livraison V1.1** : V1.1 laissait subsister un
      artefact visuel d'explosion sur ce cas. V1.2 (cf. §3 D9) le
      résout par tri préalable de la query par distance croissante.
- [ ] Compatibilité avec longue distance (test §6.3) : aucune régression
      visible — la cascade séquentielle D2 reste valide, le tri ne fait
      que choisir un ordre d'application optimal.
- [ ] Cas mixte : 10 unités groupées proches + 5 unités isolées plus
      loin, toutes cliquant la même cible. Les 10 proches doivent prendre
      les cells centrales, les 5 éloignées les cells périphériques.

---

## 7. Hors scope / V2+

### 7.1 Détection de cycle (pathologie 1)

Si le critère D3 ne déclenche pas le replan, c'est que le blocker
attend lui-même quelque chose. Pour démêler les cycles purs, V2 pourrait
ajouter :

- Construction du graphe d'attente entre les `C_NodeBlocked` du tick.
- Détection de cycles par DFS.
- Pour chaque cycle : libération + claim atomique en chaîne (rotation
  d'un cran dans le cycle).

~50 lignes de plus dans `MovementSystem`. Non nécessaire si la
pathologie 1 n'est pas observée massivement après livraison de V1.

### 7.2 Flow field

`FLOW_FIELD.md` couvre les deux pathologies par un mécanisme plus
général (champ Dijkstra inverse + `C_FlowFollower`). Plus lourd à
implémenter (nouveau Component, nouvelle Resource, branche dans
`MovementSystem`, cycle de vie reference counting) mais résout les cas
où ni l'invalidation paresseuse ni la détection de cycle ne suffisent
— typiquement très grands groupes (>15 unités), terrains complexes,
convois longue distance.

**Stratégie de décision** : livrer ce document d'abord, observer en
gameplay. Si la pathologie 2 est résolue et que la pathologie 1 est
marginale → s'en tenir là. Sinon → détection de cycle (§7.1). Si encore
insuffisant → flow field.

### 7.3 Interaction avec ARCHI_ISO_SLOT_GRID

Si le refactor iso (`ARCHI_ISO_SLOT_GRID.md`) est livré **avant** ce
document : aucun impact, le mécanisme s'applique tel quel sur le graphe
iso (même API publique).

Si livré **après** : aucun impact non plus, le toggle/restore agit sur
n'importe quel graphe A*.

Les deux refactors sont orthogonaux.

### 7.4 Override `_compute_cost` (optimisation V2+)

Remplacement de toggle/restore par un `AStar2D` customisé qui filtre
via `_compute_cost`. Permet la parallélisation du pathfinding et évite
de muter l'état du graphe. À considérer si on profile un goulot sur
`find_path_ids` ou si on parallélise.

### 7.5 Conventions à ne pas violer

- `find_path_ids(from, to)` sans `requester` **n'existe pas** dans l'API
  gameplay. Tout call site qui le ferait doit passer par
  `MapManager.graph.find_path_ids` (couche bas niveau, debug/test
  uniquement).
- Le compteur `replan_count` est **monotone croissant** sur la vie d'un
  mouvement. Réinitialisé à 0 uniquement à la pose d'un nouveau
  `C_MoveOrder` issu du sequencer (pas d'un replan).
- `_try_replan_if_permanently_blocked` n'est appelé **qu'après** pose de
  `C_NodeBlocked` — c'est le signal qu'un step-by-step a échoué et que
  le step suivant est susceptible d'échouer aussi.

---

## 8. Récap des décisions intégrées

- **D1** : `find_path_ids` claims-aware par défaut, `requester` obligatoire ; couche bas niveau accessible pour debug/test.
- **D2** : cascade séquentielle naturelle dans `PathfindingSystem` — les paths d'un groupe divergent d'emblée sans nouveau code.
- **D3 (V1.1)** : critère "blocker non en transit" = seul `C_NodeReserved` exclut le replan. V1 initial (« définitivement arrivé ») trop strict en pratique — assoupli après diagnostic test_09 ; couvre pathologies 1 et 2.
- **D4** : `replan_count` unique source de vérité ; `is_replan()` helper calculé ; pas de drapeau redondant.
- **D5** : `REPLAN_BUDGET = 3`, anti-thrashing borné.
- **D6** : toggle/restore via `set_point_disabled` ; override `_compute_cost` reporté V2+.
- **D7** : fallback claims-unaware si l'A* claims-aware retourne empty (robustesse).
- **D8** : aucun nouveau composant, aucun nouveau système ; modifications confinées à des fichiers existants.
- **D9 (V1.2)** : tri par distance croissante dans `PathfindingSystem` pour donner les slots centraux aux unités les plus proches de la cible ; supprime l'« explosion » de formation observée sur courtes distances avec gros groupes après V1.1.

**Conséquences fonctionnelles (post V1.2)** :
- Pathologie 2 (file indienne post-arrivée) résolue (V1).
- Pathologie 1 (cluster bloqué, chaîne d'attente) résolue par l'assouplissement de D3 (cf. §3 D3 « Évolution V1 → V1.1 »). Détection de cycle dédiée (§7.1) reportée à V2+ uniquement si une pathologie résiduelle apparaît.
- Artefact d'« explosion » de formation sur courtes distances résolu par le tri D9 (cf. §3 D9 « Évolution V1.1 → V1.2 »).
- Aucune régression attendue sur les cas single-unit ou peu-unité.
- Les paths d'un groupe divergent dès leur calcul, plus de superposition systématique ; l'ordre de divergence est désormais aligné sur la géométrie initiale (les unités proches prennent les cells centrales).

**Conséquences techniques** :
- ~55 lignes nouvelles, 0 nouveau fichier, 0 nouveau composant, 0 nouveau système.
- API `MapManager.find_path_ids` plus honnête (requester explicite).
- Pas d'impact sur le wire, le sequencer, le pipeline d'entrée, les composants spatiaux, les claims.

**Conséquences documentaires** :
- `ARCHITECTURE.md §3.1` à mettre à jour (signature étendue).
- `ARCHITECTURE.md §3.4` à mettre à jour (champ `replan_count` sur `C_Path` et `C_MoveOrder`).
- Référence croisée depuis `CLAIMS_REGISTRY_PHASE2.md`.

---

## 9. Questions ouvertes pour la décision finale

1. **Critère D3 trop strict ou trop laxe ?** Une unité en attaque
   (`C_AttackOrder` + `C_AttackTimer`, sans mouvement) est considérée
   définitivement arrivée et donc contournable. C'est probablement le
   bon comportement (elle ne bougera pas pour laisser passer) mais à
   confirmer en jouant. Cas limite : unité en gather active sur un
   arbre, l'allié de passage la contourne — sous-optimum si l'arbre
   sera bientôt épuisé et l'unité libre.

2. **`REPLAN_BUDGET = 3` valeur correcte ?** À tester. 1 peut suffire,
   5 pour les configurations très denses. Valeur ajustable au runtime
   par feature flag si besoin de benchmark.

3. **Fallback claims-unaware (D7) toujours actif ?** Préserve la
   robustesse mais peut masquer des cas où l'A* claims-aware devrait
   réussir et échoue par bug. Alternative : flag de debug pour
   désactiver le fallback en mode profil/test.

4. **Quand livrer par rapport à ARCHI_ISO_SLOT_GRID ?** Indépendant. Ce
   refactor est plus petit et plus localisé, peut servir de test
   grandeur nature du diagnostic "pathologie 2 = vraie cause des
   blocages observés".

5. **Quand livrer par rapport à FLOW_FIELD ?** **Avant** FLOW_FIELD. Si
   ce mécanisme résout les cas observés, FLOW_FIELD peut être différé
   ou reconsidéré. Si ce mécanisme ne suffit pas, FLOW_FIELD reste la
   réponse complète.

---

**Auteur** : généré par analyse d'architecture du 2026-05-27.
**Statut** : ACTIVE — en cours d'implémentation.
**Lecture suivante recommandée** : `FLOW_FIELD.md` (réponse alternative aux mêmes pathologies, à comparer avant arbitrage).
