# Synthèse — la couche réseau de GECS

> **Document de référence pour un agent.** Synthèse fidèle de la doc upstream
> `docs/gecs/network/` (10 fichiers), recoupée avec l'état réel du projet.
> But : comprendre **comment GECS synchronise**, et **comment ça s'articule (ou
> pas) avec la cible authoritative-server de Tiny Warriors** (SPECS §11,
> ARCHITECTURE §7).
>
> **Source de vérité = le code de l'addon** (`res://addons/gecs/network/`,
> **read-only**, voir [[feedback-no-addon-modification]]). Cette synthèse vit au
> niveau conceptuel ; tout détail critique (format exact des « recipes » de
> relation, matching d'entités inter-peers) **se vérifie dans le code** avant
> implémentation. Les points non vérifiés sont marqués ⚠️.

---

## 0. Où vit le code

La couche réseau n'est **pas** un addon séparé : elle est **bundlée dans le
plugin GECS**, sous `res://addons/gecs/network/`.

| Élément | Fichier |
|---|---|
| Surface RPC unique | `network_sync.gd` (`class_name NetworkSync`) |
| Cycle de vie entités | `spawn_manager.gd` |
| Envoi (batch par priorité) | `sync_sender.gd` |
| Réception (apply + garde echo) | `sync_receiver.gd` |
| Transform natif | `native_sync_handler.gd` |
| Relations | `sync_relationship_handler.gd` |
| Réconciliation périodique | `sync_reconciliation_handler.gd` |
| Session / peers | `network_session.gd` |
| Composants réseau | `network/components/cn_*.gd` |

> ⚠️ La doc upstream cite des chemins `addons/gecs_network/…` — **dans ce projet
> le chemin réel est `addons/gecs/network/…`**. Aucun addon `gecs_network`
> séparé n'est installé.

---

## 1. Le modèle en une phrase

GECS Network est un modèle de **réplication d'état orienté entité** : le serveur
**diffuse les propriétés de composants** (taguées par priorité) vers les
clients, gère le **cycle de vie** des entités (spawn/despawn/late-join), assigne
automatiquement des **marqueurs d'autorité** par peer, synchronise les
**transforms** via le `MultiplayerSynchronizer` natif de Godot, sérialise les
**relations**, et **réconcilie** périodiquement l'état complet pour corriger la
dérive. L'autorité serveur s'obtient en **gatant les systèmes** par marqueur /
groupe.

**Ce n'est pas** un modèle lockstep / commandes-seules-sur-le-wire. Il transmet
de **l'état**, pas des intentions. → tension avec la cible de Tiny Warriors,
voir §10.

---

## 2. Mise en place

Point d'entrée unique, **un seul `NetworkSync` par `World`** :

```gdscript
_network_sync = NetworkSync.attach_to_world(world)          # 2e arg optionnel : NetAdapter
_network_sync.debug_logging = true
_network_sync.reconciliation_interval = 30.0               # ADV-02, défaut 30 s
_network_sync.entity_spawned.connect(_on_entity_spawned)   # signaux directs, pas de middleware
_network_sync.local_player_spawned.connect(_on_local_player_spawned)
```

- `NetworkSync` doit être **enfant du `World`** et attaché **avant** toute
  connexion de peer (sinon late-join cassé).
- Pas d'objet de config : la priorité se déclare **par propriété** (§4).
- Transports via `TransportProvider` : `ENetTransportProvider` (défaut, natif)
  ou `SteamTransportProvider` (nécessite GodotSteam ; chargement dynamique, donc
  compile même sans l'extension). Backend custom via `NetAdapter`.
- Réglages dans **Project Settings > `gecs_network/sync/`** : `high_hz` (20),
  `medium_hz` (10), `low_hz` (2), `reconciliation_interval` (30 s). REALTIME =
  tick physique, hard-codé.

---

## 3. Composants réseau

| Composant | Rôle | Notes |
|---|---|---|
| `CN_NetworkIdentity.new(peer_id)` | **Obligatoire** sur toute entité réseau. Porte l'ownership. | `peer_id` : `0` = serveur (ennemis, projectiles, pickups) ; `1` = host-joueur ; `2+` = clients. |
| `CN_NetSync.new()` | **Obligatoire** pour toute sync de propriété (y compris spawn-only). | Scanne les composants au spawn, construit la table de priorités depuis les `@export_group`, pilote le pipeline d'envoi. |
| `CN_NativeSync.new()` | Optionnel. Crée un `MultiplayerSynchronizer` Godot pour position/rotation. | À **combiner** avec `CN_NetSync` (transform via natif, reste via NetSync). Props : `sync_position`, `sync_rotation`, `root_path`, `replication_interval`, `replication_mode`. |
| `CN_LocalAuthority` / `CN_RemoteEntity` / `CN_ServerAuthority` | Marqueurs d'autorité. | **Assignés automatiquement** par `SpawnManager` (remove-then-add idempotent). **Ne jamais les poser/retirer à la main.** |

**Bundles types** (dans `define_components()`, par concaténation d'array) :
- Joueur / unité à transform + état : `[CN_NetworkIdentity.new(pid), CN_NetSync.new(), CN_NativeSync.new()] + [...]`
- Projectile / spawn-only : `[CN_NetworkIdentity.new(pid), CN_NetSync.new()] + [...]`
- Suivi d'ownership sans sync auto : `[CN_NetworkIdentity.new(pid)]`

---

## 4. Synchronisation de propriétés — paliers de priorité

La priorité de sync se déclare **inline sur les propriétés** via
`@export_group(CN_NetSync.<TIER>)`. Toutes les props sous un sentinelle héritent
du palier jusqu'au groupe suivant. **Seules les `@export` sont sérialisées.**

| Palier | Fréquence | Transport | Pour |
|---|---|---|---|
| `REALTIME` | ~60 Hz | Unreliable | données temps réel critiques (rare) |
| `HIGH` | 20 Hz | Unreliable | vélocité, flags d'input, état d'animation |
| `MEDIUM` | 10 Hz | Reliable | HP, état d'IA, XP |
| `LOW` | 2 Hz | Reliable | inventaire, stats, upgrades |
| `SPAWN_ONLY` | une fois au spawn | Reliable | valeurs figées après spawn (vélocité initiale d'un projectile, couleur) |
| `LOCAL` | jamais | — | état purement client (prédiction, cache HUD) |

```gdscript
class_name C_NetVelocity
extends Component

@export_group(CN_NetSync.HIGH)
@export var direction: Vector3 = Vector3.ZERO   # 20 Hz

@export_group(CN_NetSync.LOCAL)
@export var predicted_position: Vector3 = Vector3.ZERO   # jamais transmis
```

> Au-dessus de 20 Hz → UDP unreliable (vitesse > fiabilité). 10 Hz et moins →
> reliable. `SPAWN_ONLY`/`LOCAL` sont **exclus** des tables dirty-tracking : un
> custom send handler enregistré dessus n'est **jamais** appelé (le spawn-only
> passe par `SpawnManager.serialize_entity`).

---

## 5. Cycle de vie — spawn / late-join

```text
1. Serveur : ECS.world.add_entity(entity)
2. SpawnManager détecte CN_NetworkIdentity → call_deferred("_deferred_broadcast")
3. Serveur pose les valeurs de composants (cette frame, APRÈS add_entity)
4. Fin de frame : _deferred_broadcast sérialise les @export de tous les CN_NetSync
5. rpc_broadcast_spawn() → payload à tous les clients
6. Client : instancie l'entité depuis sa scène, applique les données
7. _inject_authority_markers() : pose CN_LocalAuthority / CN_RemoteEntity / CN_ServerAuthority
```

**Règle d'or — poser les valeurs APRÈS `add_entity()`** : `define_components()`
tourne pendant `add_entity` et remet les défauts ; le broadcast différé capture
les valeurs de **fin de frame**.

```gdscript
ECS.world.add_entity(projectile)                 # défauts posés ici
projectile.get_component(C_NetPosition).position = spawn_pos   # APRÈS
projectile.get_component(C_NetVelocity).direction = dir
```

- **Late-join** : à la connexion d'un client, l'état complet du monde (incl.
  relations bundlées) est renvoyé pour reconstruire le graphe en une passe.
- **Ne jamais écrire de `@rpc` custom** pour spawn/sync — l'addon s'en charge.

---

## 6. Pipeline d'envoi / réception

```text
SyncSender._process(delta):
  pour chaque palier (REALTIME/HIGH/MEDIUM/LOW) dont l'intervalle est écoulé :
    pour chaque entité CN_NetSync :
      dirty = CN_NetSync.check_changes_for_priority(palier)
      si dirty non vide → batch dans le payload sortant
  → NetworkSync.rpc_sync_components_(un)reliable → clients

SyncReceiver.handle_sync_components(payload, sender):
  valide l'autorité de l'émetteur
  pour chaque update :
    _applying_network_data = true     # garde anti-echo
    apply via comp.set() (ou custom receive handler)
    CN_NetSync.update_cache_silent()  # met à jour le cache SANS marquer dirty
    _applying_network_data = false
```

**Garde anti-echo** : `CN_NetSync._applying_network_data`. Tant qu'il est `true`,
`SyncSender` saute le dirty-check du composant → une valeur reçue n'est jamais
re-broadcastée. **Ne pas écrire de propriété dans un callback de sync** sans
comprendre cette garde ; pour modifier en réception (blending), passer par un
**custom receive handler** (§8).

---

## 7. Modèle d'autorité (le cœur du multi)

Trois marqueurs, **assignés automatiquement** selon `peer_id` vs peer local :

| Owner de l'entité | Sur le serveur | Sur un client |
|---|---|---|
| Serveur (`peer_id=0`) | `CN_LocalAuthority` + `CN_ServerAuthority` | `CN_RemoteEntity` + `CN_ServerAuthority` |
| Host-joueur (`peer_id=1`) | `CN_LocalAuthority` | `CN_RemoteEntity` |
| Client (`peer_id=2+`) | `CN_RemoteEntity` | `CN_LocalAuthority` (sur ce client seulement) |

**Distinction clé** : `CN_ServerAuthority` = `peer_id == 0` **uniquement**. Le
host-joueur (`peer_id=1`) **n'est pas** server-authority. → Pour tester
l'ownership serveur, utiliser `has_component(CN_ServerAuthority)`, **jamais**
`CN_NetworkIdentity.is_server_owned()` (qui contourne le système de marqueurs).

### Patterns de query par autorité

```gdscript
# A — joueur local seul (input, caméra, feedback)
q.with_all([C_PlayerInput, CN_LocalAuthority])

# B — physique : ignorer les entités distantes (transform géré par MultiplayerSynchronizer)
q.with_all([C_NetVelocity]).with_none([CN_RemoteEntity])

# C — entités server-owned, sûr serveur+client (gating au niveau entité)
q.with_all([C_EnemyAI, CN_ServerAuthority, CN_LocalAuthority])

# D — comportement différent local vs distant (full physics vs anim-only) via sub_systems()

# E — gating de groupe entier côté serveur :
func _process(delta):
    world.process(delta, "input")
    world.process(delta, "physics")
    if multiplayer.is_server():
        world.process(delta, "server-authoritative")   # IA, spawn, loot
```

> **Piège Pattern E** : les callbacks Node (`_ready`, signaux, Timers) tournent
> sur **tous** les peers quel que soit le groupe → un système serveur-only qui
> utilise un signal/Timer doit garder explicitement `if not multiplayer.is_server(): return`.

**Discipline** : toujours inclure les marqueurs d'autorité dans les queries
(sinon traitement redondant + bugs). État exclusif : cooldowns/timers/compteurs
appartiennent à **un seul** système (le serveur), sinon double-incrément sur le host.

---

## 8. Relations sur le réseau (lien direct avec le Lot 6)

`SyncRelationshipHandler` sérialise les relations ECS via des **« creation
recipes »** : des dictionnaires légers encodant le composant de relation (classe
+ props exportées) et la **cible** (Entity / Component / Script) pour que
n'importe quel peer reconstruise le lien.

Comportements clés :
- **Résolution d'entité différée** : si la cible n'est pas encore spawnée chez le
  récepteur, la résolution est mise en attente et retentée à l'apparition.
- **Bundling au late-join** : les relations sont jointes au payload de world-state.
- **Validation de chemin** : tout script entrant est validé (`res://` +
  `ResourceLoader.exists`) avant instanciation.

> **C'est la confirmation du Lot 6** (ARCHITECTURE §8) : un `var target: Entity`
> n'est pas sérialisable ; une relation `R_BuildsFor` l'est nativement, via la
> recipe qui référence la cible et la résolution différée. C'est exactement la
> raison de migrer les liens persistants en relations **avant** le réseau.
> ⚠️ Le **format exact des recipes** et la **clé d'identité** utilisée pour
> référencer la cible (UUID `entity.id` ? autre ?) sont à **vérifier dans
> `sync_relationship_handler.gd`** au démarrage du branchement — ça conditionne
> la migration `entity_id` → UUID (voir §10).

> **✅ LIVRÉ — réimplémentation MAISON (lot NET_RELATIONS_WIRE, `addons/` écarté).**
> Le projet **ne dépend pas** de `SyncRelationshipHandler` : transport maison
> (`res://net/relation_replication.gd` serveur, `res://client/client_relation_applier.gd`
> client). Le **shape conceptuel `{r, tt, t}` est préservé** mais le chemin de script
> `r` est **interné en `rt:u8`** via un catalogue fermé (`RelationWireCatalog`) → plus
> de chemin `res://` sur le wire, **donc plus de validation de chemin entrant à faire**
> (la surface de confiance de l'addon disparaît). Clé d'identité = **`entity.id`** (UUID
> durable, résolution différée par `World.entity_added`), conforme à l'attendu ci-dessus.
> Différences voulues vs addon : **server-authoritative strict** (l'addon autorise le
> owner à émettre — pas nous), **owner-scoped + garde fog cible** (l'addon broadcast),
> **périmètre fermé** `R_Attacks`+`R_BuildsFor` (`R_BelongsTo` exclu, privacy Faction).
> Détails : `NET_RELATIONS_WIRE.md`, ARCHITECTURE §8.9.

---

## 9. Custom handlers, réconciliation

**Custom send/receive handlers** (`NetworkSync.register_send_handler` /
`register_receive_handler`, par **type de composant**, enregistrés en
`System._ready()` avec garde `null`) : interceptent le pipeline par défaut.
Usage canonique = **blending de correction serveur** (lerp au lieu de snap),
prédiction client.

- Send : retourne `{prop: val}` (envoie ça), `{}` (supprime), `null` (défaut).
- Receive : retourne `true` (géré, skip `comp.set()`) ou `false` (fallback).
- **Le framework appelle `update_cache_silent()` automatiquement** après le
  receive handler — **ne pas** l'appeler soi-même (double-cache).

**Réconciliation (ADV-02)** : `SyncReconciliationHandler` rebroadcaste
périodiquement l'état complet (serveur only) pour corriger la dérive (perte de
paquets, downsampling de priorité). Intervalle : `reconciliation_interval`
(défaut 30 s ; 5–10 s pour jeu rapide, `-1.0` = valeur ProjectSettings ;
`broadcast_full_state()` = one-shot serveur).

### Pièges fréquents (troubleshooting)
- `CN_NetSync` absent → **rien** n'est envoyé, même au spawn (cause n°1 de
  « spawn-only sans valeurs »).
- Valeurs posées **avant** `add_entity()` → écrasées par les défauts.
- `update_cache_silent()` est une méthode de **`CN_NetSync`** (le composant), pas
  de `NetworkSync` (le node).
- Mutations structurelles pendant sync/itération → passer par `cmd` (command
  buffer), jamais `world.*` direct.
- Un seul `NetworkSync` par World (garde anti double-attach).

---

## 10. Implications & tensions pour Tiny Warriors

Cette section est l'essentiel pour un architecte — **GECS Network ne recouvre
pas exactement la cible décrite dans SPECS §11 / ARCHITECTURE §7.**

### 10.1 Deux philosophies à réconcilier

| | GECS Network | Tiny Warriors (cible) |
|---|---|---|
| Sur le wire (montant) | rien de spécifique ; inputs synchronisés comme **état de composant** (`C_PlayerInput` en HIGH) | **Intents** sérialisés (commandes) via `ClientGateway` → `Sequencer` |
| Sur le wire (descendant) | **état de composants** broadcasté par paliers + transform natif + réconciliation | **conséquences** (snapshot), filtrées par fog-of-war |
| Sim | systèmes gatés par autorité, pas de tick déterministe imposé | **fil de l'eau** (temps réel, autorité serveur) ; réplication d'**état** à **10 Hz** (snapshots delta+ack), **pas** de tick de sim déterministe ; ordering par ordre d'arrivée des Intents |

Ce ne sont **pas** incompatibles, mais il faut **décider de l'articulation** :

- **Montant (commandes)** : le pipeline `InputManager → EventRouter →
  ClientGateway → Sequencer` (ARCHITECTURE §7) reste la voie des **Intents**.
  GECS Network ne le remplace pas — il ne sait transmettre que de l'état. Le
  modèle « input comme `C_PlayerInput` synchronisé » de GECS est une
  **alternative** qu'on a déjà écartée au profit des Intents (déterminisme,
  anti-triche dans l'`AuthoritativeSequencer`).
- **Descendant (réplication d'état)** : c'est là que GECS Network est
  directement utilisable comme **couche de « diffusion filtrée »** — `SyncSender`
  diffuse les propriétés de composants serveur→clients aux bons paliers
  (positions/anim en HIGH, HP en MEDIUM, etc.), `SpawnManager` gère
  spawn/despawn/late-join, `SyncRelationshipHandler` réplique les liens. **Le
  fog-of-war (filtrage par visibilité) n'est pas fourni** par GECS Network —
  il est désormais **réalisé maison** par un **interest management par peer**
  (lot 2, `NET_FOG_OF_WAR.md`) : `ServerReplication.build_snapshot_for(peer)` ne
  réplique que ce qui est dans le rayon réseau (`C_Net_Vision`) des viewers du
  peer (+ auto-vision), avec état par-peer `known`/`ghosted` et spawn/despawn
  ciblés. Ce choix vaut indépendamment du downlink retenu ci-dessous (la couche
  snapshot maison actuelle le porte directement).

**Décision ouverte à trancher avant le branchement** : adopter
`SyncSender`/`SyncReceiver`/`SpawnManager` comme downlink (et garder le Sequencer
pour l'uplink Intents), **ou** écrire une couche snapshot maison. La première
voie économise énormément de plomberie ; la seconde donne le contrôle total du
fog-of-war et du format de snapshot. **Pas encore tranchée** ; à documenter en
ARCHITECTURE §10 le moment venu.

### 10.2 Ce que ça valide dans le plan actuel

- **Lot 6 (relations)** : confirmé indispensable. `SyncRelationshipHandler`
  réplique les relations, pas les `var target: Entity`. → §8 ci-dessus.
  **✅ Réplication wire LIVRÉE en maison** (lot NET_RELATIONS_WIRE) : recipe
  `{src, rt, tt, t}` keyée `entity.id`, `rt:u8` interné, server-authoritative
  owner-scoped. La clé d'identité ⚠️ ci-dessous est **tranchée = `entity.id`**.
- **`entity_id` → UUID** : GECS Network identifie l'ownership via
  `CN_NetworkIdentity.peer_id`, mais le **matching d'une entité d'un peer à
  l'autre** (pour appliquer un update de propriété ou résoudre une cible de
  relation) repose sur une clé d'identité ⚠️ **à identifier dans le code**
  (`spawn_manager.gd` / `sync_relationship_handler.gd`). Notre migration wire
  `instance_id` → `entity.id` doit s'aligner sur **cette** clé. À vérifier en
  priorité.
- **Scoping spatial (ARCHITECTURE §10)** : GECS Network impose **un
  `NetworkSync` par `World`** → renforce l'argument « état spatial scoped-World »
  plutôt que façade statique globale-process. Et il **ne réplique pas la map** :
  cohérent avec « topologie A\* rebuild-able, occupation = index dérivé
  reconstruit côté client » — on ne synchronise pas `_spot_claims`, on réplique
  `C_GridSpot`/`C_GridFootprint` et on rebuild l'index.
- **Sequencer solo/multi (ARCHITECTURE §7.7)** : le split
  `LocalSequencer`/`AuthoritativeSequencer` correspond bien au gating
  serveur-only (Pattern E + `multiplayer.is_server()`).
- **Ownership `CN_NetworkIdentity.peer_id` exploité côté serveur (lot 1,
  `NET_OWNERSHIP_SESSION`)** : le `peer_id` d'ownership n'est plus seulement
  **transporté** (posé au spawn, répliqué dans `ENTITY_SPAWN.owner_peer_id`) — il
  est désormais **lu côté serveur pour valider** : `AuthoritativeSequencer._ownership_ok`
  extrait le `peer_id` propriétaire de chaque entité d'un Intent et le compare au
  `peer_id` émetteur (hook permissif v1 : logge le mismatch, ne bloque pas — fork
  F1). L'attribution faction↔peer (roster serveur) garantit l'invariant
  `CN_NetworkIdentity.peer_id` == peer propriétaire de la faction.
- **Détection de changement delta+ack (lot 3, `NET_DELTA_ACK`)** : notre
  réplication incrémentale **reprend l'idée du dirty-cache de `CN_NetSync`**
  (comparer la valeur courante à un cache pour n'envoyer que les changements),
  mais l'adapte à l'architecture auth-server maison sur deux points clés :
  (a) la détection vit dans `ServerReplication` **par comparaison** (`last_values`),
  **hors de l'ECS** — aucun composant `C_NetDirty`, zéro intrusion sim (vs le
  dirty-tracking intégré au composant côté GECS) ; (b) la baseline n'est **pas
  globale** mais **par-peer via ack** (ring de changesets + `acked_tick`), ce qui
  donne l'auto-réparation sur perte et le fallback resync sans état
  par-entité-par-peer. C'est la traduction « transport maison » du concept GECS,
  pas sa réutilisation (l'addon reste écarté, §0).
- **Dérivation de présentation serveur-side sans coupler la sim au réseau (lot 4,
  `NET_SNAPSHOT_CONTENT`)** : l'état d'animation répliqué (action / facing / carry /
  depleted) est **dérivé côté serveur** par `AnimResolveSystem` (groupe LOGIC
  `capture`, hors `C_Display`) via la SSOT `AnimResolver.resolve(entity)`, qui **LIT
  la sim et écrit `C_ResolvedAnim`** — elle n'écrit **jamais** dans la sim.
  `ServerReplication` se contente de **lire** `C_ResolvedAnim` pour l'encoder. La
  logique ECS reste donc **indépendante du réseau** (cohérent §10.1) : aucun système
  de gameplay ne sait qu'il est répliqué ; seul un système de *capture* dédié
  matérialise l'état de présentation, consommé uniformément par `AnimationSystem`
  (sim comme réplique, où `C_ResolvedAnim` est rempli par l'application de snapshot).

### 10.3 Règles d'or à retenir pour l'implémentation
1. `CN_NetSync` sur **toute** entité synchronisée (sinon rien ne part).
2. Poser les valeurs **après** `add_entity()`.
3. Déclarer la priorité par `@export_group` ; **seules les `@export` partent**.
4. Ne **jamais** poser/retirer les marqueurs d'autorité à la main.
5. Pas de `@rpc` custom ; pas de `world.*` direct pendant la sync (→ `cmd`).
6. Un seul `NetworkSync` par World.
7. Addon **read-only** : si un comportement surprend, chercher la cause côté
   projet d'abord ([[feedback-no-addon-modification]]).

---

## Index documentaire upstream

| Fichier | Contenu |
|---|---|
| `docs/gecs/network/architecture.md` | pipeline de handlers, flows spawn/sync/relation/réconciliation |
| `docs/gecs/network/authority.md` | modèle d'autorité, patterns de query A–E |
| `docs/gecs/network/components.md` | `CN_*` en détail |
| `docs/gecs/network/sync-patterns.md` | continuous vs spawn-only, paliers, LOCAL |
| `docs/gecs/network/custom-sync-handlers.md` | send/receive handlers (prédiction, blending) |
| `docs/gecs/network/configuration.md` | `attach_to_world`, ProjectSettings, transports, `NetAdapter` |
| `docs/gecs/network/best-practices.md` | discipline de query/bande passante, état exclusif |
| `docs/gecs/network/troubleshooting.md` | pièges fréquents |
| `docs/gecs/network/migration-v1-to-v2.md` | rupture v0.1.x→v1.0.0 (`SyncConfig` supprimé, etc.) |
| `docs/gecs/network/examples.md` | `example_network/` commenté |
