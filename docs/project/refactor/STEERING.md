# Steering — évitement en transit

!!! note "Spec + motivation"
    La **Phase 1** est spécifiée ci-dessous ([Spec Phase 1 (actée)](#spec-phase-1-actee)) ;
    la **comparaison d'options** qui l'a motivée suit en
    [annexe](#annexe-comparaison-doptions-motivation) (contexte historique).

    **Statut** : SPEC non encore livrée — backlog spatial
    [B-EVO-6](SPATIAL_MIGRATION_BACKLOG.md).

    Voisins : [design/MOVEMENT_PATHFINDING.md](../design/MOVEMENT_PATHFINDING.md),
    [design/SPATIAL_MODEL.md](../design/SPATIAL_MODEL.md),
    [design/SPATIAL_CLAIMS.md](../design/SPATIAL_CLAIMS.md).

---

## Spec Phase 1 (actée) {#spec-phase-1-actee}

### Objet

Supprimer la **superposition entre unités en mouvement** (transit-vs-transit) en
introduisant une **occupation de spot dure pendant le transit**, résolue par
bump-and-wait + tiebreak déterministe + yield. Tout reste **discret**
(granularité spot) et **snapshot-pur** (`cell + spot_id`, jamais de position
sous-cellulaire libre).

Le problème précis : `MovementSystem` fait avancer chaque unité le long de son
`C_Path` cell par cell. En transit, elle vise la voie (`lane_spot`) ; à
l'arrivée, elle saisit un spot (`arrival-grab`). Aucun claim de transit
n'existe → **deux unités peuvent occuper la même position en mouvement et se
traversent**. C'est ce que la Phase 1 corrige.

**Dans la Phase 1** : le substrat de réservation, le pas d'avance
réserve-suivant / relâche-origine, l'attente sur contention, le tiebreak
déterministe, le yield sur deadlock dur. La contention contre un spot **posé**
(transit-vs-posé) est gérée *par effet de bord* — le mobile contourne (yield,
[§Yield](#yield-resolution-de-deadlock-dur)) ; **déplacer** une unité posée pour
dégager le passage reste hors périmètre
([hors périmètre](#hors-perimetre-differe)).

### Décisions de conception (actées)

| # | Décision |
|---|---|
| D1 | **Régime conservateur, granularité spot.** Atome d'occupation = **spot** (5/cell pour l'infanterie ; cell entière pour les véhicules, cf. B-EVO-3, non implémenté). Densité cible = **1 unité / spot**. |
| D2 | **Réservation dure, exclusive, sans expiration.** Un spot a **un seul détenteur**, qu'il soit Réservé (transit) ou Occupé (repos). |
| D3 | **Un seul spot détenu à tout instant** par une unité en mouvement : sa **cible**. Le basculement vers la cible et le relâchement de l'origine se font dans la **même transaction (intra-tick)**. |
| D4 | **Aucun replan sur contention de transit.** Une contention déclenche attente puis yield, **jamais** un recalcul de chemin (écueil historique, cf. [annexe](#annexe-comparaison-doptions-motivation)). |
| D5 | **Deadlock dur → yield.** Une unité déterministe recule pour céder ; le jitter local est **assumé** (feedback joueur). |

### Modèle de données — registre tri-état de spot

**Registre d'occupation unifié.** Le registre existant
`MapManagerCore._spot_claims` (spot_id → Entity) devient la **source unique
d'exclusivité** : il contient désormais les spots **Réservés comme Occupés** (un
détenteur max). Une **phase** par spot distingue les deux états.

> **Pourquoi unifié** : l'exclusivité doit porter sur les deux états à la fois
> (un spot Réservé par X refuse toute réservation/occupation par Y, et
> inversement). Un registre unique garantit l'invariant « un spot = un
> détenteur » sans risque de désynchronisation entre deux dictionnaires.

Ajouts à `MapManagerCore` :

```gdscript
enum SpotPhase { RESERVED, OCCUPIED }

## spot_id (int) → SpotPhase. Miroir des clés de _spot_claims.
var _spot_phase: Dictionary = {}

## Réservation de transit (dure, exclusive). Échoue (false) si spot_id < 0,
## si la cell est désactivée, ou si un AUTRE détenteur tient le spot.
## Idempotent avec bascule : si l'entité tient déjà ce spot (Réservé OU Occupé),
## repasse sa phase à RESERVED et renvoie true.
func reserve_spot(spot_id: int, entity: Entity) -> bool

## Phase d'un spot : SpotPhase.RESERVED / SpotPhase.OCCUPIED, ou -1 si libre.
func spot_phase(spot_id: int) -> int
```

Modifications de l'existant :

- **`claim_spot(spot_id, entity)`** : pose `_spot_phase[spot_id] =
  SpotPhase.OCCUPIED`, **y compris** dans la branche idempotente (bascule
  **RESERVED → OCCUPIED** — flip de pose d'une unité arrivant sur son spot de
  transit). Refus si autre détenteur : inchangé.
- **`release_spot`** / **`release_all_spots`** : effacent aussi l'entrée dans
  `_spot_phase`.
- **`is_spot_free(spot_id)`** : implémentation **inchangée**. Comme les spots
  Réservés sont désormais dans `_spot_claims`, ils sont **exclus
  automatiquement**.

**Conséquence assumée** : `is_spot_free` (et donc `closest_free_spot`,
`cell_full_for_infantry`, `find_best_spot`, `is_footprint_free`) traite un spot
**Réservé en transit** comme indisponible. C'est **voulu** : on ne choisit pas
un spot de repos / de pose de bâtiment qu'une unité traverse. Les sélecteurs
concernés retentent déjà au tick suivant en cas d'échec de `claim_spot` ; la
réservation étant momentanée, la dégradation est bornée à un retry.

**Façade `MapManager`** : ajouter les passe-plats statiques
`reserve_spot(spot_id, entity) -> bool` et `spot_phase(spot_id) -> int` (même
garde `_current == null → push_error` que les autres passe-plats spot).

### Composants — ajouts à `C_Path`

```gdscript
## spot de transit actuellement détenu (phase RESERVED). -1 si aucun.
## Invariant : une unité en transit en détient exactement un.
@export var reserved_spot_id: int = -1

## Ticks consécutifs de bump-and-wait infructueux sur le spot suivant.
## Remis à 0 à chaque avance réussie. Seuil de yield = Constants.YIELD_RETRY_TICKS.
@export var bump_wait_ticks: int = 0
```

`lane_spot` (renommé depuis `lane_slot` — rôle inchangé), `cells`,
`current_index`, `priority`, `arrival_spot_id` : inchangés.

**Constante** à ajouter à `Constants` :

```gdscript
## Nb de ticks de bump-and-wait infructueux avant d'escalader au yield.
## 10 Hz → 8 ticks ≈ 0,8 s : assez pour qu'un croisement transitoire se résolve
## seul, assez court pour rester réactif. À ajuster au playtest.
const YIELD_RETRY_TICKS: int = 8
```

### Algorithme — `MovementSystem`

`MovementSystem` reste dans le groupe `physics`, `Runs.Before BehaviourSystem`
(inchangé). Le spot détenu (`reserved_spot_id`) suit l'unité ; sa position
logique est ce spot, le rendu interpole (MVC inchangé).

**Ordre de traitement intra-tick (obligatoire).** Au début de `process`, **trier
les entités de tête en queue** : clé primaire = **cells restantes**
(`cells.size() - current_index`) **croissant** (les plus avancées d'abord),
tiebreak = identifiant d'entité croissant. Tri **stable et déterministe**
(replay/debug).

> **Pourquoi** : un suiveur traité avant son leader verrait le spot suivant
> encore détenu et attendrait un tick de plus → shimmer / demi-vitesse. En
> traitant les leaders d'abord, ils relâchent leur spot d'origine **avant** que
> le suiveur soit traité → tapis roulant serré.

**Pas de transit** (`current_index < cells.size() - 1`). Soit
`next_spot = spot_id_of(cells[current_index], lane_spot)` :

1. **Si `reserved_spot_id == next_spot`** (déjà sécurisé) → avancer vers
   `spot_world(next_spot)` (`_step_toward`). À l'arrivée dessus,
   `current_index += 1` et `bump_wait_ticks = 0`.
2. **Sinon, tenter `reserve_spot(next_spot, self)`** :
   - **Succès** → `release_spot(ancien reserved_spot_id)`, puis
     `reserved_spot_id = next_spot`, `bump_wait_ticks = 0` (handoff atomique :
     l'unité détient sa cible et a libéré son origine). Avancer.
   - **Échec** (Réservé/Occupé par un autre) → **bump-and-wait** :
     `bump_wait_ticks += 1`, l'unité **reste sur son spot courant**. Si
     `bump_wait_ticks >= YIELD_RETRY_TICKS` → **yield**
     ([§Yield](#yield-resolution-de-deadlock-dur)).

**Approche destination** (`current_index >= cells.size() - 1`) — arrival-grab
existant, routé par le registre tri-état :

- **Move dirigé** (`arrival_spot_id >= 0`, spot pré-claim **Occupé** par
  l'appelant — combat/gather/recrutement) : **dès l'entrée en approche**, si
  `reserved_spot_id != arrival_spot_id`, `release_spot(reserved_spot_id)` puis
  `reserved_spot_id = arrival_spot_id`. L'arrival-grab étant sauté, le **dernier
  spot de transit doit être relâché ici** — sinon les suiveurs sont cadencés par
  l'**arrivée** du leader au lieu de sa **progression**. Avancer vers
  `spot_world(arrival_spot_id)`. À l'arrivée : `_settle`.
- **Move libre** (`arrival_spot_id == -1`) : choisir le spot final
  (`closest_free_spot` → overflow `find_best_spot` borné → `_settle_fallback`,
  logique inchangée). Soit `final` ce spot :
  - si `final == reserved_spot_id` : déjà tenu en RESERVED ;
  - sinon : `reserve_spot(final, self)` ; si succès,
    `release_spot(reserved_spot_id)` et `reserved_spot_id = final` ; en cas de
    re-route overflow, recalculer `cells` comme aujourd'hui.
  - `arrival_spot_id = final`, puis avancer vers `spot_world(final)`.

**Pose (`_settle`)**, à l'arrivée sur le spot final :

1. **Si `reserved_spot_id != -1` et `!= arrival_spot_id`** →
   `release_spot(reserved_spot_id)`. **Indispensable** pour le **move dirigé**
   (arrival-grab sauté → l'unité tient encore son dernier spot de transit) ;
   sans ce release, ce spot **fuit** et les suiveurs bump-and-wait dessus
   indéfiniment. Pour un move libre, `reserved_spot_id == arrival_spot_id` à ce
   stade → pas de release.
2. `claim_spot(arrival_spot_id, self)` (flip **RESERVED → OCCUPIED**).
3. Écrire `C_GridSpot.spot_id = arrival_spot_id`, `reserved_spot_id = -1`,
   retirer `C_Path`.

(`_settle_fallback` : idem, relâche le spot de transit résiduel.)

### `PathfindingSystem` — transition repos → transit

À la pose d'un `C_Path` (`C_MoveOrder → C_Path`), au lieu de **relâcher** le spot
de présence :

1. `reserve_spot(C_GridSpot.spot_id, entity)` (flip OCCUPIED → RESERVED du spot
   de départ — l'unité y est encore physiquement) ;
2. `reserved_spot_id = C_GridSpot.spot_id` ;
3. `C_GridSpot.spot_id = -1`.

L'annulation / le remplacement d'un `C_Path` (et `release_all_spots` au despawn)
doit **relâcher `reserved_spot_id`** en plus de `arrival_spot_id`.
`release_all_spots` couvre le cas général (les deux spots sont dans
`_spot_claims`).

### Yield (résolution de deadlock dur) {#yield-resolution-de-deadlock-dur}

Déclenché quand `bump_wait_ticks >= YIELD_RETRY_TICKS` sur `next_spot`. Chaque
unité bloquée évalue une **décision déterministe partagée** (mêmes entrées →
même issue chez les deux protagonistes) et **n'agit que sur elle-même** (aucune
mutation croisée).

1. **Bloqueur** : `blocker = entity_at_spot(next_spot)`.
   **Garde « file en mouvement »** : si `blocker` est en transit (`C_Path`)
   **et** progresse (`bump_wait_ticks < YIELD_RETRY_TICKS`), le spot se libérera
   seul → **patienter** (rester en bump-and-wait, ne **pas** reculer). On ne
   poursuit **que si** le bloqueur est **posé** (sans `C_Path`) **ou** lui-même
   bloqué au seuil (chaîne / deadlock réel). Sans cette garde, le recul se
   déclenche dans une file qui avance → oscillation d'animation.
2. **Désignation** : comparer `(priorité, id)` — priorité = `C_Path.priority`
   (**0** si le bloqueur n'a pas de `C_Path`, donc posé). Le **`céder`** = plus
   basse priorité ; à égalité, **id le plus grand**. L'autre = le `gagnant`.
3. **Probe de recul `recoil(X)`** — premier spot libre (`is_spot_free`) parmi,
   dans cet ordre déterministe :
   1. le spot de voie de la cell immédiatement **derrière** X
      (`cells[current_index - 1]` si `current_index > 0`, au `lane_spot`) ;
   2. les 5 spots de la **cell physique courante** de X (indices `0..4`) ;
   3. les spots de la **cell voisine opposée au bloqueur** (`0..4`).

   Calculable en lecture seule pour soi **comme pour le bloqueur**. Une unité
   **sans `C_Path`** (posée) n'a **aucun** candidat de recul en Phase 1.
4. **Résolution** — préférence au `céder`, sinon inversion vers le `gagnant`,
   sinon attente :
   - **`recoil(céder)` existe** → le `céder` recule (si je suis le `céder`, je
     recule ; si `gagnant`, j'attends).
   - **sinon `recoil(gagnant)` existe** → **inversion des rôles** : le `gagnant`
     recule, le `céder` étant boxé.
   - **sinon** → **les deux boxés** : attente (`bump_wait_ticks` reste au seuil,
     ré-évaluation aux ticks suivants). **Résidu assumé**
     ([hors périmètre](#hors-perimetre-differe)), couvert plus tard par le
     scatter d'unité posée / la prévention A\*.
5. **Exécuter le recul** (par l'unité désignée en 4, sur elle-même) : soit
   `r = recoil(self)` ; `reserve_spot(r)`, `release_spot(reserved_spot_id)`,
   `reserved_spot_id = r`, se déplacer dessus ; puis **re-router** :
   `cells = graph.find_path_cells(spot_world(r), spot_world(dest))`,
   `current_index = 1 if cells.size() > 1 else 0`, `bump_wait_ticks = 0`.

> **Asymétrie & terminaison** : (2)+(4) forment un **ordre total déterministe**
> → **une seule** unité recule à un instant donné (pas d'oscillation). La
> préférence va au `céder` ; l'inversion ne sacrifie la progression du `gagnant`
> que lorsque le `céder` est physiquement boxé (sinon : freeze permanent). La
> priorité est une *préférence*, pas un absolu : en deadlock dur, **la
> progression prime**. Couvre aussi le **transit-vs-posé** : un bloqueur posé
> n'ayant aucun candidat de recul, c'est toujours le mobile qui contourne.

### Invariants garantis

- **I1** — À toute frontière de tick, une unité avec `C_Path` détient
  **exactement un** spot dans `_spot_claims` (phase RESERVED), sauf l'instant de
  pose (OCCUPIED via `C_GridSpot`).
- **I2** — Deux unités ne détiennent jamais le même spot (exclusivité).
- **I3** — La position logique d'une unité est toujours un spot adressable
  (`cell + spot_id`) → **snapshot pur**, aucune position sous-cellulaire libre.
- **I4** — Aucune contention de transit ne déclenche `find_path_cells`, **sauf**
  le re-route explicite du yield — borné, jamais en boucle par tick.
- **I5** — Interruption d'ordre en plein transit : pose propre sur la cible
  détenue ou re-route depuis la position ; **aucune marche-arrière** hors yield.

### Hors périmètre (différé) {#hors-perimetre-differe}

Dans l'ordre de priorité pressenti, pour des specs ultérieures :

1. **Déflexion latérale (« scatter » de transit)** — sur contention, dévier vers
   un spot d'une cell voisine avant-diagonale libre (filtre de **progression
   monotone**, one-shot puis commit). Généralise `overflow_cell` au transit. À
   mesurer après le minimal — peut s'avérer superflu.
2. **Coordination de voie par cell (Option C)** — répartir les `lane_spot` des
   unités traversant une même cell (étalement latéral).
3. **Modulation des coûts A\*** — **seul** outil retenu pour la **prévention**
   des couloirs/goulots contestés (router les flux au calcul).
4. **Scatter d'une unité posée** — ordonner à un bloqueur immobile de s'écarter
   (transit-vs-posé), pour le cas « les deux boxés ».
5. **Véhicules** — occupation cell entière (`claim_cell_block`), cf. B-EVO-3 ;
   aucune unité véhicule n'existe encore.

### Critères d'acceptation testables

- **CA1** — Colonne en mouvement : espacement **~1 spot** (pas ~2 cells),
  **aucune superposition** en transit.
- **CA2** — Flux qui se croisent : **pas d'oscillation** ; la perdante du
  tiebreak attend, l'autre passe, reprise immédiate.
- **CA3** — Tête-à-tête en couloir 1-large : une unité **déterministe** recule,
  l'autre passe ; pas de blocage permanent (hors résidu « les deux boxés »).
- **CA4** — **Aucun replan** sur contention : pas de pic CPU `PathfindingSystem`
  sur un ordre groupé dense. Seul le re-route de yield appelle
  `find_path_cells`.
- **CA5** — **I1/I3** vérifiables par assertion : une entité en transit a
  toujours `reserved_spot_id >= 0` et exactement une entrée dans
  `_entity_spot_claims`.
- **CA6** — Interruption en plein transit : pose propre ou re-route, **aucune
  marche-arrière**.
- **CA7** — Déterminisme : même séquence d'ordres → même résolution (tri stable,
  `delta` fixe 10 Hz, zéro aléatoire).
- **CA8** — Au despawn / annulation : ni `reserved_spot_id` ni `arrival_spot_id`
  ne restent dans `_spot_claims` (pas de fuite).
- **CA9** — Une **file en mouvement** ne produit **ni recul ni oscillation** :
  le yield/recul n'apparaît que sur bloqueur posé ou deadlock réel.

### Degrés de liberté restants (Implémenteur)

Sans impact sur le comportement observable :

- **Stockage du compteur et du spot** : champs sur `C_Path` (recommandé) vs
  composant dédié.
- **Forme du tri front-to-back** : `sort_custom` sur l'`Array` reçu, ou tri
  d'une copie (ne pas muter une query mutante sans `.duplicate()`).
- **Valeur de `YIELD_RETRY_TICKS`** : 8 par défaut, à régler au playtest.

### Zones de code touchées

- `ecs/systems/s_movement.gd` — algorithme + yield (cœur).
- `ecs/systems/s_pathfinding.gd` — transition repos → transit.
- `map/map_manager_core.gd` — registre tri-état + `reserve_spot` / `spot_phase`.
- `map/map_manager.gd` — passe-plats.
- `ecs/components/c_path.gd` — deux champs + renommage `lane_slot → lane_spot`.
- `Constants` — `YIELD_RETRY_TICKS`.

---

## Annexe — comparaison d'options (motivation) {#annexe-comparaison-doptions-motivation}

*Contexte historique : la note d'exploration qui a mené à la spec ci-dessus. La
Phase 1 est le régime **conservateur** de l'option F (grille C&C fidèle), enrichi
d'un tiebreak et d'un yield déterministes.*

### Le cadrage

La cible est **auth-server à réplication d'état**, **pas du lockstep** : un seul
process (serveur) porte la sim autoritative. Un steering **continu / flottant**
serait donc viable côté sim — **pas besoin de bit-déterminisme inter-machines**.
Ce qui reste exigé :

1. **Reproductibilité replay/debug** : ordre stable (tri par `entity_id`),
   `delta` fixe (10 Hz), zéro aléatoire.
2. **Non-régression du jitter** : *le* risque. Tout schéma créant une boucle de
   rétroaction avec le pathfinding rerentre dans les pathologies que la migration
   cell+spot a éliminées.
3. **Représentabilité sur le wire** : `Vector2` est interdit sur le wire ; le
   modèle transmet `cell + spot_id`. Un steering aux positions sous-cellulaires
   libres pose là un **vrai point dur** — que la spec évite en restant discrète.

**Invariant de conception** : le steering **perturbe la position, jamais le
chemin ni les claims**. Couche **par-dessus** `MovementSystem`, bornée. Cet
isolement empêche de recréer le couplage steering↔pathfinding qui produisait le
jitter.

### Trois lieux d'attaque

Les unités ont déjà des spots de destination distincts (arrival-grab), ce qui
résout la superposition **au repos** — pas en transit. La superposition de
transit est une propriété des **chemins** et des **couloirs partagés** :

| Lieu | Levier |
|---|---|
| **L3 — endpoints** | spots distincts — **acquis** (arrival-grab), résout le repos |
| **L1 — calcul du chemin** | faire **diverger** les chemins (coût A\* dynamique, voies coordonnées) |
| **L2 — runtime** | réagir à la proximité pendant le pas (steering, bump-and-wait) |

### Options explorées

- **A — Boids (séparation continue par force).** Séparation « vraie », fluide,
  bien comprise. **Mais** état de vélocité accumulé → **oscillation**, tuning
  délicat : l'option la plus proche de ce que la migration redoutait.
- **B — A\* sensible à l'occupation (coût de cell dynamique).** Discret,
  déterministe. **Mais** ne règle pas le chevauchement *intra-flux*, et surtout
  **réintroduit le A\* claims-aware** que la migration a retiré (churn de
  replan = cause du jitter). Écarté comme solution de B-EVO-6 (retenu **hors
  Phase 1** pour la seule *prévention* des couloirs, cf.
  [hors périmètre](#hors-perimetre-differe) point 3).
- **C — Voies multiples intra-cell (spreading discret déterministe).** Affecter
  des `lane_slot` distincts aux unités traversant une même cell. Déterministe,
  entier, snapshot-compatible, zéro boucle de force. **Mais** granularité
  grossière (5 voies/cell), ne sépare pas *entre* deux waypoints. Retenu **hors
  Phase 1** (point 2).
- **D — Relaxation positionnelle (PBD, sans vélocité).** Passe de contrainte a
  posteriori : écarter symétriquement les paires trop proches. Pas d'état de
  vélocité → pas d'oscillation. **Mais** exige un index spatial par tick, une
  **position sous-cellulaire libre** (donc le point dur snapshot), et un clamp.
- **F — Grille C&C fidèle : occupation de transit + bump-and-wait.** Ce que fait
  *réellement* C&C : pas de steering. La non-superposition vient de l'occupation
  de cell (bitfield 5 spots + `Overlapper[3]`) et d'un protocole bump-and-wait
  (réserver la cible, attendre si bloqué, **conserver le chemin**, ne recalculer
  qu'après délai — **jamais** sur simple contact ; scatter du bloqueur ami).
  **Snapshot-compatible sans rien inventer**, look 1995.

### Pourquoi bump-and-wait (F) pour la Phase 1

Le **jitter est le juge de paix** : la migration cell+spot a acheté sa fluidité
en supprimant toute interaction inter-unités en transit. Classement par risque
de jitter croissant : **F/PBD discret < C < A (boids) ≪ B (A\* claims-aware)**.

Confrontation à l'historique TW (`DROP_TRANSIT_CLAIMS_EXPERIMENT`,
`LAZY_PATH_INVALIDATION`) — verdict en deux temps :

- ✅ **Le churn CPU venait bien du replan** (mécanisme `LAZY_PATH`). C&C ne
  recompute jamais sur un moving-block → F l'évite par construction (d'où **D4 :
  aucun replan sur contention**).
- ⚠️ **Le freeze/deadlock ne venait PAS du replan** mais des **claims eux-mêmes**
  (cycles d'attente, destinations qui bloquent les suivants). C&C ne *résout*
  pas ce deadlock : il le **tolère** (retry borné → scatter/abandon).

**Conséquence** : F n'est pas un « retour gratuit à C&C ». Retrouver
l'authenticité C&C (zéro superposition, snapshot simple) **coûte** de
re-accepter le bump/attente. La Phase 1 tranche ce compromis : régime
**conservateur** (densité 1 unité/spot ≈ 1 unité/cell, look C&C), réservation
**dure** (pas soft/pipelinée → pas de 3e état inter-spot, snapshot pur), et
résolution du deadlock par un **yield déterministe** (l'unité de plus basse
priorité recule) plutôt que par l'abandon/scatter aléatoire de C&C. Le résidu
(« les deux boxés ») est **assumé** et différé au scatter d'unité posée.

Le régime **pipeliné** (relâcher le spot de queue tôt pour densifier au-delà d'1
unité/cell) est écarté de la Phase 1 : il imposerait un 3e état « arrêté en
transit », une proximité *par position* et la dé-quantification du snapshot — le
prix exact que la réservation dure évite.

### Référence : ce que fait réellement C&C Tiberian Dawn

Source : `CnC_Remastered_Collection/TIBERIANDAWN` (`FINDPATH.CPP`, `FOOT.CPP`,
`DRIVE.CPP`, `CELL.H`) — constantes à reconfirmer avant implémentation.

- **Occupation de cell** (`CellClass`) : bitfield `Occupy{Center,NW,NE,SW,SE,…}`
  = **nos 5 spots** + `OccupierPtr` (1 occupant) + **`Overlapper[3]`** (jusqu'à 3
  unités chevauchant la cell en déplacement). Notre modèle cell+spot en est un
  port ; on avait abandonné l'équivalent `Overlapper` (claims de transit) — la
  Phase 1 le réintroduit comme réservation dure.
- **Évitement = grille, jamais steering.** Aucun boids/RVO/force.
- **Bump-and-wait runtime** (`DRIVE.CPP`) : cell suivante `MOVE_MOVING_BLOCK` →
  `Stop_Driver()`, **chemin conservé**, retry au tick suivant (`TryTryAgain`) ;
  recalcul **seulement** après `PathDelay.Expired()`. Cell de destination
  réservée (`Overrun_Square`) ; bloqueur ami → **scatter**.
- **Leçon clé** : C&C ne recompute jamais sur un moving-block — il **patiente**.
  Le jitter de l'ancien modèle TW venait du replan claims-aware à chaque tick,
  pas du principe d'occupation.

---

**Auteur** : agent Claude, rôle Architecte. Spec Phase 1 transit-vs-transit
actée avec l'utilisateur ; annexe = note d'exploration ayant motivé le choix.
Suites différées : voir [hors périmètre](#hors-perimetre-differe).
