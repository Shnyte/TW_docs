# Snapshots delta + ack — réplication d'état incrémentale

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **chapeau, §4.3, §4.6**. Détail dans `NET_SPECS_REVIEW.md §8`.
>
> **⟳ Évolution 2026-06-18 (démarrage lot 3).** Décision wire : le resync (§4.5) est porté par un
> **flag `resync:u8` dans le header v2** (§5), pas par un type de paquet dédié ni l'inférence du
> canal. Sections modifiées : **§5, §4.5, §4.6**.

> **Statut : LIVRÉ (lot 3, 2026-06-19).** Validé : audit code + `refs_validate_project`=0
> + observation runtime (delta effectif, mouvement lisse, robustesse à la perte à 60 % de
> drop avec auto-réparation, resync de secours). Sites : `p_state_snapshot.gd` (format v2),
> `p_ack.gd` (nouveau), `server_replication.gd` (ring/last_values/peer_acked/resync),
> `server_main.gd` (route `ACK`), `client_gateway.gd` (application + ack), `net_packet.gd`
> (type `ACK`), `constants.gd` (RING_LEN/RESYNC_THRESHOLD). **Note connue** : sur lien
> totalement inactif, ENet cesse de délivrer les acks unreliable → resync reliable
> périodique (inoffensif, unités immobiles ; optimisation future = ack idle reliable).
> Optimisation du canal `STATE_SNAPSHOT` (10 Hz, unreliable). **Préalable dur :
> `NET_FOG_OF_WAR.md`** (fog avant delta — décision d'ordre actée) : ce lot consomme
> l'état par-peer `known(P)` posé par le fog (§4.2). *Complémentarité conceptuelle*
> (mécanismes orthogonaux) : l'interest réduit *quelles* entités sont dans le scope d'un
> peer ; le delta réduit le *coût par tick* de celles qui y sont mais sont inactives —
> mais l'implémentation **dépend** de `known(P)`, **pas de mode dégradé** `known(P) = tout`.
> Préalables livrés : squelette M0–M2.

---

## 1. Objet

Aujourd'hui chaque `STATE_SNAPSHOT` est **complet** : à chaque tick, *toutes* les
entités visibles re-transmettent leur position (`handle + x + y`), même immobiles. Le
coût suit le nombre d'entités visibles, pas l'activité réelle (une armée à l'arrêt, des
bâtiments, se re-paient 10×/s pour rien).

Ce lot passe à une **réplication incrémentale** : n'envoyer à chaque peer que les
**champs qui ont changé depuis le dernier état qu'il a acquitté** (delta), avec un
mécanisme d'**ack** garantissant la robustesse à la perte sur le canal unreliable.

---

## 2. Décisions actées

| # | Décision |
|---|---|
| D1 | **Delta = valeurs absolues courantes des champs changés** (jamais un diff-de-diff). Un seul paquet récent se suffit ; aucune dépendance à la réception des paquets intermédiaires. |
| D2 | **Robustesse à la perte par ack par peer** : la « baseline » d'un peer n'avance qu'à l'ack ; un paquet perdu re-rentre dans le delta suivant (auto-réparation). |
| D3 | **Détection de changement = ring de changesets globaux par tick + pointeur `acked_tick` par peer** (§4). Pas de liste mutable par client, pas de copie de baseline par peer. |
| D4 | **Encodage par-champ (bitmask)** remplaçant le format positionnel fixe `handle+x+y`. Extensible (prépare le lot « contenu de snapshot étendu »). |
| D5 | **Fallback resync complet reliable** quand un peer n'a pas acquitté depuis `RESYNC_THRESHOLD` ticks (dépassement de la fenêtre du ring). Seuil `> RTT-en-ticks + marge`. |

---

## 3. Le piège évité (justification du modèle D3)

Le modèle naïf « liste de modifs par client, **coalescée** par entité, **vidée à
l'ack** » contient une **désync silencieuse** :

- Tick 10 : E modifiée → pending(P) = `{E: v10}`, envoyé.
- Tick 11 : pas d'ack → E re-modifiée → pending(P) coalescé = `{E: v11}`, envoyé.
- L'ack **du tick 10** arrive → « vider la liste » efface `{E: v11}`, **jamais
  acquittée** → E reste à v10 chez P jusqu'à son prochain mouvement.

La coalescence (souhaitable) rend le « vider en bloc » faux : à l'ack, la liste mélange
des entrées acquittées-inchangées (effaçables) et des entrées **plus récentes que
l'ack** (à garder). Le **ring + pointeur d'ack** (§4) rend ce piège *structurellement
impossible* : on ne mute jamais le passé, on ne fait qu'avancer un pointeur.

---

## 4. Modèle — ring de changesets + pointeur d'ack

### 4.1 Structures (côté serveur, dans `ServerReplication`)

```
changeset_ring : RingBuffer<tick → Set<handle>>   ## global ; handles dont un champ répliqué a changé à ce tick
                                                  ## longueur RING_LEN (≈ RESYNC_THRESHOLD)
last_values    : Dictionary<handle → valeurs>     ## cache global pour DÉTECTER le changement (§4.3)
peer_acked     : Dictionary<peer_id → int>        ## dernier tick de snapshot acquitté par ce peer
```

Aucune copie de baseline par peer ; aucun état par-entité-par-peer. État par peer = **un
entier** (`acked_tick`). `known(P)` est déjà tenu par le lot fog.

### 4.2 Construction du delta pour un peer P (au tick de synchro `T`)

```
gap      = ⋃_{t ∈ ]peer_acked[P] .. T]} changeset_ring[t]    ## handles changés depuis l'ack de P
to_send  = gap ∩ known(P)                                    ## ∩ ce que P a le droit de voir (fog)
→ pour chaque handle de to_send : émettre {handle, bitmask champs changés, valeurs COURANTES}
```

- **Coalescence implicite** : l'union d'ensembles dédoublonne → une entrée par entité,
  valeur lue **en courant** au moment du send (jamais périmée).
- **Effacement sélectif gratuit** : un handle changé au tick 11 (> ack de P) reste dans
  `gap` même si P a acquitté le tick 10 → le piège §3 n'existe pas.
- **Redondance bornée = tolérance à la perte** : tant que P n'a pas acquitté, une entité
  changée est re-envoyée chaque tick (≈ RTT fois) → plusieurs chances de passer sur
  l'unreliable, sans blocage reliable. Dès l'ack, elle quitte `gap`.

### 4.3 Détection du changement (peuplement de `changeset_ring[T]`)

**Une fois par tick, globalement** (pas par peer) :

```
pour chaque handle de registry.handles() :
    v = valeurs répliquées courantes de l'entité (v1 : C_Locatable.position quantifiée)
    si v != last_values[handle] :
        changeset_ring[T].add(handle)
        last_values[handle] = v
```

- **Défaut : détection par COMPARAISON** contre `last_values` — **zéro intrusion dans la
  sim** (cohérent « logique ECS indépendante du réseau », ARCHITECTURE). Coût
  `O(N_réseau)` **une fois** par tick (pas par peer).
- **Seed à l'enregistrement** : `register_entity` initialise `last_values[handle]` à la
  **valeur courante de l'entité** au moment de l'allocation du handle (sinon faux « changé »
  au 1er tick). *Décorrélé de l'émission `ENTITY_SPAWN`* : sous fog (`NET_FOG_OF_WAR §4.1`),
  `register_entity` n'émet **plus** de spawn global — le spawn devient par-peer et différé,
  tandis que `last_values` est **global** (détection une fois par tick). Le seed lit donc la
  valeur courante, pas « la valeur du `ENTITY_SPAWN` ». **Purge au despawn** (`unregister`).
- **Fork (§8-F1)** : si `N_réseau` devient gros et majoritairement statique, remplacer la
  comparaison par un marqueur `C_NetDirty` posé par les systèmes mutateurs (collecte
  `O(changements)`) — au prix du couplage sim↔réseau et du churn de composant. Non retenu
  par défaut.

### 4.4 Ack (côté client → serveur)

- Le client tient `last_applied_snapshot_tick` et **émet un `PAck { last_snapshot_tick }`**
  à sa cadence de consommation (≈ 10 Hz), **unreliable** (un ack perdu = baseline pas
  avancée ce tour, rattrapé au suivant ; un ack plus récent supersède).
- Serveur : à réception, `peer_acked[P] = max(peer_acked[P], last_snapshot_tick)`.
- **Fork (§8-F2)** : piggyback de l'ack sur les `PIntent` quand il y en a, pour éviter un
  paquet dédié — mais le `PAck` autonome reste nécessaire (un client sans ordre doit
  quand même acquitter). Défaut : paquet dédié, piggyback en option.

### 4.5 Fallback resync complet (D5)

Si `T - peer_acked[P] > RESYNC_THRESHOLD` (P trop en retard / burst de perte / ring
dépassé) : le serveur envoie un **snapshot complet de `known(P)` en reliable** avec le
**flag `resync=1`** (§5), repositionne `peer_acked[P]` au tick de ce resync.
`RESYNC_THRESHOLD ≈ RING_LEN`, et **> RTT-en-ticks + marge** (sinon resync en boucle sur
latence normale). Le flag (et non le canal) porte la sémantique : le client arme `snap=true`
(§4.6) sans inférer quoi que ce soit du canal de réception.

### 4.6 Côté client — application

- Les deltas portent des **valeurs absolues** (D1) → appliquer le plus récent suffit.
- **Ignorer tout snapshot dont `tick ≤ last_applied_snapshot_tick`** (l'unreliable
  réordonne ; un vieux paquet ne doit pas écraser un plus récent). **Exception : un paquet
  `resync=1` (§4.5) s'applique toujours** — c'est une ré-baseline autoritaire reliable, jamais
  un retardataire à dropper (son `tick` courant est de toute façon `≥ last_applied`).
- Appliquer les champs présents (bitmask) sur la réplique ; mettre à jour
  `last_applied_snapshot_tick` ; émettre l'ack.
- **Intégration rendu (`SYSTEM_GROUPS_CADENCE_RENDER §3.1`)** : la couche d'application
  client (`ClientGateway.drain_inbound`) est le **producteur unique de `C_RenderInterp`**.
  À chaque champ `POSITION` appliqué, elle pousse `(now, position, snap)` dans le buffer.
  - `snap = false` pour un mouvement continu normal (l'entité a réellement voyagé `p0→p1`).
  - `snap = true` (discontinuité, pas de trajet) pour un **resync complet** (§4.5) — la
    position absolue corrige une dérive, l'interpolateur ne doit pas glisser depuis l'ancienne.
  - Le **spawn** et la **réapparition après brouillard** arment aussi `snap=true` — mais ils
    arrivent par `ENTITY_SPAWN` (pilotés par `NET_FOG_OF_WAR §4`), pas par ce canal.
  La vérité autoritaire reste `C_Locatable` (écrite par l'application snapshot) ; `C_RenderInterp`
  en est dérivé pour le rendu interpolé.

---

## 5. Format `PStateSnapshot` v2 (par-champ)

```
STATE_SNAPSHOT:
  type   : u8
  tick   : u32                       ## tick de synchro serveur (référence d'ack)
  resync : u8                        ## 1 = resync complet reliable (§4.5) → client arme snap=true ;
                                     ##     0 = delta normal (snap=false). 1 octet, dans le header.
  count  : u16
  count × :
    handle      : u32
    field_mask  : u8   (ou u16 si > 8 champs un jour)   ## bits = champs présents
    [si bit POSITION] x : s32, y : s32
    [si bit … (HP, anim… — lot contenu étendu)]
```

- **v1** : un seul bit `POSITION`. Le bitmask est trivial mais **pose le format
  extensible** réutilisé par le lot « contenu de snapshot étendu » (HP, anim, orientation).
- **Flag `resync`** (décision 2026-06-18) : un **seul** type de paquet `STATE_SNAPSHOT`
  porte les deux régimes ; le flag `resync` (header, u8) distingue le resync complet (§4.5)
  du delta normal — auto-descriptif, indépendant du canal, testable unitairement. Le client
  arme `C_RenderInterp.snap = true` sur **toutes** les positions d'un paquet `resync=1` (§4.6).
- Décodage **borné** (rappel SERVER_SKELETON §5) : valider `count`, le `field_mask`, et
  chaque champ avant lecture ; paquet malformé → `null`, pas de crash.

---

## 6. Sites de code impactés (sans patcher)

| Fichier | Nature |
|---|---|
| `res://net/packets/p_state_snapshot.gd` | Format v2 par-champ (bitmask) ; encode/décode bornés ; valeurs absolues. |
| `res://net/packets/p_ack.gd` *(nouveau)* | `PAck { last_snapshot_tick: u32 }`, C→S, unreliable. |
| `res://net/server_replication.gd` | **Cœur.** `changeset_ring`, `last_values` (détection par comparaison), `peer_acked` ; `build_snapshot_for(peer)` → delta `gap ∩ known(P)` ; seed/purge `last_values` sur register/unregister ; fallback resync. |
| `res://net/server_main.gd` | Router le `PAck` entrant → `peer_acked` ; (déjà : accumulateur 10 Hz appelle la passe snapshot). |
| `res://client/client_gateway.gd` | `last_applied_snapshot_tick`, discard out-of-order, application par bitmask, émission du `PAck`. |
| `res://net/net_packet.gd` | Ajout du type `ACK` au catalogue. |

> **Aucun `addons/**`.** Réutilise `known(P)` (fog) et `NetHandleRegistry` (handles monotones, pas de réemploi → pas de collision dans le ring/cache).

---

## 7. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. **Delta effectif** : une entité **immobile** dans `known(P)` n'apparaît **pas** dans les `STATE_SNAPSHOT` envoyés à P après acquittement (taille de paquet décroît quand le mouvement cesse). Vérifiable par taille/contenu.
3. **Robustesse à la perte (simulée)** : en injectant une perte de snapshots vers un peer, l'entité concernée **réapparaît** dans le delta au tick suivant (pas de désync permanente) tant que le peer n'a pas acquitté.
4. **Piège §3** : après un mouvement coalescé (v10 puis v11) et un ack du **seul** tick 10, le peer reçoit bien **v11** (pas figé à v10). Test ciblé.
5. **Valeurs absolues + out-of-order** : un snapshot plus ancien reçu après un plus récent est **ignoré** (pas de régression de position).
6. **Fallback resync** : un peer privé d'ack > `RESYNC_THRESHOLD` ticks reçoit un **snapshot complet reliable** et se resynchronise.
7. **Détection sans intrusion sim** : aucun système gameplay ne référence le réseau ; la détection vit dans `ServerReplication` (par comparaison). Grep : pas de `C_NetDirty` (défaut comparaison).
8. **Seed/purge** : une entité fraîchement spawnée n'émet un delta qu'**après** son premier mouvement réel (pas de faux « changé » au 1er tick) ; une entité despawnée quitte `last_values`/scope.
9. `SPECS.md` **non modifié** (infrastructure, pas de comportement de jeu).

> **Validation = manuelle/observationnelle** (1 serveur + clients ; logs de taille/contenu de snapshot, injection de perte par un drop artificiel côté envoi). **Pas de `run_scene_headless`**.

---

## 8. Forks

| Fork | Statut |
|---|---|
| **F1 — Collecte du changeset** | **Défaut : comparaison** (`last_values`, zéro couplage, `O(N_réseau)`/tick global). **Option** : composant `C_NetDirty` posé par les systèmes mutateurs (`O(changements)`) si `N_réseau` gros + majoritairement statique — au prix du couplage sim↔réseau, du churn de composant, et d'une **discipline à risque d'échec muet** (tout mutateur doit marquer). Tranchable à la mesure. |
| **F2 — Transport de l'ack** | **Défaut : `PAck` dédié unreliable.** Option : piggyback sur `PIntent` quand présent (le `PAck` autonome reste requis pour un client sans ordre). |
| **F3 — `RING_LEN` / `RESYNC_THRESHOLD`** | À calibrer : `> RTT-en-ticks + marge` ; dimensionne la mémoire du ring. Valeur initiale prudente (ex. 30 ticks = 3 s à 10 Hz), à ajuster en mesure. |

---

## 9. Hors périmètre (conçu pour, non implémenté)

- **Contenu de snapshot étendu** (HP, anim, orientation, couleur) : lot séparé. Ce lot **pose le format par-champ** qu'il consommera ; il ne définit que le champ POSITION.
- **Quantification fine / bit-packing** des valeurs (au-delà du `s32` pixel actuel) : lot séparé.
- **Compression** (entropy coding) du flux : non envisagé.
- **Suppression de la redondance de re-send avant ack** (suivi per-entité « envoyé@tick S non acquitté ») : volontairement écartée — réintroduit l'état par-entité-par-peer et le piège §3 ; la redondance bornée est une **feature** (tolérance à la perte).

---

## 10. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §7.7 / §1.3** : le canal snapshot est **delta + ack** (valeurs absolues des champs changés, ring + `acked_tick` par peer, format par-champ) ; ajouter le type paquet `ACK`.
- **ARCHITECTURE.md §10** : item « delta+ack (livré) » + pointer cette spec.
- **NETWORK_GECS.md** : la détection par comparaison reprend l'idée du dirty-cache GECS (`CN_NetSync`), mais **par-peer via ack** (et non broadcast global) — acter.
- **SPECS.md** : **non touché** (infrastructure).
- **Mémoire** : acter le modèle (ring de changesets + pointeur d'ack, valeurs absolues, comparaison par défaut, fallback resync).
