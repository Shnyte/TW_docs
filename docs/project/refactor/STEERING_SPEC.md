# Spec — Évitement en transit, Phase 1 : transit-vs-transit (B-EVO-6)

> **Spec implémentable.** Décisions de conception **et** design technique arrêtés.
> Un Implémenteur doit pouvoir réaliser cette spec sans choix de conception
> résiduel (les seuls degrés de liberté restants sont signalés §12).
>
> **Motivation et comparaison d'options** : [STEERING.md](STEERING.md) (note
> d'exploration — pourquoi cette approche plutôt qu'un steering continu / A\*
> claims-aware / boids). Ce fichier-ci ne ré-argumente pas, il spécifie.
>
> Voisins : [design/MOVEMENT_PATHFINDING.md](../design/MOVEMENT_PATHFINDING.md),
> [design/SPATIAL_MODEL.md](../design/SPATIAL_MODEL.md),
> [design/SPATIAL_CLAIMS.md](../design/SPATIAL_CLAIMS.md),
> backlog [SPATIAL_MIGRATION_BACKLOG.md](SPATIAL_MIGRATION_BACKLOG.md) B-EVO-6.

---

## 1. Objet

Supprimer la **superposition entre unités en mouvement** (transit-vs-transit) en
introduisant une **occupation de spot dure pendant le transit**, résolue par
bump-and-wait + tiebreak + yield. Tout reste **discret** (granularité spot) et
**snapshot-pur** (`cell + spot_id`, jamais de position sous-cellulaire libre).

**Ce qui est dans la Phase 1** : le substrat de réservation, le pas d'avance
réserve-suivant / relâche-origine, l'attente sur contention, le tiebreak
déterministe, le yield sur deadlock dur. La contention contre un spot **posé**
(transit-vs-posé) est gérée *par effet de bord* — le mobile contourne (§8) ;
**déplacer** une unité posée pour dégager le passage reste hors périmètre (§10).

**Ce qui est explicitement hors Phase 1** : voir §10.

## 2. Décisions de conception (actées)

| # | Décision |
|---|---|
| D1 | **Régime conservateur, granularité spot.** Atome d'occupation = **spot** (5/cell pour l'infanterie ; cell entière pour les véhicules, cf. B-EVO-3, non implémenté). Densité cible = **1 unité / spot**. |
| D2 | **Réservation dure, exclusive, sans expiration.** Un spot a **un seul détenteur**, qu'il soit Réservé (transit) ou Occupé (repos). |
| D3 | **Un seul spot détenu à tout instant** par une unité en mouvement : sa **cible**. Le basculement vers la cible et le relâchement de l'origine se font dans la **même transaction (intra-tick)**. |
| D4 | **Aucun replan sur contention de transit.** Une contention déclenche attente puis yield, **jamais** un recalcul de chemin (écueil historique, cf. STEERING.md §9). |
| D5 | **Deadlock dur → yield.** Une unité déterministe recule pour céder ; le jitter local est **assumé** (feedback joueur). |

## 3. Modèle de données — registre tri-état de spot

### 3.1 Décision : registre d'occupation **unifié**

Le registre existant `MapManagerCore._spot_claims` (spot_id → Entity) devient la
**source unique d'exclusivité** : il contient désormais les spots **Réservés
comme Occupés** (un détenteur max, inchangé). Une **phase** par spot distingue
les deux états.

> **Pourquoi unifié et non deux registres séparés** : l'exclusivité doit porter
> sur les deux états à la fois (un spot Réservé par X doit refuser toute
> réservation/occupation par Y, et inversement). Un registre unique garantit
> l'invariant « un spot = un détenteur » sans risque de désynchronisation entre
> deux dictionnaires.

### 3.2 Ajouts à `MapManagerCore`

```gdscript
enum SpotPhase { RESERVED, OCCUPIED }

## spot_id (int) → SpotPhase. Miroir des clés de _spot_claims.
var _spot_phase: Dictionary = {}
```

