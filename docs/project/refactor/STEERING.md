# Steering / évitement local en transit (B-EVO-6) — note d'exploration

> **Statut : note d'exploration (historique de motivation).** La direction est
> tranchée et spécifiée à part : voir [STEERING_SPEC.md](STEERING_SPEC.md)
> (Phase 1 transit-vs-transit). Ce document conserve la comparaison d'options
> qui a mené à cette décision.
> Objet : comparer les approches d'évitement local pour supprimer la
> **superposition des unités pendant le déplacement** (B-EVO-6), dans le cadre
> d'un steering qui **vit dans la simulation** (modifie réellement
> `C_Locatable.position`), pas une couche purement cosmétique côté rendu.
>
> Anchré sur l'état livré : modèle cell+spot, `arrival-grab`, A\* claims-unaware.
> Voisins : [design/MOVEMENT_PATHFINDING.md](../design/MOVEMENT_PATHFINDING.md),
> [design/SPATIAL_MODEL.md](../design/SPATIAL_MODEL.md),
> [design/SPATIAL_CLAIMS.md](../design/SPATIAL_CLAIMS.md),
> backlog [SPATIAL_MIGRATION_BACKLOG.md](SPATIAL_MIGRATION_BACKLOG.md) B-EVO-6.

---

## 1. Le problème, précisément

`MovementSystem` (`res://ecs/systems/s_movement.gd`) fait avancer chaque unité
le long de son `C_Path` cell par cell : en transit elle vise la **voie**
(`spot_world(cell, lane_slot)`), à l'arrivée elle saisit un spot
(`arrival-grab`). **Aucun claim de transit** : deux unités peuvent occuper la
même position en mouvement, elles **se traversent**. C'est un choix assumé — il
a **supprimé le jitter et la marche-arrière** de l'ancien modèle quinconce.

Conséquence visuelle : superposition pendant le déplacement, surtout en
recrutement en rafale et en ordre de groupe. B-EVO-6 veut la finition : un flux
fluide **sans** chevauchement, **sans** rapporter le jitter.

**Ce que B-EVO-6 n'est PAS** : le débordement directionnel « en queue » à
l'arrivée (look C&C) est **déjà livré** via `MapManager.overflow_cell()` +
`closest_free_spot()`. La note archivée `archive/CNC_DIRECTIONAL_BIAS.md` (le
« biais directionnel ») traitait ce sujet-là, sur l'ancien modèle quinconce —
elle est **périmée**. Steering = pendant le trajet ; biais directionnel = au
point d'arrivée. Sujets distincts.

## 2. La contrainte qui cadre tout (et qui est plus souple qu'il n'y paraît)

La cible est **auth-server à réplication d'état**, **pas du lockstep**
(`ARCHITECTURE.md §7.7` : en multi, le client n'a pas de sequencer ; le serveur
simule et broadcaste des snapshots, le client rend l'ECS répliqué). Donc :

- **Pas besoin de bit-déterminisme inter-machines** : un seul process (serveur)
  porte la sim autoritative. Du steering **continu / flottant est viable**
  côté sim. → « dans la simulation » **n'impose pas de rester en entier**.
- Ce qui reste exigé :
  1. **Reproductibilité de replay/debug** : itération à ordre stable (tri par
     `entity_id`), `delta` de sim fixe (10 Hz), **aucun `Math.random`** (déjà
     interdit dans les scripts), pas de dépendance à l'ordre de hash non trié.
  2. **Non-régression du jitter** : c'est *le* risque. Tout schéma qui crée une
     boucle de rétroaction avec le pathfinding ou les claims rerentre dans les
     pathologies que la migration a éliminées (cf. §5).
  3. **Représentabilité sur le wire (snapshot)** : un steering en sim rend les
     positions de transit **réellement libres** (sous-cellulaires, hors voie).
     Le modèle actuel évite ça (le wire passe par cell + `spot_id`, et
     `Vector2` est interdit sur le wire — `§1.3`). **C'est le vrai point dur**
     (cf. §6, question ouverte n°1).

> Cadencement : sim 10 Hz, rendu 60 Hz avec interpolation. Un steering calculé à
> 10 Hz est lissé par l'interpolation de rendu — pas de saccade visuelle à
> craindre de ce côté. Le steering s'insère dans le groupe `physics`.

## 3. Invariant de conception à tenir

> **Le steering perturbe la position, il n'a jamais autorité sur le chemin ni
> sur les claims.** Il ne modifie pas `current_index`, `lane_slot`,
> `arrival_spot_id`, ni aucun `claim_spot`. Il ne peut pas désactiver une cell
> ni replanifier. C'est une couche **par-dessus** `MovementSystem`, bornée, qui
> ne sait que « écarter un peu ». Cet isolement est ce qui empêche de recréer le
> couplage steering↔pathfinding qui produisait le jitter.

### 3.1 Modèle de « masse » : qui pousse qui

Le steering agit entre **toute paire d'unités proches**, et c'est d'abord un
problème **mouvement-contre-mouvement** — pas seulement mouvement-contre-arrêt.
Un modèle de masse uniforme couvre les deux cas proprement :

- **Transit ↔ transit** (cas premier) : les deux unités sont mobiles, **masse
  égale** → elles s'écartent **symétriquement**, chacune de la moitié du
  recouvrement. C'est ce qui sépare deux colonnes qui se croisent, un flux qui
  rattrape un autre, ou un groupe qui s'évase en marchant.
- **Transit ↔ posée** (cas dérivé) : l'unité posée (`C_GridSpot`, sans
  `C_Path`) est une **ancre de masse infinie** → elle ne bouge pas, seule la
  mobile s'écarte (du recouvrement entier). C'est ce qui fait « le flux contourne
  un amas au repos » — mais c'est un sous-cas du même mécanisme, pas une règle à
  part.
