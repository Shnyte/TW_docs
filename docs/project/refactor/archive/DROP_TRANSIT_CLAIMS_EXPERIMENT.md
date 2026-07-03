# Drop Transit Claims — Spec d'expérimentation

> **Statut : EXPERIMENT — non mergé.** Branche `TW_0.4.0_exp`.
> Aucune intégration prévue sur `master` tant que les résultats en jeu
> n'ont pas été validés par le user. Le user a explicitement prévu un
> rollback par `git pull master` + `git reset` si l'expérience est
> abandonnée.
>
> Document destiné à recevoir les résultats observationnels (mesures CPU,
> comportements visuels, bugs) que le user collectera en jouant les
> scénarios listés en §5. L'agent a livré les modifications de code et la
> validation statique ; il ne peut pas piloter un jeu interactif à 20
> unités via MCP.
>
> Complète et **expérimente une déviation contrôlée** de :
> - `CLAIMS_REGISTRY.md` (Phase 1 — registre centralisé).
> - `CLAIMS_REGISTRY_PHASE2.md` (Phase 2 — claim destination dans PathfindingSystem).
> - `LAZY_PATH_INVALIDATION.md` (V1.2 — pathfinding claims-aware + replan paresseux).

---

## 1. Objectif

Tester si la pose de claims **pendant le transit** (sur le node de
présence courant et sur le next-step) est nécessaire au bon
fonctionnement du mouvement, ou si elle ne fait qu'introduire des
contentions inutiles (pics CPU sur replans en cascade, file indienne
qui se fige, explosion de formation au départ).

### 1.1 Modèle de claim cible

| État de l'unité | Claim |
|---|---|
| **Au repos** (pas de `C_Path` ni `C_MoveOrder`) | Claim sur le node de présence (`C_GridNode.node_id`) |
| **En mouvement** (avec `C_Path` actif) | Claim **uniquement** sur la destination finale (posé par `PathfindingSystem` Phase 2). **Aucun claim** sur le node de présence courant, ni sur les nodes intermédiaires du path |
| **Mort** | `release_all_claims` libère le claim de destination unique |

### 1.2 Conséquences attendues

- **Plus de file indienne possible** : aucune unité en transit ne peut
  bloquer une autre (pas de claim → `find_path_ids` claims-aware ne
  voit que les unités au repos comme obstacles).
- **Plus de pic CPU sur les replans en cascade** : le critère
  `_try_replan_if_permanently_blocked` devient inopérant (jamais de
  `C_NodeBlocked` posé), donc plus de `C_MoveOrder` synthétique
  re-entrant dans `PathfindingSystem`.
- **Superpositions visuelles possibles entre unités en mouvement**
  (acceptable C&C-like — les unités se traversent quand elles bougent).
- **L'A* claims-aware** continue d'éviter les unités au repos, qui
  gardent leur claim de présence.

### 1.3 Hypothèses à valider en jeu

H1. Le pic CPU au premier mouvement de 20 unités vers une cible
    éloignée disparaît (ou diminue significativement).
H2. L'« explosion » de formation au départ (artefact V1.1 résolu par
    V1.2 via le tri par distance) reste résolue, ou réapparaît.
H3. Les unités convergent correctement à destination, distribuées
    autour de la cell visée via `NodeQuery.find_free_near_node`.
H4. Les régressions fonctionnelles (combat, placement, recrutement)
    ne sont pas introduites.

---

## 2. Modifications appliquées (code)

### 2.1 `res://ecs/systems/s_movement.gd`

#### `_try_claim_next(entity, path, _grid_node, _mov)`

**Avant** (V1.2) :

```gdscript
var next_id: int = path.node_ids[path.current_index]
if MapManager.claim_node(next_id, entity):
    var reserved := C_NodeReserved.new()
    reserved.target_node_id = next_id
    cmd.add_component(entity, reserved)
    if entity.has_component(C_NodeBlocked):
        cmd.remove_component(entity, C_NodeBlocked)
    MapManager.release_node(grid_node.node_id)
else:
    if mov.is_vehicle:
        return
    if not entity.has_component(C_NodeBlocked):
        cmd.add_component(entity, C_NodeBlocked.new())
    _try_replan_if_permanently_blocked(entity, path, next_id)
```

**Après** (expé) :

