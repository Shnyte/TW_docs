# Pipeline d'entrée & séquencement

> Du périphérique à l'ECS : qualification des gestes, routage contextuel,
> intentions réseau-ables, séquencement déterministe. Cible authoritative-server
> (sim 10 Hz). Conventions de coordonnées : voir [SPATIAL_MODEL.md](SPATIAL_MODEL.md).
> Ordre de tick : voir [ECS_SCHEDULING.md](ECS_SCHEDULING.md).

## Objet

Acheminer une action brute du joueur jusqu'à une mutation de l'ECS, par un
pipeline à responsabilités séparées qui prépare le réseau (intentions
sérialisables, point d'écriture unique, séquencement par horloge) sans le brancher.

## État d'implémentation

- Pipeline client **livré** en mode **loopback** (solo) : `InputManager`,
  `EventRouter`, `ClientGateway` (autoload), `LocalSequencer`.
- Migration **tick → horloges** (`client_ts` / `server_ts`) **livrée** — résout
  un bug de rejet silencieux des intents (voir §Horloges).
- Conventions et pièges **G.U.I.D.E** stabilisés (sélection, modifiers).
- Couche **réseau** (transport ENet, snapshots, `AuthoritativeSequencer`) :
  **hors scope** (spécifiée, non implémentée).

## Architecture du pipeline

```
CLIENT
  Périph → InputManager ─signaux→ EventRouter
                                     ├→ LocalAction → ClientGateway.apply_local()
                                     ├→ UI directe (caméra, panneaux, modes UI)
                                     └→ Intent     → ClientGateway.submit_intent()
                                                          │
                                              ClientGateway (autoload)
                                              - estampille client_ts
                                              - point d'écriture unique ECS
                                              - drain_inbound() avant tick_logic
                                                          │
                                       loopback ↓     networked ↓ (transport)
                                       LocalSequencer   AuthoritativeSequencer (serveur)
                                          _translate_*      validate + order + log + inject
                                              ECS local         ECS autoritaire → snapshots
```

Trois cadences : **60 Hz** `InputManager`/`EventRouter` (contexte UI frais) ;
**10 Hz** `ClientGateway.drain_inbound` + `Sequencer.tick` (logique) ; **60 Hz**
rendu ECS / interpolation.

## Composants

### InputManager (node de scène, pas autoload)

Reçoit les actions G.U.I.D.E, qualifie les gestes ambigus (drag vs click à 5 px),
émet des **signaux sémantiques bruts**. **Ne pose plus aucun composant ECS**, ne
connaît ni la sélection ni les modes de jeu.

```gdscript
signal click(world_pos: Vector2, modifiers: Dictionary)   # {ctrl, shift, alt}
signal right_click(world_pos: Vector2, modifiers: Dictionary)
signal drag_completed(rect: Rect2, modifiers: Dictionary)
signal hotkey_pressed(action_name: String)
signal camera_axis(value: Vector2)
```

Expose aussi un getter pull-based `get_pointer_world_position()` (utilisé par le
`PlacementController`, cf. [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md)).

### EventRouter (node de scène, pas autoload)

Écoute `InputManager`, consulte le contexte de jeu (sélection courante en lecture
ECS, ce qu'il y a sous le curseur, mode UI actif) et décide pour chaque event :
(1) muter l'UI Godot directe, (2) fabriquer une `LocalAction`, (3) fabriquer un
`Intent`, ou (4) l'ignorer. C'est lui qui **délègue aux controllers de mode**
(placement, spawn) quand un mode est actif — voir
[ECS_SCHEDULING.md](ECS_SCHEDULING.md) §B. Pas autoload : n'a de sens qu'en
gameplay et dépend du contexte de la partie.

### ClientGateway (autoload)

Point d'entrée unique du pipeline et **seul écrivain de composants gameplay** sur
l'ECS local (invariant ; toute autre écriture est un bug). Existe avant la partie
(connexion en amont), survit aux changements de scène.

```gdscript
enum Mode { LOOPBACK, NETWORKED }
func connect_loopback(local_sequencer: Sequencer) -> void
func connect_networked(transport: NetworkTransport) -> void   # futur
func apply_local(action: LocalAction) -> void
func submit_intent(intent: Intent) -> void   # intent.client_ts = Time.get_ticks_msec()
func drain_inbound() -> void                 # no-op en loopback
func get_selection_snapshot() -> Array[int]
```

Le Gateway **ne connaît aucun tick** ; il n'utilise que son horloge monotone
`Time.get_ticks_msec()`. En loopback, `submit_intent` appelle directement
`local_sequencer.submit(intent)` (même monde ECS, pas de copie).

### Sequencer — deux rôles, deux fichiers

| | `LocalSequencer` (solo / loopback) | `AuthoritativeSequencer` (multi, **futur**) |
|---|---|---|
| Fichier | `res://sequencer/local_sequencer.gd` | `authoritative_sequencer.gd` (à créer) |
| Possédé par | `ClientGateway` | node serveur dédié, process distinct |
| Validation | **aucune** (anti-triche inutile contre soi-même) | clamping timestamp, ownership, cohérence catalogue |
| Ordering | FIFO d'arrivée | déterministe `(server_ts, peer_id)` |
| Log replay | non | append-only |

Rôle commun : recevoir les `Intent` via `submit(intent)`, buffer jusqu'au tick,
puis dispatcher par type via `_translate_*` qui pose les composants-événements
dans l'ECS. En networked, le client n'a **pas** de Sequencer (le Gateway envoie
au transport et consomme les snapshots).

## Types

### Intent (RefCounted, sérialisable)

```gdscript
class_name Intent extends RefCounted
var peer_id: int = -1       # rempli par Gateway/transport
var client_ts: int = -1     # horloge locale client, rempli au submit_intent
var server_ts: int = -1     # référentiel serveur, calculé par le Sequencer
func to_dict() -> Dictionary
static func from_dict(d: Dictionary) -> Intent
```

Sous-classes (périmètre initial) :

```
MoveIntent    : entity_ids: Array[int], destination_node_id: int
AttackIntent  : entity_ids: Array[int], target_id: int
GatherIntent  : entity_ids: Array[int], source_id: int
BuildIntent   : recipe_id: StringName, target_cell: Vector2i, peon_ids: Array[int]
CancelIntent  : entity_ids: Array[int]
```

**Convention de position sur le wire** : toute position de gameplay transite en
`node_id: int` (déterministe, compact ; `PathfinderGraph` est l'unique détenteur
du couple id ↔ monde). L'`EventRouter` résout `MapManager.graph.closest_node_id(world_pos)`
à la fabrication de l'Intent ; le Sequencer valide (`has_node` + non désactivé)
puis traduit en composant ECS. Exception : `BuildIntent` est **cell-based**
(`target_cell: Vector2i`), car la pose désactive les nodes des cells couvertes
(voir [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md)).

### LocalAction (RefCounted, jamais sérialisé)

```
SelectionAction : variant ∈ {CLICK_SINGLE, CLICK_ADDITIVE, BOX}, click_pos, box_rect
```

La **sélection ne transite jamais** par le réseau : elle reste confinée au client.

## Horloges (ordering déterministe)

Le client ne connaît pas le tick serveur. Il estampille chaque Intent avec son
`Time.get_ticks_msec()` local (`client_ts`). Le serveur convertit en `server_ts`
via un **delta calibré au handshake** (algorithme de Cristian) :

```
delta_peer = T_s0 - T_c0 - (T_c1 - T_c0)/2   # stocké via register_peer(peer_id, ...)
server_ts  = client_ts + delta_peer
```

Validation anti-triche (serveur) par **clamping** : rejet si
`server_ts < now - MAX_LATE_MS (500)` ou `> now + MAX_AHEAD_MS (50)`. Ordering
des intents par `(server_ts, peer_id)`. **Loopback** : `delta = 0` (même process),
`server_ts ≈ client_ts`, pipeline strictement identique au networked (pas de
branche conditionnelle).

> **Bug résolu par construction** : l'ancien modèle `target_tick` rejetait
> silencieusement tous les intents après 100 ms (variable `_tick` jamais
> incrémentée côté Gateway). En supprimant la notion de tick partagé, plus rien
> à synchroniser.

## Ordre par tick (loopback)

```
_physics_process(delta):
    Sequencer.tick(delta)               # dispatch + injection ECS
    ClientGateway.drain_inbound()       # no-op en loopback
    default_systems.tick_logic(delta)   # input → physics → sim → bg → run-last
_process(delta):
    default_systems.tick_render(delta)  # animation → render
```

Le tick reste **interne** au Sequencer (découpe la file d'Intent à 10 Hz) — il
n'apparaît dans aucun Intent. Latence introduite : jusqu'à **100 ms** entre le
clic et l'application (conforme au design 10 Hz ; à surveiller comme input lag).

## Conventions & pièges G.U.I.D.E

### Modifiers fonctionnels (pas d'actions chordées) — convention adoptée

G.U.I.D.E n'a pas de `NotChordedAction` : si deux actions partagent le clic gauche
et que l'une est chordée, l'input est **consommé** par la version chordée
(impossible de distinguer clic pur vs shift+clic). De plus, `completed` sur une
action chordée fire au release du **chord**, pas de l'input (latence inacceptable).

**Convention** : les modifiers sont des **actions indépendantes** bindées à une
touche, **sans trigger chord**, nommées par rôle gameplay
(`additive_modifier.tres` = Shift, `patrol_modifier.tres` = Ctrl). `InputManager`
interprète lui-même la simultanéité via `action.is_triggered()` :

```gdscript
func _is_additive_active() -> bool:
    return action_additive_modifier != null and action_additive_modifier.is_triggered()
```

**Anti-pattern à éviter** : créer une action `a_xxx_additive` en chordant `a_xxx`
sur un modifier (reproduit le piège mécaniquement).

### Autres pièges UI

- **`mouse_filter`** : tout `Control`/`Panel` posé en feedback visuel par-dessus
  une zone cliquable (halo de sélection, drag-box) **doit** être en
  `MOUSE_FILTER_IGNORE`. La valeur par défaut `STOP` avale les clics, d'autant
  plus piégeuse que le node est instancié dynamiquement.
- **Hitbox de sélection** : `C_Locatable.position` est au pied de l'unité, le
  sprite s'étend au-dessus → utiliser `Rect2(-20, -40, 40, 45)` (offset Y négatif)
  dans `SELECTION_BOUNDS` de `e_<unit>.gd` pour couvrir le corps rendu. Adapter
  pour les unités plus larges en gardant le décalage négatif.

## Critères d'acceptation testables

- `test_01/02/04` restent **pleinement jouables** via le pipeline, comportement
  identique à avant (test témoin).
- Sur `test_01`, cliquer droit plusieurs fois après le premier tick produit un
  ordre **à chaque clic** (non-régression du bug `target_tick`).
- Un Intent au `client_ts` manipulé hors seuils est rejeté silencieusement.
- Shift+clic distingue bien sélection additive vs remplacement (convention
  modifier fonctionnel).
- `refs_validate_project` = 0 ; `refs_find_usages` sur l'API supprimée
  (`emit_intent`, `current_tick`, `target_tick`) = 0.

## Écarts résiduels & dette connue

- **`entity_ids` = `instance_id` Godot**, pas l'UUID GECS `entity.id` : non stable
  entre clients. **À convertir avant le branchement réseau.**
- **`_translate_move`/`_translate_attack` passent par `Behavior.emit_command`**
  (et non pose directe de `C_MoveOrder`) pour préserver la garde de priorité du
  `BehaviourSystem` et l'annulation des tâches persistantes. À revoir si le
  serveur doit éviter `BehaviourSystem`.
- **`Sequencer._process(delta)` interne** conservé en relais de `tick(delta)`
  pour ne pas migrer `test_03/test_05` ; à retirer quand tous les bootstraps
  appelleront `tick` + `drain_inbound` explicitement.
- **TODO en `push_warning`** : `_translate_build` (besoin du registry de recettes,
  cf. [BUILDING_CONSTRUCTION.md](BUILDING_CONSTRUCTION.md)), `_translate_cancel`
  (annulation d'ordres), `set_logger` (log append-only), `connect_networked` /
  `drain_inbound` networked.
- **`recipe_warrior.gd` obsolète** : seul `test_02` l'utilise encore (instancie
  `RecipeWarrior.new()`). Les stats canoniques d'une unité vivent dans
  `e_<unit>.gd.define_components()` + le `SpawnContext`. À supprimer avec
  `UnitFactory.spawn` legacy quand `test_02` sera migré.

## Hors scope (couche réseau, à traiter ailleurs)

Transport effectif (ENet/Steam), snapshots filtrés par fog of war, prédiction
client, `AuthoritativeSequencer`, log persistant, raffinement continu du RTT
(moyenne glissante sur les acks), modes UI multiples.

## Pointeurs

- `res://input/input_manager.gd`, `res://input/event_router.gd`,
  `res://client/client_gateway.gd`, `res://sequencer/sequencer.gd`
  (→ `local_sequencer.gd`), `res://client/intent/*`, `res://client/local_action/*`.
- Historique : `refactor/archive/INPUT_PIPELINE.md` (inclut le détail des
  horloges §2.4.1, le plan de migration en 7 étapes et l'historique des pièges
  G.U.I.D.E §14).
