# Architecture réseau

!!! note "Doc consolidée"
    Regroupe les lots réseau livrés (transport, identité, session, fog serveur/client)
    et la synthèse du réseau GECS. Sources d'origine conservées dans le dépôt Godot
    (`docs/project/refactor/NET_*`). Specs de réplication à venir : voir
    [Réplication (spec)](NETWORK_REPLICATION.md).

Cette page décrit l'état **livré** de la couche réseau de Tiny Warriors : un serveur
autoritaire sur transport eNet maison, l'identité d'entité sur le wire, le cycle de
vie de session avec ownership, et le fog-of-war des deux côtés. Elle relie ces choix
à la couche réseau du framework GECS et acte le point encore à trancher.

## Cible & principes

Modèle **authoritative-server** strict : le serveur est le **seul** simulateur, ce
qu'il calcule fait foi (modèle snapshot, **pas** lockstep, pas de tick déterministe).

- **Sim au fil de l'eau** : la sim serveur tourne à sa cadence physique propre
  (chaque `tick_logic`), **non bridée**.
- **Egress snapshots 10 Hz** : le 10 Hz est la cadence de *synchronisation réseau*
  (émission des snapshots), **découplée** de la sim.
- **Uplink = Intents** (commandes sérialisées) via `ClientGateway` → `AuthoritativeSequencer`.
- **Downlink = conséquences** (snapshots d'état), filtrées par fog-of-war.
- Ordering par **numéro de séquence serveur monotone** à l'arrivée des Intents ;
  la fairness sur contention simultanée est arbitrée par les ops atomiques de la sim
  (`claim_footprint`, coûts `PlacementSystem`, premier-arrivé-gagne), pas par le batching.

Trois cadences **indépendantes** à ne pas coupler : sim continue, application des
Intents immédiate (frame suivante), snapshot 10 Hz. Cf. cadence ECS dans
[ECS scheduling](design/ECS_SCHEDULING.md).

## Transport & socle serveur

!!! success "Livré (M0–M2, localhost 2-process)"
    Transport, handshake, handle compact, spawn/despawn/snapshot, round-trip d'un
    `MoveIntent`, `AuthoritativeSequencer` minimal. Testé observationnellement.

**Transport = eNet bas niveau maison** (`ENetConnection` / `ENetPacketPeer`, paquets
binaires forgés), dans les deux sens. **PAS** le multijoueur haut-niveau Godot
(`@rpc` / `MultiplayerSynchronizer`), **PAS** `addons/gecs/network/`. Motivation :
fog-of-war natif (filtrage par peer = défaut), pas de couplage `NodePath`, validation
de sécurité explicite (client hostile), marge d'optimisation maximale.

- **`NetworkServer`** (`res://net/network_server.gd`) — `create_host_bound`, poll
  `service()`, allocation de **peer-id** maison, `client_peers: Dictionary[int, ENetPacketPeer]`.
  Signaux `peer_connected` / `peer_disconnected` / `packet_received`.
- **`NetworkClient`** (`res://net/network_client.gd`) — `create_host(1)` + `connect_to_host`.

**Protocole** : base `PacketInfo` (header 1 octet `PACKET_TYPE` + payload).

| Type | Sens | Flag | Payload |
|---|---|---|---|
| `HELLO` / `WELCOME` | handshake | reliable | peer_id assigné, session_id |
| `ENTITY_SPAWN` | S→C | reliable | `handle:u32`, `entity_id:str`, `scene_path:str`, état initial |
| `ENTITY_DESPAWN` | S→C | reliable | `handle:u32`, `reason:u8` (`FOG_EXIT`/`REMOVED`) |
| `STATE_SNAPSHOT` | S→C | unreliable | `tick:u32`, n×(`handle:u32`, cell/pos quantifiée) |
| `INTENT` | C→S | reliable | `intent_type:u8`, champs (handles + cells) |

- **Validation au `decode` (obligatoire côté serveur)** : borner la longueur avant
  toute lecture. Un `INTENT` malformé d'un client hostile ne doit jamais lire hors
  limites ni planter le sequencer.
- **Canaux eNet séparés** reliable (commandes/spawn) / unreliable (snapshots) pour
  éviter le head-of-line blocking.

**`AuthoritativeSequencer`** (`res://sequencer/authoritative_sequencer.gd`) : reçoit
les Intents décodés via `submit(intent, peer_id)`, leur attribue un seq monotone à
l'arrivée, les applique **au fil de l'eau** (frame suivante, ordre des seq) — pas de
batch 10 Hz. Il **instancie `default_systems`** en sous-ensemble par rôle :

- `LocalSequencer` (solo/loopback) → groupes LOGIC + RENDER complets.
- `RemoteSequencer` (client réseau) → groupes RENDER seulement (la sim est distante).
- `AuthoritativeSequencer` (serveur) → groupes LOGIC seulement, pas de rendu.

La logique de traduction d'Intent est factorisée dans un module partagé
`SequencerTranslate` (`res://sequencer/sequencer_translate.gd`), réutilisé par les deux
sequencers pour ne pas dupliquer `_translate_*`. Détail : [ARCHITECTURE](ARCHITECTURE.md) §7.7.

## Identité d'entité sur le wire

!!! success "Livré"
    Migration `instance_id` Godot → `entity.id` GECS (String UUID). Frontière unique
    via `EcsHelpers.resolve_id` / `ids_of` ; aucun `instance_id` ne fuit sur le chemin Intent.

L'`instance_id` Godot est un `int64` **local au process**, non déterministe entre
machines — inutilisable pour un serveur autoritaire. L'identité durable est
l'**`entity.id` GECS** : `String` UUID v4, posée à `World.add_entity()`, stable et
unique-dans-le-World, résolvable en O(1) via le registre `entity_id_registry`
(`world.get_entity_by_id(id)`).

**Deux registres tenus par le serveur (autorité) et répliqués :**

- **`entity.id`** (UUID String) : identité durable, transmise **une fois** dans
  `ENTITY_SPAWN`. Amorce le mapping ; sert aussi à la résolution différée des relations.
- **handle de session** (`u32`, compteur serveur) : alias compact alloué au spawn,
  mappé `handle ↔ entity.id` via `NetHandleRegistry` (`res://net/net_handle_registry.gd`).

Règle figée de sélection wire — le critère n'est **pas** reliable vs unreliable, mais
« l'entité est-elle déjà mappée des deux côtés au moment de l'envoi ? » :

- **`entity.id` String** là où il faut **amorcer/résoudre durablement** un mapping :
  `ENTITY_SPAWN` et la réplication des relations.
- **handle `u32`** partout où l'entité est **déjà connue des deux côtés** : `INTENT`
  (champs d'identité), `ENTITY_DESPAWN`, `STATE_SNAPSHOT`.

Le trafic par-tick référence donc le handle (compact), la mémoire reste en `entity.id`.
`peer_id` (u8, connexion) et `entity.id`/handle (gameplay) sont **deux espaces
disjoints** à ne jamais confondre.

## Session, ownership & anti-triche

!!! success "Livré (lot 1)"
    Roster de factions par peer, spawn événementiel des unités de départ, purge à la
    déconnexion, hook d'ownership câblé (permissif v1) + garde validité catalogue/cible active.

Le spawn devient **événementiel, par peer** (les `_spawn_starter` / `_spawn_faction`
au boot disparaissent).

**Modèle d'ownership.** Source de vérité = `CN_NetworkIdentity.peer_id`, posé au spawn
par le serveur, répliqué dans `ENTITY_SPAWN.owner_peer_id`. Invariant : le `peer_id`
d'une entité == le peer propriétaire de sa faction ; posé une fois, une entité ne
change pas de camp. `peer_id == 0` = serveur/neutre (ressources, environnement), non
commandable ; joueurs = `peer_id ≥ 1`.

**Cycle de vie session :**

- **Roster** : liste ordonnée de slots `{team, color}` attribués dans l'ordre d'arrivée
  (v1 : 2 slots localhost). Point d'attribution = `assign_faction(peer_id, choice := null)`
  (seam lobby : le choix faction+couleur viendra du lobby à terme).
- **Connexion** : après `WELCOME`, avant `replicate_all_to` — attribuer une faction,
  spawner ses unités taguées `CN_NetworkIdentity(peer_id)`, puis `register_entity`.
- **Late-join** : `replicate_all_to(peer_id)` renvoie l'état courant complet (unités du
  peer + celles des autres), positions à jour ; pas de cold-start.
- **Déconnexion** : `ServerReplication.purge_peer` retire les entités du peer (→
  `ENTITY_DESPAWN`), libère le slot de faction, recycle le `peer_id`.

**Anti-triche v1** dans `AuthoritativeSequencer._apply(intent, peer_id)`, **avant**
`translate` — ordre : ownership → validité → translate.

- **Validité catalogue/cible (ACTIVE)** : cell de `MoveIntent` valide ; cibles
  d'`Attack`/`Gather`/`AssignBuilders` résolvent en entité vivante ; `recipe_id`
  ∈ `BuildingCatalog` ; `RecruitIntent` porte `C_ProductionCapability` et
  `unit_id ∈ cap.produces`. Un Intent invalide est **rejeté + loggué** au sequencer.
- **Ownership (MODÈLE + HOOK, enforcement DIFFÉRÉ)** : `_ownership_ok` extrait le
  `CN_NetworkIdentity.peer_id` de chaque entité de l'Intent et le compare à l'émetteur.
  v1 **permissif** : logge le mismatch (observabilité de triche), **ne bloque pas**.

!!! warning "Forks ouverts"
    **F1 — politique d'enforcement ownership** (rejet total / filtrage des entités
    ownées / warn-only) : différée. **F2 — roster de factions vs enum `Team`** : v1
    réutilise `C_Faction.Team` (2 slots) ; généralisation N-factions symétriques liée
    au lobby + skinning. Clamping timestamp / rate-limit également hors périmètre v1.

