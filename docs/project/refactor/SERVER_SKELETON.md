# Squelette réseau — serveur autoritaire + transport eNet maison

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§5, §9**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : LIVRÉ (M0–M2).** Implémenté et testé en localhost 2-process — cf. ARCHITECTURE.md §10. Document conservé comme spec de référence du squelette.
> Jalon : premier branchement réseau (préalables `entity_id` wire + Lot 6 relations : LIVRÉS).
> Décisions actées (voir §2). Cible de ce document : un **squelette tracer-bullet
> end-to-end en localhost 2-process**, pas le réseau complet.

---

## 1. Objet

Poser le squelette d'un **serveur autoritaire** et son transport, en validant la
boucle complète sur la plus fine tranche possible : le serveur spawne une entité,
elle est répliquée chez le client, le client émet un ordre, le serveur le résout
par `entity.id` et applique, la conséquence re-réplique. Zéro `instance_id` ;
l'identité fait l'aller-retour.

Ce squelette **n'est pas** le réseau fini : pas de delta/ack, pas d'interest
management, pas de réconciliation, pas de prédiction client. Mais son protocole
est **conçu pour les accueillir** (§13).

## 2. Décisions actées (par l'utilisateur)

1. **Transport = eNet bas niveau maison**, dans les deux sens (`ENetConnection` /
   `ENetPacketPeer`, paquets binaires forgés). **PAS** le multijoueur haut-niveau
   Godot (`@rpc` / `MultiplayerSynchronizer`), **PAS** `addons/gecs/network/`
   (couche transport/sync RPC).
   - *Pourquoi* : fog-of-war natif (filtrage par peer = défaut), pas de couplage
     `NodePath`, validation de sécurité explicite (client hostile), marge
     d'optimisation maximale (handle compact, delta, quantification). Cf. analyse
     de la conversation et `NETWORK_GECS.md §10`.
2. **Identité durable = `entity.id`** (UUID String GECS, déjà sur le wire des
   Intents). Sur le trafic **par-tick**, mappée sur un **handle compact de session**
   (§6).
3. **Déploiement : localhost 2-process d'abord**, puis hôte distant (phase
   ultérieure, hors de cette spec).
4. **Ce qu'on garde de GECS** (sans son transport) : le **modèle d'identité**
   `entity.id`, le **format de recipe de relation** `{r, tt, t}` comme structure
   de données (pour plus tard), et **`CN_NetworkIdentity` comme simple composant de
   données** (ownership `peer_id` — son docstring le permet : « pure data component,
   no external dependencies »). Les marqueurs d'autorité GECS (`CN_LocalAuthority`…)
   ne sont **pas** réutilisés (ils étaient posés par le `SpawnManager` RPC).
5. **Cadence** : la sim serveur tourne **au fil de l'eau** (à sa cadence physique
   propre, **non bridée**) ; le **10 Hz est la cadence de *synchronisation réseau***
   (émission des snapshots), découplée de la sim. Le serveur calcule en continu, il
   ne *synchronise* les clients qu'à 10 Hz.
6. **Le sequencer instancie `default_systems`** (et non plus la scène bootstrap) —
   sous-ensemble de groupes selon le rôle : `LocalSequencer` = complet,
   `RemoteSequencer` (client) = animation/rendu seul, `AuthoritativeSequencer`
   (serveur) = groupes logiques seuls. (ARCHITECTURE §2.1 à actualiser.)

## 3. Architecture cible (squelette)

```
   CLIENT (process, fenêtre, 60 Hz)                SERVEUR (process, headless, sim au fil de l'eau, sync 10 Hz)
   ┌─────────────────────────────┐                ┌─────────────────────────────────┐
   │ InputManager → EventRouter   │                │ AuthoritativeSequencer          │
   │      → ClientGateway         │   Intents      │   (valide + _translate_*)       │
   │   (mode NETWORKED)           │ ───paquets───► │      → World (sim autoritaire)  │
   │                              │   uplink       │   default_systems LOGIC_GROUPS  │
   │ World (réplique)             │                │                                 │
   │   ← drain_inbound applique   │ ◄──paquets──── │ snapshot par peer (fog-ready)   │
   │   RenderSystem (interp 60Hz) │   downlink     │                                 │
   │ NetworkClient (ENetConnection)│                │ NetworkServer (ENetConnection)  │
   └─────────────────────────────┘                └─────────────────────────────────┘
```