- **Posée ↔ posée** : ignoré (deux ancres, déjà sur des spots disjoints par
  `arrival-grab`).

Autrement dit : « est mobile » ⇒ poussable ; « est posée » ⇒ ancre. Le voisinage
considéré inclut **les deux** populations ; seule la masse diffère.

### 3.2 Destinations distinctes ≠ chemins distincts : trois lieux d'attaque

Piège conceptuel : les unités ont **déjà** des spots de destination distincts
(arrival-grab + moves dirigés). Cela résout la superposition **au repos** — pas
en transit. La superposition de transit est une propriété des **chemins** et des
**couloirs partagés**, pas des endpoints. Dans le modèle actuel : A\*
claims-unaware → suites de cells quasi identiques pour des destinations voisines ;
`lane_slot` figé = spot-index de la cell de départ, **non coordonné par cell** →
deux unités de même `lane_slot` visent le même point dans une cell traversée ;
fan-out seulement à la **dernière cell**. Elles *finissent* séparées, elles ne
*voyagent* pas séparées.

Le problème peut s'attaquer à **trois lieux** distincts :

| Lieu | Levier | Options |
|---|---|---|
| **L3 — endpoints** | spots de destination distincts | **acquis** (arrival-grab) — résout le repos uniquement |
| **L1 — calcul du chemin** | faire **diverger les chemins** (moins de cells partagées) | **C** (voies coordonnées par cell), A\* claims-aware en cascade (= ancien `LAZY_PATH`), flow-field |
| **L2 — runtime** | réagir à la proximité réelle pendant le pas | **D** (steering) / **F** (bump-and-wait) |

**L1 était l'ancien modèle TW** : `LAZY_PATH_INVALIDATION` (A\* claims-aware +
cascade D2 + tri distance D9) faisait diverger les chemins au calcul. Efficace en
terrain ouvert, mais (a) impuissant aux **limites physiques** (goulot 1 cell,
entonnoir devant la cible, flux croisés — *aucune divergence n'existe*), et (b)
la variante claims-aware ramène le **churn CPU** que la migration a retiré.
L'**Option C** est un L1 *cheap* (coordination de `lane_slot` par cell, discret,
déterministe, hors wire) qui n'a pas ce défaut.

**Conséquence de cadrage** : le design pertinent est **en couches**, pas un choix
unique. L3 (acquis) → **L1 cheap (C)** pour le gros de l'étalement → **L2 (D ou F)**
seulement pour le **résidu** que C ne peut pas écarter (goulots, entonnoirs, flux
croisés). Commencer par C résout la majorité de la superposition **sans rouvrir
ni le snapshot ni le churn**, et **reporte — voire rend optionnel** — le choix
D-vs-F (§9), désormais cantonné au seul résidu.

## 4. Options

### Option A — Séparation continue type boids (force, capée)

Nouveau système dans `physics`, **après** `MovementSystem`. Pour chaque unité en
transit : somme des vecteurs de répulsion des voisins dans un rayon R, appliquée
comme **déplacement borné** à `C_Locatable.position`. Le seek vers la voie reste
porté par `MovementSystem` (inchangé).

