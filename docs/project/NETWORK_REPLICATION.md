# Réseau — Réplication (spec)

!!! warning "Spec — non livré"
    Format de réplication d'état spécifié mais pas encore implémenté. Consolide les lots
    NET_DELTA_ACK, NET_SNAPSHOT_CONTENT, NET_RELATIONS_WIRE. Architecture réseau livrée :
    voir [Architecture réseau](NETWORK_ARCHITECTURE.md).

## Vue d'ensemble

Le serveur autoritaire réplique son état vers les clients sur **deux canaux distincts et
orthogonaux**, chacun adapté à la nature de sa donnée :

- **Snapshot d'état gameplay** — canal **unreliable, delta @ 10 Hz**. Porte les champs qui
  changent en continu (position) ou sur événement fréquent (HP, animation, orientation). La
  perte est tolérée par redondance bornée + acquittement par peer (§ Delta & acquittement).
- **Canal relations** — canal **reliable, sur événement**. Porte les liens du graphe GECS
  (`R_Attacks`, `R_BuildsFor`). Les relations changent sur événement d'ordre (épars, pas en
  continu) → reliable, pas de réémission (§ Relations sur le wire).

Les deux canaux sont **bornés par le fog** : un peer ne reçoit que ce qu'il a le droit de
voir (`known(P)`, produit par le lot fog). La couche gameplay reste **indépendante du
réseau** — la détection de changement se fait par comparaison côté serveur, sans intrusion
dans la sim (cf. [Ordonnancement ECS](design/ECS_SCHEDULING.md)).

Statuts d'implémentation des lots consolidés ici : **NET_DELTA_ACK** et
**NET_SNAPSHOT_CONTENT** sont posés comme spec (leur mécanique est décrite ci-dessous) ;
**NET_RELATIONS_WIRE** est spécifié. Cette page décrit le **format cible** de réplication.

## Delta & acquittement

Le canal snapshot passe d'un envoi **complet** (toutes les entités visibles re-transmettent
leur état à chaque tick) à une **réplication incrémentale** : n'envoyer à chaque peer que
les **champs qui ont changé depuis le dernier état qu'il a acquitté**.

### Modèle serveur — ring de changesets + pointeur d'ack

Structures dans `ServerReplication` :

```
changeset_ring : RingBuffer<tick → Set<handle>>   ## global ; handles dont un champ répliqué a changé à ce tick
last_values    : Dictionary<handle → valeurs>     ## cache global pour DÉTECTER le changement
peer_acked     : Dictionary<peer_id → int>        ## dernier tick de snapshot acquitté par ce peer
```

L'état par peer se réduit à **un entier** (`acked_tick`). Aucune copie de baseline par peer,
aucun état par-entité-par-peer.

**Détection de changement** (une fois par tick, globalement, pas par peer) : pour chaque
handle, comparer les valeurs répliquées courantes à `last_values` ; si elles diffèrent,
marquer le handle dans `changeset_ring[T]` et mettre à jour le cache. Détection **par
comparaison** — zéro couplage sim↔réseau, coût `O(N_réseau)` une fois par tick. Le seed de
`last_values` se fait à la **valeur courante de l'entité au `register_entity`** (décorrélé
de l'émission `ENTITY_SPAWN`, devenue par-peer sous fog) ; purge au despawn.

**Construction du delta pour un peer P** (au tick de synchro `T`) :

```
gap      = ⋃_{t ∈ ]peer_acked[P] .. T]} changeset_ring[t]    ## handles changés depuis l'ack de P
to_send  = gap ∩ known(P)                                    ## ∩ ce que P a le droit de voir (fog)
→ pour chaque handle : émettre {handle, field_mask, valeurs COURANTES}
```

- **Valeurs absolues** : le delta porte les valeurs courantes des champs changés, jamais un
  diff-de-diff → appliquer le plus récent suffit, aucune dépendance aux paquets intermédiaires.
- **Coalescence implicite** : l'union d'ensembles dédoublonne (une entrée par entité, lue en
  courant au send). Un handle changé après l'ack de P reste dans `gap` → pas de désync
  silencieuse à l'ack partiel.