Nouvelles méthodes :

```gdscript
## Réservation de transit (dure, exclusive). Échoue (false) si spot_id < 0,
## si la cell est désactivée, ou si un AUTRE détenteur tient le spot.
## Idempotent avec bascule : si l'entité tient déjà ce spot (Réservé OU Occupé),
## repasse sa phase à RESERVED et renvoie true.
func reserve_spot(spot_id: int, entity: Entity) -> bool

## Phase d'un spot : SpotPhase.RESERVED / SpotPhase.OCCUPIED, ou -1 si libre.
func spot_phase(spot_id: int) -> int
```

Modifications de l'existant :

- **`claim_spot(spot_id, entity)`** : pose désormais `_spot_phase[spot_id] =
  SpotPhase.OCCUPIED`. **Y compris** dans la branche idempotente « l'entité tient
  déjà ce spot » : elle doit **basculer la phase RESERVED → OCCUPIED** (c'est le
  flip de pose d'une unité qui arrive sur son spot de transit). Le reste de la
  sémantique (refus si autre détenteur) est inchangé.
- **`release_spot`** et **`release_all_spots`** : effacent aussi l'entrée
  correspondante dans `_spot_phase`.
- **`is_spot_free(spot_id)`** : **inchangé** dans son implémentation
  (`not _spot_claims.has(spot_id) and not graph.is_cell_disabled(...)`). Comme
  les spots Réservés sont désormais dans `_spot_claims`, `is_spot_free` les
  **exclut automatiquement**.

### 3.3 Conséquence assumée de 3.2

`is_spot_free` (et donc `closest_free_spot`, `cell_full_for_infantry`,
`find_best_spot`, `is_footprint_free`) traite un spot **Réservé en transit**
comme indisponible. C'est **voulu** : on ne choisit pas un spot de repos / de
pose de bâtiment qu'une unité est en train de traverser. Les sélecteurs
concernés (arrival-grab, placement d'attaque, gather/build) retentent déjà au
tick suivant en cas d'échec de `claim_spot` (gestion de race existante) ; la
réservation étant momentanée, la dégradation est bornée à un retry.

### 3.4 Façade `MapManager`

Ajouter les passe-plats statiques `reserve_spot(spot_id, entity) -> bool` et
`spot_phase(spot_id) -> int` (même garde `_current == null → push_error` +
valeur neutre que les autres passe-plats spot).

## 4. Composants — ajouts à `C_Path`

```gdscript
## spot de transit actuellement détenu (phase RESERVED). -1 si aucun.
## Invariant : une unité en transit en détient exactement un.
@export var reserved_spot_id: int = -1

## Ticks consécutifs de bump-and-wait infructueux sur le spot suivant.
## Remis à 0 à chaque avance réussie. Seuil de yield = Constants.YIELD_RETRY_TICKS.
@export var bump_wait_ticks: int = 0
```

`lane_spot` (renommé depuis `lane_slot` — mise à jour de nomenclature, rôle
inchangé), `cells`, `current_index`, `priority`, `arrival_spot_id` : inchangés.
(`@export` sur un Component est conforme — requis par le debugger GECS.)

## 5. Constantes

Ajouter à `Constants` :

```gdscript
## Nb de ticks de bump-and-wait infructueux avant d'escalader au yield (§8).
## 10 Hz → 8 ticks ≈ 0,8 s : assez pour qu'un croisement transitoire se résolve
## seul, assez court pour rester réactif. À ajuster au playtest.
const YIELD_RETRY_TICKS: int = 8
```

## 6. Algorithme — `MovementSystem`

`MovementSystem` reste dans le groupe `physics`, `Runs.Before BehaviourSystem`
(inchangé). Le spot détenu (`reserved_spot_id`) suit l'unité ; sa position
logique est ce spot, le rendu interpole (MVC inchangé).

### 6.1 Ordre de traitement intra-tick (obligatoire)

Au début de `process(entities, …)`, **trier les entités de tête en queue** :
clé primaire = **nombre de cells restantes** `cells.size() - current_index`
**croissant** (les plus avancées d'abord), tiebreak = identifiant d'entité
croissant. Tri **stable et déterministe** (replay/debug).

> **Pourquoi** : un suiveur traité avant son leader verrait le spot suivant
> encore détenu et attendrait un tick de plus → shimmer / demi-vitesse. En
> traitant les leaders d'abord, ils relâchent leur spot d'origine **avant** que
> le suiveur soit traité → le suiveur avance le même tick → tapis roulant serré.

### 6.2 Pas de transit (`current_index < cells.size() - 1`)

Soit `next_spot = spot_id_of(cells[current_index], lane_spot)` (le spot, sur la
voie, de la cell dans laquelle l'unité entre).

1. **Si `reserved_spot_id == next_spot`** (spot suivant déjà sécurisé) → avancer
   physiquement vers `spot_world(next_spot)` (`_step_toward`). À l'arrivée
   dessus, `current_index += 1` (et `bump_wait_ticks = 0`).
2. **Sinon, tenter `reserve_spot(next_spot, self)`** :
   - **Succès** → `release_spot(ancien reserved_spot_id)` puis
     `reserved_spot_id = next_spot` ; `bump_wait_ticks = 0`. (Handoff atomique :
     l'unité détient désormais sa cible et a libéré son origine.) Avancer vers
     `spot_world(next_spot)`.
   - **Échec** (spot Réservé ou Occupé par un autre) → **bump-and-wait** :
     `bump_wait_ticks += 1`, l'unité **reste sur son spot courant** (ne bouge
     pas). Si `bump_wait_ticks >= Constants.YIELD_RETRY_TICKS` → **procédure de
     yield** (§8).

### 6.3 Approche destination (`current_index >= cells.size() - 1`)

Reprend l'arrival-grab existant, routé par le registre tri-état :

- **Move dirigé** (`arrival_spot_id >= 0`, spot pré-claim **Occupé** par
  l'appelant — combat/gather/recrutement) : **dès l'entrée en approche**, si
  `reserved_spot_id != arrival_spot_id`, `release_spot(reserved_spot_id)` puis
  `reserved_spot_id = arrival_spot_id`. L'arrival-grab étant sauté (le spot final
  est déjà connu et détenu), le **dernier spot de transit doit être relâché ici,
  pas à la pose** — sinon il reste tenu toute la jambe finale et les suiveurs sont
  cadencés par l'**arrivée** du leader au lieu de sa **progression**. Puis avancer
  vers `spot_world(arrival_spot_id)`. À l'arrivée : `_settle`.
- **Move libre** (`arrival_spot_id == -1`) : choisir le spot final
  (`closest_free_spot` → sinon overflow `find_best_spot` borné → sinon
  `_settle_fallback`, **logique inchangée**). Soit `final` ce spot :
  - si `final == reserved_spot_id` : on le tient déjà en RESERVED ;
  - sinon : `reserve_spot(final, self)` ; si succès,
    `release_spot(reserved_spot_id)` et `reserved_spot_id = final` ; en cas de
    re-route overflow (cell voisine), recalculer `cells` comme aujourd'hui.
  - `arrival_spot_id = final`, puis avancer vers `spot_world(final)`.

### 6.4 Pose (`_settle`)

À l'arrivée sur le spot final :
1. **Si `reserved_spot_id != -1` et `reserved_spot_id != arrival_spot_id`** →
   `release_spot(reserved_spot_id)`. **Indispensable** pour le **move dirigé**
   (`arrival_spot_id` pré-claim par l'appelant → l'arrival-grab §6.3 est sauté,
   l'unité tient donc encore son **dernier spot de transit**, distinct du spot
   d'arrivée). Sans ce release, ce spot de transit **fuit** (reste détenu à vie →
   les suiveurs bump-and-wait dessus indéfiniment). Pour un move libre,
   `reserved_spot_id == arrival_spot_id` à ce stade → pas de release (le flip
   suffit).
2. `claim_spot(arrival_spot_id, self)` (flip **RESERVED → OCCUPIED**, §3.2).
3. Écrire `C_GridSpot.spot_id = arrival_spot_id`, `reserved_spot_id = -1`,
   retirer `C_Path`.

(`_settle_fallback` : idem — relâche le spot de transit résiduel — en se posant
sur un spot libre de la cell courante.)

## 7. `PathfindingSystem` — transition repos → transit

À la pose d'un `C_Path` (transformation `C_MoveOrder → C_Path`), au lieu de
**relâcher** le spot de présence (`C_GridSpot.spot_id`) :

1. `reserve_spot(C_GridSpot.spot_id, entity)` (flip OCCUPIED → RESERVED du spot
   de départ — l'unité y est encore physiquement) ;
2. `reserved_spot_id = C_GridSpot.spot_id` ;
3. `C_GridSpot.spot_id = -1` (l'unité n'est plus « au repos »).

L'annulation / le remplacement d'un `C_Path` (et `release_all_spots` au
despawn) doit **relâcher `reserved_spot_id`** en plus de `arrival_spot_id`.
`release_all_spots` (déjà appelé aux endroits de cleanup) couvre le cas général
puisque les deux spots sont dans `_spot_claims`.

## 8. Yield (résolution de deadlock dur)

Déclenché quand `bump_wait_ticks >= YIELD_RETRY_TICKS` sur le `next_spot`. Chaque
unité bloquée évalue une **décision déterministe partagée** (mêmes entrées → même
issue chez les deux protagonistes) et **n'agit que sur elle-même** : aucune
mutation croisée d'entité.

1. **Bloqueur** : `blocker = entity_at_spot(next_spot)`.

   **Garde « file en mouvement »** : si `blocker` est en transit (a un `C_Path`)
   **et** progresse (`bump_wait_ticks < YIELD_RETRY_TICKS`), le spot va se
   libérer seul → **patienter** (rester en bump-and-wait, ne **pas** reculer).
   On ne poursuit (étapes 2-5) **que si** le bloqueur est **posé** (sans
   `C_Path`, il ne bougera pas seul) **ou** lui-même bloqué au seuil (chaîne /
   deadlock réel). Sans cette garde, le recul se déclenche dans une file qui
   avance → marche arrière → **oscillation d'animation** (facing inversé). Les
   N-cycles restent couverts : tous les maillons atteignent le seuil → la garde
   passe → résolution asymétrique normale.
2. **Désignation** : comparer `(priorité, id)` — priorité = `C_Path.priority`
   (**0** si le bloqueur n'a pas de `C_Path`, donc s'il est posé). **Le `céder` =
   la plus basse priorité** ; à égalité, **identifiant d'entité le plus grand**.
   L'autre = le `gagnant`.
3. **Probe de recul `recoil(X)`** — premier spot libre (`is_spot_free`) parmi,
   dans cet ordre déterministe :
   1. le spot de voie de la cell immédiatement **derrière** X le long de sa
      direction d'arrivée (`cells[current_index - 1]` si `current_index > 0`, au
      `lane_spot`) ;
   2. les 5 spots de la **cell physique courante** de X (indices `0..4`) ;
   3. les spots de la **cell voisine opposée au bloqueur** (indices `0..4`).

   `recoil(X)` est calculable en lecture seule pour soi **comme pour le
   bloqueur**. Une unité **sans `C_Path`** (posée / Occupé) n'a **aucun**
   candidat de recul en Phase 1 (déplacer un bloqueur posé relève du scatter
   d'unité posée, différé §10).
4. **Résolution** — préférence au `céder`, sinon inversion vers le `gagnant`,
   sinon attente :
   - **`recoil(céder)` existe** → c'est le `céder` qui recule. (Si je suis le
     `céder` je recule (5) ; si je suis le `gagnant` j'attends.)
   - **sinon `recoil(gagnant)` existe** → **inversion des rôles** : c'est le
     `gagnant` qui recule, le `céder` désigné étant boxé. (Si je suis le
     `gagnant` je recule (5) ; sinon j'attends.)
   - **sinon** → **les deux sont boxés** : attente (`bump_wait_ticks` reste au
     seuil, on ré-évalue aux ticks suivants). **Résidu assumé** (§10), couvert
     plus tard par le scatter d'unité posée / la prévention A\*.
5. **Exécuter le recul** (par l'unité désignée en 4, sur elle-même) : soit
   `r = recoil(self)` ; `reserve_spot(r)`, `release_spot(reserved_spot_id)`,
   `reserved_spot_id = r`, se déplacer dessus ; puis **re-router** :
   `cells = graph.find_path_cells(spot_world(r), spot_world(dest))`,
   `current_index = 1 if cells.size() > 1 else 0` ; `bump_wait_ticks = 0`.

> **Asymétrie & terminaison** : la décision (2)+(4) est un **ordre total
> déterministe** → **une seule** unité recule à un instant donné, jamais les deux
> (pas d'oscillation). La **préférence** va au `céder` (basse priorité) ;
> l'**inversion** ne sacrifie la progression du `gagnant` que lorsque le `céder`
> est physiquement boxé — cas où préserver la priorité signifierait un **freeze**
> permanent. La priorité est donc une *préférence*, pas un absolu : en deadlock
> dur, **la progression prime**. Le résidu se réduit au seul cas « les deux
> boxés ». Ce mécanisme couvre aussi le **transit-vs-posé** : un bloqueur posé
> n'ayant aucun candidat de recul, c'est toujours le mobile qui contourne.

## 9. Invariants & propriétés garanties

- **I1** — À toute frontière de tick, une unité avec `C_Path` détient
  **exactement un** spot dans `_spot_claims` (`reserved_spot_id`, phase
  RESERVED), sauf l'instant de pose où il devient OCCUPIED via `C_GridSpot`.
- **I2** — Deux unités ne détiennent jamais le même spot (exclusivité
  `reserve_spot`/`claim_spot`).
- **I3** — La position logique d'une unité est toujours un spot adressable
  (`cell + spot_id`) → **snapshot pur**, aucune position sous-cellulaire libre.
- **I4** — Aucune contention de transit ne déclenche `find_path_cells`, **sauf**
  le re-route explicite du yield (§8) — borné, jamais en boucle par tick.
- **I5** — Interruption d'ordre en plein transit : l'unité détient déjà sa
  cible → pose propre dessus ou re-route depuis sa position ; **aucune
  marche-arrière** hors yield.

## 10. Hors périmètre (différé)

Dans l'ordre de priorité pressenti, à traiter dans des specs ultérieures :

1. **Déflexion latérale (« scatter » de transit)** — *optimisation de fluidité*.
   Sur contention, dévier vers un spot d'une cell voisine **avant-diagonale**
   libre (candidats = cells à distance 1 de la cell courante **et** de la cell
   visée ; filtre de **progression monotone** `dist(C,dest) ≤ dist(A,dest)` ;
   **one-shot puis commit**). Généralise `overflow_cell` au transit. À ajouter et
   **mesurer** après validation du minimal — peut s'avérer superflu.
2. **Coordination de voie par cell (Option C)** — répartir les `lane_spot` des
   unités traversant une même cell (étalement latéral), au lieu d'un `lane_spot`
   figé par unité. Densifie l'usage des 5 spots/cell en flux parallèle.
3. **Modulation des coûts A\*** — **seul** outil retenu pour la **prévention** des
   couloirs/goulots contestés (router les flux sur des couloirs distincts au
   calcul). Décision utilisateur : aucun autre mécanisme envisagé pour ce cas.
4. **Scatter d'une unité posée** — ordonner à un bloqueur **immobile** de
   s'écarter (transit-vs-**posé**), pour le cas « les deux boxés » (résidu §8).
5. **Véhicules** — occupation cell entière (`claim_cell_block`), cf. B-EVO-3 ;
   aucune unité véhicule n'existe encore.

## 11. Critères d'acceptation testables

- **CA1** — Une colonne en mouvement maintient un espacement d'**~1 spot** (pas
  ~2 cells) ; **aucune superposition** entre unités en transit.
- **CA2** — Deux flux qui se croisent : **pas d'oscillation** ; la perdante du
  tiebreak attend, l'autre passe, reprise immédiate.
- **CA3** — Tête-à-tête en couloir 1-large : une unité **déterministe** recule
  pour céder, l'autre passe ; pas de blocage permanent (hors résidu §8 « les deux
  boxés »).
- **CA4** — **Aucun replan** déclenché par une contention de transit : pas de pic
  CPU `PathfindingSystem` sur un ordre groupé dense (vs régression). Seul le
  re-route de yield appelle `find_path_cells`.
- **CA5** — **I1/I3** vérifiables par assertion en test : une entité en transit
  a toujours `reserved_spot_id >= 0` et exactement une entrée dans
  `_entity_spot_claims`.
- **CA6** — Interruption en plein transit (stop / nouvel ordre) : pose propre sur
  le spot détenu ou re-route ; **aucune marche-arrière**.
- **CA7** — Déterminisme : même séquence d'ordres → même résolution (tri stable,
  `delta` fixe 10 Hz, zéro aléatoire).
- **CA8** — Au despawn / annulation d'ordre, ni `reserved_spot_id` ni
  `arrival_spot_id` ne restent dans `_spot_claims` (pas de fuite de réservation).
- **CA9** — Une **file en mouvement** ne produit **ni recul ni oscillation** : un
  suiveur derrière un leader qui progresse patiente puis avance, sans jamais
  reculer ; le yield/recul n'apparaît que sur bloqueur posé ou deadlock réel.

## 12. Degrés de liberté restants (pour l'Implémenteur)

Seuls choix non tranchés, sans impact sur le comportement observable :

- **Stockage du compteur et du spot** : champs sur `C_Path` (recommandé ici) vs
  composant dédié. La spec suppose `C_Path` (§4).
- **Forme exacte du tri front-to-back** : `sort_custom` sur l'`Array` reçu par
  `process`, ou tri d'une copie. (Ne pas muter une query mutante sans
  `.duplicate()` — cf. convention projet.)
- **Valeur de `YIELD_RETRY_TICKS`** : 8 par défaut, à régler au playtest.

## 13. Zones de code touchées

- `ecs/systems/s_movement.gd` — §6, §8 (cœur).
- `ecs/systems/s_pathfinding.gd` — §7 (transition repos → transit).
- `map/map_manager_core.gd` — §3.2 (registre tri-état + `reserve_spot` /
  `spot_phase`).
- `map/map_manager.gd` — §3.4 (passe-plats).
- `ecs/components/c_path.gd` — §4 (deux champs ajoutés + renommage `lane_slot` →
  `lane_spot`, à propager dans `s_movement.gd` / `s_pathfinding.gd`).
- `Constants` — §5 (`YIELD_RETRY_TICKS`).

## 14. Pointeurs

- Motivation / comparaison d'options : `STEERING.md`.
- Modèle spatial : `design/SPATIAL_MODEL.md`, `design/SPATIAL_CLAIMS.md`,
  `design/MOVEMENT_PATHFINDING.md`.
- API existante : `MapManagerCore.claim_spot` / `release_spot` / `is_spot_free` /
  `entity_at_spot` / `closest_free_spot` / `overflow_cell` / `spot_id_of` /
  `cell_of_spot` / `spot_world` ; `graph.find_path_cells` / `cell_id` /
  `has_cell_node` / `is_cell_disabled`.

---

**Auteur** : agent Claude, rôle Architecte. Spec Phase 1 transit-vs-transit,
décisions actées avec l'utilisateur. Suites différées : §10.
