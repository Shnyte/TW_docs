# Pipeline d'entrée et séquencement — Spec technique

> Document de référence pour l'implémentation. Lu par les agents en complément
> de `SPECS.md` (fonctionnel) et `AGENT_ONBOARDING.md` (procédural).
> Cible : architecture authoritative-server, simulation déterministe 10 Hz.
> État actuel : couche serveur non branchée, pipeline client à implémenter.

---

## 1. Vue d'ensemble

Quatre composants côté client + un côté serveur. Chacun a un rôle unique,
non recouvrant.

```
   ┌──────────────────────────────────────────────────────────────────┐
   │                            CLIENT                                │
   │                                                                  │
   │  Périph ─► InputManager  ─signaux─►  EventRouter                 │
   │           (node de scène)           (node de scène)              │
   │                                          │                       │
   │                            ┌─────────────┼─────────────┐         │
   │                            ▼             ▼             ▼         │
   │                       LocalAction    UI direct      Intent       │
   │                            │       (caméra,           │          │
   │                            │        panneaux,         │          │
   │                            │        modes UI)         │          │
   │                            └────┐                 ┌───┘          │
   │                                 ▼                 ▼              │
   │                              ┌────────────────────────┐          │
   │                              │   ClientGateway        │          │
   │                              │   (autoload)           │          │
   │                              │   - apply_local()      │          │
   │                              │   - submit_intent()    │          │
   │                              │   - drain_inbound()    │          │
   │                              └────────────────────────┘          │
   │                                  │              │   ▲            │
   │                          inject  │       send   │   │ receive    │
   │                                  ▼              ▼   │            │
   │                            ECS local         Outbox Inbox        │
   │                                                                  │
   └──────────────────────────────────────────│──────│────────────────┘
                                              ▼      │
                                       ┌─────────────────┐
                                       │   Transport     │ (loopback ou ENet)
                                       └─────────────────┘
                                              │      ▲
   ┌──────────────────────────────────────────│──────│────────────────┐
   │                            SERVER        │      │                │
   │                                          ▼      │                │
   │                                       Inbox   Outbox             │
   │                                          │      ▲                │
   │                                          ▼      │                │
   │                                   ┌──────────────────┐           │
   │                                   │   Sequencer      │           │
   │                                   │   - validate     │           │
   │                                   │   - enqueue      │           │
   │                                   │   - log          │           │
   │                                   │   - inject       │           │
   │                                   └──────────────────┘           │
   │                                          │                       │
   │                                          ▼                       │
   │                                   World ECS autoritaire          │
   │                                          │                       │
   │                                          ▼                       │
   │                                   Snapshotter                    │
   │                                   (filtré par peer)              │
   │                                          │                       │
   │                                          ▼                       │
   │                                       Outbox                     │
   └──────────────────────────────────────────────────────────────────┘
```

Trois cadences :

- **60 Hz** : InputManager + EventRouter (contexte UI frais).
- **10 Hz** : ClientGateway.drain_inbound, Sequencer.tick (logique de jeu).
- **60 Hz rendu** : ECS rendu, interpolation visuelle.

---

## 2. Composants

### 2.1 InputManager

**Statut** : existant (`res://input/input_manager.gd`), à refactorer.
**Type** : **node de scène**, instancié par la scène de partie. **Pas autoload.**

**Rôle** :

- Recevoir les actions G.U.I.D.E (clic, drag, hotkey, axes).
- Qualifier les gestes ambigus (drag vs click à 5 px).
- Émettre des **signaux** d'events sémantiques bruts.

**Non-responsabilités** :

- Ne pose plus aucun composant ECS.
- Ne connaît pas la sélection courante, ni les modes de jeu, ni ce qui est
  sous le curseur.

**API publique (signaux émis)** :

```gdscript
signal click(world_pos: Vector2, modifiers: Dictionary)
   # modifiers = {ctrl: bool, shift: bool, alt: bool}
signal right_click(world_pos: Vector2, modifiers: Dictionary)
signal drag_completed(rect: Rect2, modifiers: Dictionary)
signal hotkey_pressed(action_name: String)
signal camera_axis(value: Vector2)
```

**Changements vs existant** :

- Retrait de `_event_entity`, `_emit_click_select`, `_emit_box_select`.
- Retrait de la dépendance directe à `Entity` / `C_SelectionEvent`.
- Conserve la détection drag-vs-click et la liaison G.U.I.D.E.

### 2.2 EventRouter

**Statut** : nouveau (`res://input/event_router.gd`).
**Type** : **node de scène**, instancié par la scène de partie. **Pas autoload.**

**Pourquoi pas autoload** :

- N'a de sens qu'en contexte de gameplay (pas en menu, pas en lobby).
- Dépend du contexte de jeu actif (sélection courante, mode UI).
- Cycle de vie naturellement aligné sur la scène de partie.

**Rôle** :

