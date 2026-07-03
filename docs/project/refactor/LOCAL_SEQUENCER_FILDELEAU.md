# `LocalSequencer` solo → fil-de-l'eau — traduction immédiate à la soumission

> **Statut : LIVRÉ (2026-06-28, Implémenteur).** Conforme D1–D7, aucune déviation ; `refs_validate_project`=0. Journal : `NET_SPECS_REVIEW.md` §9 (h).
> Supprime le buffer 10 Hz du `LocalSequencer` (mode solo) : un Intent soumis est
> **traduit immédiatement** dans l'ECS local, à la volée, **sans tick ni accumulateur**.
> Aligne la responsivité du solo sur le fil-de-l'eau du serveur. Refactor **solo-only**,
> **rayon d'impact = le seul `local_sequencer.gd`** (+ un commentaire de constante).
> Préalables : squelette M0–M2 (`SERVER_SKELETON.md` §9, §11).

---

## 1. Objet

Le `LocalSequencer` (solo / loopback) **bufferise** aujourd'hui les Intents dans `_pending`
et ne les traduit qu'aux **frontières 10 Hz** (`const TICK_INTERVAL = 0.1` + accumulateur
`_elapsed` → `_run_tick()`, relayé par `_process`). Conséquence : un ordre attend **jusqu'à
100 ms** avant d'être posé dans l'ECS — alors que le serveur, lui, applique les Intents
**au fil de l'eau** (chaque frame, `AuthoritativeSequencer.tick_logic`). **Le solo est donc
moins réactif que le réseau**, l'inverse de l'attendu.

Cible : en solo, le client est sa propre source d'Intents (tuyau pur, aucune anti-triche —
décision projet D7). Il n'y a **aucune raison de batcher** : `submit(intent)` **traduit
directement**. Le `TICK_INTERVAL` est un vestige de l'ancien modèle « tick sim à 10 Hz »,
caduc depuis le passage de la simulation au fil-de-l'eau (`SERVER_SKELETON`).

### 1.1 Lien avec le lot snapshot

`NET_SNAPSHOT_CONTENT.md` (§3.3) notait *« seul l'ordonnancement d'intents du
`LocalSequencer` est bufferisé 10 Hz »* comme unique réserve de cadence en solo. **Ce lot
lève cette réserve** : après refactor, plus rien n'est bridé à 10 Hz côté solo.

---

## 2. Décisions actées

| # | Décision |
|---|---|
| **D1** | **Traduction immédiate dans `submit()`.** `submit(intent)` appelle directement `_translator.translate(intent)` — plus de file, plus de tick. **Aval utilisateur 2026-06-14.** |
| **D2** | **Suppression totale du mécanisme de tick** : `TICK_INTERVAL`, `_elapsed`, `_tick_number`, `_pending`, `tick()`, `_run_tick()`, `_process()` sont **retirés**. Le `LocalSequencer` n'a plus de notion de temps ni de buffer. |
| **D3** | **`_translator.configure(...)` appelé une fois à l'injection des dépendances**, pas par Intent (aujourd'hui rappelé à chaque `_run_tick`). Les dépendances (`world`, catalogues, factory) sont stables après les `set_*` ; reconfigurer à chaque `set_*` (ou via un flag « configuré » paresseux avant le 1er `translate`) suffit. |
| **D4** | **ECS et `ClientGateway` inchangés.** `ClientGateway.submit_intent` (branche loopback) continue d'appeler `_sequencer.submit(intent)` — site **non modifié**. Aucun système ni composant ECS ne change. La traduction reste dans la chaîne gateway→sequencer→translator (invariant « ClientGateway = écrivain unique » préservé). |
| **D5** | **Sûreté d'itération : identique au précédent existant.** `submit()` est appelé depuis le pipeline d'entrée (`EventRouter`), **jamais** depuis l'intérieur d'un `world.process()` → aucune mutation en pleine itération de query. C'est **exactement le schéma déjà en place** : `ClientGateway._apply_selection_action` fait déjà `ECS.world.add_entity(...)` de façon **synchrone** sur l'input. La traduction immédiate n'introduit **aucune nouvelle catégorie de risque**. |
| **D6** | **Solo-only, impact réseau nul.** Le client réseau passe par `RemoteSequencer` (ne tique aucune sim ; les Intents sont appliqués côté serveur). `AuthoritativeSequencer` / `RemoteSequencer` / `SequencerTranslate` **inchangés**. |
| **D7** | **Le 10 Hz n'est pas un cadencement de séquenceur.** `Constants.SERVER_TICK_RATE` / `SERVER_TICK_INTERVAL` ne désigne que la **cadence de synchro réseau** (broadcast snapshot). Son commentaire (« Détermine la cadence de la simulation **et du Séquenceur** ») est **périmé** → à corriger. `LocalSequencer.TICK_INTERVAL` (duplicata hardcodé) est **supprimé**, pas repointé. |