```gdscript
var next_id: int = path.node_ids[path.current_index]
var reserved := C_NodeReserved.new()
reserved.target_node_id = next_id
cmd.add_component(entity, reserved)
```

- `claim_node(next_id, entity)` **supprimé**.
- `release_node(grid_node.node_id)` **supprimé**.
- Branche d'échec entière **supprimée** (plus de `C_NodeBlocked`, plus
  d'appel à `_try_replan_if_permanently_blocked`).
- `C_NodeReserved` conservé comme **marqueur d'intention de transit**
  (sans claim associé) pour piloter `_advance_to_node`.
- Paramètres `_grid_node` et `_mov` préfixés par `_` (non utilisés
  dans ce modèle ; conservés dans la signature pour rollback facile).

#### `_advance_to_node(entity, path, grid_node, mov, delta)`

**Inchangé en pratique** — le code actuel ne contenait déjà aucun
`claim_node` ni `release_node` à l'arrivée sur un node intermédiaire ou
final. Il update `C_GridNode.node_id`, `loc.position`, incrémente
`current_index`, retire `C_NodeReserved`. Conforme à la spec.

#### `_try_replan_if_permanently_blocked(entity, path, blocked_node_id)`

**Conservé tel quel** mais **plus jamais appelé** (la branche d'échec
qui était son seul call site a été supprimée). Code mort dans la
branche d'expérience pour faciliter le rollback. À supprimer si
l'expérience est intégrée.

#### En-tête du fichier

La docstring du fichier a été réécrite pour décrire le nouveau modèle
(deux états seulement : `C_NodeReserved` présent = en transit, aucun =
prochaine étape à initier ; plus de cas `C_NodeBlocked`).

### 2.2 `res://ecs/systems/s_pathfinding.gd`

**Insertion** juste avant `MapManager.claim_node(target_node_id, entity)`
dans la boucle principale :

```gdscript
# EXPERIMENT : libère le claim de présence initial puisque MovementSystem
# ne le fait plus pendant le transit. Au repos, le claim sur
# C_GridNode.node_id est conservé ; dès qu'un MoveOrder est traité, on
# bascule en "claim uniquement sur destination". release_node est
# idempotent (no-op si non claim).
var grid_node := entity.get_component(C_GridNode) as C_GridNode
if grid_node != null:
    MapManager.release_node(grid_node.node_id)
```

Le reste du système est **inchangé** :
- Bloc cleanup de l'ancien `C_Path` (libère `path.node_ids[-1]`) — toujours actif.
- Bloc cleanup de `C_NodeReserved` (libère `reserved.target_node_id`) — toujours actif. **Voir §4 risque latent**.
- Bloc cleanup de `C_NodeBlocked` — toujours actif (defensive, même si jamais posé dans ce modèle).
- Redirection via `NodeQuery.find_free_near_node` — toujours active.
- Tri par distance (V1.2 D9) — toujours actif.
- Fallback claims-unaware (D7) — toujours actif.

### 2.3 Composants et systèmes non modifiés

- `C_NodeBlocked` : **conservé** (code mort dans cette branche, mais
  pas supprimé pour rollback).
- `C_NodeReserved` : sémantique conservée ; passe du statut "claim
  associé" à "marqueur sans claim".
- `MapManagerCore` : aucun changement.
- `TerminateSystem` : aucun changement. `release_all_claims` continue
  de libérer le claim de destination unique à la mort de l'unité.
- `BehaviourSystem` : aucun changement. `_stop_movement` libère
  toujours `C_NodeReserved.target_node_id` via `MapManager.release_node`
  (voir §4 risque latent).
