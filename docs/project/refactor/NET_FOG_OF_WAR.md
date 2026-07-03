# Interest management réseau — visibilité par peer (moitié serveur du fog-of-war)

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§4.0 (nouveau), §4.1, §4.2, §6, §7**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : LIVRÉ — moitié SERVEUR (lot 2).** Interest management par peer dans
> `ServerReplication` (état par-peer `known`/`ghosted`/`pending_despawn`/`ghost_pos`),
> bi-rayon `C_Vision` (révélation client) / `C_Net_Vision` (interest serveur,
> range > Vision), distance Euclidienne au carré, `tick_interest()` avant
> `broadcast_snapshots()`, `build_snapshot_for(peer)` filtré `net_visible \ ghosted`,
> fantôme bâtiment (`is_ghostable` = présence `C_GridFootprint`), despawn qualifié
> `reason:u8` `FOG_EXIT`/`REMOVED` — cf. ARCHITECTURE.md §7.7/§10 et
> NETWORK_GECS.md §10.1. La **moitié CLIENT / rendu** (shroud tri-état, révélation,
> grisé des bâtiments) reste **à faire** : lot séparé `FOG_OF_WAR_CLIENT.md`.
> **Moitié SERVEUR / anti-triche** du fog-of-war. La **moitié CLIENT / rendu**
> (shroud tri-état, révélation, grisé des bâtiments) est un **lot séparé** :
> `FOG_OF_WAR_CLIENT.md`. Les deux sont **indépendants** une fois le **contrat
> d'intégration** fixé (§5) ; ce document livre les composants, l'interest
> management serveur et ce contrat — **pas** le rendu.
> Lot suivant `NET_OWNERSHIP_SESSION.md` (fournit l'ownership par peer dont dépend
> la visibilité). Remplit le seam `ServerReplication.build_snapshot_for(peer_id)`
> (SERVER_SKELETON §8/§13).

---

## 1. Objet

Un peer ne reçoit **que les données que sa faction est en droit de connaître**.
Aujourd'hui `build_snapshot_for(_peer_id)` ignore `_peer_id` et `register_entity`
broadcast l'`ENTITY_SPAWN` à **tous** → chaque client connaît toutes les entités.

Ce lot transforme la réplication en **interest management par peer** : le serveur
calcule à chaque tick de synchro (10 Hz) l'ensemble des entités dans le **rayon
réseau** de chaque peer, et pilote **spawn/despawn par peer** selon les transitions.
**Le client n'a aucune réplique de ce qui est hors de ce rayon** — la frontière
réseau est la frontière anti-triche.

**Ce lot ne fait pas le rendu du fog.** Il garantit *quelles données* arrivent au
client ; *ce que le joueur voit* (shroud, révélation progressive, fantômes grisés)
est le lot client (§5, `FOG_OF_WAR_CLIENT.md`).

---

## 2. Décisions actées (par l'utilisateur)

| # | Décision | Conséquence |
|---|---|---|
| D1 | **Vrai fog à marge bornée** | Aucune réplique au-delà du rayon réseau. La **marge** entre le rayon réseau et le rayon de vision joueur (§D2) est une **fuite bornée et assumée** (~1–2 cells / qq px, accordable) : un cheater lisant la RAM ne « voit » une unité que 1–2 cells avant de la voir légalement → gain quasi nul vs ses déplacements. |
| D2 | **Deux rayons découplés** | `C_Net_Vision` (interest **serveur**, le grand) découplé de `C_Vision` (révélation **client**, le petit). **Invariant `C_Net_Vision.range > C_Vision.range`.** Le grand pilote la réplication ; le petit pilote ce que le joueur voit (lot client). |
| D3 | **Fantôme « dernier vu » pour les bâtiments** | Une **unité** sortie du rayon réseau est despawnée. Un **bâtiment** déjà vu reste répliqué (fantôme, figé) ; détruit hors-vision → `ENTITY_DESPAWN` **différé au prochain regard** (F3 tranché). |
| D4 | **Distance Euclidienne (au carré), rayons en cells float, calcul en monde** | Disque (≠ carré Chebyshev), marge sub-cell accordable au pixel près. Test : `dist_world² ≤ (range_cells × CELL)²` — pas de `sqrt`. Autorat en cells (intuitif), précision en monde. |
| D5 | **Périmètre scindé** | Ce lot = réseau/serveur (interest + composants + contrat). Le **rendu FoW client** = lot séparé (`FOG_OF_WAR_CLIENT.md`). |