---

## 3. Forme cible (esquisse, sans patcher)

```gdscript
## LocalSequencer — traduction immédiate (solo). Tuyau pur (D7 inchangé).
var _translator: SequencerTranslate = SequencerTranslate.new()
var _world_override: World = null
var _building_catalog: BuildingCatalog = null
var _unit_catalog: UnitCatalog = null
var _unit_factory: UnitFactory = null
var _configured: bool = false

func set_world(world: World) -> void:        _world_override = world ;     _configured = false
func set_building_catalog(c: BuildingCatalog) -> void:  _building_catalog = c ;  _configured = false
func set_unit_catalog(c: UnitCatalog) -> void:          _unit_catalog = c ;      _configured = false
func set_unit_factory(f: UnitFactory) -> void:          _unit_factory = f ;      _configured = false

func submit(intent: Intent) -> void:
    if intent == null: return
    if not _configured:
        _translator.configure(_world_override, _building_catalog, _unit_catalog, _unit_factory)
        _configured = true
    _translator.translate(intent)            ## fil-de-l'eau : posé dans l'ECS immédiatement
```

Disparaissent : `const TICK_INTERVAL`, `var _elapsed`, `var _tick_number`, `var _pending`,
`func tick`, `func _run_tick`, `func _process`. Le commentaire d'en-tête (« buffer jusqu'au
prochain tick (10 Hz) ») est réécrit (« traduit immédiatement à la soumission »).

> **Pourquoi le flag `_configured`** : les `set_*` peuvent arriver après la construction ;
> reconfigurer à chaque `set_*` (invalidation `_configured`) garantit que le translator a
> les dépendances courantes avant le 1er `translate`, sans reconfigurer à chaque Intent.

---

## 4. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. **Traduction immédiate** : un Intent soumis pose son effet dans l'ECS **dans la foulée**
   (même frame) — un ordre de move amorce le déplacement sans le micro-délai 10 Hz.
   Vérifiable à l'œil / log : l'ordre « répond » instantanément.
3. **Vestiges supprimés** : grep — plus de `TICK_INTERVAL`, `_elapsed`, `_tick_number`,
   `_pending`, `tick`, `_run_tick`, `_process` dans `local_sequencer.gd`.
4. **FIFO préservé** : plusieurs Intents soumis successivement sont traduits dans l'ordre de
   soumission (recrutement en rafale : l'allocation/relâche de spots reste correcte, §3
   `_translate_recruit` inchangé — la séquence par-`submit` reproduit la boucle par-tick).
5. **ECS / `ClientGateway` intouchés** : diff vide sur `client_gateway.gd`, les systèmes et
   composants ECS, `sequencer_translate.gd`.
6. **Iso-fonctionnel** : `test_07` / `test_08` / `test_09` / `test_10` / `test_10b` passent
   (sélection → ordre → ECS, build, assign, recruit) — juste **plus réactif** ; aucun test
   n'assertait le timing 10 Hz. Vérifié à l'œil / log (pas de `run_scene_headless`).
7. **Constante corrigée** : commentaire de `Constants.SERVER_TICK_RATE` /
   `SERVER_TICK_INTERVAL` = **cadence de synchro réseau**, pas « du Séquenceur » ; aucun code
   n'utilise cette constante comme cadence d'application d'Intents.
8. **Impact réseau nul** : `AuthoritativeSequencer`, `RemoteSequencer` **inchangés** (diff vide).
9. `SPECS.md` **non modifié** : aucune **règle de jeu** ne change (amélioration de
   réactivité ressentie, pas de mécanique nouvelle).