- **Serveur** : seul à faire tourner la sim autoritaire, **au fil de l'eau** — à sa
  cadence physique propre (chaque `tick_logic`), **non bridée à 10 Hz**. Le **10 Hz
  est la cadence de *synchronisation réseau*** (émission des snapshots), découplée de
  la sim : le serveur calcule en continu, il ne *synchronise* qu'à 10 Hz.
- **Client** : ne tourne **pas** la sim ; il détient une réplique (entités +
  `C_Locatable` poussés par le serveur) et tourne **uniquement** les groupes de
  rendu (`animation`, `render`) + le pipeline d'entrée. (Prédiction client = hors
  squelette.)
- **`ClientGateway` redevient l'écrivain unique de l'ECS local** : en NETWORKED,
  c'est `drain_inbound()` qui applique l'état répliqué. (Plus de tension §10.1 :
  contrairement à GECS qui écrivait hors Gateway, ici tout passe par lui.)

## 4. Couche transport (basée sur `res://samples/network/`)

Promouvoir les samples en code de prod sous `res://net/` (à confirmer :
emplacement). Deux nodes autonomes, **sans dépendance au multijoueur haut-niveau** :

- **`NetworkServer`** (`res://net/network_server.gd`) — `ENetConnection.create_host_bound`,
  poll `service()` jusqu'à `EVENT_NONE` dans `_process`, allocation de **peer-id**
  maison, `client_peers: Dictionary[int, ENetPacketPeer]`. Signaux :
  `peer_connected(peer_id)`, `peer_disconnected(peer_id)`, `packet_received(peer_id, data)`.
  Envoi : `send_to(peer_id, packet, flag)`, `broadcast(packet, flag)`.
- **`NetworkClient`** (`res://net/network_client.gd`) — `ENetConnection.create_host(1)`
  + `connect_to_host`, même boucle de poll. Signaux : `connected`, `disconnected`,
  `packet_received(data)`. Envoi : `send(packet, flag)`.

> Ce sont essentiellement tes samples (`server_network_handler.gd` /
> `client_network_handler.gd`), nettoyés : gardes de vide sur `available_peer_ids`,
> `get_meta("id")` défensif, et nommage harmonisé.

**peer_id ≠ entity_id.** Le `peer_id` (u8, niveau connexion, alloué par le serveur)
identifie un **joueur/connexion** ; l'`entity_id` (UUID, gameplay) identifie une
**entité**. Ne jamais les confondre. `CN_NetworkIdentity.peer_id` relie une entité
à son peer propriétaire.

## 5. Protocole de paquets

Base `PacketInfo` (de tes samples) : **header 1 octet `PACKET_TYPE`** + payload,
`encode()`/`decode()` sur `PackedByteArray`, `flag` (`FLAG_RELIABLE` / `0`), `send` /
`broadcast`. Sous-classe par type.

Types du squelette :

| Type | Sens | Flag | Payload |
|---|---|---|---|
| `HELLO` / `WELCOME` | handshake | reliable | peer_id assigné, session_id |
| `ENTITY_SPAWN` | S→C | reliable | `handle:u32`, `entity_id:str`, `scene_path:str`, état initial |
| `ENTITY_DESPAWN` | S→C | reliable | `handle:u32`, `reason:u8` (`FOG_EXIT`/`REMOVED` — ajouté par `NET_FOG_OF_WAR §4.0` ; en v1 squelette : toujours `REMOVED`) |
| `STATE_SNAPSHOT` | S→C | unreliable | `tick:u32`, n×(`handle:u32`, `cell:Vector2i` ou pos quantifiée) |
| `INTENT` | C→S | reliable | `intent_type:u8`, champs (handles + cells) |

**Encodage des types non triviaux** (helpers sur `PacketInfo` ou util) :
- **String** (`entity_id`, `scene_path`) : `encode_u16(len)` + octets UTF-8.
  ⚠️ **PAS `encode_u8`** (les samples l'utilisent pour des peer-id ≤255 ; un UUID
  fait 36 o).
