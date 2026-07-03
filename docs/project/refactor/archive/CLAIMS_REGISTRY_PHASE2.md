# Claims Registry — Phase 2 (extension MoveOrder + SPECS §3)

> Suite de `CLAIMS_REGISTRY.md` (Phase 1, livrée). Périmètre exclusif :
> centraliser le claim de la destination finale dans `PathfindingSystem`
> de sorte que **tous** les ordres de mouvement (joueur, AUTO, approach
> d'attaque, recrutement) bénéficient de l'anti-superposition par
> construction.
>
> Cette Phase 2 **supersède partiellement** Phase 1 D4 — le claim
> immédiat dans `_translate_recruit` est retiré et délégué à
> `PathfindingSystem`. Voir §3 D1 ci-dessous.
>
> Complète :
> - `CLAIMS_REGISTRY.md` §3 (sémantique de claim) et §7.1 (Phase 2 ici réalisée).
> - `RECRUITMENT_FLOW.md` §3.3 et §4 D6 (simplification du `_translate_recruit`).
> - `SPECS.md` §3 (déplacement) — révision documentée en §7 ci-dessous.

---

## 1. Objectif

Étendre le claim de la destination finale à **tous** les `C_MoveOrder` :

1. **Ordres joueur** (`MoveIntent` via `_translate_move`).
2. **Ordres AUTO** (DetectionSystem → BehaviourSystem → C_MoveOrder).
3. **Approach d'attaque** (`BehaviourSystem._handle_attack` qui pose un MoveOrder vers un node d'attaque optimal).
4. **Recrutement** (`_translate_recruit` qui pose un MoveOrder vers le rally).

Au lieu de propager la logique de claim sur chacun de ces sites, on la
centralise dans `PathfindingSystem` — le seul système qui transforme
`C_MoveOrder` en `C_Path`. Toutes les sources d'ordres bénéficient de
l'anti-superposition gratuitement.

**Conséquence sur SPECS §3** : la règle "Position d'arrivée non garantie :
si la position visée est occupée à l'arrivée, l'unité attend qu'elle se
libère sans recalculer son chemin" devient un cas dégénéré qui ne devrait
plus se produire au cas nominal. Remplacée par "la destination est
redirigée vers le node libre le plus proche au moment où l'ordre est
calculé". Mise à jour SPECS §7 ci-dessous.

---

## 2. État de référence

### 2.1 Acquis Phase 1

- `MapManagerCore` registre centralisé `_node_claims` + index inversé `_entity_claims`.
- `MapManager.release_all_claims(entity)` idempotente.
- `TerminateSystem` libère via `release_all_claims`.
- `LocalSequencer._translate_recruit` claim immédiatement le `target_node_id` après `_find_free_node_near_rally`.

### 2.2 Écart à combler