- **Redondance bornée = tolérance à la perte** : tant que P n'a pas acquitté, une entité
  changée est re-envoyée chaque tick (≈ RTT fois) → plusieurs chances sur l'unreliable, sans
  blocage reliable. Dès l'ack, elle quitte `gap`.

### Acquittement (client → serveur)

Le client tient `last_applied_snapshot_tick` et émet un **`PAck { last_snapshot_tick }`** à
sa cadence de consommation (≈ 10 Hz), **unreliable** (un ack perdu = baseline pas avancée ce
tour, rattrapé au suivant ; un ack plus récent supersède). Serveur :
`peer_acked[P] = max(peer_acked[P], last_snapshot_tick)`.

### Fallback resync reliable

Si `T - peer_acked[P] > RESYNC_THRESHOLD` (peer trop en retard, burst de perte, ring
dépassé) : le serveur envoie un **snapshot complet de `known(P)` en reliable** avec un **flag
`resync=1`** dans le header, et repositionne `peer_acked[P]` au tick du resync.
`RESYNC_THRESHOLD ≈ RING_LEN` et **> RTT-en-ticks + marge** (sinon resync en boucle sur
latence normale). Le **flag** (pas le canal) porte la sémantique : le client détecte le
resync sans inférer quoi que ce soit du canal de réception.

### Application client

