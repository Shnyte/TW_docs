# Refactor — Groupes de systèmes, cadence & contrat de rendu

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§2.3, §3.1**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Spec de refactor actionnable.** Formalise la réflexion menée sur (1) la
> répartition des systèmes ECS en groupes, (2) le modèle de cadence local/réseau,
> (3) le contrat de rendu interpolé. Complète et **met à jour** la source de
> vérité par thème [design/ECS_SCHEDULING.md](../design/ECS_SCHEDULING.md) — une
> fois ce refactor livré, ECS_SCHEDULING.md doit refléter l'état ci-dessous.
>
> **Statut : LIVRÉ (lot 0).** Nouvelle structure de groupes, modèle de cadence
> et contrat de rendu interpolé en place — source : `ecs/default_systems.gd`.
> Groupes LOGIC (`physics → perception → decision → combat → construction →
> gathering → capture → run-last`), RENDER (`selection → animation → render`) et
> BACKGROUND (`background`, tiqué hors réplique) ; sim fil-de-l'eau 60 Hz partout,
> egress snapshot gaté à 10 Hz par accumulateur de temps côté serveur ;
> composant `C_RenderInterp {p0,t0,p1,t1,snap}` interpolé, producteur solo
> `PositionCapture`. Le détail est aligné dans la source de vérité par thème
> [design/ECS_SCHEDULING.md](../design/ECS_SCHEDULING.md).
>
> **Note (pont 0b) :** côté client réseau, la réplique ne tique pas
> `PositionCapture` ; le producteur unique de `C_RenderInterp` y est
> `ClientGateway.drain_inbound` (armé au spawn `snap=true`, glissé à chaque
> snapshot `snap=false`). Décision de séquencement tirée en avant pour restaurer
> le rendu réseau rendu dépendant de `C_RenderInterp` par ce lot — cf.
> `NET_SPECS_REVIEW.md` (addendum lots réseau).

---

## 0. Fil rouge — le modèle de cadence canonique

La cible **n'est pas** une simulation déterministe à 10 Hz. Décision actée :

- **Simulation au fil de l'eau** (temps réel, ~60 Hz `_physics_process`), autorité
  serveur. Pas de tick de sim à pas fixe imposé, pas de re-simulation déterministe.
- **10 Hz = fréquence de réplication des snapshots réseau** (serveur → clients),
  **uniquement**. Ce n'est pas une cadence de simulation.
- **Ingestion des intents au fil de l'eau** : appliqués au prochain step de sim,
  ordonnés par un **numéro de séquence serveur monotone** attribué à l'arrivée
  (pas de batch par tick). Voir [ARCHITECTURE.md §7.4](../ARCHITECTURE.md).