Trois sites posent un `C_MoveOrder` sans réserver la destination :
- `LocalSequencer._translate_move` (ordres joueur).
- `BehaviourSystem._handle_move` (consomme `C_CommandEvent` MOVE de toute origine).
- `BehaviourSystem._handle_flee` (FLEE).
- `BehaviourSystem._handle_attack` (calcule un node d'attaque + pose un MoveOrder).

Et un site claim "à la main" — qui peut être simplifié :
- `LocalSequencer._translate_recruit` claim après `_find_free_node_near_rally`.

---

## 3. Décisions de design

### D1 — Le claim destination vit dans `PathfindingSystem`

`PathfindingSystem` est **le seul** système qui transforme `C_MoveOrder` en
`C_Path`. Tous les sites évoqués en §2.2 passent par lui. Y centraliser
le claim couvre toute la surface en un seul patch.

**Logique nouvelle dans `PathfindingSystem.process`** (pour chaque entité avec MoveOrder) :

1. Libère l'ancien `C_Path` et son node final (si présent) — cleanup.
2. Libère l'ancien `C_NodeReserved.target_node_id` (si présent) — cleanup.
3. Convertit `order.destination` (Vector2) → `target_node_id` via `closest_node_id`.
4. **Cherche un node libre** proche de `target_node_id` (boucle d'élargissement, helper factorisé — cf. D3).
5. **Claim ce node** pour l'entité.
6. Calcule le path vers ce node (pas vers `order.destination` directement).
7. Pose le `C_Path`.

**Idempotence de `claim_node`** : si l'entité avait déjà claim ce node (cas d'un MoveOrder qui pointe sur le node courant ou un node déjà revendiqué par elle-même), le claim est no-op (cf. Phase 1 §3 D4).

### D2 — Phase 1 D4 retirée : plus de claim dans `_translate_recruit`

`LocalSequencer._translate_recruit` est simplifié — il pose simplement un
`Behavior.emit_command(unit, MOVE, AUTO, null, rally_world)`.
`PathfindingSystem` fait la recherche + claim au tick suivant.

**Suppression** côté sequencer :
- L'appel `MapManager.claim_node(target_node_id, unit)` et la re-tentative.
- L'helper `_find_free_node_near_rally` (déplacé dans NodeQuery — cf. D3).
- Les constantes `INITIAL_SEARCH_RADIUS` / `MAX_SEARCH_RADIUS` (vivent dans le helper unifié).

**Conséquence** : le pre-distribution multi-recrutements émerge naturellement de l'itération de `PathfindingSystem`. Si 5 RecruitIntent sont traités dans le même tick :
- 5 unités spawn avec leur `MoveOrder` vers `rally_world`.
- `PathfindingSystem` itère sur les 5 entités. La 1ère claim `rally_node`, les suivantes voient le claim → cherchent voisin libre.

Ordre déterministe d'itération assuré par la query GECS (V1 acceptable, futur réseau s'appuiera sur le tri par tick + emitter_id du sequencer authoritative).

### D3 — Helper `NodeQuery.find_free_near_node(target_id, ...)`

Factorisation de la boucle d'élargissement précédemment dans `LocalSequencer._find_free_node_near_rally`. Devient une lib statique :

```gdscript
const DEFAULT_INITIAL_RADIUS := 3
const DEFAULT_MAX_RADIUS := 20

static func find_free_near_node(
    target_id: int,
    initial_radius: int = DEFAULT_INITIAL_RADIUS,
    max_radius: int = DEFAULT_MAX_RADIUS
) -> int:
    ## Cherche un node libre proche de target_id par boucle d'élargissement
    ## (doublement du rayon à chaque échec). Retourne target_id lui-même s'il
    ## est libre, ou le node libre le plus proche en distance Euclidienne.
    ## Retourne -1 si épuisé jusqu'au plafond.
    if target_id < 0:
        return -1
    if MapManager.is_node_free(target_id):
        return target_id
    var target_world := MapManager.graph.node_position(target_id)
    var center_cell := MapManager.graph.node_cell(target_id)
    var radius := initial_radius
    while radius <= max_radius:
        var node := MapManager.find_best_node(
            NodeQuery.free_node(),
            NodeQuery.closest_world_to(target_world),
            center_cell,
            radius
        )
        if node != -1:
            return node
        radius *= 2
    return -1
```

Placé dans `res://shared/node_query.gd` — section "Recherches élargies" en
bas du fichier.

Consommateurs futurs probables : tout site qui veut "un node libre dans
un voisinage" (rally point, déposit point pour gather, position de retrait
pour FLEE, etc.).

### D4 — Comportement quand toute la zone est saturée

Si `find_free_near_node` retourne `-1` (plafond atteint), `PathfindingSystem`
**ne pose pas de C_Path**. L'unité reste sur son node courant.

Cas d'usage attendu :
- Carte minuscule complètement remplie d'unités.
- Erreur de plus haut niveau (ordre vers une zone inaccessible).

