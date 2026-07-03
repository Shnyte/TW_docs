# Registre centralisé des claims spatiaux — Spec technique

> Document de référence pour la refonte du modèle d'occupation spatiale
> de `MapManager`. Périmètre Phase 1 : centralisation des claims via un
> index inversé, méthode `release_all_claims`, et application au
> recrutement (claim immédiat de la destination finale). Phase 2 (claim
> de destination pour les `MoveIntent` joueur + révision SPECS §3) hors
> scope de ce document.
>
> Complète :
> - `ARCHITECTURE.md §3` (modèle spatial, claims node-id).
> - `RECRUITMENT_FLOW.md §4 D6` (boucle d'élargissement + cache local — à supprimer une fois cette refonte livrée).
> - `ARCHI_PATHFINDING.md` (motivations historiques du modèle node-id).

---

## 1. Objectif

Trois problèmes liés à corriger ensemble :

1. **Bug actuel** : plusieurs unités recrutées convergent vers le même rally point — `MapManager.is_node_free` ignore les destinations finales déjà visées par d'autres unités (cf. RECRUITMENT_FLOW §4 D6). Contournement V1 par cache local `_pending_destinations` côté sequencer + query ECS sur `C_Path`. Solution fragile et duplicative.
2. **Bug latent** : `TerminateSystem` libère uniquement `C_GridNode.node_id` (node courant) et `C_GridFootprint.cells` (bâtiment) à la mort d'une entité — **il ne libère pas `C_NodeReserved.target_node_id`** (next-step en transit). Une unité tuée en plein déplacement laisse un node fantôme claim dans `_occupied_nodes`. Symptôme : `is_node_free(id)` retourne false pour un node où personne ne se trouve.
3. **État dispersé** : connaître l'ensemble des claims d'une entité demande de lire `C_GridNode`, `C_NodeReserved`, `C_GridFootprint` et de raisonner case par case. La logique de cleanup en est fragile.

**Cible** : un **registre unique** côté `MapManager` qui maintient tous les claims (présence, transit, destination, footprint) avec un **index inversé** entité → nodes claim. Une méthode `release_all_claims(entity)` libère tout d'un coup à la mort.

---

## 2. État actuel — audit des sites

### 2.1 Claims posés

| Site | Méthode | Sémantique |
|---|---|---|
| `unit_factory.gd` (spawn / spawn_prefab / spawn_prefab_at_node) | `claim_node` (centre + fallback quadrants) | Spawn d'unité — node de présence |
| `unit_factory.gd` (spawn_prefab véhicule, spawn_resource_source) | `claim_cell_block`, `claim_quadrants` | Véhicule (5 nodes) / arbre (4 quadrants) |
| `unit_factory.gd` (spawn_building) | `claim_footprint` | Bâtiment en spawn direct |
| `s_placement.gd` (PlacementSystem) | `claim_footprint` | Bâtiment via chantier |
| `s_movement.gd` (MovementSystem) | `claim_node` | Next-step en transit |

### 2.2 Releases ciblés (à conserver tels quels)

Ces sites font des releases **intentionnels** dans leur contexte. Pas de migration vers `release_all_claims` — ils savent **pourquoi** ils libèrent.

| Site | Méthode | Pourquoi |
|---|---|---|
| `s_movement.gd:72` | `release_node(grid_node.node_id)` | Node précédent libéré quand l'unité a claim le next-step |
| `s_pathfinding.gd:33` | `release_node(reserved.target_node_id)` | Annulation d'un move en transit (nouveau MoveOrder reçu) |
| `s_behaviour.gd:146` | `release_node(reserved.target_node_id)` | `_stop_movement` — l'unité s'arrête sur sa cell courante |
| `s_gather_hit_event.gd:67` | `release_quadrants(src_cell)` | Source de ressource épuisée |
| `s_build_cancel.gd:34` | `release_footprint(footprint.cells)` | Annulation joueur de chantier |

### 2.3 Releases de cleanup (à migrer vers `release_all_claims`)

Un seul site — `TerminateSystem` — est concerné.

| Site | Méthode actuelle | Problème |
|---|---|---|
| `s_terminate.gd:38-40` | `release_cell_block` (véhicule) ou `release_node` (infanterie) | Libère uniquement le node courant — **fuite si `C_NodeReserved` présent** |
| `s_terminate.gd:45` | `release_footprint(cells)` | OK pour bâtiment, mais ne couvre pas les éventuels claims auxiliaires futurs |

→ Migration : `release_all_claims(entity)` couvre les trois cas (véhicule, infanterie, bâtiment) et tous les types de claims (présent, transit, destination, footprint).

---

## 3. Décisions de design

### D1 — Index inversé `_entity_claims: Dictionary[Entity, Array[int]]`

`MapManager` (`MapManagerCore`) maintient désormais deux structures cohérentes :

```gdscript
var _node_claims: Dictionary = {}        # node_id → Entity (renommage de _occupied_nodes)
var _entity_claims: Dictionary = {}      # Entity → Array[int]  (nouveau)
```

Toutes les opérations `claim_*` / `release_*` mettent à jour **les deux** dicts en cohérence.

**Pourquoi un index inversé séparé** : permet `release_all_claims(entity)` en O(k) où k = nombre de claims de cette entité (typiquement 1-2 pour une unité, jusqu'à 4-9 pour bâtiments/véhicules). Sans index, il faudrait scanner tout `_node_claims`.

**Pourquoi pas un composant ECS `C_NodeClaims`** : le registre est consulté par des sites non-ECS (UnitFactory, BehaviourSystem qui lit `is_node_free` côté pathfinding). Le centraliser dans MapManager garde l'API symétrique.

### D2 — Renommage `_occupied_nodes` → `_node_claims`

Cosmétique mais clarifie la sémantique : "claim" couvre la présence physique **ET** les réservations (transit, destination future). "Occupied" suggérait à tort que l'entité est physiquement présente.

API publique inchangée : `is_node_free`, `entity_at_node`, `claim_node`, `release_node` gardent leurs noms.

### D3 — Méthode `release_all_claims(entity)`

```gdscript
func release_all_claims(entity: Entity) -> void:
    ## Libère tous les nodes claim par cette entité — quel que soit leur
    ## rôle (présence courante, next-step en transit, destination finale,
    ## footprint, quadrants, cell block).
    ##
    ## À appeler par TerminateSystem à la mort d'une entité. Couvre tous
    ## les cas de fuite possible (notamment C_NodeReserved en transit).
    if not _entity_claims.has(entity):
        return
    for id in _entity_claims[entity]:
        _node_claims.erase(id)
    _entity_claims.erase(entity)
```

**Idempotent** : appelable plusieurs fois sans effet de bord (le check `has(entity)` retourne false au 2e appel).

**Pas de gestion spéciale pour `release_footprint`** : le footprint est un cas particulier où les nodes sont `set_node_disabled(id, true)` (désactivés dans le graphe), **pas** ajoutés à `_node_claims`. Donc `release_all_claims` ne le concerne pas — `release_footprint` reste appelé séparément par TerminateSystem si `C_GridFootprint` est présent.

Voir D5 sur la cohabitation des deux modèles.

### D4 — Claim de la destination finale au recrutement

> **Superseded par `CLAIMS_REGISTRY_PHASE2.md`** : depuis la Phase 2, le claim
> de la destination finale est posé par `PathfindingSystem` pour **tous** les
> MoveOrder (joueur, AUTO, attack approach, recrutement). `_translate_recruit`
> n'effectue plus de claim ni de boucle d'élargissement local — il pose
> uniquement un `Behavior.emit_command MOVE AUTO` vers le rally_world.
> Le helper de recherche élargie a été factorisé dans
> `NodeQuery.find_free_near_node`. Voir CLAIMS_REGISTRY_PHASE2 §3 D1 et D2.

Dans `LocalSequencer._translate_recruit`, après `_find_free_node_near_rally` :

```gdscript
var target_node_id := _find_free_node_near_rally(cap.rally_node_id)
if target_node_id == -1:
    return  # idle au spawn
if not MapManager.claim_node(target_node_id, unit):
    # Race théorique : un autre claim a eu lieu pendant ce tick — re-tente
    target_node_id = _find_free_node_near_rally(cap.rally_node_id)
    if target_node_id == -1:
        return
    if not MapManager.claim_node(target_node_id, unit):
        return  # abandon, restera idle au spawn
```

**Conséquence côté MovementSystem** : à l'arrivée sur le rally, `claim_node(rally, unit)` est appelé à nouveau. Il est **idempotent par construction** (cf. `MapManagerCore.claim_node` : "si l'entité occupe déjà ce node, renvoie true sans rien changer") — no-op.

**Conséquence sur `_pending_destinations` + `_gather_targeted_destination_ids`** : devenus **inutiles**. Le claim immédiat met le node dans `_node_claims` au moment du recrutement → `MapManager.is_node_free` reflète directement la réalité. À **supprimer** dans la même livraison.

**Pendant le trajet** : l'unité a deux entrées dans `_entity_claims` :
- son node courant (`C_GridNode.node_id`)
- sa destination (claim au recrutement)

À chaque étape, MovementSystem ajoute le next-step et retire le précédent. À l'arrivée, l'unité a finalement deux entrées : son node courant **= la destination**. Le claim "destination" et le claim "présent" coïncident sur le même node, mais ne sont stockés qu'une fois dans `_entity_claims[entity]` puisque c'est une `Array` de node_ids — il faudra dédupliquer.

**Pattern de déduplication** dans `claim_node` :

```gdscript
func claim_node(id: int, entity: Entity) -> bool:
    ## (logique existante de validation : graphe, désactivation, occupant)
    ...
    _node_claims[id] = entity
    if not _entity_claims.has(entity):
        _entity_claims[entity] = []
    if not (id in _entity_claims[entity]):
        _entity_claims[entity].append(id)
    return true
```

Et dans `release_node` :

```gdscript
func release_node(id: int) -> void:
    var occupant = _node_claims.get(id, null)
    _node_claims.erase(id)
    if occupant != null and _entity_claims.has(occupant):
        _entity_claims[occupant].erase(id)
        if _entity_claims[occupant].is_empty():
            _entity_claims.erase(occupant)
```

### D5 — Coexistence avec `set_node_disabled` (footprint)

`claim_footprint` n'utilise **pas** `_node_claims` — il appelle `graph.set_node_disabled(id, true)` qui désactive les nodes dans le graphe directement. C'est une troisième sémantique : "ces nodes n'existent plus comme cells navigables".

**Pourquoi garder les deux modèles** :
- Bâtiment : occupation **permanente** (jusqu'à destruction). Sortir du graphe est cohérent.
- Unité : occupation **transitoire** (un tick à un node, puis le suivant). Rester dans le graphe permet à d'autres unités d'y passer dès qu'elles ne sont plus là.

`release_all_claims(entity)` ne gère que `_node_claims`. Pour les bâtiments, `TerminateSystem` continue à appeler `release_footprint(cells)` **en plus** de `release_all_claims(entity)` (cohérent — le footprint utilise un autre canal).

À long terme, on pourrait unifier (claims permanents vs transitoires sous une même API). Hors scope V1.

### D6 — Sémantique de `entity_at_node` et `is_node_free`

`entity_at_node(id)` retourne désormais l'entité qui **revendique** le node (présent OU réservé). Conséquence pour les filtres `NodeQuery` qui l'utilisent (`occupied_by_entity`, `enemy_of`, `ally_of`, `has_component`) : ils peuvent identifier une entité qui n'est pas **physiquement** sur le node — uniquement en route.

**Impact concret** :
- `NodeQuery.enemy_of(my_team)` : pendant une attaque, l'attaquant cherche un node d'attaque libre **à portée du target**. Si le target a réservé un node de destination, ce node ressort comme "ennemi" alors que physiquement personne n'y est. Cas dégénéré rare (et pas franchement faux — le target *va* y être).
- `NodeQuery.occupied_by_entity()` : utilisé pour vérifier "est-ce qu'il y a quelqu'un ici". Retourne true même pour une revendication future. Cohérent avec "non disponible".

Aucun call site existant ne s'appuie sur "présence physique exclusivement". Si un besoin précis émerge, on ajoutera `entity_physically_at_node(id)` qui consulte `C_GridNode` côté ECS.

**Documentation à mettre à jour** : `ARCHITECTURE.md §3.1` mentionner cette nouvelle sémantique de `entity_at_node`.

---

## 4. Surfaces modifiées

### 4.1 `res://map/map_manager_core.gd`

**Renommage interne** :
- `var _occupied_nodes: Dictionary = {}` → `var _node_claims: Dictionary = {}`

**Ajout** :
- `var _entity_claims: Dictionary = {}` (Entity → Array[int]).
- Méthode `release_all_claims(entity: Entity) -> void`.

**Modifications dans claim_node / release_node** : maintien cohérent de `_entity_claims` (cf. D4 patterns).

**Modifications dans claim_cell_block / release_cell_block / claim_quadrants / release_quadrants** : doivent aussi maintenir `_entity_claims` puisque ces méthodes ajoutent à `_node_claims` (anciennement `_occupied_nodes`).

**`is_node_free`, `entity_at_node`** : pas de changement de signature, juste consulter `_node_claims` au lieu de `_occupied_nodes`.

**Pas de changement** sur `is_footprint_free`, `claim_footprint`, `release_footprint`, `find_best_node`, `iter_occupied_nodes`.

### 4.2 `res://map/map_manager.gd` (façade)

Aucun changement d'API publique. La façade délègue déjà à `MapManagerCore` — la nouvelle méthode `release_all_claims` y est juste ajoutée comme passe-plat.

### 4.3 `res://ecs/systems/s_terminate.gd`

```gdscript
func process(entities: Array[Entity], _components: Array, _delta: float) -> void:
    for entity in entities:
        ## Libère tous les claims spatiaux de l'entité d'un coup (couvre
        ## C_GridNode, C_NodeReserved, et les claims auxiliaires futurs).
        ## Cf. docs/project/refactor/CLAIMS_REGISTRY.md.
        MapManager.release_all_claims(entity)

        ## Footprint de bâtiment : sémantique distincte (set_node_disabled
        ## sur le graphe, pas _node_claims), à libérer séparément.
        var footprint := entity.get_component(C_GridFootprint) as C_GridFootprint
        if footprint:
            MapManager.release_footprint(footprint.cells)
            # ... (peons détachement inchangé)

        ## Display inchangé
        ...
```

Les anciens blocs `if grid_node and mov:` (release_cell_block / release_node selon véhicule ou pas) sont **supprimés** — `release_all_claims` les remplace.

### 4.4 `res://sequencer/local_sequencer.gd`

**Suppressions** :
- `var _pending_destinations: Dictionary = {}` (champ).
- `_pending_destinations.clear()` au début de `_run_tick`.
- Méthode `_gather_targeted_destination_ids()`.
- Filtre composite `NodeQuery.and_([free_node, not_targeted])` dans `_find_free_node_near_rally`.

**Modifications** :
- `_find_free_node_near_rally` retrouve sa forme simple (filtre = `NodeQuery.free_node()` seul, scorer = `closest_world_to`, boucle d'élargissement préservée).
- `_translate_recruit` : après `_find_free_node_near_rally`, appel à `MapManager.claim_node(target_node_id, unit)` avec re-tentative en cas d'échec (D4).

### 4.5 Sites inchangés (audit ci-dessus)

Aucune modification :
- `unit_factory.gd` (claims au spawn restent ponctuels)
- `s_movement.gd` (claim/release step-by-step inchangés)
- `s_pathfinding.gd` (release `C_NodeReserved` inchangé — c'est un cas d'annulation explicite, pas de "mort")
- `s_behaviour.gd` (release dans `_stop_movement` inchangé)
- `s_gather_hit_event.gd`, `s_build_cancel.gd`, `s_placement.gd` (claims/releases ciblés intentionnels)

---

## 5. Plan d'implémentation séquencé

Toutes les étapes via MCP `godot-agent-tools`. `refs_validate_project = 0` après chaque étape.

### Étape 1 — `MapManagerCore` : index inversé + `release_all_claims`

- Renommer `_occupied_nodes` → `_node_claims`.
- Ajouter `_entity_claims: Dictionary`.
- Modifier `claim_node`, `release_node`, `claim_cell_block`, `release_cell_block`, `claim_quadrants`, `release_quadrants` pour maintenir `_entity_claims`.
- Ajouter `release_all_claims(entity)`.
- **Critère** : test ad-hoc — claim_node sur 3 nodes par la même entité, `release_all_claims` libère les 3 d'un coup ; `_entity_claims.has(entity)` retourne false ensuite.

### Étape 2 — `MapManager` façade : passe-plat

- Ajouter `release_all_claims(entity)` qui délègue à core.
- **Critère** : compile OK, `refs_validate_project = 0`.

### Étape 3 — `TerminateSystem` : migration

- Remplacer le bloc `if grid_node and mov: ...` par `MapManager.release_all_claims(entity)`.
- **Garder** le bloc footprint séparé (cf. D5).
- **Critère** : `refs_validate_project = 0` ; régression à valider : test_02 (combat → mort d'unité) toujours jouable, aucun warning console.

### Étape 4 — `LocalSequencer` : claim destination + nettoyage

- Modifier `_translate_recruit` : `MapManager.claim_node(target_node_id, unit)` après `_find_free_node_near_rally`, avec re-tentative en cas d'échec.
- Supprimer `_pending_destinations`, `_gather_targeted_destination_ids`, le filtre composite dans `_find_free_node_near_rally`.
- **Critère** : test manuel sur test_09 — recruter 10 Warriors en cascade, chaque unité doit se diriger vers un **node distinct**, aucune superposition même en spam-clic rapide.

### Étape 5 — Bug latent en transit (vérification)

- Test manuel : recruter un Warrior, le tuer en plein trajet vers le rally (via combat ou debug). Spawner un autre Warrior — il doit pouvoir cibler la même destination sans warning de claim échoué.
- Avant cette refonte, le `C_NodeReserved.target_node_id` restait fantôme dans `_occupied_nodes`. Maintenant `release_all_claims` le libère.

### Étape 6 — Documentation

- `ARCHITECTURE.md §3.1` : mentionner la nouvelle sémantique de `entity_at_node` (revendication ≠ présence physique). Ajouter `release_all_claims` à la table des API.
- `RECRUITMENT_FLOW.md §4 D6` : marquer le bloc "exclusion via `_pending_destinations` + query `C_Path`" comme **obsolète** depuis cette refonte ; remplacer par "le claim immédiat de la destination dans `_translate_recruit` rend l'exclusion automatique via `is_node_free`".

---

## 6. Critères d'acceptation testables

### 6.1 Multi-recrutement (régression du bug initial)

- [ ] Lancer test_09. Poser un Castle. Cliquer Warrior 10 fois rapidement.
- [ ] Chaque Warrior se dirige vers une cell **distincte** autour du rally point.
- [ ] Aucune superposition.
- [ ] Pas de warning console.

### 6.2 Mort en transit (correction du bug latent)

- [ ] Recruter un Warrior. Pendant qu'il marche vers le rally, le tuer (combat avec un Torch debug, ou via console).
- [ ] Recruter un nouveau Warrior. Il peut viser la même cell de destination sans collision.
- [ ] `MapManager.iter_occupied_nodes()` (via debug) ne contient pas de node fantôme.

### 6.3 Cleanup à la destruction de bâtiment

- [ ] Détruire un Castle (combat ou debug). Son footprint est libéré, et son `C_ProductionCapability` (avec `spawn_node_id` / `rally_node_id`) disparaît du monde.
- [ ] Le bouton Warrior devient invisible si plus aucun Castle PLAYER.

### 6.4 Override joueur (régression)

- [ ] Recruter un Warrior. Avant qu'il arrive, le sélectionner et clic droit ailleurs.
- [ ] Le Warrior change de destination immédiatement. **Le rally point libéré est utilisable par un autre recrutement**.

### 6.5 Régression test_02 (combat / mort)

- [ ] test_02 toujours jouable, pas de warning sur les releases.

### 6.6 Régression test_04 (gathering)

- [ ] test_04 jouable, sources de ressources s'épuisent normalement (`release_quadrants` toujours fonctionnel).

### 6.7 Régression test_07 (placement bâtiment via chantier)

- [ ] test_07 jouable, `claim_footprint` / `release_footprint` toujours fonctionnels.

---

## 7. Hors scope — Phase 2 (à phaser séparément)

### 7.1 Claim de destination pour MoveIntent joueur

> **Réalisée — voir `CLAIMS_REGISTRY_PHASE2.md`.** Option A retenue : la
> centralisation du claim dans `PathfindingSystem` couvre tous les MoveOrder
> (joueur, AUTO, attack approach, recrutement) et redirige automatiquement
> vers le node libre le plus proche via `NodeQuery.find_free_near_node`.
> SPECS §3 a été mis à jour en conséquence (destination redirigée à la pose,
> superposition à l'arrivée impossible, distribution multi-unités émergente).

### 7.2 Unification footprint / claims

Les deux modèles (`_node_claims` pour transitoire, `set_node_disabled` pour permanent) pourraient être unifiés sous une API commune. Aucune urgence — la séparation actuelle est sémantiquement claire.

### 7.3 Pathfinding qui consulte les claims

Aujourd'hui le pathfinding ignore les claims unitaires (il calcule un path optimal en ignorant les autres unités, qui sont mobiles). Faire que `find_path_ids` exclue les nodes revendiqués pourrait éviter les blocages mais introduirait des recalculs constants. À ne pas faire — le step-by-step `claim_node` dans MovementSystem gère déjà les contentions au runtime.

---

## 8. Récap des décisions intégrées

- **D1** : `MapManagerCore` ajoute un index inversé `_entity_claims: Dictionary[Entity, Array[int]]`. Maintenu en cohérence par toutes les opérations claim_*/release_*.
- **D2** : Renommage `_occupied_nodes` → `_node_claims` (sémantique élargie : présent + transit + destination + véhicule + quadrants).
- **D3** : Méthode `release_all_claims(entity)` qui libère tous les nodes claim par l'entité d'un coup. Idempotent.
- **D4** : `LocalSequencer._translate_recruit` claim immédiatement la destination via `claim_node` (avec re-tentative en cas de race). Supprime `_pending_destinations` et la query `C_Path`.
- **D5** : `claim_footprint` reste sur son canal séparé (`set_node_disabled`). `release_all_claims` ne le touche pas — `TerminateSystem` appelle les deux.
- **D6** : `entity_at_node(id)` retourne désormais "l'entité qui revendique" (présent OU réservé). Aucun call site existant n'en souffre.

**Bug latent corrigé en passant** : `TerminateSystem` libère désormais aussi `C_NodeReserved.target_node_id` (via `release_all_claims`). Une unité tuée en transit ne laisse plus de node fantôme.

**Code retiré** : `_pending_destinations` + `_gather_targeted_destination_ids` + filtre composite — toute la fix V1 du bug "convergence rally" qui devient superflue.