- **Vector2i** (cell) : `encode_s32(x)` + `encode_s32(y)`.
- **Array** : `encode_u16(count)` + éléments.

**Validation au `decode` (obligatoire côté serveur)** : borner la longueur avant
toute lecture de champ. Un `INTENT` malformé d'un client hostile ne doit jamais
lire hors limites ni planter l'`AuthoritativeSequencer`. (Les samples décodent sans
garde — à corriger.)

**Canaux** : reliable (commandes/spawn) et unreliable (snapshots) sur des **canaux
eNet séparés** pour éviter le head-of-line blocking. (Samples : tout sur canal 0.)

## 6. Identité sur le wire — `entity.id` durable + handle compact

Deux registres, tenus **par le serveur** (autorité) et **répliqués** :

- **`entity.id`** (UUID String) : identité durable. Transmise **une fois**, dans
  `ENTITY_SPAWN`. C'est la clé que portent déjà les Intents en mémoire (`Array[String]`).
- **handle de session** (`u32`, compteur serveur) : alias compact attribué au spawn,
  envoyé dans `ENTITY_SPAWN` à côté de l'UUID. **Tout le trafic par-tick (snapshots,
  champs d'Intent) référence le handle**, jamais l'UUID 36 o.

Mappings :
- **Serveur** : `handle → Entity` (et `entity.id → handle`). À l'`add_entity`
  d'une entité réseau, alloue un handle, broadcast `ENTITY_SPAWN`.
- **Client** : `handle → Entity` (réplique) et `entity.id → handle`. Reçoit
  `ENTITY_SPAWN`, instancie la réplique, enregistre les deux sens.

**Frontière de conversion** :
- *Uplink* — `ClientGateway` sérialise un Intent : pour chaque `entity.id` du
  payload, écrit le **handle** (lookup `entity.id → handle`).
- *Décodage serveur* — reconstruit le payload de l'Intent en `entity.id` (lookup
  `handle → Entity.id`) **OU** résout directement `handle → Entity`. Choix retenu :
  reconstruire l'`entity.id` String pour que **`_translate_*` reste inchangé**
  (il consomme déjà des `entity.id` via `EcsHelpers.resolve_id`).

> Conséquence : la migration `entity_id` qu'on vient de livrer **n'est pas
> retouchée**. Le wire est compact (handles), la mémoire reste en `entity.id`.

## 7. Uplink — Intents forgés

Chaque sous-classe d'`Intent` reçoit un encodage binaire (en complément du
`to_dict`/`from_dict` existant, qu'on peut garder pour debug/log) :

- `MoveIntent` → `INTENT{ type=MOVE, handles:[u32], cell:Vector2i }`
- `AttackIntent` → `{ type=ATTACK, handles:[u32], target:u32 }`
- `GatherIntent`, `AssignBuildersIntent`, `RecruitIntent`, `CancelIntent` : idem,
  champs identité = handles, positions = cell `Vector2i`.

Flux : `EventRouter` produit l'Intent (en `entity.id`, inchangé) →
`ClientGateway.submit_intent` (mode NETWORKED) sérialise (entity.id→handle) →
`NetworkClient.send(packet, FLAG_RELIABLE)` → serveur `packet_received` → décode →
`AuthoritativeSequencer.submit(intent, peer_id)`.

## 8. Downlink — spawn / despawn / snapshot (seam fog-of-war)

- **`ENTITY_SPAWN` / `ENTITY_DESPAWN`** : émis quand le serveur ajoute/retire une
  entité réseau (`CN_NetworkIdentity` présent). Reliable.
- **`STATE_SNAPSHOT`** : émis à chaque tick serveur (10 Hz), unreliable. Pour le
  squelette : positions (`C_Locatable` → cell ou pos quantifiée) des entités.
- **Filtrage par peer = seam fog-of-war** : `broadcast` envoie à tous en v1 ; le
  point d'extension est `build_snapshot_for(peer_id)` qui ne met que les entités
  **visibles** par ce peer. **En v1 (squelette), pas de filtrage** (tout le monde
  voit tout) — mais l'API est par-peer dès le départ pour que le fog-of-war soit un
  *remplissage de fonction*, pas une refonte.