Comportement V1 acceptable : pas de chemin posé. Le `C_MoveOrder` est
consommé dans tous les cas (comportement actuel inchangé). L'unité ne
bouge pas, le joueur peut redonner un ordre ailleurs.

**Note** : ce cas dégénéré était déjà géré par PathfindingSystem (chemin
de taille ≤ 1 → pas de `C_Path` posé). On étend juste la définition de
"chemin inutile" à "destination saturée".

### D5 — Annulation propre de l'ordre précédent

Cas important : une unité reçoit un nouveau MoveOrder pendant qu'elle est
en route. Son état actuel :
- `C_GridNode.node_id = current` (claim sur sa position).
- `C_NodeReserved.target_node_id = next` (claim sur l'étape suivante).
- `C_Path.node_ids[-1] = old_dest` (claim sur la destination finale **depuis Phase 2**).

Le nouvel ordre doit libérer `next` et `old_dest`, garder `current`
(l'unité doit rester revendiquante sur sa position).

`PathfindingSystem` doit donc, avant de calculer le nouveau path :

```gdscript
# Libère la destination de l'ancien path (Phase 2)
if entity.has_component(C_Path):
    var old_path := entity.get_component(C_Path) as C_Path
    if old_path.node_ids.size() > 0:
        var old_dest := old_path.node_ids[old_path.node_ids.size() - 1]
        MapManager.release_node(old_dest)
    cmd.remove_component(entity, C_Path)

# Libère le next-step en transit (déjà existant)
if entity.has_component(C_NodeReserved):
    var reserved := entity.get_component(C_NodeReserved) as C_NodeReserved
    MapManager.release_node(reserved.target_node_id)
    cmd.remove_component(entity, C_NodeReserved)
```

**Edge case** : si `old_dest == next` (l'unité était sur le dernier step),
les deux release portent sur le même node. Idempotent (le 2e est no-op).

**Edge case** : si `old_dest == current` (théoriquement impossible : si
l'unité est arrivée, `C_Path` est retiré par MovementSystem avant ce
tick). Garde implicite par le flow.

Mais attention : on doit s'assurer qu'on **ne libère pas `current`**.
Le release `old_dest` est sûr car `old_dest ≠ current` tant que `C_Path`
existe. Le release `next` est aussi sûr (sinon claim_node sur `next`
n'aurait jamais réussi). OK.

### D6 — `_stop_movement` de BehaviourSystem suit le même pattern

`BehaviourSystem._stop_movement` libère actuellement `C_NodeReserved.target_node_id`. Doit aussi libérer la destination du `C_Path` :

```gdscript
func _stop_movement(entity: Entity, grid: C_GridNode) -> void:
    if entity.has_component(C_NodeReserved):
        var reserved := entity.get_component(C_NodeReserved) as C_NodeReserved
        MapManager.release_node(reserved.target_node_id)
        cmd.remove_component(entity, C_NodeReserved)
    if entity.has_component(C_NodeBlocked):
        cmd.remove_component(entity, C_NodeBlocked)
    if entity.has_component(C_Path):
        var path := entity.get_component(C_Path) as C_Path
        if path.node_ids.size() > 0:
            MapManager.release_node(path.node_ids[path.node_ids.size() - 1])
        cmd.remove_component(entity, C_Path)
    var loc := entity.get_component(C_Locatable) as C_Locatable
    if loc != null:
        loc.position = MapManager.graph.node_position(grid.node_id)
```

Note : on peut factoriser cette "libération du dernier node du path" dans
un helper local (ex: `_release_path_destination(entity)`) appelé par
PathfindingSystem et BehaviourSystem. Détail d'implémentation.

---

## 4. Surfaces modifiées

### 4.1 `res://shared/node_query.gd`

**Ajout** : `static func find_free_near_node(target_id, initial_radius, max_radius) -> int` (cf. D3).

### 4.2 `res://ecs/systems/s_pathfinding.gd`

**Modifications** :
- Libération étendue de l'ancien `C_Path.node_ids[-1]` avant calcul (cf. D5).
- Avant le calcul du chemin : `target_node_id = NodeQuery.find_free_near_node(closest_node_id(order.destination))`.
- `MapManager.claim_node(target_node_id, entity)` (idempotent si déjà revendiqué).
- Si `find_free_near_node` retourne `-1` : skip pose du C_Path (l'ordre est consommé sans effet).
- Calcul du path vers `MapManager.graph.node_position(target_node_id)` (au lieu de `order.destination`).

### 4.3 `res://ecs/systems/s_behaviour.gd`

**Modifications** :
- `_stop_movement` libère `C_Path.node_ids[-1]` en plus de `C_NodeReserved.target_node_id` (cf. D6).
- `_handle_attack` reste **inchangé** : son `find_best_node` pose un MoveOrder vers une position d'attaque. PathfindingSystem se chargera du claim + de la redirection éventuelle (si la position visée est devenue occupée entre-temps).

### 4.4 `res://sequencer/local_sequencer.gd`

**Simplifications** :
- `_translate_recruit` : retire l'appel à `MapManager.claim_node(target_node_id, unit)` + re-tentative. Pose seulement le `Behavior.emit_command(unit, MOVE, AUTO, null, rally_world)`. Le rally_world est `MapManager.graph.node_position(cap.rally_node_id)`.
- `_find_free_node_near_rally` : **supprimé** (factorisé dans `NodeQuery.find_free_near_node`).
- Constantes `INITIAL_SEARCH_RADIUS` / `MAX_SEARCH_RADIUS` : **supprimées** (déplacées dans NodeQuery comme `DEFAULT_*`).

**Conservation** :
- `_translate_move` : inchangé. Pose un MoveOrder par unité vers `dest_world` commun. PathfindingSystem se charge de la pre-distribution.

### 4.5 `res://docs/project/SPECS.md` §3

**Avant** :
> Position d'arrivée non garantie : si la position visée est occupée à
> l'arrivée, l'unité attend qu'elle se libère sans recalculer son chemin.
> La répartition d'un groupe sur une case n'est pas planifiée à l'avance
> — chaque unité prend la première position libre dans l'ordre d'arrivée.

**Après** (cf. §7 ci-dessous) :
> Destination redirigée à la pose de l'ordre : la cell visée est claim
> par l'unité dès le calcul du chemin. Si elle est déjà revendiquée
> (par un allié), l'unité est redirigée vers la position libre la plus
> proche. **La superposition à l'arrivée n'est plus possible**.
>
> Multi-unités : la distribution émerge naturellement de l'ordre de
> traitement — chaque unité claim séquentiellement, la 1ère prend la
> cell ciblée, les suivantes les voisines libres.

---

## 5. Plan d'implémentation séquencé

### Étape 1 — `NodeQuery.find_free_near_node`

- Patcher `res://shared/node_query.gd` : ajouter le helper + ses constantes.
- **Critère** : `NodeQuery.find_free_near_node(some_id)` retourne `some_id` si libre, sinon un voisin libre, sinon -1.

### Étape 2 — `PathfindingSystem` : claim destination + libération ancienne

- Patcher `res://ecs/systems/s_pathfinding.gd` selon §4.2.
- Garder le bloc "annulation état précédent" (`C_Path`, `C_NodeReserved`, `C_NodeBlocked`) mais étendre pour libérer `path.node_ids[-1]`.
- Ajouter la recherche + claim avant `find_path_ids`.
- **Critère** : `refs_validate_project = 0`.

### Étape 3 — `BehaviourSystem._stop_movement` : libération destination

- Patcher `res://ecs/systems/s_behaviour.gd` selon §4.3 (`_stop_movement` étendu).
- **Critère** : `refs_validate_project = 0`.

### Étape 4 — Simplification `LocalSequencer`

- Retirer le claim dans `_translate_recruit`.
- Supprimer `_find_free_node_near_rally` et ses constantes locales.
- **Critère** : `refs_validate_project = 0`. test_09 reste jouable, recrutements distribués correctement.

### Étape 5 — Mise à jour SPECS §3

- Modifier `res://docs/project/SPECS.md` §3 selon §7 ci-dessous (fonctionnel pur, pas de noms techniques).
- **Critère** : SPECS reflète le nouveau comportement.

### Étape 6 — Mise à jour documentation transverse

- `res://docs/project/refactor/CLAIMS_REGISTRY.md` §3 D4 : marquer la sous-section "claim dans `_translate_recruit`" comme **superseded par Phase 2** — le claim est désormais dans PathfindingSystem.
- `res://docs/project/refactor/CLAIMS_REGISTRY.md` §7.1 : marquer comme **réalisé** (lien vers ce document).
- `res://docs/project/refactor/RECRUITMENT_FLOW.md` §3.3 et §4 D6 : mettre à jour pour pointer vers PathfindingSystem comme site du claim. La boucle d'élargissement est désormais une référence à `NodeQuery.find_free_near_node`.
- `res://docs/project/ARCHITECTURE.md` §3.3 : ajouter `NodeQuery.find_free_near_node` à la table des filtres/helpers.

---

## 6. Critères d'acceptation testables

### 6.1 Régression Phase 1 (multi-recrutement)

- [ ] test_09 : spam Warrior 10× → chaque unité va vers une cell distincte autour du rally point. Pas de superposition.
- [ ] Même comportement qu'avant Phase 2 (la simplification ne dégrade rien).

### 6.2 Multi-unités sur un clic joueur (nouveau)

- [ ] test_09 : recruter 5 Warriors, les sélectionner tous, clic droit sur une cell.
- [ ] Les 5 Warriors se distribuent sur la cell cliquée + les voisines libres. **Aucun n'arrive sur un node déjà revendiqué**.
- [ ] Régression test_08 : sélection + box select + clic droit sur cell vide → mêmes unités, distribution autour de la cell.

### 6.3 Clic sur cell occupée

- [ ] Sélectionner un Warrior. Clic droit sur un autre Warrior allié.
- [ ] Le Warrior **ne se superpose pas** — il va à la cell la plus proche libre.

### 6.4 Approach d'attaque (régression BehaviourSystem)

- [ ] test_08 / test_09 : Warrior PLAYER attaque un Torch ENEMY. Le Warrior se déplace vers une position d'attaque à portée. À l'arrivée, il attaque. **Comportement identique à avant Phase 2**.
- [ ] Si la position d'attaque optimale calculée par `_handle_attack` est occupée entre-temps : PathfindingSystem redirige vers le node libre le plus proche. Pas de blocage.

### 6.5 Override d'ordre en cours

- [ ] Donner un ordre move à un Warrior. Pendant qu'il marche, donner un nouvel ordre move ailleurs.
- [ ] L'unité change de direction immédiatement. **Le node de destination précédent est libéré** (`MapManager.iter_occupied_nodes()` ne contient plus ce node).
- [ ] Aucun warning console.

### 6.6 Mort en transit (régression Phase 1)

- [ ] Tuer un Warrior en plein trajet vers une destination revendiquée. Une autre unité peut prendre cette destination.

### 6.7 Cas dégénéré : saturation totale

- [ ] Sur une zone très saturée (rare en pratique), donner un ordre move. L'unité reste sur place (pas de C_Path posé). Pas de crash.

---

## 7. Mise à jour SPECS §3 (texte fonctionnel proposé)

Refonte de la sous-section "Ordre de déplacement" pour refléter le nouveau
comportement. Pas de noms techniques (cohérent avec la convention SPECS).

**Texte avant** (extrait pertinent) :
> Arrivée à destination : la dernière position du chemin est la position
> d'arrivée. L'unité claim cette position à la fin du trajet.
>
> Position d'arrivée non garantie : si la position visée est occupée à
> l'arrivée, l'unité attend qu'elle se libère sans recalculer son chemin.
> La répartition d'un groupe sur une case n'est pas planifiée à l'avance
> — chaque unité prend la première position libre dans l'ordre d'arrivée.
> Le placement déterministe d'une formation est prévu plus tard.

**Texte après proposé** :
> Destination redirigée à la pose de l'ordre : la position visée est
> réservée par l'unité au moment où l'ordre est traité, **pas à l'arrivée**.
> Si la position est déjà revendiquée (par un allié en route ou présent
> sur la case), l'unité est redirigée vers la position libre la plus
> proche en distance Euclidienne. **La superposition d'unités à l'arrivée
> n'est plus possible.**
>
> Multi-unités : quand le joueur ordonne à plusieurs unités d'aller à la
> même cell, chaque unité réserve sa propre destination dans l'ordre de
> traitement — la première prend la cell cible, les suivantes se
> distribuent sur les cells libres voisines. Comportement émergent au V1 ;
> la formation déterministe (placement choisi par le joueur ou par le
> moteur) reste prévue plus tard.
>
> Saturation totale : si aucune cell libre n'est trouvée dans un voisinage
> raisonnable, l'unité ne bouge pas — l'ordre est consommé silencieusement.
> Le joueur peut redonner un ordre ailleurs.
>
> Position occupée en chemin : conservé tel quel — l'infanterie attend
> sur place tant qu'elle ne peut pas avancer, sans recalculer son chemin.
> Elle retente sa réservation à chaque tick.

---

## 8. Hors scope V3+

- **Formation déterministe** : choisir le pattern de placement (ligne, carré, cercle) au clic. SPECS §3 mentionne déjà "prévu plus tard". V3.
- **Pathfinding qui consulte les claims unitaires** : aujourd'hui le pathfinding ignore les unités (elles bougent). Faire qu'il les considère introduirait des recalculs constants. Hors scope.
- **Réservation par chemin entier** : claim de **tous** les nodes du path (pas seulement next-step + destination). Évite les collisions intermédiaires mais bloque beaucoup d'unités. Hors scope au V1.
- **Anti-superposition pour les ennemis** : si une unité PLAYER vise une cell où un ENEMY a réservé, elle est redirigée (comportement V2). Comportement à valider en gameplay — peut-être qu'on veut au contraire "permettre la collision en attaque" pour pousser ailleurs. Hors scope rotation V2.

---

## 9. Récap des décisions intégrées

- **D1** : `PathfindingSystem` devient le **seul** site de claim destination. Couvre tous les types d'ordres (joueur, AUTO, attack, recrutement).
- **D2** : Phase 1 D4 (claim dans `_translate_recruit`) **retirée** — simplification du sequencer.
- **D3** : `NodeQuery.find_free_near_node(target_id, ...)` — factorisation de la boucle d'élargissement.
- **D4** : Saturation totale → pas de C_Path posé, ordre consommé silencieusement, unité ne bouge pas.
- **D5** : Annulation d'ordre libère la destination de l'ancien path (en plus du next-step).
- **D6** : `_stop_movement` (BehaviourSystem) suit le même pattern de libération.

**Conséquences fonctionnelles** :
- SPECS §3 mis à jour : "destination redirigée à la pose, pas d'attente à l'arrivée, multi-unités distribuée séquentiellement".
- Anti-superposition par construction pour **tous** les types d'ordres.

**Code retiré côté sequencer** :
- `_find_free_node_near_rally` (déplacé dans NodeQuery).
- Constantes `INITIAL_SEARCH_RADIUS` / `MAX_SEARCH_RADIUS` locales.
- Bloc claim + re-tentative dans `_translate_recruit`.