- **+** Séparation « vraie », fluide, bien comprise.
- **−** État de vélocité accumulé → risque d'**oscillation** ; tuning délicat
  (poids séparation vs progression) ; peut ralentir l'arrivée ; peut pousser sur
  une cell de footprint (→ clamp obligatoire). C'est l'option la plus proche de
  ce que la migration redoutait.
- Déterminisme : OK si voisins itérés en ordre trié et `delta` fixe.

### Option B — A\* sensible à l'occupation (coût de cell dynamique)

Les cells très fréquentées coûtent plus cher → les flux s'étalent sur des cells
parallèles. C'est l'« option intermédiaire » citée dans B-EVO-6.

- **+** Discret, déterministe, réutilise le pathfinding ; pas de force.
- **−** **Ne règle pas** le chevauchement *intra-flux* (deux unités même
  cell/voie se superposent toujours) — B-EVO-6 le dit explicitement. Surtout :
  **réintroduit le A\* claims-aware** que la migration a justement retiré (le
  churn de toggle/replan était la cause du jitter). **Revient sur une décision
  livrée** → déconseillé comme solution de B-EVO-6 (éventuellement utile
  séparément pour le contournement d'amas au repos, pas pour le steering).

### Option C — Voies multiples intra-cell (spreading discret déterministe)

Aujourd'hui `lane_slot` est **un** offset fixe pour tout le trajet. Variante :
quand plusieurs unités traversent la même cell, leur affecter des `slot`
différents (réutilise les 5 spots comme **voies de transit**).

- **+** Déterministe, entier, dans la discipline cell+spot, **zéro boucle de
  force**, snapshot-compatible (reste adressable en `spot_id`/cell).
- **−** Granularité grossière (5 voies/cell) ; ne sépare pas deux unités
  *entre* deux waypoints ; l'affectation de voie demande un compteur transitoire
  par cell (à garder **soft** — surtout pas un hard-claim, sous peine de
  réintroduire la contention).

### Option D — Passe de relaxation positionnelle (PBD, sans vélocité) — *recommandée*

Après que `MovementSystem` a bougé tout le monde, une **passe de contrainte** :
pour chaque paire d'unités en transit dont la distance < `min_sep`, les écarter
symétriquement de la moitié du recouvrement. 1–2 itérations. C'est de la
*position-based dynamics* : **pas d'état de vélocité**, donc **pas d'oscillation
ni de momentum**. Les unités posées sont des **ancres fixes** (poussent sans
être poussées).

- **+** Stable par construction (le défaut #1 — le jitter — vient de la
  vélocité ; ici il n'y en a pas). Découplée du pathfinding et des claims
  (pure contrainte a posteriori). Traite gratuitement « le flux contourne les
  amas au repos » (ancres). Correction **bornée par tick** → prévisible.
  Déterministe si paires itérées en ordre stable.
- **−** Voisinage en O(n²) naïf → besoin d'un **index spatial par tick** (§6).
  Peut pousser sur une cell invalide → **clamp** sur cell habitable. Sépare
  moins « anticipativement » qu'un boids (réactif, pas prédictif) — acceptable
  pour de l'infanterie lente.

### Option F — Modèle C&C fidèle : occupation de transit + bump-and-wait *(à part du steering)*

Ce que fait **réellement** C&C TD (cf. §10) : aucun steering. La non-superposition
vient de l'**occupation de cell** (bitfield `Occupy{Center,NW,NE,SW,SE}` =
nos 5 spots, + `Overlapper[3]` pour les unités qui chevauchent en transit) et
d'un protocole **bump-and-wait** :

- la cell de destination est **réservée** pendant le trajet (`Overrun_Square`),
  le milieu de trajet est marqué (`Mark_Track`) ;
- cell suivante bloquée par une unité mobile (`MOVE_MOVING_BLOCK`) →
  `Stop_Driver()`, **on conserve le chemin** et on **réessaie au tick suivant**
  (compteur `TryTryAgain = PATH_RETRY`, abandon après épuisement) ;
- recalcul **seulement** après `PathDelay.Expired()` — **jamais** sur un simple
  contact ;
- bloqueur ami immobile → on lui ordonne de **scatter**.

- **+** **Fidèle au look 1995** (le north star du projet) ; réutilise le bitfield
  de spots déjà en place ; pas de position sous-cellulaire libre → **reste
  adressable cell+spot, snapshot-compatible sans rien inventer** (lève le point
  dur §6.1).
- **−** C'est **le modèle claims-aware que la migration a abandonné** pour cause
  de jitter. **MAIS** : l'anti-jitter de C&C tient à une distinction que
  l'ancienne implémentation TW a vraisemblablement écrasée — *blocage transitoire
  → attendre & réessayer le MÊME chemin* (pas de replan) ; *blocage persistant →
  recompute, mais seulement après délai*. Le jitter de l'ancien modèle venait
  probablement du **churn de replan à chaque tick**, pas du bump-and-wait.
- **Sépare aussi le mouvement-contre-mouvement** : deux unités qui visent la même
  cell suivante → l'une réserve, l'autre patiente/contourne. Pas de poussée
  continue.

> **F n'est pas un steering** : c'est l'alternative *« et si on faisait comme
> C&C plutôt que d'ajouter une couche moderne ? »*. À mettre en regard de D.
> Le vrai choix de fond est **F (grille fidèle, discret) vs D (steering moderne,
> continu)** — voir §7.

### Option E — Hybride C + D

Spreading de voies discret (C, autoritatif/entier, gros de l'étalement) +
relaxation continue bornée (D) pour le résidu intra-voie. Plus de pièces, mais
chaque couche reste simple et la part « entière » domine.

## 5. Pourquoi le jitter est le juge de paix

La migration cell+spot a acheté sa fluidité en **supprimant toute interaction
inter-unités pendant le transit**. Réintroduire cette interaction est
exactement ce que B-EVO-6 demande — donc le critère de réussite n'est pas
« est-ce que ça sépare » mais « est-ce que ça sépare **sans** rapporter
l'oscillation / la marche-arrière / le thrashing de chemin ».

Classement par **risque de jitter** (croissant) : **D (PBD) < C (voies) < A
(boids) ≪ B (A\* claims-aware)**. C'est la raison principale pour laquelle je
place **D** (et secondairement C) devant A et B.

### 5.1 Le cas dur : mouvement-contre-mouvement

Mouvement-contre-arrêt est facile (une ancre, une mobile, ça converge). Le cas
qui fait mal est **deux flux mobiles qui interagissent** :

- **Flux croisés / tête-à-tête** : deux unités qui se poussent mutuellement
  alors qu'elles sont chacune tirées vers leur voie peuvent **ping-ponger** d'un
  tick à l'autre. La PBD aide (pas de vélocité accumulée → l'écart ne
  s'auto-entretient pas après disparition du recouvrement), mais ne garantit pas
  l'absence d'oscillation tant que les voies cibles restent en conflit.
- **Atténuation directionnelle** : pousser **perpendiculairement** à l'axe de
  marche (et non radialement) réduit le ping-pong frontal — l'unité « glisse »
  de côté au lieu de reculer. À considérer comme raffinement de D.
- **Limite assumée** : le **deadlock de deux flux denses opposés dans un goulot**
  reste un problème dur. RVO/ORCA (cap-anticipation) le gère mieux que la PBD,
  mais au prix exact qu'on cherche à éviter (vélocité, tuning, déterminisme plus
  lourd). Décision de cadrage à prendre : **accepter une dégradation gracieuse**
  (les flux ralentissent et se faufilent, sans blocage dur) plutôt que viser
  l'évitement optimal. À valider — c'est un choix de design, pas un détail
  d'implémentation.

## 6. Questions ouvertes (à trancher avant toute spec)

1. **Représentation snapshot des positions de transit** *(bloquant réseau)*.
   Le steering rend les positions sous-cellulaires libres. Comment le serveur
   les réplique-t-il, sachant que `Vector2` est interdit sur le wire et que le
   modèle actuel transmet cell + `spot_id` ? Options : (a) quantifier la
   position en (cell, slot, sous-offset compressé) ; (b) assumer un canal
   snapshot distinct du canal Intent, où des positions quantifiées entières
   sont permises (le `spot_id` y est déjà admis — `§1.3`) ; (c) ne pas
   répliquer le steering du tout et le recalculer côté client comme **pure
   cosmétique de rendu** — mais ça contredit le choix « dans la simulation ».
   → **À clarifier en premier**, ça peut requalifier tout le reste.

2. **Index de voisinage**. Les unités en transit ne claim pas → pas d'index
   existant. Construire un **hash spatial par tick** (bucket par
   `world_to_cell`, balayage 8-voisins). Où vit-il : nouveau helper partagé, ou
   extension de `MapManagerCore` ? Coût négligeable si borné au voisinage.

3. **Place dans le tick**. `MovementSystem` tourne `Runs.Before BehaviourSystem`
   pour que portée/arrêt opèrent sur la position fraîche. Une passe de steering
   **après** `MovementSystem` et **avant** `BehaviourSystem` décale la position
   que `BehaviourSystem` lit pour les décisions de portée → à valider (ou placer
   le steering en toute fin de `physics`, en acceptant un tick de retard sur la
   perception).

4. **Rayon / distance de séparation**. `C_Movable` n'a pas de rayon
   (`speed`, `is_vehicle` seulement). Ajouter `radius`/`min_sep` sur `C_Movable`
   ou une constante globale ? Les **véhicules** (`is_vehicle`, claim de cell
   entière) sont probablement hors steering (ils occupent déjà la cell).

5. **Périmètre d'application**. Steering sur le transit libre uniquement, ou
   aussi sur les **moves dirigés** (combat/gather/recrutement, qui visent un
   `target_spot_id` déjà claim et distinct) ? A priori transit libre seulement —
   les approches dirigées ont déjà des spots disjoints.

6. **Atténuation à l'arrivée**. La séparation doit **décroître vers 0** près du
   spot d'arrivée, sinon elle empêche l'unité de se poser proprement sur son
   spot (et rerentre en conflit avec `arrival-grab`).

## 7. Recommandation

Le fork est philosophique, pas algorithmique :

- **Voie D — steering moderne (continu, additif).** Perturbe la position
  par-dessus l'arrival-grab existant. **Préserve la convergence garantie** de la
  migration ; coûte la complexité snapshot (§6.1) et porte le risque
  d'oscillation mouvement-contre-mouvement (§5.1).
- **Voie F — grille C&C fidèle (discret).** Occupation de transit +
  bump-and-wait. Snapshot-compatible *sans rien inventer*, look 1995 — **mais**
  ré-importe la classe **deadlock/freeze** que la migration a supprimée, gérée à
  la C&C (retry borné → **abandon** + scatter) → **convergence non garantie**.

**Recommandation (instruite par §9 et §3.2) : en couches, pas un choix unique.**

1. **L1 cheap d'abord = Option C** (coordonner les `lane_slot` par cell). Gros de
   l'étalement, discret, déterministe, **ne touche ni le snapshot ni le churn**.
   Premier pas à meilleur rapport gain/risque ; suffit probablement en terrain
   ouvert.
2. **L2 pour le résidu seulement** (goulots, entonnoirs, flux croisés que C ne
   peut écarter). C'est *là* seulement que tranche le dilemme :
   - **D** (steering additif) — *défaut* : préserve la convergence garantie de la
     migration ; porter le `Overlapper` de C&C comme **index de voisinage en
     lecture seule** (répond à §6.2), jamais comme bloqueur.
   - **F** — *seulement si* tu veux le **game-feel C&C** (bousculade, scatter,
     abandon/re-ordre) ; son vrai gain est la simplicité snapshot, pas
     l'anti-jitter. Décision de game-feel.

Commencer par C peut **rendre D/F optionnels** si le résidu s'avère négligeable
en jeu — à mesurer avant de s'engager sur une couche L2.

- **Préalable** : trancher le **snapshot (§6.1)** pour D ; l'index `Overlapper`
  ne touche pas le wire.
- **Garde-fous D** : invariant §3 (pas d'autorité sur chemin/claims), ancres =
  unités posées, atténuation à l'arrivée, clamp sur cell habitable, ordre stable.
- **Garde-fou F** (si retenu) : ne **jamais** recomputer sur un moving-block
  (transitoire → attendre/retry même chemin ; persistant → replan après délai) —
  c'est l'écueil exact de l'ancien modèle TW.

## 8. Pointeurs

- `res://ecs/systems/s_movement.gd` — point d'intégration (`_step_toward`,
  phases transit/arrivée).
- `res://ecs/components/c_movable.gd`, `c_path.gd`, `c_grid_spot.gd`.
- `res://map/map_manager.gd` / `map_manager_core.gd` — index d'occupation,
  `world_to_cell`, candidats hôtes d'un index de voisinage transit.
- `MOVEMENT_PATHFINDING.md` §« Évolutions futures » (renvoie ici),
  `SPATIAL_MIGRATION_BACKLOG.md` B-EVO-6.
- Périmé / historique : `archive/CNC_DIRECTIONAL_BIAS.md` (biais directionnel à
  l'arrivée, ancien modèle quinconce).

## 9. Confrontation C&C ↔ historique TW : verdict sur l'hypothèse

L'hypothèse de départ (« le jitter venait du churn de replan, pas du bump-and-wait »)
se vérifie en partie seulement, à la lecture des notes d'archive TW
(`DROP_TRANSIT_CLAIMS_EXPERIMENT.md`, `LAZY_PATH_INVALIDATION.md`). Arc réel :

1. **Modèle initial (quinconce + claims de transit)** : au repos, claim du node
   de présence ; en transit, `_try_claim_next` **claim le next-step** et libère
   le précédent. C'est **exactement** l'`Overlapper`/réservation de C&C.
2. **Pathologies observées** (`LAZY_PATH §1.1`) : (1) **cluster bloqué** —
   destinations mutuellement claim, cycle d'attente, *aucun mouvement* ; (2)
   **file indienne qui se fige** — les premiers arrivés claim leurs cells de
   destination, qui bloquent le passage des suivants.
3. **`LAZY_PATH_INVALIDATION` (V1→V1.2)** : *tentative de correction dans le
   modèle claims-aware* — A\* claims-aware + **replan paresseux** quand bloqué
   (`REPLAN_BUDGET`) + tri par distance. C'est **ce replan qui a produit le
   churn CPU**.
4. **`DROP_TRANSIT_CLAIMS_EXPERIMENT`** : isole la variable — on **retire les
   claims de transit** (claim uniquement sur la destination). Attendu : plus de
   file indienne, plus de cascade de replans, superposition en transit assumée.
5. **Migration cell+spot** : généralise ce choix (A\* claims-unaware,
   arrival-grab, zéro claim de transit) → jitter **éliminé**.

**Verdict en deux temps :**

- ✅ **Le churn CPU venait bien du replan** (mécanisme `LAZY_PATH`). C&C ne
  recompute jamais sur un moving-block → ce churn-là, F l'évite par construction.
- ❌ **Mais le *freeze*/deadlock ne venait PAS du replan** — il venait des
  **claims eux-mêmes** (cycles d'attente mutuels + destinations qui bloquent les
  suivants). Le replan était la *tentative de fix*, pas la cause. C&C ne
  *résout* pas ce deadlock : il le **tolère** via `TryTryAgain` (retry borné →
  **abandon** + son « scold ») et **scatter** du bloqueur ami. Convergence non
  garantie : on re-ordonne l'unité.

**Conséquence pour F.** F ne ressuscite pas le churn (bien), mais **ré-importe la
classe deadlock/freeze** que la migration a précisément supprimée. F ne la
neutralise qu'à la manière C&C : bump → wait → retry → **abandon** + scatter.
C'est un **feel** (unités qui se bousculent, patientent, parfois renoncent et
demandent un re-ordre), pas une convergence lisse garantie. La migration a fait
le **choix inverse en connaissance de cause** : accepter la superposition en
transit *pour* garantir la convergence.

**Donc F n'est pas le « retour gratuit à C&C » que je laissais entendre.** C'est
un **changement de philosophie de mouvement** : retrouver l'authenticité C&C
(zéro superposition, look 1995, snapshot simple) **au prix** de re-accepter le
bump/abandon/scatter et l'absence de convergence garantie.

**La bonne pièce de C&C à porter dans D.** Le `Overlapper[3]` de C&C — registre
*léger* d'occupation de transit par cell — est exactement l'**index de voisinage**
qui manque à D (question §6.2). On peut le porter **comme index de séparation
(lecture), jamais comme bloqueur de mouvement ni déclencheur de replan**. On
récupère ainsi le bon de C&C (occupation cheap, cell-bucketée) sans son mauvais
(deadlock, abandon). C'est la synthèse propre. **Reco finale : voir §7.**

## 10. Référence : ce que fait réellement C&C Tiberian Dawn

Source : `CnC_Remastered_Collection/TIBERIANDAWN` (`FINDPATH.CPP`, `FOOT.CPP`,
`DRIVE.CPP`, `CELL.H`). Lecture faite via le code source publié — détails de
constantes à reconfirmer en lecture directe avant toute implémentation.

- **Pathfinding 1995 = crawler directionnel + suivi de contour** (`Find_Path`,
  `Follow_Edge` horaire/anti-horaire), bitfields `Overlap` anti-backtrack.
  **Pas de l'A\*** : `Find_Better_Path` (A\*) a été **ajouté par le remaster**.
- **Occupation de cell** (`CellClass`) : bitfield
  `Occupy{Center,NW,NE,SW,SE,Vehicle,Building}` = **nos 5 spots + flag véhicule**.
  + `OccupierPtr` (1 occupant) **+ `Overlapper[3]`** (jusqu'à 3 unités qui
  chevauchent la cell *pendant un déplacement*). Notre modèle cell+spot en est
  un port ; on a **abandonné l'équivalent `Overlapper`** (claims de transit).
- **Évitement = grille, jamais steering.** Aucun boids/RVO/force/position
  sous-cellulaire continue.
- **Bump-and-wait runtime** (`DRIVE.CPP`) : cell suivante `MOVE_MOVING_BLOCK` →
  `Stop_Driver()`, **chemin conservé**, retry au tick suivant ; compteur
  `TryTryAgain = PATH_RETRY` ; recalcul **seulement** après `PathDelay.Expired()`.
  Cell de destination réservée en transit (`Overrun_Square`), milieu de trajet
  marqué (`Mark_Track`). Bloqueur ami → ordre de **scatter** (`Incoming` +
  `IsScatter`).
- **Coût pathfinding** : unité mobile = `MOVE_MOVING_BLOCK`, **traversable mais
  cher** (pénalité ×3 environ) — pas un mur. Le moteur préfère contourner mais
  peut traverser un flux.
- **Leçon clé pour TW** : C&C ne recompute jamais sur un moving-block — il
  **patiente**. Le jitter de l'ancien modèle TW venait probablement du
  **replan claims-aware à chaque tick**, pas du principe d'occupation.

## 11. Piste convergente (exploration en cours) : modèle réserve/occupe à deux états

> **⚠️ Correctif — voir [STEERING_SPEC.md](STEERING_SPEC.md) (spec actée).**
> Cette section a fondé la décision mais comporte deux imprécisions désormais
> tranchées :
> 1. **Granularité.** « ≈ 1 spot » ≠ « ≈ 1 unité par cell » (ligne du gate,
>    plus bas). L'atome d'occupation est le **spot** : jusqu'à **5 unités par
>    cell** (infanterie), cell entière pour les véhicules. La cible de densité
>    actée est **1 unité / slot**.
> 2. **« Réservé soft » et « relâche tôt ».** La réservation de transit retenue
>    est **dure et exclusive** (un seul détenteur), pas soft/pipelinable. Et
>    « relâcher tôt » n'implique le régime *pipeliné* (3e état, érosion snapshot)
>    **que** combiné à *expiry + plusieurs détenteurs par slot* — ce que la spec
>    n'a pas. La variante actée (réservation dure sans expiration, où l'unité
>    bascule sa réservation vers le **slot cible** dès le départ du pas et
>    relâche l'origine dans la même transaction) garde l'invariant « un seul
>    slot détenu à tout instant » → **atomique et snapshot-pure**. Voir
>    [STEERING_SPEC.md §3](STEERING_SPEC.md).

Issue de l'échange utilisateur. **Candidat le plus prometteur** : discret,
snapshot-friendly, aligné C&C, sans churn ni oscillation. À formaliser en spec si
retenu.

- **Deux états de spot** (= `Occupier` vs `Overlapper[3]` de C&C) :
  - **Occupé** : une unité y est posée *ou arrêtée* → exclusif, **dur**. On n'y
    entre jamais.
  - **Réservé (transit)** : marqueur « je passe / je vais ici » → **soft**,
    plusieurs unités peuvent pipeliner.
- **Correctness = le flip d'état, pas une inférence temporelle.** Une unité qui
  s'arrête *pour n'importe quelle raison* flippe son spot Réservé→Occupé. Le
  suiveur lit cet état à chaque tick (il évalue déjà « puis-je avancer ? ») →
  s'arrête net derrière, **zéro télescopage**. Reprise → Occupé→Réservé.
- **Tightness = headway/following derrière un leader en mouvement** (réservé). Le
  proxy temporel *cheap* devient **sûr** ici : son seul mode d'échec (leader
  stallé non détecté) est précisément capté par le flip Occupé. Reste à choisir
  proxy-temps (tick-based) vs gap réel (following 1D) pour la distance de suite.