- Écouter les signaux de l'InputManager.
- Consulter le contexte de jeu (sélection, ce qu'il y a sous le curseur, mode UI).
- Décider de la nature de chaque event :
  1. mute l'UI Godot directe (caméra, panneaux, modes UI),
  2. fabrique une `LocalAction` → `ClientGateway.apply_local()`,
  3. fabrique un `Intent` → `ClientGateway.submit_intent()`,
  4. swallow (event sans effet dans ce contexte).

**Périmètre version minimale (premier jet)** :

- Pas de machine d'état des modes UI (un seul mode implicite : normal).
- Connaît la sélection courante via lecture ECS (en lecture seule, pas en écriture).
- Reproduit le périmètre fonctionnel des scènes test (`test_01`, `test_02`, `test_04`).
- À enrichir quand la pose de bâtiments arrivera (mode placement explicite).

**API publique** :

```gdscript
class_name EventRouter extends Node

@export var input_manager: InputManager
@export var gateway: ClientGateway   # injecté par la scène

# Connecté aux signaux de input_manager dans _ready.
# Aucune méthode publique nécessaire au premier jet — tout passe
# par les callbacks de signaux.
```

### 2.3 ClientGateway

**Statut** : nouveau (`res://client/client_gateway.gd`).
**Type** : autoload (`ClientGateway`).

**Pourquoi autoload** :

- Doit exister avant le lancement d'une partie (connexion au serveur en amont).
- Survit aux changements de scène (lobby → partie → fin de partie).
- Mutex unique d'écriture ECS local.

**Rôle** :

- Recevoir les `LocalAction` et `Intent` du `EventRouter`.
- **Estampiller chaque `Intent`** avec l'horloge locale du client (`client_ts`)
  au moment du `submit_intent`. Le Gateway ne connaît **aucun tick** — il
  n'utilise que son horloge monotone.
- Maintenir la connexion réseau (ou le loopback in-process). À la première
  connexion, envoie son horloge initiale au serveur pour calibrage.
- Drainer l'Inbox (snapshots reçus) **juste avant** chaque `tick_logic` ECS.
- Être le seul écrivain de composants gameplay dans l'ECS local.

**API publique** :

```gdscript
class_name ClientGateway extends Node

enum Mode { LOOPBACK, NETWORKED }
var mode: Mode

# Lifecycle
func connect_loopback(local_sequencer: Sequencer) -> void
func connect_networked(transport: NetworkTransport) -> void
func disconnect() -> void

# Pipeline d'entrée (appelé par EventRouter)
func apply_local(action: LocalAction) -> void
func submit_intent(intent: Intent) -> void
   # Implémentation : intent.client_ts = Time.get_ticks_msec()
   #                  → _sequencer.submit(intent) en loopback
   #                  → transport.send(intent) en networked

# Pipeline de sortie (appelé par le bootstrap de scène avant tick_logic)
func drain_inbound() -> void

# État (lu par EventRouter et HUD)
func get_selection_snapshot() -> Array[int]   # IDs entités sélectionnées
```

**Note sur le tick** : le Gateway **n'expose plus** `current_tick()`. Le tick
autoritaire est un détail interne au serveur, jamais partagé. Le client
travaille uniquement avec son horloge locale `Time.get_ticks_msec()`.

**Invariant** :

- **Seul** `ClientGateway` modifie des composants gameplay sur les entités
  de l'ECS local. Toute autre écriture est un bug.

**Mode loopback (solo / prototype)** :

- `submit_intent()` appelle directement `local_sequencer.submit(intent)`.
- `drain_inbound()` lit les composants posés par le Sequencer dans le même
  monde ECS (pas de copie, pas de snapshot).

**Mode networked (futur)** :

- `submit_intent()` sérialise et envoie via `transport.send()`.
- `drain_inbound()` lit les paquets reçus par `transport`, désérialise, applique.

### 2.4 Sequencer (refactor)

**Statut** : existant (`res://sequencer/sequencer.gd`), à refactorer.
**Type** : instance possédée — par le `ClientGateway` en loopback, par un
node serveur dédié en networked. **Pas autoload.**

**Décision projet (révisée 2026-05)** : deux fichiers distincts, deux rôles
distincts. Le fichier actuel `res://sequencer/sequencer.gd` est renommé
`local_sequencer.gd` et devient minimaliste (tuyau). Le futur
`authoritative_sequencer.gd` sera créé quand le serveur dédié arrivera.
Référence transverse : `ARCHITECTURE.md` §7.7.

#### 2.4.A `LocalSequencer` (solo / loopback)

**Fichier** : `res://sequencer/local_sequencer.gd`.
**Classe** : `LocalSequencer extends Node`.
**Type** : instance possédée par le `ClientGateway` en mode loopback. Pas autoload.

**Rôle** : tuyau pur entre le client et son propre ECS local.

- Recevoir les `Intent` via `submit(intent)`, les buffer jusqu'au prochain tick.
- À chaque `tick(delta)` (10 Hz), dispatcher chaque Intent par type via `_translate_*`
  qui pose les composants-événements dans l'ECS.

**Non-responsabilités** (par décision projet) :

- **Aucune validation anti-triche.** Pas de clamping timestamp, pas de
  vérification ownership, pas de vérification catalogue.
- Pas de `register_peer` / `unregister_peer` — un seul « peer » implicite
  (le joueur local), pas de notion de delta horloge.
- Pas de log autoritaire pour replay (déplacé hors scope V1 ; reviendra
  côté serveur quand pertinent).

**Raison** : en solo, le client est sa propre source d'Intents. Il n'a
aucun incentive à se protéger contre lui-même. Si le joueur veut tricher
dans sa partie (mod, cheatcode), c'est sa partie. Garder du code de
protection inerte alourdit le fichier sans bénéfice.

**API publique** :

```gdscript
class_name LocalSequencer extends Node

func set_world(world: World) -> void
func set_catalog(catalog: BuildingCatalog) -> void   # injecté par le bootstrap

func submit(intent: Intent) -> void                  # mise en file
func tick(delta: float) -> void                      # 10 Hz, dispatch + ECS
```

**Cycle interne** :

```
submit(intent)  → _pending.append(intent)

tick(delta)     → _elapsed += delta
                  si _elapsed >= TICK_INTERVAL :
                      _elapsed -= TICK_INTERVAL
                      pour chaque intent in _pending :
                          _translate(intent)
                      _pending.clear()
```

Aucun tri (ordre FIFO d'arrivée). Aucun rejet. Aucun log.

#### 2.4.B `AuthoritativeSequencer` (multi / serveur dédié, futur)

**Fichier** : `res://sequencer/authoritative_sequencer.gd` (**à créer**
quand le réseau sera branché).
**Classe** : `AuthoritativeSequencer extends Node`.
**Type** : instance possédée par un node serveur dédié, dans un process
distinct du client.

**Rôle** : filtre autoritaire entre le réseau et l'ECS serveur.

- Recevoir les `Intent` depuis le transport (potentiellement hostiles).
- **Convertir `client_ts` → `server_ts`** via delta calibré au handshake.
- **Valider** : clamping timestamp (`MAX_LATE_MS` / `MAX_AHEAD_MS`),
  ownership (peer_id a-t-il le droit de bouger ces unités ?), cohérence
  payload vs catalogue serveur (recipe_id existe ? footprint connu ?).
- Ordonner déterministiquement par `(server_ts, peer_id)`.
- Logger en append-only (replay).
- Injecter dans l'ECS serveur, broadcaster les conséquences via snapshots.

**API anticipée** (à finaliser au moment de l'implémentation réseau) :

```gdscript
class_name AuthoritativeSequencer extends Node

func set_world(world: World) -> void
func set_catalog(catalog: BuildingCatalog) -> void   # catalogue serveur
func set_logger(logger: SequencerLog) -> void

func register_peer(peer_id: int, client_clock_at_handshake: int) -> void
func unregister_peer(peer_id: int) -> void

func submit(intent: Intent, peer_id: int) -> void    # vient du transport
func tick(delta: float) -> void
```

La gestion des horloges (§2.4.1) reste pertinente pour ce sequencer
autoritaire. Elle ne s'applique pas au `LocalSequencer`.

**Côté client en mode networked** : pas de Sequencer du tout. Le
`ClientGateway` envoie directement au transport et consomme les snapshots
reçus pour mettre à jour son ECS répliqué.

**Changements vs existant** :

- API renommée : `submit(intent: Intent)` remplace
  `receive_intention(peer_id, tick, payload)`.
- `_inject_into_ecs` devient `_translate(intent)` — table de dispatch par
  type d'`Intent` (RefCounted, pas Dictionary).
- Séparation explicite de `_validate()` (rejet) et `_enqueue()` (tri).
- **Ordering par timestamp horloge, pas par tick.** Le tick autoritaire
  reste un mécanisme interne (rythme de simulation), invisible des intents.
- En mode loopback : `peer_id` implicite (0), `delta_horloge = 0`
  (Gateway et Sequencer partagent la même `Time.get_ticks_msec()`).
- Retrait des raccourcis `emit_intent()` et `emit_gather_intent_local()`
  (déplacés vers `ClientGateway.apply_local` ou `submit_intent`).

**API publique** :

```gdscript
class_name Sequencer extends Node

# Configuration
func set_world(world: World) -> void
func set_logger(logger: SequencerLog) -> void

# Calibrage horloges (cf. §2.4.1)
func register_peer(peer_id: int, client_clock_at_handshake: int) -> void
func unregister_peer(peer_id: int) -> void

# Pipeline
func submit(intent: Intent, peer_id: int = 0) -> void
func tick(delta: float) -> void   # appelé par le bootstrap ECS avant tick_logic
```

### 2.4.1 Gestion des horloges

Le client ne connaît pas le tick du serveur. Il estampille chaque `Intent`
avec son `Time.get_ticks_msec()` local. Le serveur convertit ce timestamp
en référentiel serveur via un **delta calibré à la connexion**.

**Calibrage initial (handshake)** :

```
C → S : HELLO(client_clock = T_c0)
        S note T_s0 = now_server()
S → C : HELLO_ACK(server_clock = T_s0)
        C note T_c1 = now_client() à la réception

RTT estimé   : T_c1 - T_c0
delta_peer   : T_s0 - T_c0 - (T_c1 - T_c0) / 2
               → server_ts ≈ client_ts + delta_peer
```

Algorithme de Cristian, suffisant pour démarrer. Le serveur stocke
`_clock_delta_per_peer[peer_id] = delta_peer` via `register_peer()`.
Le raffinement continu du RTT (moyenne glissante sur les acks) est un TODO
documenté en §8.

**Conversion à la réception** :

```gdscript
func submit(intent: Intent, peer_id: int = 0) -> void:
    if intent.peer_id < 0: intent.peer_id = peer_id
    var delta := _clock_delta_per_peer.get(peer_id, 0)
    intent.server_ts = intent.client_ts + delta
    if not _validate(intent): return
    _enqueue(intent)
```

**Validation par clamping (anti-triche)** :

```gdscript
const MAX_LATE_MS  := 500   # tolérance pour gros pings
const MAX_AHEAD_MS := 50    # tolérance pour fluctuations / horloge légèrement avance

func _validate(intent: Intent) -> bool:
    var now := Time.get_ticks_msec()
    if intent.server_ts < now - MAX_LATE_MS:  return false   # trop ancien
    if intent.server_ts > now + MAX_AHEAD_MS: return false   # manipulation future
    return true
```

Les seuils sont des paramètres serveur, ajustables selon le réseau
(LAN strict vs WAN large).

**Mode loopback (solo)** :

En loopback, pas de calibrage : `_clock_delta_per_peer[0] = 0` au
`connect_loopback`. Le `client_ts` du Gateway sert directement de
`server_ts`. Pipeline identique au mode networked — pas de branche
conditionnelle.

**Replay** :

Le log autoritaire stocke `(server_ts, peer_id, intent_payload)`. Rejouable
tel quel, propriété centrale du sequencer canonique préservée.

---

## 3. Types

### 3.1 Intent

**Base** : `RefCounted`. Format détaillé à valider avec l'utilisateur
(workflow et sérialisation à définir séparément).

```gdscript
class_name Intent extends RefCounted

# Champs communs
var peer_id: int = -1        # rempli par Gateway/transport
var client_ts: int = -1      # ms depuis démarrage process client,
                             # rempli par ClientGateway au submit_intent
                             # via Time.get_ticks_msec()
var server_ts: int = -1      # ms en référentiel serveur,
                             # rempli par Sequencer à la réception
                             # via client_ts + _clock_delta_per_peer[peer_id]
                             # (en loopback : delta=0, donc server_ts = client_ts)

# Méthodes attendues sur chaque sous-classe :
func to_dict() -> Dictionary
static func from_dict(d: Dictionary) -> Intent
```

**Note sur les horloges** :

Les Intents portent **deux** timestamps complémentaires :
- `client_ts` : horloge locale du client à l'émission. Sérialisé sur le wire.
  Permet au serveur de calculer la latence et de mesurer le RTT.
- `server_ts` : horloge serveur correspondante, calculée par le Sequencer
  à partir du `client_ts` et du delta calibré pour ce peer. Sert à
  l'ordering déterministe `(server_ts, peer_id)` et au log autoritaire.
  **Non transmis sur le wire** dans le sens client→serveur (c'est le
  serveur qui le calcule). Inclus dans le log pour le replay et dans les
  snapshots descendants si le client en a besoin.

Le client **ne connaît jamais** le tick autoritaire. Le tick est un
mécanisme interne au serveur (rythme de simulation), invisible des intents.

**Sous-classes (périmètre initial)** :

```
MoveIntent     : entity_ids: Array[int], destination_node_id: int
AttackIntent   : entity_ids: Array[int], target_id: int
GatherIntent   : entity_ids: Array[int], source_id: int
BuildIntent    : recipe_id: StringName, target_cell: Vector2i, peon_ids: Array[int]
CancelIntent   : entity_ids: Array[int]
```

**Note de cohérence avec le pathfinding** :

Le projet utilise un graphe A* en quinconce dont l'API publique est
**node-id-based** (cf. `docs/project/refactor/ARCHI_PATHFINDING.md`,
règles d'or §9). Toute donnée de position **qui transite sur le réseau**
doit utiliser des `node_id` (int), pas des `Vector2` :

- déterministe par construction (pas d'imprécision flottante entre clients),
- compact (un int vs deux floats),
- `PathfinderGraph` est le seul détenteur du couple id ↔ position monde.

**Conversion à la frontière Intent → composant ECS** :

- L'`EventRouter` résout le `node_id` au moment où il fabrique l'`Intent` :
  `MapManager.graph.closest_node_id(world_pos)`.
- Le `Sequencer` valide l'`Intent` (`MapManager.graph.has_node(id)`
  + `not is_node_disabled(id)`), puis traduit en composant ECS. Pour
  `MoveIntent` : pose un `C_MoveOrder.destination = MapManager.graph.node_position(id)`.
- `C_MoveOrder` reste en `Vector2` (consommation immédiate par
  `PathfindingSystem`, qui appelle `find_path_ids(from_world, to_world)`).
  Aucune modification du pipeline pathfinding existant.

**Cas particulier `BuildIntent`** :

La pose d'un bâtiment est sémantiquement **cell-based** (footprint en cells,
le placement désactive ensuite les 5 nodes de chaque cell couverte).
`target_cell: Vector2i` est donc le bon type, déterministe et stable
sous sérialisation.

### 3.2 LocalAction

**Base** : `RefCounted`. Non sérialisable (ne transite jamais).

```gdscript
class_name LocalAction extends RefCounted
# Pas de champ commun obligatoire au premier jet
```

**Sous-classes (périmètre initial)** :

```
SelectionAction :
   variant : SelectionVariant  # CLICK_SINGLE | CLICK_ADDITIVE | BOX
   click_pos : Vector2         # si CLICK_*
   box_rect  : Rect2           # si BOX
```

---

## 4. Cycle de vie

### 4.1 Démarrage de l'application

1. Autoloads chargés dans l'ordre : `ECS` (framework), 
   `ClientGateway`.
2. `ClientGateway` est en état **déconnecté**. Pas de mode actif.

### 4.2 Lancement d'une partie (solo / loopback)

1. Scène de partie chargée.
2. La scène instancie son `World` ECS, son `default_systems`, et **un
   `Sequencer` local**.
3. La scène appelle `ClientGateway.connect_loopback(local_sequencer)`.
4. La scène instancie son `EventRouter`, branche `input_manager` et `gateway`.
5. Le pipeline est opérationnel.

### 4.3 Lancement d'une partie (networked, futur)

1. Étapes 1-2 idem (pas de Sequencer local).
2. `ClientGateway.connect_networked(transport)` — connexion ENet/Steam.
3. EventRouter instancié pareil. Le pipeline est opérationnel.

### 4.4 Ordre par tick (mode loopback)

```
   _physics_process(delta):
	   Sequencer.tick(delta)              # validate + enqueue + log + inject
	   ClientGateway.drain_inbound()      # no-op en loopback (même monde)
	   default_systems.tick_logic(delta)  # input → physics → sim → bg → run-last

   _process(delta):
	   default_systems.tick_render(delta) # animation → render
```

En networked, `drain_inbound()` n'est plus un no-op : il consomme les
snapshots reçus du serveur et pose les composants correspondants.

**Le tick reste un mécanisme interne au Sequencer.** Il découpe la file
d'`Intent` en lots à traiter (le `_run_tick` interne s'incrémente toutes
les `TICK_INTERVAL` secondes). Mais ce tick **n'apparaît dans aucune
`Intent`** : l'ordering se fait par `(server_ts, peer_id)`, pas par tick.
Le client peut donc soumettre une `Intent` à tout moment sans rien savoir
de la cadence serveur.

---

## 5. Plan d'implémentation séquencé

Chaque étape laisse le projet jouable.

### Étape 1 — Squelettes des types

- Créer `res://client/intent/intent.gd` (base RefCounted).
- Créer les sous-classes : `move_intent.gd`, `attack_intent.gd`,
  `gather_intent.gd`, `build_intent.gd`, `cancel_intent.gd`.
- Créer `res://client/local_action/local_action.gd` + `selection_action.gd`.
- Format `to_dict`/`from_dict` : stub minimal, à raffiner.
- **Critère de fin** : classes compilables, `refs_validate_project` = 0 issue.

### Étape 2 — `ClientGateway` (squelette)

- Créer `res://client/client_gateway.gd`.
- Enregistrer comme autoload `ClientGateway`.
- Méthodes `apply_local`, `submit_intent`, `drain_inbound`, `connect_loopback`
  implémentées en mode loopback uniquement.
- Pas encore utilisé par quoi que ce soit.
- **Critère de fin** : projet démarre, autoload visible, méthodes appelables
  depuis console de debug.

### Étape 3 — Refactor du `Sequencer`

- Renommer `receive_intention()` → `submit(intent, peer_id=0)`.
- Remplacer la consommation `Dictionary` par dispatch sur sous-classes
  d'`Intent`.
- Séparer `_validate` / `_enqueue`.
- Conserver `_log_intention` (encore stub, append-only à brancher plus tard).
- Conserver `emit_intent` et `emit_gather_intent_local` **temporairement**
  comme proxies vers la nouvelle API (déprécation à l'étape 7).
- **Critère de fin** : le pipeline `Sequencer.submit(MoveIntent.new(...))`
  pose un `C_MoveOrder` sur les entités cibles, exactement comme avant.

### Étape 4 — `EventRouter` minimal

- Créer `res://input/event_router.gd`.
- Branché sur les signaux de l'InputManager (étape 5 fera émerger les signaux ;
  pour l'instant : appel direct en bouchant l'écart).
- Version minimale : transcrit click/right-click/drag → `SelectionAction`
  ou `Intent` (selon contexte minimal).
- Posé en node de scène dans `test_02` en premier lieu.
- **Critère de fin** : `test_02` continue à fonctionner avec le pipeline
  complet : InputManager → EventRouter → Gateway → Sequencer → ECS.

### Étape 5 — Refactor `InputManager`

- Retrait de la pose directe de `C_SelectionEvent`.
- Retrait de `_event_entity`.
- Émet uniquement des signaux (`left_click`, `right_click`, `drag_completed`,
  `hotkey_pressed`, `camera_position`, `camera_zoom`).
- Conserve la qualification drag-vs-click et la liaison G.U.I.D.E.
- **Critère de fin** : `input_manager.gd` ne contient plus aucune référence
  à `Entity`, `C_*` ou `ECS.world`.

### Étape 6 — Migration des scènes test

- `test_01`, `test_02`, `test_04` : remplacer les usages directs de `_input`
  par EventRouter + Gateway.
- Conserver le comportement de jeu identique (test témoin).
- **Critère de fin** : trois scènes jouables comme avant, mais via le pipeline.

### Étape 7 — Dépréciation des raccourcis

- Retirer `Sequencer.emit_intent()` et `Sequencer.emit_gather_intent_local()`.
- Vérifier que tous les callsites passent par `ClientGateway`.
- **Critère de fin** : `refs_validate_project` = 0 issue ;
  `refs_find_usages` sur les méthodes retirées = aucune référence.

---

## 6. Migration depuis l'existant — tableau de change

| Élément actuel | Devient | Étape |
|---|---|---|
| `InputManager.gd` (pose `C_SelectionEvent`) | Émet signaux uniquement | 5 |
| `InputManager._event_entity` | Supprimé | 5 |
| `Sequencer.receive_intention(peer_id, tick, payload)` | `Sequencer.submit(intent, peer_id)` | 3 |
| `Sequencer.emit_intent(component)` | Déprécié → `ClientGateway.submit_intent(intent)` | 3 puis 7 |
| `Sequencer.emit_gather_intent_local(peons, source)` | Déprécié → `ClientGateway.submit_intent(GatherIntent.new(...))` | 3 puis 7 |
| Tests : `_input` direct posant `C_*` | Pipeline complet via EventRouter | 6 |
| `_inject_move_order` / `_inject_gather_order` (Sequencer) | `_translate` par dispatch sur sous-classes Intent | 3 |
| Pas de point d'écriture unique ECS | `ClientGateway` = mutex unique | 2 |

---

## 7. Tests et validation

### Tests fonctionnels (par étape)

- Étapes 3, 4, 6 : les scènes `test_01`, `test_02`, `test_04` restent
  pleinement jouables. Comportement identique à avant.
- Étape 7 : aucune régression observable.

### Validation projet

- `refs_validate_project` = 0 issue après chaque étape.
- `refs_find_usages` sur API supprimée = 0 référence après l'étape 7.

### Test témoin (esprit)

Le pipeline complet doit reproduire l'expérience joueur des scènes test
actuelles **sans aucun changement visible**. Si une scène se comporte
différemment, c'est une régression et l'étape n'est pas validée.

---

## 8. Hors scope (à traiter ailleurs)

- Format détaillé des `Intent` (sérialisation wire, workflow d'édition).
- Couche réseau effective (`NetworkTransport`, ENet, snapshots).
- Snapshotter serveur (filtrage par fog of war).
- Prédiction client (optimiste ou visuelle).
- Modes UI multiples (placement de bâtiment, rally point, menu radial).
- Log persistant côté serveur (rotation, archivage).
- **Raffinement continu du RTT** : moyenne glissante sur les acks pour
  ajuster `_clock_delta_per_peer[peer_id]` au cours de la partie.
  Le calibrage initial à la connexion suffit pour le V1. À ajouter quand
  la dérive d'horloge sur des parties longues deviendra observable.

---

## 9. Schéma explicatif global

À insérer dans la §11 de `SPECS.md`, en complément du texte fonctionnel.
Format ASCII, terminologie fonctionnelle (pas de noms techniques).

```
   Joueur ──► Périphériques ──► Acteur d'entrée
									   │
									   ▼
							  Routeur d'événements
									   │
							  ┌────────┼────────┐
							  ▼        ▼        ▼
						 Action     UI        Intention
						 locale     directe   (réseau-able)
							  │                  │
							  └────► Passerelle ◄┘
									 client
									   │
									   ▼
								 (réseau ou loopback)
									   │
									   ▼
							  Séquenceur autoritaire
									   │
									   ▼
								Monde du jeu
								  (10 Hz)
									   │
									   ▼
								  Diffusion
								  filtrée
									   │
									   ▼
							  Passerelle client
									   │
									   ▼
								Monde répliqué
									   │
									   ▼
								  Rendu 60 Hz
```

Texte fonctionnel adjacent (proposition) :

> Pipeline complet, du joueur au monde :
>
> 1. **Le périphérique** émet une action brute (clic, touche, drag).
> 2. **L'acteur d'entrée** qualifie le geste (drag vs clic, modifier actif).
> 3. **Le routeur** interprète l'action selon le contexte de jeu courant :
>    sélection, ce qui est sous le curseur, mode UI. Il produit soit une
>    **action locale** (sélection, caméra, mode UI), soit une **intention**
>    de gameplay (déplacement, attaque, collecte, construction).
> 4. **La passerelle client** est le point unique d'écriture du monde répliqué.
>    Les actions locales sont appliquées immédiatement. Les intentions sont
>    envoyées au serveur (ou rebouclées en mode solo) accompagnées d'un
>    horodatage de tick.
> 5. **Le séquenceur autoritaire** valide, ordonne déterministiquement,
>    journalise, injecte dans le monde autoritaire.
> 6. **La diffusion** retourne aux clients le résultat observable, filtré
>    par la visibilité de chaque joueur (brouillard de guerre). Ne contient
>    jamais d'intentions brutes — uniquement leurs conséquences.
>
> La sélection ne transite jamais par le réseau : elle vit dans l'action
> locale et reste confinée au client.

---

## 10. Récap des décisions intégrées

- **Périmètre Intent initial** : Move, Attack, Gather, Build, Cancel.
- **LocalAction initial** : Selection (3 variantes).
- **InputManager** : node de scène
- **EventRouter** : node de scène, version minimale (pas d'autoload, pas de
  modes UI au premier jet).
- **ClientGateway** : autoload, existe avant la partie, gère la connexion
  en amont.
- **Sequencer** : possédé par le Gateway en loopback, par un node dédié
  en serveur.
- **RefCounted** plutôt que Resource pour `Intent` et `LocalAction`.
- **Pas de prédiction** au démarrage.
- **Drain explicite** avant `tick_logic`.
- **Migration en 7 étapes**, scènes test = critère témoin.

---

## 11. État d'implémentation (livraison initiale)

Section ajoutée après exécution des 7 étapes décrites en §5. Documente ce qui
est en place, les déviations vs le plan et les TODO restants.

### 11.1 Fichiers livrés

- `res://client/intent/intent.gd` — base `Intent` (RefCounted, `peer_id`, `client_ts`, `server_ts`, `to_dict`, `from_dict` stub). **Mis à jour §12 : `target_tick` retiré au profit de `client_ts` / `server_ts`.**
- `res://client/intent/move_intent.gd` — `entity_ids: Array[int]`, `destination_node_id: int`.
- `res://client/intent/attack_intent.gd` — `entity_ids`, `target_id: int`.
- `res://client/intent/gather_intent.gd` — `entity_ids`, `source_id: int`.
- `res://client/intent/build_intent.gd` — `recipe_id: StringName`, `target_cell: Vector2i`, `peon_ids`.
- `res://client/intent/cancel_intent.gd` — `entity_ids`.
- `res://client/local_action/local_action.gd` — base `LocalAction` (RefCounted).
- `res://client/local_action/selection_action.gd` — `SelectionVariant` { CLICK_SINGLE, CLICK_ADDITIVE, BOX }, `click_pos`, `box_rect`.
- `res://client/client_gateway.gd` — autoload `ClientGateway` (script avec `class_name _ClientGateway`, voir §11.4).
- `res://input/event_router.gd` — `EventRouter`, écoute les 5 signaux `InputManager`, fabrique `SelectionAction` / `MoveIntent`, appelle `ClientGateway`.
- `res://input/input_manager.gd` — refactoré : 5 signaux purs, plus aucune référence ECS.
- `res://sequencer/sequencer.gd` — refactoré : `submit(intent, peer_id)`, `tick(delta)`, dispatch typé `_translate` (Move, Gather, Attack, Build, Cancel).

### 11.2 Scènes touchées

- `res://tests/test_02/test_02.tscn` — node `EventRouter` ajouté en enfant, script attaché.
- `res://tests/test_01/test_01.gd`, `test_02/test_02.gd`, `test_04/test_04.gd` —
  instancient un `Sequencer` local, appellent `ClientGateway.connect_loopback`,
  et envoient leurs ordres clic-droit via `ClientGateway.submit_intent` au lieu
  de poser directement les composants (test_01) ou d'appeler `Behavior.emit_command`
  (test_02 et test_04).

### 11.3 Déviations notables vs le plan

#### `Sequencer._translate_move` et `_translate_attack` passent par `Behavior.emit_command`

Le plan §3.1 spécifie « Pour `MoveIntent` : pose un `C_MoveOrder.destination = ...` ». L'implémentation pose à la place un `C_CommandEvent` via `Behavior.emit_command(entity, Behavior.MOVE, Constants.ORDER_PRIORITY_PLAYER, null, dest_world)`.

Raison : la pose directe de `C_MoveOrder` court-circuite la garde de priorité du `BehaviourSystem` et l'annulation automatique des tâches persistantes (`C_GatherOrder`, `C_BuildOrder`, `C_RepairOrder`). Le test critère §7 demande « comportement identique » — passer par `Behavior.emit_command` préserve ce comportement.

Si le réseau veut éviter `BehaviourSystem` côté serveur, la conversion `Intent → composant final` devra être revue ; pour l'instant la sémantique « ordre joueur » du pipeline existant prime.

#### `entity_ids: Array[int]` contient des `instance_id` Godot, pas l'`entity.id` GECS

Le plan §3.1 dit `Array[int]`. L'API GECS `World.get_entity_by_id(id: String)` attend une String (UUID). En mode loopback, le Sequencer résout les ids via `instance_from_id(int) -> Object` (fonction Godot native).

Pour le passage au réseau, ces ids ne sont **pas** stables entre clients. Le wire format devra utiliser `entity.id` GECS (StringName/UUID). Le commentaire de doc dans `_translate_move` le signale.

#### Le `Sequencer` continue à ticker via son propre `_process(delta)`

Le plan §4.4 décrit un tick explicite par le bootstrap ECS :
```
_physics_process(delta):
    Sequencer.tick(delta)
    ClientGateway.drain_inbound()
    default_systems.tick_logic(delta)
```

L'implémentation expose `tick(delta)` public mais conserve un `_process(delta)` qui le relaie, pour ne pas avoir à modifier les bootstraps de toutes les scènes (`test_03`, `test_05` en particulier qui n'ont pas été migrées). Le bootstrap explicite reste à faire — quand tous les test bootstraps appelleront `Sequencer.tick` + `ClientGateway.drain_inbound` manuellement, le `_process` interne pourra être retiré.

#### Le `ClientGateway._apply_selection_action` réutilise `C_SelectionEvent` + `SelectionSystem`

Le plan §2.3 dit « ClientGateway est le seul écrivain de composants gameplay ». L'implémentation pose un `C_SelectionEvent` sur une entity-event jetable, que le `SelectionSystem` ECS consomme au tick suivant pour mettre à jour `C_Selectable.is_selected`.

Concrètement, ClientGateway écrit `C_SelectionEvent` ; `SelectionSystem` écrit `C_Selectable.is_selected`. L'écriture est techniquement déléguée à un système ECS, ce qui respecte l'invariant de fait (la sélection n'est pas un composant gameplay réseau-able, elle est purement client). Solution simple, zéro régression sur `test_01`.

#### `class_name _ClientGateway` sur le script autoload

Le script `res://client/client_gateway.gd` porte `class_name _ClientGateway` (préfixé `_`, suivant le pattern GECS `class_name _ECS`). Sans ce class_name, le static type checker GDScript ne peut pas résoudre les méthodes de l'autoload `ClientGateway` quand elles sont appelées depuis un autre script (`ClientGateway.apply_local(action)` était considéré comme accès à un `Node` brut, donc erreur de parse).

### 11.4 Pipeline réellement exercé par les scènes test

Pour les actions de gameplay (clic droit), les scènes appellent **directement**
`ClientGateway.submit_intent`. La chaîne `InputManager → EventRouter → Gateway`
n'est pas exercée tant qu'aucune action G.U.I.D.E n'est configurée pour le
clic droit dans les scènes (chantier à part). Le node `EventRouter` posé dans
`test_02.tscn` est donc présent mais inerte.

État actuel exercé :
```
test_xx._input  ──►  ClientGateway.submit_intent  ──►  Sequencer.submit  ──►
Sequencer._run_tick  (toutes les 100 ms)  ──►  _translate_*  ──►
Behavior.emit_command / pose composant  ──►  ECS
```

État cible quand G.U.I.D.E sera branché :
```
G.U.I.D.E action  ──►  InputManager signal  ──►  EventRouter callback  ──►
ClientGateway.{apply_local|submit_intent}  ──►  ...  (reste identique)
```

Les actions de debug (Ctrl/Shift+clic pour spawn d'unités) restent en
`_input` direct et ne passent pas par le pipeline — ce ne sont pas des
ordres de gameplay réseau-ables.

### 11.5 TODO branchés en `push_warning` dans le code

- `Sequencer._translate_build` — nécessite un registry de recettes (`StringName → BuildingRecipe`).
- `Sequencer._translate_cancel` — logique d'annulation d'ordres en cours sur entity_ids.
- `Sequencer.set_logger` — stub, attendant `SequencerLog` (append-only persistance).
- `ClientGateway.connect_networked` — non implémenté, hors scope §8.
- `ClientGateway.drain_inbound` — no-op en loopback, à implémenter pour le mode networked.
- `EventRouter._on_hotkey`, `_on_camera_axis` — signaux déclarés sur `InputManager` mais aucun callsite émetteur (pas d'actions G.U.I.D.E correspondantes définies).

### 11.6 Latence introduite

Le `Sequencer` ticke à 10 Hz (`TICK_INTERVAL = 0.1`). Un ordre soumis via
`ClientGateway.submit_intent` est mis en file et traité au prochain `_run_tick`,
soit une latence maximale de **100 ms** entre le clic et l'application de
l'ordre dans l'ECS. C'est conforme au design 10 Hz authoritative-server, mais
plus lent que la pose directe `C_MoveOrder` pré-refactor (qui était immédiate).
Acceptable pour le critère « jouable comme avant » ; à surveiller si une
sensation d'input lag se fait sentir.

### 11.7 Pièges d'outillage MCP rencontrés

Documentés ici pour les sessions suivantes (les conventions du projet sont
strictes sur l'usage du MCP `godot-agent-tools`) :

1. **Cache stale après création d'un nouveau `class_name`** : un `script_patch`
   qui dépend d'un `class_name` fraîchement déclaré échoue au parse avec
   « failed to parse — changes rolled back » tant qu'un
   `editor_reload_filesystem` n'a pas été appelé. À faire systématiquement
   entre la création d'un script et son premier usage typé ailleurs.

2. **Référence à un autoload via son nom global** : `script_patch` peut
   échouer au parse réel alors qu'un `dry_run` du même contenu passe.
   Cause identifiée : l'autoload doit avoir un `class_name` sur son script
   (pattern `_NomAutoload` style GECS) pour que le static type checker
   résolve ses méthodes.

3. **`scene_add_node` ne reconnaît pas un `class_name` GDScript custom**
   (ex: `EventRouter`). Contournement : ajouter un `Node` natif et utiliser
   `script_attach` pour rattacher le `.gd` ensuite.

Ces trois pièges sont des contournements ; ils ne sont pas des bugs de
règle d'outillage à modifier.

---

## 12. Synthèse des changements à appliquer (passage tick → horloges)

Section ajoutée après la livraison initiale (§11). Documente les
modifications à appliquer pour passer du modèle `target_tick` au modèle
**horloge client / horloge serveur**, conformément à la décision actée :
« le client ne connaît pas le tick autoritaire, il estampille avec son
horloge locale et le serveur ordonne par timestamp converti ».

Cette refonte **résout par construction** le bug critique relevé à
l'audit (variable `ClientGateway._tick` jamais incrémentée → rejet
silencieux des intents après 100 ms). En supprimant la notion de tick
partagé, il n'y a plus rien à synchroniser entre Gateway et Sequencer.

### 12.1 Changements de structure

| Élément | Avant | Après |
|---|---|---|
| `Intent.target_tick: int` | rempli par Gateway au submit | **Supprimé** |
| `Intent.client_ts: int` | n'existait pas | rempli par `ClientGateway.submit_intent` via `Time.get_ticks_msec()` |
| `Intent.server_ts: int` | n'existait pas | rempli par `Sequencer.submit` via `client_ts + delta_peer` |
| `ClientGateway._tick: int` | déclaré, jamais incrémenté (bug) | **Supprimé** |
| `ClientGateway.current_tick()` | méthode publique | **Supprimée** |
| `Sequencer._clock_delta_per_peer: Dictionary` | n'existait pas | `peer_id → int (ms)` |
| `Sequencer.register_peer(peer_id, client_clock)` | n'existait pas | calibrage initial (algo de Cristian) |
| `Sequencer.unregister_peer(peer_id)` | n'existait pas | cleanup à la déconnexion |
| `Sequencer._validate` : condition de rejet | `target_tick < _tick_number` | clamping `[now - MAX_LATE_MS, now + MAX_AHEAD_MS]` sur `server_ts` |
| `Sequencer._run_tick` : clé de tri | `(target_tick, peer_id)` | `(server_ts, peer_id)` |
| `Sequencer._tick_number` | exposé (validation) | reste **interne** (rythme de simulation seulement) |

### 12.2 Fichiers à modifier

| Fichier | Modifications |
|---|---|
| `res://client/intent/intent.gd` | Remplacer `target_tick` par `client_ts` + `server_ts`. Adapter `to_dict` (sérialiser uniquement `client_ts` côté client, le `server_ts` est attribué côté serveur). |
| `res://client/intent/{move,attack,gather,build,cancel}_intent.gd` | Pas de changement direct (les champs spécifiques sont inchangés). Vérifier que `super.to_dict()` couvre le nouveau format. |
| `res://client/client_gateway.gd` | Retirer le membre `_tick: int` et la méthode `current_tick()`. Dans `submit_intent` : remplacer `intent.target_tick = _tick` par `intent.client_ts = Time.get_ticks_msec()`. |
| `res://sequencer/sequencer.gd` | Ajouter `_clock_delta_per_peer: Dictionary` + `register_peer`/`unregister_peer`. Dans `submit` : calculer `server_ts = client_ts + delta`. Remplacer `_validate` (tick périmé) par clamping sur `server_ts`. Changer la clé de tri `_intent_order_lt` pour `(server_ts, peer_id)`. Conserver `_tick_number` interne pour le découpage de simulation (jamais exposé). |

### 12.3 Constantes à introduire

```gdscript
# Dans Sequencer (ou shared/constants.gd selon préférence) :
const MAX_LATE_MS  := 500   # tolérance pour gros pings (rejet si trop ancien)
const MAX_AHEAD_MS := 50    # tolérance pour fluctuations (rejet si trop futur)
```

Seuils initiaux, à ajuster empiriquement selon le réseau cible (LAN vs WAN).

### 12.4 Comportement loopback (équivalence stricte)

En loopback, à `connect_loopback(local_sequencer)` :

```gdscript
_sequencer = local_sequencer
_sequencer.register_peer(0, Time.get_ticks_msec())
# delta_peer ≈ 0 par construction (même process, même horloge)
mode = Mode.LOOPBACK
```

Le pipeline est strictement le même qu'en networked, seul le transport
diffère. Pas de branche conditionnelle dans `submit`.

### 12.5 Tests / critères de validation

- **Bug résolu** : sur `test_01`, cliquer droit plusieurs fois après le
  premier tick doit produire des ordres effectifs à chaque clic (test
  visuel manuel).
- **Ordering** : deux clics rapides séparés de 30 ms doivent rester
  ordonnés correctement même s'ils tombent dans le même tick serveur
  (constructible mais difficile à observer visuellement — à vérifier via
  le log autoritaire quand il sera implémenté).
- **Validation** : un intent dont le `client_ts` est manipulé (au-delà
  des seuils) doit être rejeté silencieusement (à tester via injection
  manuelle d'un `Intent` avec `client_ts` truqué).
- `refs_validate_project` = 0 issue après modification.

### 12.6 TODO résultants

- **Raffinement continu du RTT** (hors scope §8) : mettre à jour
  `_clock_delta_per_peer[peer_id]` via une moyenne glissante sur les acks
  réseau. Pas nécessaire au V1.
- **Persistance du log autoritaire** : stocker `(server_ts, peer_id, intent)`
  pour replay. Reste hors scope §8.
- **Synchronisation périodique** des horloges si parties longues : à
  envisager si la dérive devient observable.

### 12.7 Items connexes relevés à l'audit (à traiter dans la foulée)

- **Alignement spec §2.1 ↔ §10** : §2.1 dit « InputManager : autoload », §10
  récap dit « InputManager : node de scène ». L'implémentation reflète §10.
  Mettre à jour §2.1 pour cohérence (« node de scène, instancié par la scène
  de partie à côté de l'EventRouter »).
- **`entity_ids` en `instance_id` Godot, pas `entity.id` GECS** : non
  transférable au réseau. À convertir vers les UUIDs `entity.id` GECS avant
  le branchement réseau. Documenté §11.3, à ne pas oublier.
- **Tick explicite dans le bootstrap** (§4.4) : retirer le `_process(delta)`
  interne du `Sequencer` une fois `test_03/test_05` migrés sur l'appel
  explicite `_sequencer.tick(delta)` dans `_physics_process`.

---

## 13. État d'implémentation §12 (refonte tick → horloges)

Section ajoutée après exécution des changements §12. Documente ce qui a été
modifié, ce qui a été aligné dans la documentation et les écarts résiduels
vs la spec §12.

### 13.1 Fichiers modifiés

- `res://client/intent/intent.gd`
  - Champ `target_tick: int` retiré.
  - Champs `client_ts: int = -1` et `server_ts: int = -1` ajoutés.
  - `to_dict()` sérialise désormais `{peer_id, client_ts}` (le `server_ts`
    est calculé côté serveur à la réception, donc non transmis sur le wire
    dans le sens client→serveur).

- `res://sequencer/sequencer.gd`
  - Constantes `MAX_LATE_MS = 500` et `MAX_AHEAD_MS = 50` ajoutées.
  - `_clock_delta_per_peer: Dictionary` ajouté (peer_id → delta horloge ms).
  - `register_peer(peer_id, client_clock_at_handshake)` ajouté — calibre
    `delta = now_server - client_clock_at_handshake` (algo de Cristian
    simplifié, sans correction RTT pour le V1).
  - `unregister_peer(peer_id)` ajouté — cleanup à la déconnexion.
  - `submit(intent, peer_id)` calcule `intent.server_ts = intent.client_ts + delta`
    avant validation.
  - `_validate(intent)` rejette par clamping sur `server_ts` :
    rejet si `< now - MAX_LATE_MS` ou `> now + MAX_AHEAD_MS`.
    Cas permissif : `client_ts < 0` (non renseigné par le Gateway) accepté.
  - `_intent_order_lt` trie par `(server_ts, peer_id)` au lieu de
    `(target_tick, peer_id)`.
  - `_tick_number` est conservé en interne (rythme de simulation) mais
    n'apparaît plus dans la validation, le tri ou les Intents.

- `res://client/client_gateway.gd`
  - Membre `_tick: int = 0` retiré.
  - Méthode `current_tick() -> int` retirée.
  - `submit_intent(intent)` remplit `intent.client_ts = Time.get_ticks_msec()`
    (remplace `intent.target_tick = _tick`).
  - `connect_loopback(local_sequencer)` appelle
    `_sequencer.register_peer(0, Time.get_ticks_msec())` après assignation.
  - `disconnect_gateway()` appelle `_sequencer.unregister_peer(0)` si un
    sequencer est branché.

### 13.2 Documentation alignée

- `INPUT_PIPELINE.md` §1 — schéma ASCII : « InputManager (autoload) » →
  « InputManager (node de scène) ». Flèche `events` → `signaux` pour
  cohérence avec §2.1. (Résout l'incohérence §1 ↔ §10 relevée en §12.7.)
- `INPUT_PIPELINE.md` §11.1 — description du fichier `intent.gd` mise à
  jour : `target_tick` remplacé par `client_ts` / `server_ts`, avec
  pointeur vers §12.
- `docs/project/ARCHITECTURE.md` — API publique mise à jour :
  - `ClientGateway.current_tick()` retiré, note explicative ajoutée
    (« le Gateway ne connaît aucun tick »).
  - `Sequencer.register_peer` / `unregister_peer` ajoutés à la liste.
  - Champs communs Intent : `peer_id`, `client_ts`, `server_ts` (au lieu
    de `peer_id`, `target_tick`), avec pointeur vers §2.4.1.

### 13.3 Bug résolu par construction

Le rejet silencieux des Intents après 100 ms — relevé à l'audit
pré-implémentation §12 — n'existe plus. Cause initiale :
`ClientGateway._tick` était déclaré mais jamais incrémenté, donc tous les
Intents arrivaient au Sequencer avec `target_tick = 0`, et dès que le
Sequencer avait dépassé son premier tick (au bout de 100 ms), la condition
de validation `intent.target_tick < _tick_number` rejetait tous les Intents
suivants.

Avec le nouveau modèle, il n'y a plus de tick partagé entre Gateway et
Sequencer : l'ordering se fait sur `server_ts` calculé à partir de
l'horloge `Time.get_ticks_msec()` calibrée au handshake. Aucune variable
à incrémenter côté Gateway, aucune dérive possible.

### 13.4 Comportement loopback

En loopback, `connect_loopback` appelle `register_peer(0, Time.get_ticks_msec())`
sur le Sequencer local. Comme Gateway et Sequencer partagent le même process
et la même horloge monotone, le delta calculé vaut `≈ 0`, donc
`server_ts ≈ client_ts` à quelques microsecondes près. Le pipeline est
strictement le même qu'en networked : pas de branche conditionnelle dans
`Sequencer.submit`.

### 13.5 Écarts résiduels vs §12

- **`entity_ids` en `instance_id` Godot** (rappelé en §12.7) : non modifié
  dans cette session, à convertir vers `entity.id` UUID GECS avant le
  branchement réseau effectif. Reste documenté en §11.3 et §12.7.
- **`Sequencer._process(delta)` interne** (§12.7) : conservé en relais de
  `tick(delta)` pour éviter de migrer `test_03/test_05`. À retirer
  ultérieurement lorsque tous les bootstraps appelleront `tick` + `drain_inbound`
  explicitement.
- **Raffinement continu du RTT** (§12.6 et §8) : non implémenté. Le
  calibrage initial via `register_peer` est suffisant pour le V1 ; le
  raffinement par moyenne glissante sur les acks viendra avec la couche
  réseau effective.
- **Persistance du log autoritaire** (§12.6) : `_log_intention` reste un
  stub. Branchement avec `SequencerLog` reste hors scope.

### 13.6 Validation

- `refs_validate_project` = 0 issue après application complète.
- Recherche de `target_tick` / `current_tick` / `._tick` dans le code
  GDScript hors `addons/` : aucun callsite restant. Les seules occurrences
  dans la doc sont les sections explicatives qui décrivent la migration
  elle-même (§12 et la note ARCHITECTURE.md).

### 13.7 Tests manuels suggérés (post-livraison §12)

Reproduit la check-list §12.5 pour confirmation visuelle :

1. Lancer `test_01`. Cliquer droit plusieurs fois après le premier tick
   du Sequencer. Le warrior doit se déplacer à chaque clic (avant §12 :
   le premier clic passait, les suivants étaient rejetés silencieusement).
2. Sur `test_02`, spawn quelques warriors puis clics droits successifs.
   Tous les ordres doivent être exécutés, pas de mort silencieuse.
3. Sur `test_04`, alterner clic droit sur arbre et clic droit dans le
   vide. Les peons alternent Gather / Move sans saturation.

---

## 14. Pièges UI / G.U.I.D.E (incident sélection test_08)

Trois pièges découverts pendant la mise au point de la sélection click /
shift+click sur `test_08`. Documentés ici parce qu'ils sont transverses et
re-toucheront toute UI gameplay côté joueur — pas seulement la sélection.

### 14.1 Panels par-dessus les unités sélectionnées avalent les clics

Symptôme : sur une unité **déjà sélectionnée**, un clic gauche suivant ne
produit **aucun** événement G.U.I.D.E (aucun signal `select` / `select_box`
émis, aucun callback d'InputManager appelé). Difficile à diagnostiquer car la
trace est totalement vide — on peut croire à un état G.U.I.D.E coincé.

Cause : `rendering/ui/selection_display.tscn` est un `Panel` (halo de
surbrillance) dont le `mouse_filter` valait `MOUSE_FILTER_STOP` (valeur par
défaut Godot pour `Control`). Quand l'unité est sélectionnée, le Panel devient
visible, posé sur le sprite, et **intercepte tout clic** avant qu'il atteigne
le canvas / G.U.I.D.E.

Fix : `mouse_filter = MOUSE_FILTER_IGNORE` (2) sur le node root du Panel dans
`selection_display.tscn`. Idem `selection_panel.tscn` (drag-box UI), déjà
positionné sur `mouse_filter = 2` à sa création.

Règle générale : **tout `Control` / `Panel` posé en feedback visuel par-dessus
une zone cliquable doit explicitement avoir `mouse_filter = IGNORE`**. La
valeur par défaut `STOP` est piégeuse parce que le node n'est pas visible
dans la scène de jeu courante — il est instancié dynamiquement par
`DisplayBase._apply_selection_visual` et passe sous le radar des revues de
scène.

### 14.2 G.U.I.D.E consomme l'input clic gauche au profit du chord additif

> Piège documenté pour mémoire. La solution adoptée est §14.4 (modifiers
> fonctionnels au lieu d'actions chordées). Le code actuel n'utilise plus
> de trigger `chorded_action` sur des inputs partagés.

Symptôme : avec `a_select_additive` configurée comme `m_left_click` + chord
sur `k_shift`, un shift+clic gauche ne déclenche **jamais** `a_select`. Ni
`just_triggered` ni `completed` ne fire sur `a_select` tant que Shift est
maintenu — vérifié par instrumentation, pas de signal du tout.

Mécanique : G.U.I.D.E n'a pas de `NotChordedAction` natif. Quand deux actions
partagent le même input (left mouse) et que l'une a un trigger chordé actif,
l'input est **consommé** par la version chordée et la version sans chord est
court-circuitée. Conséquence : impossible d'avoir deux actions distinctes pour
clic pur vs shift+clic en se reposant sur la résolution G.U.I.D.E.

### 14.3 `completed` sur action chordée fire au release du CHORD, pas de l'input

> Piège documenté pour mémoire. Voir §14.4 pour la solution adoptée.

Symptôme : sur une action `chord(k_shift)`, `.completed` ne fire qu'au moment
où l'utilisateur relâche **Shift**, pas le bouton gauche. Latence mesurée par
estampillage `Time.get_ticks_msec()` : >10 secondes si l'utilisateur maintient
Shift longtemps. UX inacceptable pour distinguer drag vs clic au release.

Cause : le trigger chordé (`guide_trigger_chorded_action.gd`) est de type
`IMPLICIT` et conserve l'action « triggered » tant que le chord reste actif.
`completed` ne fire qu'à la rupture du chord — donc au release de **Shift**,
pas du bouton.

### 14.4 Convention adoptée — modifiers fonctionnels, pas d'actions chordées

Après les pièges §14.2 et §14.3, on a abandonné l'approche « action chordée
par modifier » au profit d'une approche **modifier fonctionnel** où
InputManager interprète lui-même la pression simultanée.

**Côté G.U.I.D.E** : les modifiers sont des actions indépendantes, bindées à
une touche physique, sans aucun trigger chord. Naming par rôle gameplay :
- `additive_modifier.tres` — bindée par défaut sur Shift, exprime « le joueur
  veut compléter la sélection courante au lieu de la remplacer ».
- `patrol_modifier.tres` — bindée par défaut sur Ctrl, exprime « le joueur
  veut patrouiller au lieu d'attaquer/déplacer ».

**Côté InputManager** : aucune connexion à des actions chordées. À chaque
décision (press, release), on query l'état du modifier via
`action.is_triggered()` :

```gdscript
func _on_select_start():
    _drag_start = action_pointer_position.value_axis_2d
    if not _is_additive_active():
        select_started.emit()  # clear sélection courante (mode non-additif)

func _on_drag_completed():
    if _is_dragging:
        select_box.emit(...)
        return
    if _is_additive_active():
        select_additive.emit(_drag_start)
    else:
        select.emit(_drag_start)

func _is_additive_active() -> bool:
    return action_additive_modifier != null \
        and action_additive_modifier.is_triggered()
```

Gains :
- Pas de cycle press→release dupliqué (un seul, sur `action_select`).
- Pas de raw `_input` pour court-circuiter une latence G.U.I.D.E.
- Pas de flag de guard contre les double-fires.
- L'intent fonctionnel (`additive`, `patrol`) est explicite dans le nom des
  actions G.U.I.D.E et reste remappable (le `.tres` du modifier expose son
  binding).

**Anti-pattern à éviter** : créer une action `a_xxx_additive` en chordant
`a_xxx` sur un modifier. Ça reproduit §14.2 / §14.3 mécaniquement.

**Cas qui marche encore avec chord G.U.I.D.E** : action qui ne s'intéresse
qu'au press (`just_triggered`), pas au release. Exemple historique :
`a_patrol = right_click + chord(k_ctrl)` — fonctionnait, mais on a quand
même migré pour cohérence (un seul style dans le projet).

### 14.5 Hitbox de sélection — point logique au pied, hitbox sur le corps

Symptôme : lors de tests rapides, un clic « visuellement sur le warrior »
manque parfois sa hitbox et désélectionne tout. Logique :
`C_Locatable.position` est posé sur la **case grille** où le warrior se tient
(point au sol, équivalent aux pieds), tandis que le sprite s'étend
verticalement au-dessus.

Avant ajustement : `Rect2(-20, -20, 40, 40)` (symétrique autour du point
logique) — décale le rectangle 20 px au-dessus et 20 px en-dessous des pieds.
Couvre mal la moitié haute du corps sprite.

Après ajustement : `Rect2(-20, -40, 40, 45)` (offset négatif en Y) — le
rectangle commence 40 px au-dessus du point logique (la tête) et descend 5 px
en dessous des pieds. Couvre tout le corps tel qu'il est rendu.

**Convention** : pour les unités humanoïdes de taille standard (warrior, peon,
swordsman, …), utiliser tel quel `Rect2(-20, -40, 40, 45)` dans la constante
`SELECTION_BOUNDS` du fichier `e_<unit>.gd`. Adapter pour les unités plus
larges (chariots, géants) en gardant le décalage négatif en Y.

### 14.6 `recipe_warrior.gd` est obsolète — seul `test_02` l'utilise

Note pour éviter une perte de temps déjà constatée : modifier
`recipes/recipe_warrior.gd` **n'affecte pas** `test_08` ni les scènes qui
utilisent le pattern entity-prefab (`UnitFactory.spawn_prefab(E_WARRIOR_SCENE, ctx)`).
Seul `test_02` instancie encore `RecipeWarrior.new()` directement.

Valeurs canoniques d'une unité : **toujours** dans `e_<unit>.gd.define_components()`
(stats statiques) et dans le `SpawnContext` (stats runtime au spawn). La recipe
est conservée uniquement pour ne pas casser `test_02` ; à supprimer en même
temps que `UnitFactory.spawn` legacy quand `test_02` aura été migré.