## Fog of war & interest management

Le fog-of-war est scindé en deux moitiés **indépendantes**, reliées par un contrat :
le serveur décide *quelles données* arrivent (anti-triche), le client décide *ce qui
est montré* (rendu).

### Moitié serveur — interest management

!!! success "Livré (lot 2)"
    Interest management par peer dans `ServerReplication`, bi-rayon `C_Vision` /
    `C_Net_Vision`, distance Euclidienne au carré, despawn qualifié `reason:u8`.

**Deux rayons découplés**, invariant `C_Net_Vision.range > C_Vision.range` :

- **`C_Net_Vision`** (interest **serveur**, le grand) pilote la réplication. Rien n'est
  répliqué au-delà — **la frontière réseau est la frontière anti-triche**.
- **`C_Vision`** (révélation **client**, le petit) pilote ce que le joueur voit (moitié
  client). Présent sur la réplique via `define_components`, non utilisé par l'interest.

La **marge** entre les deux est une fuite bornée et assumée (~1–2 cells) : un cheater
RAM voit une unité 1–2 cells avant de la voir légalement.

`ServerReplication` tient un état **par peer** : `known` (répliquées), `ghosted`
(sous-ensemble : bâtiments hors-rayon conservés en fantôme, `ghosted ⊆ known`),
`pending_despawn`. Boucle 10 Hz par peer (`tick_interest()` avant `broadcast_snapshots()`) :