---

## 3. Modèle de visibilité réseau

### 3.1 Les deux rayons

```gdscript
class_name C_Vision
extends Component
## Rayon de RÉVÉLATION joueur (fog client), en cells (float). Ce que le JOUEUR voit.
## Consommé par le lot RENDU client (FOG_OF_WAR_CLIENT.md) — arrive gratuitement sur
## la réplique via define_components. NON utilisé par l'interest serveur.
@export var range_cells: float = 6.0

class_name C_Net_Vision
extends Component
## Rayon de RÉPLICATION réseau (interest management serveur), en cells (float).
## INVARIANT : range_cells > C_Vision.range_cells (marge bornée, fuite assumée D1).
## Frontière anti-triche : rien n'est répliqué au-delà.
@export var range_cells: float = 7.0
```

- Les deux sont des **stats de build** → posés via `define_components()` des
  entity-prefabs (unités, bâtiments, peons), pas par le factory runtime.
- Une entité **sans** `C_Net_Vision` ne révèle rien pour le réseau (elle peut être
  vue, pas voir) — ex. sources de ressource, projectiles.
- `C_Vision` est présent sur la réplique client (utile au lot rendu) ; le serveur ne
  s'en sert pas pour l'interest (il utilise `C_Net_Vision`).

### 3.2 Règle de visibilité réseau (par peer)

Une entité `E` est **dans le rayon réseau** d'un peer `P` ssi **l'une** de :

1. **Auto-vision** : `E` possédée par `P` (`CN_NetworkIdentity.peer_id == P`) — un peer reçoit toujours ses propres entités, sans condition de portée.
2. **Révélée** : il existe un viewer `V` possédé par `P`, portant `C_Net_Vision`, tel que `dist_world(V, E)² ≤ (V.C_Net_Vision.range_cells × CELL)²`.

`CELL` = taille de cell monde (cf. `MapManager` / `Constants`). Distance Euclidienne
au carré (pas de `sqrt`).

### 3.3 Entités « fantômables » (D3)

`is_ghostable(E)` = **bâtiment statique**. Implémentation : présence de
`C_GridFootprint` (empreinte multi-cell des bâtiments) — **à confirmer comme marqueur
de bâtiment au build** (alternative : tag dédié). Les unités (`C_GridSpot`) ne sont
pas fantômables.

### 3.4 État par peer (serveur, nouveau)

`ServerReplication` tient, **par peer** :

```
known:   Set<handle>   ## entités répliquées (ENTITY_SPAWN envoyé, pas encore despawn)
ghosted: Set<handle>   ## sous-ensemble de known : bâtiments hors-rayon conservés en fantôme
```

Invariant `ghosted ⊆ known`. Hors `known` ⇒ **aucune** réplique chez ce peer.

---

## 4. Boucle d'interest management (10 Hz)

Pilotée par l'accumulateur de synchro existant (`server_main.gd`). À chaque tick,
**par peer** `P` :

1. **Calculer `net_visible(P)`** = handles dans le rayon réseau de `P` (§3.2, Euclidien carré).
2. **Diff vs `known(P)`** :
   - `handle ∈ net_visible \ known` → **ENTITY_SPAWN** (reliable, position courante) ; `known += handle` ; si `∈ ghosted`, `ghosted −= handle` (le fantôme redevient live). **Côté client, un spawn (entrée d'intérêt ou réapparition d'un fantôme) est une discontinuité de position → arme `snap=true` sur `C_RenderInterp`** (`SYSTEM_GROUPS_CADENCE_RENDER §3.3`, F8) : pas de glissement depuis l'origine ni depuis l'ancienne position figée.
   - `handle ∈ known \ net_visible` :
     - `is_ghostable` → **pas de despawn** ; `ghosted += handle` (figé, plus de mise à jour).
     - sinon (unité) → **ENTITY_DESPAWN** `reason = FOG_EXIT` (reliable) ; `known −= handle`.
3. **STATE_SNAPSHOT** : positions des handles `∈ net_visible \ ghosted` uniquement. Unreliable.