- **Replay = enregistrement/relecture du flux de snapshots** (pas de
  re-simulation depuis le journal d'intents). Voir [SPECS.md §11](../SPECS.md).
  Le journal d'intents reste, pour audit / anti-triche / débogage.

### Matrice de déploiement

| Déploiement | `tick_logic` | `tick_render` | MovementSystem | Rendu |
|---|---|---|---|---|
| **Solo / loopback** | 60 Hz (fil de l'eau) | 60 Hz | tourne @ 60 Hz | interpolé (≈16 ms de retard) |
| **Serveur dédié** | **60 Hz (fil de l'eau)** | — (pas de rendu) | tourne @ 60 Hz | — |
| **Client réseau** | — (n'exécute pas la sim) | 60 Hz | **ne tourne pas** | interpolé (≈100 ms de retard) |

**La sim tourne à 60 Hz partout** (solo + serveur) : charge étalée, pas de burst.
**Seul l'envoi de snapshot** (serveur) est gaté à **10 Hz**, après `tick_logic`
(voir §1). Les **groupes et systèmes sont identiques partout** ; seul le **driver**
compose la cadence d'envoi et l'ensemble des groupes tickés selon le déploiement.

---

## 1. La sim reste fil de l'eau partout ; seul l'ENVOI de snapshot est cadencé

> **Correction d'une version antérieure de cette note.** Ne **pas** faire tourner
> la sim serveur à 10 Hz (`Engine.physics_ticks_per_second = 10`) : ce serait un
> **burst** de tout `tick_logic` toutes les 100 ms — l'opposé du fil de l'eau.

La sim tourne **au fil de l'eau (60 Hz, `_physics_process`)** sur le solo **comme**
sur le serveur : beaucoup de petits pas, charge continue. On **ne throttle jamais**
un système de cœur de sim par un early-return interne (la sim doit rester cohérente
— tous les systèmes voient le même step, dans l'ordre). Le **seul** élément cadencé
est l'**egress réseau**, gaté par un **accumulateur de temps** — robuste au
**catch-up** de Godot (`_physics_process` peut tourner plusieurs fois par frame ;
un gate par temps cumulé envoie toujours à ~10 Hz, jamais un par tick).

### Boucle serveur (dédié headless)

```gdscript
const SEND_DT := 0.1   # 10 Hz d'envoi
var _send_acc := 0.0

func _physics_process(delta: float) -> void:   # 60 Hz, fil de l'eau
    _net.poll_incoming()              # draine les intents reçus → file (n° séquence)
    _sequencer.apply_queued()         # injecte les intents en attente (fil de l'eau)
    _systems.tick_logic(delta)        # step de sim COMPLET, petit pas ~16 ms
    _send_acc += delta
    if _send_acc >= SEND_DT:          # gate 10 Hz
        _send_acc -= SEND_DT
        _net.build_and_enqueue_snapshot()   # APRÈS un tick_logic complet
    _net.flush()                      # service eNet (octets sortants)
```

- **Ordering garanti** : le snapshot est construit en fin d'un `tick_logic`
  **complet** → MovementSystem (et tout le reste, jusqu'au `run-last`/despawns) a
  tourné. Pas de phase « mouvement appliqué mais pas échantillonné ». Les pas
  intermédiaires non envoyés ne sont pas perdus : le delta porte des **valeurs
  absolues** (positions les plus récentes).
- **Pas de burst de sim** : 60 petits pas/s. Seul le build+enqueue snapshot tombe
  à 10 Hz, bien plus léger que tout le tick.
- **Robuste au catch-up** : le gate par accumulateur envoie ~10 Hz même si Godot
  exécute plusieurs `_physics_process` dans une frame de rattrapage.
- **Headless = uniquement `_physics_process`** : pas de rendu → pas besoin de
  `_process`. **Capper `Engine.max_fps`** sur le serveur : sinon la boucle idle de
  Godot spinne un cœur même sans `_process`.
- **Listen-server** (hôte qui rend) : même boucle sim+envoi en `_physics_process` ;
  le rendu interpolé reste en `_process`.

### MovementSystem frame-rate-independent : NON requis dans ce modèle

La sim tournant à **60 Hz partout** (solo et serveur), MovementSystem s'exécute au
**même rythme** où qu'il tourne → pas de divergence de vitesse, et le plafond
actuel « 1 cell/step » de `_advance` ne mord pas à 60 Hz (vitesses unités très
inférieures à 60 cells/s). **Le report du reliquat de distance n'est donc pas
nécessaire** pour ce refactor. Il ne le redeviendrait que si un déploiement faisait
tourner la sim à un rythme plus grossier, ou pour des vitesses approchant 1 cell
par tick — non prévu. Les timers (windup, cooldowns) cumulent déjà `delta` via
`TimerUtils` → invariants quoi qu'il arrive.

---

## 2. Répartition des systèmes en groupes fonctionnels

### 2.1 Constat de départ

Groupe actuel `simulation` = fourre-tout de 11 systèmes. Les `deps()` révèlent en
fait **trois pipelines de domaine indépendants** (combat / construction /
collecte) + perception → décision. On découpe par **domaine fonctionnel** : ça
garde chaque chaîne `deps()` **intra-groupe** (résolue par GECS) et ne laisse que
des contraintes « phase A avant phase B » triviales à ordonner.

### 2.2 Chaînes `deps()` (vérifiées dans le code)

```
Movement  ─Before→ Behaviour                       (physics  → decision)
Detection ─Before→ Behaviour ─Before→ Attack       (perception → decision → combat)
Attack, Projectile ─Before→ Damage ─Before→ Terminate   (chaîne combat → run-last)
Placement ─Before→ BuildOrder ─Before→ Construction      (chaîne construction)
Gather    ─Before→ GatherHitEvent                       (chaîne collecte)
```

### 2.3 Nouveaux groupes

**Clock LOGIQUE** (fil de l'eau, `_physics_process`, 60 Hz) :

| Groupe | Systèmes | Notes deps |
|---|---|---|
| `physics` | MovementSystem | placé avant `decision` (Movement.Before(Behaviour)) |
| `perception` | DetectionSystem | placé avant `decision` (Detection.Before(Behaviour)) |
| `decision` | BehaviourSystem | After(Detection), Before(Attack) |
| `combat` | AttackSystem, ProjectileSystem, DamageSystem | Damage.After(Attack,Projectile) **intra** |
| `construction` | PlacementSystem, BuildOrderSystem, ConstructionSystem, BuildCancelSystem | Placement→BuildOrder→Construction **intra** |
| `gathering` | GatherSystem, GatherHitEventSystem | Gather→GatherHitEvent **intra** |
| `capture` | **PositionCapture** (nouveau, §3) + **AnimResolveSystem** (`NET_SNAPSHOT_CONTENT §3.4`) | **groupe de dérivation d'état rendu** en fin de tick, après que positions/ordres/relations sont figés. Les deux systèmes partagent ce moment : `PositionCapture` → `C_RenderInterp`, `AnimResolveSystem` → `C_ResolvedAnim`. Groupe **LOGIC** : tiqué serveur+solo, **pas** par la réplique (`SERVER_SKELETON §9`). |
| `run-last` | TerminateSystem | After(Damage) → après `combat` |

> **Convergence `capture` ↔ lot snapshot.** `AnimResolveSystem` (introduit par
> `NET_SNAPSHOT_CONTENT` pour dériver l'animation côté autorité) est le **même moment**
> que `PositionCapture` : « fin de tick logique, matérialiser l'état rendu depuis les
> composants autoritaires ». Ils cohabitent dans `capture`. Asymétrie serveur :
> `AnimResolveSystem` y est **requis** (alimente l'encodage snapshot) ; `PositionCapture`
> est inutile sans rendu (gaté `is_server` ou no-op, §6). La réplique ne tiquant pas LOGIC,
> aucun des deux ne tourne sur elle → `C_ResolvedAnim`/`C_RenderInterp` y sont remplis par
> l'**application de snapshot** (producteur unique préservé des deux côtés).

**Clock RENDU** (`_process`, variable) :

| Groupe | Systèmes | Notes |
|---|---|---|
| `selection` | SelectionSystem | **déplacé** depuis l'ancien `input` : la sélection est client-pur, gagne en réactivité hors du tick logique. *(Détection d'input toujours via GUIDE/`_input` ; SelectionSystem ne fait que consommer le `C_SelectionEvent` produit — pas un check d'input en `_process`.)* |
| `animation` | AnimationSystem | inchangé |
| `render` | RenderSystem (interpolé, §3), ProjectileRenderSystem, ImpactEventSystem | RenderSystem devient agnostique (§3) |

**Clock BACKGROUND** (throttlée, à la demande) :

| Groupe | Systèmes | Notes |
|---|---|---|
| `background` | PathfindingSystem | sorti du tick physique 60 Hz (spike CPU). Trade-off : jusqu'à un cycle de throttle de latence entre `C_MoveOrder` et `C_Path` |

Ordre `LOGIC_GROUPS` proposé :
`physics → perception → decision → combat → construction → gathering → capture → run-last`.
Toutes les chaînes lourdes restent intra-groupe ; les contraintes inter-groupes
sont satisfaites par cet ordre.

> ⚠️ **À revérifier au moment de l'implémentation** : GECS ne résout `deps()`
> qu'**intra-groupe**. Après le split, toute dépendance entre deux systèmes
> désormais dans des groupes **différents** repose sur l'ordre des groupes — le
> valider via le debugger GECS (groupes affichés + ordre attendu).

---

## 3. Contrat de rendu — interpolation uniforme

**Un seul RenderSystem**, agnostique au déploiement **et** à la fréquence de la
sim. Il interpole **toujours**, en solo comme en client. Bénéfice solo réel
au-delà du réseau : lisse le décalage de battement `_physics_process` / `_process`
sur les écrans non-60 Hz (c'est le pattern d'interpolation physique standard de
Godot — interpoler en `_process` entre deux états `_physics_process`).

### 3.1 Les trois pièces

| Pièce | Rôle | Solo | Client réseau |
|---|---|---|---|
| **`C_RenderInterp`** `{p0, t0, p1, t1, snap}` | buffer d'historique de position | sur tout renderable | sur tout renderable |
| **Producteur** | pousse `(now, C_Locatable.position, snap?)` dans le buffer | `PositionCapture` (groupe `capture`, clock logique) | la **couche d'application snapshot** (`ClientGateway.drain_inbound`) — **producteur unique** côté client |
| **RenderSystem** (uniforme) | échantillonne le buffer | **identique** | **identique** |

Seul le **producteur** diffère par déploiement. `C_Locatable.position` reste
l'unique vérité autoritaire ; `C_RenderInterp` est une préoccupation 100 % rendu.

**Câblage du producteur côté client réseau (contrat d'intégration — F8 de `NET_SPECS_REVIEW`).**
`ClientGateway.drain_inbound` est le **point unique** qui pousse dans `C_RenderInterp` et arme
le flag `snap` (§3.3) selon l'événement source — événements produits par les lots réseau, qui
référencent ce contrat :

| Événement source | Lot | `snap` |
|---|---|---|
| application d'un champ `POSITION` (mouvement continu) | `NET_DELTA_ACK §4.6` | `false` |
| **resync complet** (re-baseline après perte) | `NET_DELTA_ACK §4.5` | `true` |
| **spawn** (entrée d'intérêt) / **réapparition** d'un fantôme | `NET_FOG_OF_WAR §4` | `true` |

Sans ce câblage, les discontinuités (spawn, resync, réapparition) glisseraient depuis une
position périmée. Les lots delta/fog **doivent** donc alimenter ce producteur — ce n'est pas une
préoccupation purement « rendu ».

### 3.2 Échantillonnage agnostique à la cadence

Le retard se déduit des **timestamps**, il n'est pas configuré :

```gdscript
var alpha := clamp((now - t1) / (t1 - t0), 0.0, 1.0)
display.global_position = (p1 if interp.snap else p0.lerp(p1, alpha))
```

- Solo : `t1 - t0 ≈ 16 ms` → rendu 16 ms en arrière (imperceptible).
- Client : `t1 - t0 ≈ 100 ms` → rendu 100 ms en arrière (lisse).

Zéro paramètre, zéro `if (network)`.

### 3.3 Flag `snap` — pourquoi

L'interpolateur suppose toujours « l'entité a voyagé de `p0` à `p1` ». Faux pour
les **discontinuités** (la position change sans trajet) : **spawn** (sinon
glissement depuis la valeur par défaut), **téléport** (futur), **correction
serveur / réconciliation** (réseau), **réapparition après brouillard** (réseau).
Le **producteur** (seul à connaître la nature de l'update) tague la discontinuité
→ le renderer pose `p0 = p1` et affiche `p1` net. (Équivalent de
`reset_physics_interpolation()` de Godot.) Détection par seuil de distance
rejetée : fragile (grand pas légitime vs petit téléport indiscernables).

En **solo strict**, le seul cas est le **spawn** — traitable implicitement
(« premier échantillon → `p0 = p1` »). Le flag est la **généralisation** pour le
réseau et les téléports.

### 3.4 Extension réseau (additive, plus tard)

Sous gigue réseau, `now` peut dépasser `t1 + (t1 - t0)` → `alpha` clampe à 1 et
l'entité se fige jusqu'au prochain snapshot. Mitigation : **buffer de N
échantillons** + échantillonnage en arrière de quelques intervalles (profondeur
de buffer). **Ne touche pas le RenderSystem** — seulement la profondeur du buffer
et le producteur. En solo (cadence régulière) : jamais de gel, profondeur 1
suffit.

---

## 4. Décisions & rationale (la progression)

- **D1 — Sim fil de l'eau, pas 10 Hz déterministe.** Le 10 Hz est la cadence de
  réplication des snapshots, pas un tick de sim. *Pourquoi* : aligne la doc sur
  le travail réseau livré (eNet maison, GECS Network écarté, sim fil de l'eau /
  synchro 10 Hz) ; évite le cauchemar du déterminisme cross-platform.
- **D2 — Replay par snapshots, pas par re-simulation.** *Pourquoi* : le replay
  par journal d'intents (modèle SPECS §11 d'origine) exige un déterminisme qu'on
  abandonne ; le flux de snapshots 10 Hz fournit le replay quasi gratuitement
  (rebroadcasts full-state = keyframes). Le tiebreak `instance_id` de
  `MovementSystem` confirme que la re-simulation divergerait.
- **D3 — Sim fil de l'eau partout ; seul l'envoi snapshot est gaté.** *Pourquoi* :
  faire tourner la sim serveur à 10 Hz concentrerait tout `tick_logic` en un
  **burst** toutes les 100 ms, à l'opposé du fil de l'eau. La sim reste à 60 Hz
  (solo + serveur) ; l'egress réseau est gaté à 10 Hz par **accumulateur** (robuste
  au catch-up), envoyé **après** un `tick_logic` complet → ordering garanti
  (MovementSystem a tourné avant tout snapshot).
- **D4 — Report du reliquat MovementSystem : NON requis.** *Pourquoi* : la sim
  tournant à 60 Hz partout, il n'y a pas de divergence de cadence solo/serveur et
  le plafond « 1 cell/step » ne mord pas à 60 Hz. (Le serait seulement à cadence
  de sim plus grossière — non prévu.)
- **D5 — Découpage par domaine fonctionnel, pas par phase.** *Pourquoi* : garde
  les chaînes `deps()` intra-groupe ; un découpage par phase casserait
  `BuildOrder.After(Placement)` (action après résolution).
- **D6 — SelectionSystem sur la clock rendu.** *Pourquoi* : sélection = client
  pur (jamais sur le wire), gagne en réactivité hors du tick logique. La détection
  d'input reste en `_input` (GUIDE) ; SelectionSystem ne fait que consommer
  l'événement → pas de check d'input en `_process`.
- **D7 — Pathfinding sur clock background throttlée.** *Pourquoi* : burst A*
  événementiel ; le sortir du tick 60 Hz fixe supprime le spike CPU.
- **D8 — Rendu interpolé uniforme (solo + client).** *Pourquoi* : un seul chemin
  de rendu, pas de migration au branchement réseau, 16 ms en solo négligeable, et
  gain de fluidité sur écrans haut-rafraîchissement. L'agnosticité vient du calcul
  d'`alpha` par timestamps.
- **D9 — Flag `snap` explicite.** *Pourquoi* : seul le producteur sait
  distinguer trajet vs discontinuité ; la détection par seuil est fragile.

---

## 5. Critères d'acceptation testables

**Cadence / driver**
- [ ] Aucun early-return de throttle interne à un système de cœur de sim.
- [ ] Sim à 60 Hz sur solo **et** serveur (pas de tick de sim à 10 Hz).
- [ ] Côté serveur : le snapshot est construit **après** un `tick_logic` complet,
      gaté à 10 Hz par accumulateur (un seul envoi par fenêtre de 100 ms, même en
      catch-up).
- [ ] Serveur headless : `Engine.max_fps` cappé (pas de spin de la boucle idle).

**Groupes**
- [ ] `default_systems.tscn` contient les nouveaux nœuds `SystemGroup` ; aucun
      `group = "..."` déclaré dans `_init()`.
- [ ] Ordre intra-tick conforme ; debugger GECS affiche les groupes attendus.
- [ ] `refs_validate_project` = 0 issue.
- [ ] Régression : les scènes test_08/09 restent jouables (sélection, mouvement,
      attaque, construction, collecte).

**Rendu**
- [ ] Un seul RenderSystem, code identique solo/client.
- [ ] Solo : mouvement lisse, y compris sur affichage > 60 Hz.
- [ ] Spawn : pas de glissement depuis l'origine (snap au premier échantillon).
- [ ] `C_Locatable` n'est jamais écrit par le RenderSystem (vérité autoritaire
      intacte) ; `global_position` n'est écrit que par le RenderSystem.

---

## 6. Points ouverts

- **Burst du build snapshot (10 Hz)** : à l'échelle actuelle, le diff +
  sérialisation est léger → **mesurer avant d'optimiser**. Si un pic apparaît,
  leviers par ordre de pertinence : (1) **dirty-tracking à la mutation** (amortit
  la détection sur la sim 60 Hz au lieu d'un scan à l'envoi — change la stratégie
  « détection par comparaison » du lot delta+ack) ; (2) **étalement des clients**
  dans la fenêtre (efficace quand beaucoup de clients × snapshots fog-filtrés par
  client) ; (3) **round-robin par entité** (avancé ; casse la cohérence
  instant-unique, ack par entité). L'interpolation client tolère des cadences
  par-entité variables → l'étalement est **sûr côté rendu**.
- **Cadence de sim serveur** : 60 Hz par défaut (= solo) ; réglable (≥ cadence
  d'envoi) si on veut moins de travail total au prix d'un grain plus gros.
- **Profondeur du buffer réseau** : 1 (solo) ; N à fixer à l'ère réseau selon la
  gigue mesurée.
- **Prédiction client** des unités owned (annule la latence sur ses propres
  ordres) : non prévue. Le schéma par composant la permet (unités prédites sans
  `C_RenderInterp` → chemin direct + blending de correction), sans
  restructuration.
- **Fréquence du throttle background** (pathfinding) : à la demande vs N Hz fixe,
  à mesurer.
- **`PositionCapture` sur serveur** : inutile (pas de rendu) — soit gaté
  `is_server`, soit laissé (écriture buffer sans lecteur, coût négligeable).

---

## 7. Pointeurs

- [design/ECS_SCHEDULING.md](../design/ECS_SCHEDULING.md) — source de vérité par
  thème (à aligner sur cette spec une fois livrée).
- [SPECS.md §10, §11](../SPECS.md) — cadence & réseau (déjà corrigés).
- [ARCHITECTURE.md §7.4](../ARCHITECTURE.md) — ordering des intents (déjà corrigé).
- [Architecture réseau](../NETWORK_ARCHITECTURE.md) — articulation avec GECS Network.
- Fichiers : `res://ecs/default_systems.gd` / `.tscn`,
  `res://ecs/systems/s_movement.gd`, `res://ecs/systems/s_render.gd`,
  `res://ecs/systems/s_selection.gd`, `res://ecs/systems/s_pathfinding.gd`.