1. `net_visible(P)` = auto-vision (entités possédées, sans condition de portée) ∪
   révélées (viewer `C_Net_Vision`, test `dist_world² ≤ (range_cells × CELL)²`, **pas de `sqrt`**).
2. Diff vs `known` : entrée → `ENTITY_SPAWN` (arme `snap=true` sur `C_RenderInterp`) ;
   sortie → bâtiment (`is_ghostable`, présence `C_GridFootprint`) passe en `ghosted`
   (figé), unité → `ENTITY_DESPAWN reason=FOG_EXIT`.
3. `STATE_SNAPSHOT` = positions de `net_visible \ ghosted` uniquement.

**Raison de despawn** : `FOG_EXIT` (sortie de vision, retrait silencieux client, aucun
FX) vs `REMOVED` (retrait du World / mort, le client pose `C_Terminate` → FX). Un
bâtiment fantômé détruit est despawné **au prochain regard** (F3 tranché : différé).

### Moitié client — rendu tri-état

!!! success "Livré (lot 6)"
    Rendu tri-état via `FogManager` (`map/fog_manager.gd`) + `FogSystem`
    (`ecs/systems/s_fog.gd`, groupe client-only `fog` tiqué par `RemoteSequencer`).

Trois états par cell : **non-exploré** (noir), **exploré non-visible** (shroud grisé,
bâtiments fantômes affichés grisés, unités cachées), **visible** (plein). La visibilité
locale = union des disques `C_Vision` des répliques dont `owner_peer_id == my_peer_id`.
La mémoire d'exploration est monotone croissante, par-partie (non persistée disque).