### 4.0 Raison de despawn (qualification — anti-confusion mort / brouillard)

`ENTITY_DESPAWN` sert **deux causes distinctes** que le client doit pouvoir séparer (le FX
de mort ne doit pas jouer sur une simple sortie de vision). Le paquet porte donc un **motif**
(`reason: u8`, ajouté à `ENTITY_DESPAWN` — `SERVER_SKELETON §5/§8`, `p_entity_despawn.gd`) :

| `reason` | Émis quand | Action client |
|---|---|---|
| `FOG_EXIT` | l'entité quitte `net_visible(P)` (toujours vivante ailleurs) | retrait **silencieux** de la réplique ; aucun FX |
| `REMOVED` | l'entité est **retirée du World** (mort/destruction réelle) | retrait + **rejoue le FX de terminaison** si la réplique porte `C_TerminateAnimation` (via l'observer `C_Terminate`, qui tourne aussi sur la réplique — node FX détaché, cf. `FOG_OF_WAR_CLIENT`) |

> Le FX de mort **n'est pas** un état d'animation (`C_ResolvedAnim`/`Action`) : c'est un node
> décor détaché instancié par `TerminateAnimationObserver` sur ajout de `C_Terminate`
> (`ecs/observers/o_terminate_animation.gd`). Le répliquer = poser `C_Terminate` sur la réplique
> à la réception d'un despawn `REMOVED` (l'observer fait le reste). `FOG_EXIT` ne pose rien.

### 4.1 Lifecycle d'entité (modifié vs squelette)