- `LAZY_PATH_INVALIDATION` (V1.2) : **non supprimé** sur la branche.
  Cohabite avec le modèle expé. Devient probablement inactif (plus de
  `C_NodeBlocked` posé pour déclencher l'évaluation), mais le code
  reste en place.

---

## 3. Validation statique

| Étape | Résultat |
|---|---|
| `script_patch` sur `s_movement.gd` (parse-check intégré) | OK |
| `script_patch` sur `s_pathfinding.gd` (parse-check intégré) | OK |
| `refs_validate_project` (406 fichiers scannés) | **0 issues** |

---

## 4. Risque latent identifié (à confirmer en jeu)

### 4.1 Release fantôme de `C_NodeReserved.target_node_id`

Dans le modèle V1.2, `C_NodeReserved.target_node_id` correspond à un
claim posé par `MovementSystem._try_claim_next`. Le release de ce node
dans `PathfindingSystem` (bloc cleanup à l'override) ou
`BehaviourSystem._stop_movement` est donc cohérent : on libère ce que
l'entité a posé.

**Dans le modèle expé**, `C_NodeReserved` est un marqueur sans claim
associé. Le `release_node(reserved.target_node_id)` libère donc :
- **Soit** un node libre (no-op, OK) ;
- **Soit** un node revendiqué par **une autre entité** au repos sur
  ce node — libération **fantôme** d'un claim étranger.

Le second cas peut survenir si une unité au repos sur le node `X` se
trouve revendiquer ce node, et qu'une autre unité en transit avait
`C_NodeReserved.target_node_id = X` (path calculé avant que l'unité
au repos ne s'y pose). À l'override de l'unité en transit, le release
fantôme libère le claim de l'unité au repos.

**Conséquence** : une autre unité pourrait alors revendiquer ce node
comme destination ou s'y rendre, créant une superposition non
détectée. L'unité au repos, elle, ne saurait pas qu'elle a perdu son
claim (rien ne consulte son claim à chaque tick).

**Pourquoi je n'ai pas corrigé** : la spec dit explicitement de ne
pas dévier sur la sémantique du modèle de claim. Mention de ce
risque dans le doc pour validation user.

**Comment confirmer** :
- Lancer test_09. Recruter 5 Warriors qui finissent au repos autour
  d'un rally.
- Donner un ordre à un 6e Warrior qui traverse cette zone.
- Pendant qu'il traverse, lui donner un override d'ordre.
- Vérifier que les Warriors au repos restent claim de leurs nodes
  via `MapManager.iter_occupied_nodes()` (debug print).
- Si un node disparaît du registre alors qu'une unité y est encore au
  repos → bug confirmé.

### 4.2 Pas de claim sur l'arrivée d'une unité au repos

L'unité reçoit son claim de destination dans `PathfindingSystem` au
moment de la pose du `MoveOrder`. À l'arrivée, `MovementSystem` met à
jour `C_GridNode.node_id` mais ne re-claim pas le node — il n'en a pas
besoin, le claim de destination est déjà posé sur ce même node.

Edge case : si l'unité est tuée puis ressuscitée (ou téléportée par un
système futur) sans passer par `PathfindingSystem`, elle finit sans
claim. Hors scope V1, mais à garder en tête.

---

## 5. Mesures et observations à compléter en jeu (par le user)

Toutes les sections ci-dessous restent à compléter après une session
de jeu manuelle. L'agent ne peut pas piloter l'éditeur Godot ni
exécuter les scénarios interactifs.

### 5.1 Instrumentation suggérée

**Pic CPU PathfindingSystem.process** — ajout temporaire au début de
`process()` :

```gdscript
var _t0 := Time.get_ticks_usec()
# ... (code existant)
# À la fin de process() :
var _dt := Time.get_ticks_usec() - _t0
if entities.size() > 0:
    print("[Pathfind] N=%d dt=%dus" % [entities.size(), _dt])
```

À retirer après mesures. Comparer V1.2 (basculer sur `master`) vs expé.

### 5.2 Scénario 20 unités cible éloignée

**Procédure** :
1. Lancer `test_09`. Poser un Castle.
2. Recruter 20 Warriors en spam-clic.
3. Sélectionner les 20 unités. Clic droit cible éloignée (autre bord
   de la carte).
4. Noter le pic CPU `[Pathfind]` au tick du clic.
5. Observer pendant le trajet : pic CPU lors des replans (devrait
   être absent en expé).

**Résultats** :

| Métrique | V1.2 (master) | Expé (TW_0.4.0_exp) | Δ |
|---|---|---|---|
| Pic CPU au 1er tick post-clic (µs) | _à mesurer_ | _à mesurer_ | _à mesurer_ |
| Pic CPU max pendant trajet (µs) | _à mesurer_ | _à mesurer_ | _à mesurer_ |
| Fréquence des pics pendant trajet | _à mesurer_ | _à mesurer_ | _à mesurer_ |

### 5.3 Observations visuelles

- **Explosion au départ** : observée sur cible **proche** avec gros
  groupe. _à mesurer_
- **Superpositions visuelles en transit** : présentes / absentes,
  acceptables / choquantes ? _à mesurer_
- **Convergence finale** : toutes les unités arrivent ? Distribuées
  correctement autour de la cible ? _à mesurer_
- **Captures d'écran** : utiliser `editor_game_screenshot` (MCP) à
  T+0s, T+1s, T+3s du clic pour documenter visuellement.

### 5.4 Régressions à exclure

| Scénario | Critère | Statut |
|---|---|---|
| `test_02` : combat 2 unités | Mort/destruction propre. `MapManager.iter_occupied_nodes()` vide à la fin (hors décor). | _à valider_ |
| `test_07` : placement bâtiment | Footprint refusé sur cell occupée par unité au repos. Placement OK ailleurs. | _à valider_ |
| `test_09` : recrutement | Recrutement Warrior OK. Spam 10× → spawn, sortie, distribution autour du rally. | _à valider_ |
| **Mort en transit** | Recruter un Warrior, le tuer en route. `release_all_claims` libère bien le claim de destination unique. Pas de node fantôme. | _à valider_ |

### 5.5 Override d'ordre mid-transit (validation du risque latent §4.1)

1. 5 Warriors au repos autour d'un rally.
2. Un 6e Warrior reçoit un MoveOrder qui traverse cette zone.
3. Pendant qu'il marche, override avec un nouvel ordre ailleurs.
4. Vérifier via `MapManager.iter_occupied_nodes()` que les 5
   Warriors au repos ont **toujours** leur claim.
5. Si un claim a disparu → bug §4.1 confirmé, à reporter.

---

## 6. Bugs ou comportements inattendus rencontrés

_À compléter par le user pendant les tests._

### 6.1 Bugs avérés

_(aucun pour l'instant — observation statique uniquement)_

### 6.2 Comportements surprenants

_(à compléter)_

---

## 7. Recommandation finale

_À compléter après les mesures et observations §5._

### 7.1 Critères de décision

| Hypothèse | Cible | Mesuré |
|---|---|---|
| H1 — pic CPU 1er mouvement réduit | division par ≥ 2 vs V1.2 | _à mesurer_ |
| H2 — pas d'explosion de formation | aucun croisement visible sur courte distance | _à mesurer_ |
| H3 — convergence finale | 100 % des unités arrivent autour de la cible | _à mesurer_ |
| H4 — pas de régression fonctionnelle | test_02/07/09 OK | _à valider_ |
| Risque latent §4.1 — pas de release fantôme | claim des unités au repos préservé sous override | _à valider_ |

### 7.2 Décision

_À compléter selon le tableau ci-dessus. Options possibles :_
- **Intégrer** sur `master` — H1+H2+H3+H4 OK, risque §4.1 mitigé ou inexistant.
- **Creuser** — H1+H2+H3 OK mais §4.1 confirmé : il faut adapter
  `PathfindingSystem` et `BehaviourSystem._stop_movement` pour ne plus
  libérer fantômement le node de `C_NodeReserved` dans le modèle expé.
- **Abandonner** — régression sur H4 ou comportement inattendu majeur.
  `git pull master` + `git reset` comme prévu par le user.

---

## 8. Récap des décisions intégrées

- **E1** : `MovementSystem._try_claim_next` ne pose plus de claim, ne
  libère plus le node précédent, plus de branche d'échec.
- **E2** : `MovementSystem._advance_to_node` reste tel quel (déjà
  conforme — aucun claim/release à l'arrivée d'un node).
- **E3** : `PathfindingSystem` libère explicitement
  `C_GridNode.node_id` juste avant `claim_node(target, entity)`.
- **E4** : `C_NodeBlocked` et `_try_replan_if_permanently_blocked`
  conservés mais devenus dead code dans cette branche (rollback facile).
- **E5** : `LAZY_PATH_INVALIDATION` V1.2 cohabite — devient
  probablement inactif faute de déclencheur (`C_NodeBlocked` jamais
  posé), code non supprimé.

**Sites touchés** : 2 fichiers `.gd` (~30 lignes nettes en moins +
docstring mise à jour). Aucun composant modifié. Aucun signal cassé.
Aucun fichier `.tres` ou `.tscn` touché.

---

**Auteur** : agent Claude, expé du 2026-05-28, branche `TW_0.4.0_exp`.
**Statut** : EXPERIMENT — non mergé. Mesures et observations à
compléter par le user en jeu avant toute décision d'intégration.