- **Distinguer DÉCISION et OCCUPATION.** Le « pas atomique » ne vaut **que pour
  l'occupation** : une unité ne devient *Occupée/posée* que **sur un spot**,
  jamais à mi-arête. Il ne contraint **pas** le moment des **décisions** (un
  premier jet « toutes décisions aux frontières de spot » était trop fort) :
  - **Override d'ordre mid-arête** : appliqué **immédiatement**. L'unité reste en
    transit (Réservé) — relâche son spot réservé, re-path depuis sa position
    monde, pivote — **jamais Occupée entre deux spots**. L'invariant tient.
  - **Réaction à l'attaque** : *différable* à la prochaine frontière de spot
    (choix **par type de décision**, à acter en SPECS ; C&C *scatter*). Latence
    ≤ un pas.
- **La limite réelle — blocage mid-arête (Cas 2).** Si une réservation expire / le
  spot cible devient Occupé **pendant** un pas, le suiveur ne peut ni finir
  (superposition) ni toujours reculer (le spot de queue peut être pris) → il doit
  **s'immobiliser entre deux spots**. Ça **casse** « Occupé seulement sur un
  spot » : il faut un **3e état transitoire « arrêté en transit »** (inter-spot,
  immobile) que la proximité doit respecter **par position**, pas par claim.