- **`register_entity(E)`** : **alloue le handle seulement**, **plus de broadcast global**. La boucle §4 décide du spawn par peer. *(Le squelette broadcastait l'`ENTITY_SPAWN` à tous.)*
- **`unregister_entity(E)`** (retrait du World — destruction) : pour **chaque peer dont `known` contient le handle** (visible ou ghosted), **ENTITY_DESPAWN `reason = REMOVED`** (reliable, §4.0) ; purger `known`/`ghosted`. *(C'est la cause qui déclenche le FX de mort côté client ; à ne pas confondre avec le `FOG_EXIT` de la boucle §4.)*

### 4.2 Réconciliation du fantôme détruit — F3 tranché : différé

Un bâtiment fantômé détruit **n'est pas** despawné immédiatement chez le peer fantôme :
**despawn différé au prochain regard** (genre-correct — le joueur revoit l'emplacement
pour constater la destruction). Implémentation : garder le handle en `ghosted` **après
retrait du World**, marquer `pending_despawn` + retenir dernière position/footprint,
n'émettre l'`ENTITY_DESPAWN` (`reason = REMOVED`, §4.0 — le joueur revoit la destruction)
que quand `P` ramène un viewer en portée de la cell. *(Petit état résiduel serveur après
retrait du World — assumé.)*

### 4.3 Viewers & coût

Viewers de `P` = entités `with_all([C_Net_Vision, CN_NetworkIdentity])` possédées par
`P`. Coût naïf `O(viewers(P) × candidats)` par peer. **Acceptable v1 localhost** ;
seam d'accélération spatiale (index par cell / buckets) noté §9.

---

## 5. Contrat d'intégration avec le lot rendu client (`FOG_OF_WAR_CLIENT.md`)

Le découplage des deux lots tient à **ce contrat**. Le respecter des deux côtés rend
les deux features développables et validables séparément.

| Garantie côté SERVEUR (ce lot) | Attente côté CLIENT (lot rendu) |
|---|---|
| Réplique tout ce qui est dans `C_Net_Vision` (donc une **marge** au-delà de `C_Vision`). | **Cache** (ne rend pas) toute entité/cell hors de la `C_Vision` locale du joueur. Les pré-spawns de la marge tombent « sous » le shroud. |
| Protocole **position-only** ; **aucun flag `revealed`**. La révélation est **100 % client**. | Calcule sa FoW locale à partir des `C_Vision` de **ses propres unités** (présentes sur les répliques via `define_components`). |
| Garde les répliques de bâtiments **vus** même hors `C_Net_Vision` (fantôme). | Affiche les bâtiments explorés **grisés** (tier « exploré » du FoW tri-état). |

**Propriétés garanties par le contrat :**
- **Aucun flicker visuel** au bord `C_Vision` : la réplique reste vivante de part et d'autre (puisque `Net_Vision > Vision`) → la révélation/occultation est un pur travail client, sans spawn/despawn.
- **Pop-in masqué** : l'entité est pré-spawnée (marge) avant d'être révélée.
- **Churn réseau résiduel** au bord `C_Net_Vision` uniquement — **invisible au joueur** (sous shroud) ; pur sujet de bande passante (hystérèse temporelle au bord réseau = optimisation différée §9).

> **État intermédiaire (ce lot seul, sans le lot rendu)** : tant que le FoW client
> n'est pas livré, les entités de la marge sont **rendues normalement** (pas de shroud
> qui les cache) → la frontière est « dure » et visible. C'est **attendu** : ce lot
> livre la **frontière de données** (anti-triche), pas l'occultation visuelle. Validable
> par logs (les bons handles sont/ne sont pas répliqués), pas à l'œil.

---

## 6. Sites de code impactés (sans patcher)

| Fichier | Nature |
|---|---|
| `res://ecs/components/c_vision.gd` *(nouveau)* | `C_Vision.range_cells: float` (révélation client). |
| `res://ecs/components/c_net_vision.gd` *(nouveau)* | `C_Net_Vision.range_cells: float` (interest serveur, > Vision). |
| Entity-prefabs `res://ecs/entities/e_*.gd` | Ajouter `C_Vision` + `C_Net_Vision` (avec invariant `net > vision`) dans `define_components()`. |
| `res://net/server_replication.gd` | **Cœur du lot.** État par peer (`known`/`ghosted` + `pending_despawn`), `register_entity` → handle seul, `unregister_entity` → despawn ciblé, passe d'interest (`tick_interest()` / `update_interest_for(peer)`), `build_snapshot_for(peer)` → `net_visible \ ghosted`. |
| `res://net/server_main.gd` | Accumulateur 10 Hz : appeler la passe d'interest **avant** l'envoi des snapshots ; init/purge de l'état par-peer à la connexion/déconnexion (cohérent lot ownership). |
| `res://net/packets/p_entity_despawn.gd` | Ajout du champ **`reason: u8`** (`FOG_EXIT` / `REMOVED`, §4.0) ; encode/décode bornés. Met à jour `SERVER_SKELETON §5/§8` (catalogue `ENTITY_DESPAWN`). |
| `res://shared/ecs_helpers.gd` *(probable)* | `within_range_world(a, b, range_cells) -> bool` (carré, via `CELL`), `is_ghostable(entity) -> bool`. |
| `res://client/client_gateway.gd` | **Câblage léger ce lot** : sur `ENTITY_DESPAWN` `reason=REMOVED`, poser `C_Terminate` sur la réplique (déclenche l'observer FX) ; `FOG_EXIT` → retrait silencieux. Sur `ENTITY_SPAWN`, armer `snap=true` (`C_RenderInterp`, F8). L'occultation reste le **lot rendu**. |

> **Aucun `addons/**`.** Réutilise `CN_NetworkIdentity` (ownership).

---

## 7. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. `C_Vision` et `C_Net_Vision` existent ; unités et bâtiments les portent via `define_components()` avec **`net_vision.range_cells > vision.range_cells`** (inspection prefab).
3. Distance **Euclidienne au carré** (grep : pas de `sqrt` dans le test ; comparaison `d² ≤ r²`).
4. **Vrai fog à marge (anti-triche)** : une entité hors `C_Net_Vision` de tout viewer d'un peer **n'a aucune réplique** dans son World client (aucun handle enregistré). Critère central.
5. **Spawn/despawn par rayon réseau (unités)** : 1 serveur + 2 clients ; déplacer une unité de A dans/hors du `C_Net_Vision` d'un viewer de B déclenche `ENTITY_SPAWN`/`ENTITY_DESPAWN` ciblés vers B (logs), sans affecter A.
5b. **Raison de despawn (§4.0)** : une sortie de fog porte `reason=FOG_EXIT` (retrait silencieux, **aucun FX** chez B) ; une **mort** porte `reason=REMOVED` (B rejoue le FX de terminaison si la réplique a `C_TerminateAnimation`). Vérifiable par capture du `reason` + observation du FX.
6. **Auto-vision** : un peer reçoit toujours ses propres entités (jamais despawnées par le fog, seulement par destruction).
7. **Fantôme bâtiment (D3)** : un bâtiment de A vu une fois par B reste répliqué chez B après sortie du rayon (figé, plus de snapshot) ; aucune unité fantômée.
8. **Réconciliation différée (F3)** : un bâtiment fantômé détruit hors-vision est `ENTITY_DESPAWN`é chez B au prochain passage d'un viewer de B en portée de sa cell.
9. **Snapshot filtré** : le `STATE_SNAPSHOT` d'un peer ne contient que `net_visible \ ghosted`.
10. **Contrat (§5)** vérifiable côté serveur seul : protocole position-only (pas de flag `revealed` ajouté), répliques de bâtiments vus conservées hors-rayon.
11. `SPECS.md` : **non touché par ce lot** — la note fonctionnelle « ressenti joueur » est portée par le **lot rendu** `FOG_OF_WAR_CLIENT` (anti-doublon tranché, F7). Ce lot est infra pure.

> **Validation = manuelle/observationnelle par logs** (1 serveur + 2 clients ; quels handles sont répliqués/snapshotés). L'occultation à l'œil se validera avec le **lot rendu**. **Pas de `run_scene_headless`**.

---

## 8. Forks — état

| Fork | Statut |
|---|---|
| **F1 — Réplique de l'invisible** | **TRANCHÉ (D1)** : aucune réplique au-delà de `C_Net_Vision` ; marge bornée assumée. |
| **F2 — Source de vision** | **TRANCHÉ (D2)** : deux composants `C_Vision` (client) / `C_Net_Vision` (serveur). |
| **F3 — Despawn fantôme détruit** | **TRANCHÉ** : différé au prochain regard. |
| **F4 — Métrique de distance** | **TRANCHÉ (D4)** : Euclidienne au carré, rayons en cells float, calcul en monde. |
| **F5 — Note SPECS.md** | **TRANCHÉ : OUI** (§précision ci-dessous). |
| **F6 — Anti-flicker / révélation** | **RÉSOLU** : modèle bi-rayon (D2). Le flicker visuel est éliminé par construction (réplique stable au bord `C_Vision`) ; l'hystérèse temporelle au bord `C_Net_Vision` (bande passante) est **différée**. |
| **Predicat `is_ghostable`** | **À confirmer au build** : `C_GridFootprint` comme marqueur de bâtiment, ou tag dédié. |

**Précision SPECS.md (F5)** — note fonctionnelle à ajouter (≠ les autres lots réseau,
purement infra) : « En multijoueur, un joueur ne voit que les entités révélées par la
vision de ses unités et bâtiments ; un bâtiment déjà vu reste affiché en mémoire
(fantôme) jusqu'à un nouveau regard sur son emplacement. » À écrire avec le **lot rendu**
(c'est lui qui réalise le ressenti joueur) ou en fin de ce lot — **à confirmer** lequel
porte la note pour éviter un doublon.

---

## 9. Hors périmètre (conçu pour, non implémenté)

- **Rendu FoW client** (shroud tri-état, révélation, grisé fantômes) → **lot séparé** `FOG_OF_WAR_CLIENT.md`.
- Accélération spatiale du scan de visibilité (v1 = scan naïf).
- Hystérèse temporelle au bord `C_Net_Vision` (bande passante).
- Delta + ack des snapshots (orthogonal ; l'interest réduit déjà le volume).

---

## 10. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §7.7 / §10** : `build_snapshot_for(peer)` **filtré** par `C_Net_Vision` ; décrire les deux rayons (`C_Vision` client / `C_Net_Vision` serveur), l'état par-peer `known`/`ghosted`, le lifecycle spawn/despawn par rayon réseau. Retirer « non filtré en v1 ».
- **NETWORK_GECS.md §10.1** : le fog-of-war « non fourni par GECS Network » est réalisé par l'interest management maison par peer — acter.
- **SPECS.md** : note fonctionnelle (F5) — portée par ce lot **ou** le lot rendu (à trancher, anti-doublon).
- **Mémoire** : acter le modèle **bi-rayon** (`C_Vision` client / `C_Net_Vision` serveur, Euclidien, marge bornée) + la **scission** réseau/rendu et le **contrat §5**.