Trois préoccupations orthogonales, découplées : (1) calcul d'état par cell (modèle,
amortissable), (2) rendu du shroud terrain (vue — v1 = 2ᵉ `TileMapLayer`, shader
différé), (3) occultation des entités (`display.visible`/`modulate` par cell). Tout est
client-pur, horloge RENDU ; ne touche ni la sim ni le réseau.

**Contrat d'intégration** (miroir des deux moitiés) : le serveur réplique tout dans
`C_Net_Vision` (protocole **position-only**, aucun flag `revealed`) et garde les
répliques de bâtiments vus hors-rayon ; le client cache localement tout ce qui est hors
`C_Vision` et affiche les bâtiments explorés grisés. Conséquences : pas de flicker au
bord `C_Vision`, pop-in masqué, révélation 100 % client.

!!! warning "À retravailler (finitions)"
    Le tileset shroud v1 est volontairement brut (construit au runtime). Polish différé :
    tuiles de shroud plus soignées (bords, raccords) ou passage au shader plein écran —
    isolé dans la **vue** (`FogManager.repaint_shroud()` + tileset), sans toucher au
    modèle ni à l'occultation.

## Articulation avec GECS Network

La couche réseau du framework GECS (`res://addons/gecs/network/`, read-only) est un
modèle de **réplication d'état orienté entité** : le serveur diffuse les propriétés de
composants (taguées par priorité `REALTIME`/`HIGH`/`MEDIUM`/`LOW`/`SPAWN_ONLY`/`LOCAL`),
gère le cycle de vie (`SpawnManager`, spawn/despawn/late-join), assigne des marqueurs
d'autorité par peer (`CN_LocalAuthority` / `CN_RemoteEntity` / `CN_ServerAuthority`),
synchronise les transforms via `MultiplayerSynchronizer`, sérialise les relations
(`SyncRelationshipHandler`, recipes `{r, tt, t}`), et réconcilie périodiquement.

**Ce qu'on garde de GECS (sans son transport)** : le modèle d'identité `entity.id`, le
shape conceptuel de recipe de relation `{r, tt, t}`, et `CN_NetworkIdentity` comme
simple composant de **données** (ownership `peer_id`). Les marqueurs d'autorité RPC ne
sont **pas** réutilisés (ils étaient posés par le `SpawnManager` RPC, écarté).

### Tension état-vs-Intents (encore à trancher)

GECS Network transmet de l'**état**, pas des intentions — divergence avec la cible
Tiny Warriors.

| | GECS Network | Tiny Warriors (cible) |
|---|---|---|
| Uplink | inputs synchronisés comme **état** (`C_PlayerInput` en HIGH) | **Intents** (commandes) via `ClientGateway` → `Sequencer` |
| Downlink | **état de composants** broadcasté par paliers + réconciliation | **conséquences** (snapshot), filtrées fog-of-war |
| Sim | systèmes gatés par autorité | fil de l'eau, réplication d'état 10 Hz, pas de tick déterministe |

- **Montant (commandes)** : tranché — le pipeline `InputManager → EventRouter →
  ClientGateway → AuthoritativeSequencer` reste la voie des **Intents**. Le modèle
  « input comme état synchronisé » de GECS est écarté (déterminisme, anti-triche).
- **Fog-of-war** : tranché — non fourni par GECS Network, réalisé **maison** par
  l'interest management par peer (ci-dessus).

!!! warning "À trancher — downlink"
    Adopter `SyncSender`/`SyncReceiver`/`SpawnManager` de GECS comme downlink (en
    gardant le Sequencer pour l'uplink Intents) **ou** conserver la couche snapshot
    maison actuelle. La première voie économise énormément de plomberie ; la seconde
    donne le contrôle total du fog-of-war et du format de snapshot. **Non tranchée** —
    la couche snapshot maison (interest management, delta+ack, contenu snapshot) porte
    déjà le downlink en pratique ; le choix reste à documenter en
    [ARCHITECTURE](ARCHITECTURE.md) le moment venu. Détails de réplication à venir :
    [Réplication (spec)](NETWORK_REPLICATION.md).