- **Compromis de fond : densité ⟺ arrêt-propre (même pièce).** Le mécanisme qui
  donne la densité (relâcher le spot de queue tôt, pipeliner, expirer) est
  *exactement* celui qui crée le blocage mid-arête.
  - **Conservateur** (garder le spot de queue jusqu'à sécuriser le suivant) →
    atomique, zéro surprise, **mais espacement ≥ 1 spot** (sur-séparation revient).
  - **Pipeliné** (relâche tôt + headway/expiry) → **dense**, **mais** impose le 3e
    état + proximité par position. La règle atomique ne tient **que** dans le
    régime conservateur.
  - **Effet snapshot** : un arrêt inter-spot dé-quantifie la position → érode la
    simplicité snapshot, sauf à quantifier l'arrêt (sous-point d'arête) ou reculer
    au spot (= backtrack/jitter, à éviter). Le prix discret de la densité.
- **Complexité résiduelle (modeste)** : flip d'état dans `MovementSystem` avec
  **ordre intra-tick** soigné (traiter les arrivées-sur-spot **avant** les
  avancées qui en dépendent) ; pipelining = une forme d'awareness inter-unités ;
  **flux croisés** (même spot, même tick, chemins différents) = tiebreak
  déterministe — l'engagement vers un spot est **exclusif le temps du pas**, le
  perdant re-décide à sa frontière (attend ou overflow).