- Appliquer le snapshot le plus récent (valeurs absolues) ; **ignorer tout snapshot dont
  `tick ≤ last_applied_snapshot_tick`** (l'unreliable réordonne). **Exception** : un paquet
  `resync=1` s'applique toujours (ré-baseline autoritaire reliable).
- La vérité autoritaire est `C_Locatable` (écrite par l'application snapshot) ;
  `C_RenderInterp` en est dérivé pour le rendu interpolé. `ClientGateway.drain_inbound` est le
  **producteur unique** de `C_RenderInterp` : à chaque champ `POSITION` appliqué, il pousse
  `(now, position, snap)`. `snap = true` (discontinuité) sur **resync** ; `snap = false` pour
  un mouvement continu normal. Spawn et réapparition après brouillard arment aussi `snap=true`
  mais transitent par `ENTITY_SPAWN` (piloté par le fog), pas par ce canal.

## Contenu du snapshot

Le format `PStateSnapshot` v2 est **par-champ** (bitmask), remplaçant le format positionnel
fixe `handle+x+y`. Chaque handle émis porte un `field_mask` ne contenant **que les bits
effectivement changés**.

### Format wire

```
STATE_SNAPSHOT:
  type   : u8
  tick   : u32                       ## tick de synchro serveur (référence d'ack)
  resync : u8                        ## 1 = resync complet reliable → client arme snap=true ; 0 = delta
  count  : u16
  count × :
    handle      : u32
    field_mask  : u8                 ## bits = champs présents
    [bit POSITION] x:s32, y:s32
    [bit HP]       current_hp:u16
    [bit ANIM]     anim_packed:u8, facing:u8
```

Décodage **borné** : valider `count`, le `field_mask`, et chaque champ avant lecture ; bits
inconnus (≥ 3) ignorés (tolérance ascendante) ; paquet malformé → `null`, pas de crash.

### Champs répliqués et quantification

| Bit | Champ | Source | Encodage |
|---|---|---|---|
| 0 `POSITION` | position | `C_Locatable.position` | `x:s32, y:s32` (pixel quantifié) |
| 1 `HP` | `current_hp` | `C_Health.current_hp` | `u16` absolu, clampé `[0, max_hp]` |
| 2 `ANIM` | anim + orientation | `C_ResolvedAnim` | `anim_packed:u8` + `facing:u8` (composite atomique) |

`anim_packed` (1 octet) : `action` 3 b | `carrying_kind+1` 2 b | `source_depleted` 1 b |
spare 2 b. `facing` : `int(round(atan2(y, x) / TAU * 256)) & 0xFF` (u8 angle, ≈ 1,4° / pas),
décodé en `Vector2(cos θ, sin θ)`. Le champ `anim` est **composite atomique** sous un seul
bit : un changement de n'importe quel sous-champ marque `ANIM` changé.

`current_hp` est en valeur absolue (le client calcule le ratio de barre ; supporte les
tooltips de valeur exacte). Une entité dont un champ ne bouge pas n'émet pas le bit
correspondant (un déplacement sans dégât → `POSITION`+`ANIM`, pas `HP`).

### Animation dérivée serveur (AnimResolver → C_ResolvedAnim)

L'état d'animation (`DisplayState.action`) n'existe **nulle part en donnée** : il était
recalculé chaque tick par `AnimationSystem`, gated `C_Display` (**client-only**, absent du
serveur headless). Il est donc **dérivé côté autoritaire** :

- `AnimResolver.resolve(entity)` (`shared/anim_resolver.gd`, static, SSOT) dérive
  `{action, facing, carrying_kind, source_depleted}` depuis les orders sim
  (`C_UnderConstruction`, `C_Path`, `C_BuildOrder`, `C_GatherOrder`, `C_RepairOrder`,
  `C_AttackOrder`) + `R_Attacks` (override facing vers la cible), **sans dépendre de
  `C_Display`**. Priorité : `UNDER_CONSTRUCTION > MOVING > BUILDING > GATHERING > REPAIRING
  > ATTACKING > IDLE`.
- `AnimResolveSystem` (`ecs/systems/s_anim_resolve.gd`, groupe LOGIC `capture`, gated
  `with_all([C_AnimationState])`) écrit le résultat dans `C_ResolvedAnim`. Il tourne
  **serveur + solo**, jamais sur une réplique cliente (qui ne tique pas les groupes LOGIC).
- `AnimationSystem` devient **consommateur uniforme** de `C_ResolvedAnim` (query
  `with_all([C_Display, C_ResolvedAnim])`), + `is_selected` lu localement depuis
  `C_Selectable`. Aucune branche solo/netplay.
- `ServerReplication` **lit** `C_ResolvedAnim` pour l'encoder (il n'appelle jamais
  `AnimResolver`). Sur la réplique, `C_ResolvedAnim` est rempli par l'**application de
  snapshot** — même composant, source différente, jamais de double producteur.

Pipeline :
`MovementSystem → C_AnimationState.facing → AnimResolveSystem → C_ResolvedAnim → AnimationSystem → display`.

### Champs statiques au spawn (PEntitySpawn)

Les champs immuables ou quasi-statiques sont posés au spawn, **jamais en delta** :

- `max_hp:u16` (dénominateur de barre de vie ; `0` si pas de `C_Health`),
- `faction_color:u8` (`FactionColor{BLUE,RED,YELLOW,PURPLE}`, cosmétique, résolu au spawn ;
  premier champ concret du seam skinning — placeholder `BLUE`),
- `owner_peer_id` (déjà présent).

Une **baseline dynamique** (`current_hp`, `anim_packed`, `facing_q`) est également tirée dans
`PEntitySpawn` pour que la réplique soit correcte/animée dès la 1ère frame (corrige l'absence
d'anim à l'entrée d'intérêt — unité sortant du fog en ligne droite).

## Relations sur le wire

Les relations GECS (`Relationship(relation, target: Entity)`) portent une **référence
d'objet locale au process, non sérialisable**. Elles sont répliquées via une **« recette »**
(quelle relation, vers quelle entité) sur un **canal technique dédié, reliable, sur
événement** — distinct du snapshot gameplay.

### Périmètre

| Relation | Source → cible | Sur le wire ? |
|---|---|---|
| `R_Attacks` | attaquant → cible | **oui** |
| `R_BuildsFor` | peon → chantier | **oui** |
| `R_BelongsTo` | unité → entité Faction | **non** — exposerait l'entité Faction (`C_ResourceStockpile` privé) → fuite anti-triche |

`team` est déjà dérivé client de `owner_peer_id` et la couleur vient de `faction_color` au
spawn → répliquer `R_BelongsTo` est inutile et dangereux. Depuis l'anim dérivée serveur, les
relations ne sont **plus nécessaires pour l'animation** ; on ne les réplique que là où le
**client a besoin du lien lui-même** (affordances UI : réticule de cible, surbrillance du
chantier).

### Format wire

Recette `{src, rt, tt, t}` :

```
PRelationAdd / PRelationRemove   (canal RELIABLE, S→C)
  type : u8        ## RELATION_ADD (0x30) | RELATION_REMOVE (0x31)
  src  : string    ## entity.id de l'entité SOURCE
  rt   : u8        ## code relation (RelationWireCatalog) ; rt inconnu/0 → rejeté
  tt   : u8        ## 'E' (cible Entity) | 'N' (cible nulle)
  t    : string    ## entity.id de la CIBLE si tt='E', sinon "" (borné get_string(64))
```

Le chemin de script de la relation est **interné en `rt:u8`** via `RelationWireCatalog`
(ensemble fermé `{R_Attacks:1, R_BuildsFor:2}` ; `R_BelongsTo` absent → `code_of == 0` →
jamais émis). Plus compact (1 o vs ~30 o) et **aucun chemin de script sur le wire**.

### Résolution via entity.id

La cible est keyée `entity.id` (String UUID durable), résolue via `world.entity_id_registry`.
Motif : la cible **peut ne pas être encore répliquée** chez le récepteur → **résolution
différée** par clé durable qui survit au réordonnancement spawn/relation (là où un handle ne
serait pas encore mappé). Côté client, une recette dont la source ou la cible est absente est
enfilée dans `_pending` et rejouée sur `World.entity_added`.

### Owner-scoping (anti-triche)

**Server-authoritative strict** : seul le serveur émet des paquets relation (les clients
envoient des `Intent`, l'`AuthoritativeSequencer` pose/retire les relations). Une relation
n'est répliquée qu'au peer qui **possède l'entité SOURCE** (`CN_NetworkIdentity.peer_id`),
**et** seulement si la cible ∈ `known(P)` (garde fog ceinture-bretelles). Émission = un seul
`send_to(owner)`. Une relation portée par une entité **server-owned** (`peer_id == 0`,
IA/neutre) ne va à personne. Chaque client ne reçoit donc que les liens de **ses propres**
unités → **zéro fuite cross-faction**. Un seam allié (vision/contrôle partagés) est documenté
mais **inactif**.

**Couches** : `RelationReplication` (serveur, sœur de `ServerReplication`, branchée sur
`World.relationship_added/removed`) ; `ClientRelationApplier` (client, possédée par
`ClientGateway`, porte la file `_pending`, le retrait et la purge au despawn). Le bundle
late-join envoie les relations des entités possédées par le peer après les spawns.

## Cohérence inter-specs (décisions)

Décisions durables arbitrées entre les lots réseau (revue de cohérence) :

- **Identité wire = critère de mapping garanti, pas reliable/unreliable.** `entity.id`
  (String durable) uniquement là où il faut amorcer ou résoudre durablement un mapping encore
  incertain (`ENTITY_SPAWN`, relations) ; **handle u32** partout où l'entité est garantie
  mappée des deux côtés (`INTENT`, `ENTITY_DESPAWN`, `STATE_SNAPSHOT`).
- **Pas de `spawn_index` GECS.** Le handle compact par-tick est un handle **maison**
  (`NetHandleRegistry`, compteur u32 monotone), pas le `spawn_index` de l'addon écarté.
- **`SERVER_TICK_RATE` = cadence de synchro réseau**, ni sim ni séquenceur. La sim tourne
  au fil-de-l'eau (par frame) ; le 10 Hz n'est que la frontière d'egress du snapshot.
- **Fog préalable dur au delta** : `NET_DELTA_ACK` consomme `known(P)` ; pas de mode dégradé
  `known(P) = tout`. Ordre d'implémentation : ownership → fog → delta → contenu → relations.
- **Détection par comparaison** (`last_values`), pas de composant `C_NetDirty` posé par les
  systèmes mutateurs → zéro couplage sim↔réseau (défaut ; fork réservé si `N_réseau` gros et
  majoritairement statique).
- **`AnimResolveSystem` dans le groupe LOGIC `capture`** (aux côtés de `PositionCapture`),
  après `gathering`. Instancié par `Authoritative`/`Local`, **jamais par `Remote`** → un seul
  producteur de `C_ResolvedAnim` par contexte.
- **`team` dérivé client, `is_selected` local** : ni l'un ni l'autre ne transite sur le wire.
- **Animation de mort hors `C_ResolvedAnim`** : c'est un node FX détaché sur `C_Terminate` ;
  sa réplication passe par la raison de despawn (`ENTITY_DESPAWN reason=REMOVED`), pas par le
  snapshot.