Application client : `ClientGateway.drain_inbound()` consomme la file de paquets
downlink reçus et écrit la réplique (instancie au spawn, met à jour `C_Locatable`
au snapshot, retire au despawn). `RenderSystem` interpole vers la position reçue.

## 9. Sequencer — instanciation `default_systems` + `AuthoritativeSequencer` + traduction partagée

- **Le sequencer instancie `default_systems`** (déplacé hors de la scène bootstrap —
  ARCHITECTURE §2.1 à actualiser). Le **sous-ensemble de groupes instancié dépend du
  rôle**, et le sequencer porte le tick correspondant :
  - `LocalSequencer` (solo/loopback) → **instanciation complète** (groupes LOGIC +
    RENDER), tick logique + rendu.
  - `RemoteSequencer` (client réseau) → **groupes RENDER seulement** (`selection`,
    `animation`, `render` — cf. `SYSTEM_GROUPS_CADENCE_RENDER §2.3`), tick rendu
    uniquement (la sim est distante). *(C'est le « remote_sequencer ».)*
  - `AuthoritativeSequencer` (serveur) → **groupes LOGIC seulement**, sim au fil
    de l'eau, pas de rendu.
  > **Liste des groupes : voir `SYSTEM_GROUPS_CADENCE_RENDER §2.3`** (qui **supersède**
  > la structure `[input, physics, simulation, background, run-last]` d'origine). En
  > particulier, le groupe de **dérivation d'état rendu** (`capture` : `AnimResolveSystem`
  > + `PositionCapture`, cf. `NET_SNAPSHOT_CONTENT §3.4`) est un **groupe LOGIC** :
  > instancié par `Local` + `Authoritative`, **jamais** par `Remote` → producteur unique de
  > `C_ResolvedAnim`/`C_RenderInterp` côté sim, l'application de snapshot les remplit sur la
  > réplique.
- **Extraire `_translate_*`** (aujourd'hui dans `LocalSequencer`) dans un **module
  partagé** réutilisé par les deux sequencers — *recommandé : composition*, un
  helper `SequencerTranslate` (`res://sequencer/sequencer_translate.gd`) prenant
  `(intent, world, building_catalog, unit_catalog, unit_factory)`. Alternative :
  classe de base commune. But : **ne pas dupliquer** la logique de traduction.
  `LocalSequencer` (loopback) reste fonctionnellement inchangé.
- **`AuthoritativeSequencer`** (`res://sequencer/authoritative_sequencer.gd`,
  `class_name AuthoritativeSequencer`) — reçoit les Intents décodés via
  `submit(intent, peer_id)`, leur attribue un **numéro de séquence serveur
  monotone** à l'arrivée, et les applique **au fil de l'eau** (frame de sim
  suivante, dans l'ordre des seq) — **pas de batch 10 Hz**. Par frame :
  - **squelette** : validation **minimale** (entité résolue, existe ; ownership =
    `entity.peer_id == peer_id` à brancher mais peut être permissif en v1) ;
  - dispatche via `SequencerTranslate` ;
  - (clamping timestamp, check catalogue serveur, anti-triche complet = **hors
    squelette**, mais c'est ici que ça vivra — ARCHITECTURE §7.7).

### Cadences & ordre des intents (fil de l'eau)

Trois cadences **indépendantes**, à ne pas coupler :

| Cadence | Quoi | Pourquoi |
|---|---|---|
| **Sim = continue** (chaque frame physique) | groupes logiques au fil de l'eau | pas de burst de calcul, pas de gap input→effet |
| **Application des intents = immédiate** (frame suivante) | `AuthoritativeSequencer` applique dès réception, ordre = **seq serveur monotone** | responsivité ; ordre résistant à la triche (on n'antidate pas l'arrivée d'un paquet) |
| **Snapshot = 10 Hz** | `build_snapshot_for(peer)` + broadcast | cadence réseau, découplée de la sim |

- **Pas besoin d'ordre déterministe pour la cohérence** : le serveur est le **seul**
  simulateur (modèle snapshot, pas lockstep) → ce qu'il calcule fait foi. L'ordre ne
  sert qu'à la **fairness sur contention simultanée**, déjà arbitrée par les **ops
  atomiques de la sim** (`claim_footprint`, coûts `PlacementSystem`, premier-arrivé-
  gagne) — pas par le batching.
- **Le seq serveur** sert surtout au **tiebreak + replay déterministe** : logguer
  `(seq, frame d'application)` rejoue à l'identique, **sans** batcher.
- **Deux interpolations distinctes** : le *gap input→effet* (dû au batch serveur) est
  **éliminé** par le fil de l'eau ; l'*interpolation de rendu client* entre snapshots
  10 Hz reste (normale à tout modèle snapshot, peu coûteuse).
- **Supersède** l'ordering `(server_ts, peer_id)` + `client_ts + _clock_delta_per_peer`
  d'ARCHITECTURE §7.4 (lié au modèle batché). `client_ts` conservé pour debug / future
  lag-comp, **pas** requis pour l'ordre.
- *(Cohérence : le `LocalSequencer` solo, qui buffer encore à 10 Hz via
  `TICK_INTERVAL`, est à reconsidérer pour le fil de l'eau aussi — séparé du squelette.)*

## 10. `ClientGateway.connect_networked` + `drain_inbound`

- `connect_networked(transport: NetworkClient)` — aujourd'hui `push_error`. À
  implémenter : stocke le transport, `mode = NETWORKED`, connecte les signaux
  (`packet_received` → file inbound).
- `submit_intent(intent)` en NETWORKED : sérialise (entity.id→handle) →
  `transport.send(packet, FLAG_RELIABLE)`. (En LOOPBACK : inchangé, passe au
  `LocalSequencer`.)
- `drain_inbound()` en NETWORKED : vide la file de paquets downlink, applique
  spawn/despawn/snapshot à l'ECS client. **C'est le point d'écriture unique** de la
  réplique (cohérent avec « ClientGateway = mutex d'écriture ECS local »,
  ARCHITECTURE §7.3).

## 11. Bootstrap

- **Serveur** (scène dédiée, **headless par nature** — non interactive) : `World` +
  `AuthoritativeSequencer` (qui **instancie lui-même** les groupes logiques de
  `default_systems`, cf. §9) + `SequencerTranslate` + catalogs/factory +
  `NetworkServer` (écoute). Boucle : drain paquets `INTENT` →
  `AuthoritativeSequencer.submit` → **`tick_logic(delta)` au fil de l'eau** (chaque
  frame physique, non bridé) ; un **accumulateur 10 Hz** déclenche
  `build_snapshot_for(peer)` + `broadcast`. Spawn d'une entité réseau de départ
  (avec `CN_NetworkIdentity`).
- **Client** (scène avec fenêtre) : `World` (réplique) + `RemoteSequencer` (qui
  **instancie lui-même** les groupes `animation`/`render` seulement, cf. §9) +
  `NetworkClient` (connecte) + `ClientGateway.connect_networked` +
  `InputManager`/`EventRouter` existants + `tick_render` 60 Hz. **Aucun LOGIC_GROUP
  côté client.**

## 12. `CN_NetworkIdentity` comme donnée

Réutilisé tel quel (composant de données, sans le module RPC) pour porter
`peer_id` (ownership) sur les entités réseau. Ajouté via le factory au spawn
serveur. Sert à : le filtrage de snapshot par peer, le check d'ownership des
Intents dans l'`AuthoritativeSequencer`, et le nettoyage à la déconnexion d'un peer.

## 13. Périmètre squelette vs marge d'optimisation (conçue, non implémentée)

**Dans le squelette (v1)** : transport, handshake, handle compact, spawn/despawn,
snapshot non filtré, 1 Intent (MoveIntent) round-trip, AuthoritativeSequencer
minimal, ClientGateway NETWORKED.

**Conçu pour, mais hors v1** (le protocole les accueille sans refonte) :
- **Fog-of-war** : remplir `build_snapshot_for(peer)` (filtrage par visibilité).
- **Delta + ack** : snapshot ne portant que les champs changés depuis le dernier
  tick accusé par le peer.
- **Interest management** : ne streamer que les entités dans la vue du peer.
- **Quantification / bit-packing** des positions.
- **Réconciliation** périodique (full-snapshot de correction).
- **Prédiction client** + reconciliation d'input.
- **Validation anti-triche complète** dans l'`AuthoritativeSequencer`.

## 14. Jalons (testables incrémentalement)

- **M0 — Transport** : client se connecte au serveur en localhost, handshake
  `HELLO`/`WELCOME`, peer_id assigné, logs des deux côtés. Aucune logique de jeu.
- **M1 — Réplication de spawn** : le serveur spawne une entité → `ENTITY_SPAWN` →
  le client instancie la réplique avec le **même `entity.id`** et le bon handle ;
  un `STATE_SNAPSHOT` met à jour sa position, visible à l'écran client.
- **M2 — Round-trip d'ordre** : le client sélectionne la réplique, clic droit →
  `MoveIntent` (handles) → serveur **attribue un seq monotone**, résout par
  `entity.id`, applique **au fil de l'eau** (frame suivante), la sim avance, la
  nouvelle position re-réplique → la réplique bouge chez le client.

## 15. Critères d'acceptation (localhost)

1. `refs_validate_project` = 0 à chaque jalon.
2. **M2 complet** : ordre client → mouvement répliqué, identité en aller-retour
   **sans `instance_id`** (handles sur le wire, `entity.id` en mémoire).
3. Le client ne tourne **aucun** LOGIC_GROUP (vérifiable : retirer la sim côté
   client ne change pas le mouvement, piloté par le serveur).
4. Un `INTENT` tronqué/malformé est **rejeté proprement** par le serveur (décodage
   borné), sans crash.
5. Déconnexion d'un peer → ses entités sont retirées côté serveur, despawn
   répliqué.

> **Validation = manuelle / observationnelle** (deux instances éditeur, ou éditeur
> + export serveur ; lecture des logs). **Pas de `run_scene_headless`** sur scène
> interactive (cf. [[feedback-no-headless-tests]]). La scène **serveur** étant
> non-interactive, l'usage de `run_scene_headless` *sur elle seule* est une piste à
> explorer **plus tard, avec l'utilisateur** (hors de cette spec).

## 16. Risques / points à vérifier au build

- **Topologie « serveur dédié sans joueur »** : confirmer que la boucle eNet maison
  gère un serveur qui possède des entités `peer_id = 0` sans entité-joueur locale
  (trivial en bas niveau, mais à valider).
- **Ordre `add_entity` / pose des valeurs** : poser l'état après `add_entity` (le
  `define_components` remet les défauts) — même piège que documenté côté GECS.
- **Sérialisation des relations** (Lot 6) sur le wire : **hors squelette**, mais
  quand on l'ajoutera, réutiliser le shape `{r, tt, t}` (cible = `entity.id`, donc
  encodable en handle comme le reste). Pas un blocant M0–M2.
- **Sécurité** : tout `decode` serveur borne ses lectures (rappel §5).

## 17. Impact documentaire / mémoire (en fin d'implémentation)

- **ARCHITECTURE.md §7.7** : préciser que l'`AuthoritativeSequencer` tourne sur un
  transport **eNet bas niveau maison** (pas le multijoueur haut-niveau, pas
  `addons/gecs/network`). §1.3 : ajouter le **handle compact de session** comme
  alias par-tick de l'`entity.id` durable.
- **ARCHITECTURE.md §2.1** : la responsabilité d'instancier `default_systems` passe
  de la scène bootstrap au **sequencer** (variant par rôle : Local complet / Remote
  animation / Authoritative logique). **§2.2** : corriger « sim 10 Hz » → la sim
  serveur tourne **au fil de l'eau** ; le 10 Hz est la cadence de *synchronisation
  réseau*. Aligner aussi la mémoire `project-tiny-warriors` (« serveur tourne à 10 Hz »).
- **ARCHITECTURE.md §10** : ouvrir l'item « squelette serveur (M0–M2 livrés) » +
  pointer cette spec.
- **Mémoire** : acter « transport réseau = eNet bas niveau maison, GECS Network
  écarté (incompatible avec le forging ; fog-of-war + optimisation) ».
- **SPECS.md** : non touché (infrastructure, pas de comportement de jeu).