- **Position vs loci** : c'est un **L2 discret** (réagit au runtime via état de
  spot) qui, combiné à L3 (endpoints) et éventuellement L1-a (coût mou statique),
  pourrait suffire **sans steering 2D ni position sous-cellulaire libre** — le
  point dur snapshot (§6.1) **ne se pose pas dans le régime conservateur** (il
  réapparaît dans le régime pipeliné, cf. l'arrêt inter-spot ci-dessus).

- **▶ DÉCISION GATING (à trancher en premier, avant toute spec).** Tout se réduit
  à un curseur **conservateur ↔ pipeliné**, et le gate est une question de
  **game-feel observable** : *une colonne espacée d'≈ 1 spot (≈ 1 unité par cell,
  très C&C) est-elle visuellement suffisante ?*
  - **Oui** → régime **conservateur** : tout reste discret, atomique,
    snapshot-pur ; le 3e état et la proximité-par-position deviennent **inutiles**.
    B-EVO-6 se résout simplement.
  - **Non (colonnes plus denses voulues)** → régime **pipeliné** : il faut
    concevoir le 3e état « arrêté en transit », la proximité par position
    (following 1D) et la quantification de l'arrêt inter-spot.
  - Trancher ce gate **rend potentiellement le régime pipeliné entièrement
    inutile** → à observer en jeu (et vs la référence C&C) avant d'investir.

---

**Auteur** : agent Claude, rôle Architecte. DRAFT — approche en couches retenue
(§7) : Option C (L1) d'abord, D/F (L2) pour le résidu seulement. Le choix
game-feel D-vs-F (§9) et le snapshot (§6.1) ne se posent qu'au stade L2.