> **Validation = manuelle / observationnelle** (scènes de test interactives ; un ordre donné
> « répond » sans micro-délai). **Pas de `run_scene_headless`.**

---

## 5. Sites de code impactés (sans patcher)

| Fichier | Nature |
|---|---|
| `res://sequencer/local_sequencer.gd` | **Cœur (seul changement de logique).** `submit()` traduit immédiatement (D1) ; suppression de tout le mécanisme de tick + `_pending` (D2) ; `configure` à l'injection via flag `_configured` (D3) ; en-tête réécrit. Reste un **tuyau pur** (D7 : pas d'ownership/tri/log — inchangé). |
| `res://shared/constants.gd` | Corriger le **commentaire** de `SERVER_TICK_RATE` / `SERVER_TICK_INTERVAL` : cadence de **synchro réseau**, pas « de la simulation et du Séquenceur » (D7). Édition via **MCP / règles `.gd`** — pas en rôle Architecte. |
| `res://client/client_gateway.gd` | **Inchangé** (D4) — `submit_intent` loopback appelle déjà `_sequencer.submit`. Listé pour mémoire (à vérifier intouché, crit. 5). |
| `AuthoritativeSequencer`, `RemoteSequencer`, `SequencerTranslate`, systèmes/composants ECS | **Inchangés** (D4/D6). |
| `res://tests/test_07..10b` | **Inchangés** (ajoutent le `LocalSequencer` en child ; `submit` traduit désormais à la volée). Vérifier qu'aucun n'assert le 10 Hz (crit. 6). |

> **Aucun `addons/**`.** Refactor local au `LocalSequencer` + un commentaire de constante.

---

## 6. Forks

| Fork | Statut |
|---|---|
| **F-A — Moment de traduction** | **TRANCHÉ : immédiat dans `submit()`** (D1, aval 2026-06-14). Alternative écartée : barrière par-frame (tick() drainant `_pending` avant le tick ECS) — inutile en solo (le client est sa propre source, pas de barrière déterministe requise) et plus lourde. |
| **F-B — Timing de `configure`** | **Défaut : à l'injection via flag `_configured`** (D3). Option : reconfigurer avant **chaque** `translate` (trivlecoût, plus simple) si l'on préfère éviter le flag. Sans incidence fonctionnelle. |
| **F-C — `_tick_number`** | **Supprimé** (mort : jamais lu hors du fichier). Si un compteur de frames debug devient utile, le réintroduire explicitement (pas comme résidu du 10 Hz). |

---

## 7. Hors périmètre

- **`AuthoritativeSequencer` / réseau** : inchangés (D6). Ce lot ne touche pas l'uplink
  réseau ni le serveur.
- **Tri déterministe / ownership / log de replay en solo** : restent **hors** du
  `LocalSequencer` (décision projet D7 — le solo est sa propre source).
- **Pilotage explicite par un bootstrap solo de prod** : sans objet — il n'y a plus de
  `tick()` à piloter (la traduction est dans `submit()`).

---

## 8. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §7.7 (sequencer solo/multi)** : acter que le `LocalSequencer` **traduit
  les Intents immédiatement à la soumission** (fil-de-l'eau, plus de buffer 10 Hz) ; le
  **10 Hz = cadence de synchro réseau uniquement**.
- **`shared/constants.gd`** : commentaire de `SERVER_TICK_RATE`/`SERVER_TICK_INTERVAL`
  corrigé (fait dans le lot, in-code).
- **INPUT_PIPELINE.md §2.4.A / §4.4, BUILD_FLOW.md §2.7** : la mention « buffer 10 Hz / tick »
  du `LocalSequencer` devient « traduction immédiate ». §4.4 (« bootstrap appelle `tick()` »)
  est **caduque** (plus de `tick()`).
- **NET_SNAPSHOT_CONTENT.md §3.3** : la réserve « ordonnancement d'intents bufferisé 10 Hz »
  est **levée** (pointer ce lot).
- **SPECS.md** : **non touché** (pas de règle de jeu).
- **Mémoire projet** : acter (LocalSequencer = traduction immédiate dans `submit()`, plus de
  tick/buffer, 10 Hz = synchro réseau, ECS/ClientGateway intouchés, sûreté = précédent
  `_apply_selection_action`).
