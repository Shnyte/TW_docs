# Architecture — Timers ECS

> Note d'architecture pour Tiny Warriors. Décrit le **pattern** de gestion des
> délais temporels dans l'ECS. Le dev concret (création des fichiers, refactor
> du combat) se fait dans une session ultérieure en profil généraliste.

---

## 1. Principe

Un **timer** modélise une attente entre deux actions d'un cycle de vie
(délai pré-hit d'une attaque, durée d'un status effect, délai de respawn…).

**Choix d'archi retenu : composants timer dédiés par cycle de vie + helper
de tick partagé.**

- Pas de système central qui tick tous les timers. Chaque système métier
  tick le sien (via l'helper).
- Pas de composant `C_Timer` ubiquitaire. Une **classe de timer = un cycle
  de vie** (`C_AttackTimer`, `C_BurningTimer`, etc.).
- **Présence du composant = état actif.** À l'expiration, on **retire** le
  composant — pas de `remaining = 0` qui traîne sur un composant inactif.
- `SceneTreeTimer` **interdit pour le gameplay**. Réservé aux effets
  visuels purement client (VFX d'impact, fade-out UI). Cas existant
  légitime : `s_impact_event.gd`.

### Pourquoi ce pattern

| Critère | `SceneTreeTimer` | Composant timer ECS |
|---|---|---|
| Déterminisme (tick simulation) | ❌ | ✅ |
| Sérialisable (save / netcode) | ❌ | ✅ |
| Pause / accélération via `Engine.time_scale` | ⚠️ | ✅ (delta-piloté) |
| Visible dans le debugger GECS | ❌ | ✅ |
| Annulation propre si entité morte | ⚠️ NPE possible | ✅ retrait composant |
| Plusieurs timers concurrents sur une entité | ❌ | ✅ (composants distincts) |

---

## 2. Superclasse `TimerComponent`

Fichier : **`res://shared/timer_component.gd`**

```gdscript
class_name TimerComponent
extends Component

## Composant abstrait — toute classe de timer en hérite.
## Présence du composant = timer actif. Absence = pas de timer pour ce cycle.
## À l'expiration, le système métier RETIRE le composant.

@export var remaining: float = 0.0
@export var duration: float = 0.0  ## sert au feedback UI (progress_ratio)

func _init() -> void:
    if get_script() == TimerComponent:
        push_error("TimerComponent est abstraite — utiliser une sous-classe (C_AttackTimer, etc.).")
```

### Notes d'implémentation

- **`get_script() == TimerComponent`** dans `_init()` détecte une
  instanciation directe sans forcer les sous-classes à surcharger
  `_init()`. `class_name` est résolu globalement en GDScript 2.
- L'héritage de Component **n'est pas polymorphique en query GECS**
  (`with_all([TimerComponent])` ne matche pas `C_AttackTimer` — GECS
  indexe par `get_script().resource_path` exact). La superclasse sert
  uniquement à factoriser l'interface (`remaining`, `duration`) pour que
  l'helper et le typage statique fonctionnent. **Toujours query la
  classe concrète.**
- `@export` sur ces champs : OK (cf. AGENT_ONBOARDING §5 — `@export` sur
  Resources est autorisé pour les Components GECS, le debugger en a besoin).

---

## 3. Helper `TimerUtils`

Fichier : **`res://shared/timer_utils.gd`**

```gdscript
class_name TimerUtils

## Décrémente comp.remaining. Renvoie true si vient de franchir 0
## (passe de strictement positif à 0 dans CE tick). Idempotent pour
## les appels suivants (renvoie false tant que le composant existe).
static func tick(comp: TimerComponent, delta: float) -> bool:
    if comp.remaining <= 0.0:
        return false
    comp.remaining = maxf(0.0, comp.remaining - delta)
    return comp.remaining == 0.0

## Pose remaining et duration ensemble — garantit leur cohérence pour
## le progress_ratio. À utiliser dès qu'on (ré)arme un timer.
static func start(comp: TimerComponent, duration: float) -> void:
    comp.remaining = duration
    comp.duration = duration

## 1.0 = vient de démarrer, 0.0 = fini. Pour UI / feedback visuel.
static func progress_ratio(comp: TimerComponent) -> float:
    if comp.duration <= 0.0:
        return 0.0
    return comp.remaining / comp.duration
```

---

## 4. Pattern d'usage standard

### Cycle de vie d'un timer dans un système

```
1. Déclenchement de l'action
   → cmd.add_component(entity, C_XxxTimer.new())
   → TimerUtils.start(timer, duration)

2. Chaque tick, sub-system avec query [C_XxxOrder, C_XxxTimer, ...]
   → if TimerUtils.tick(timer, delta):
         # vient de franchir 0
         # vérifier conditions de l'action finale (cible, validité…)
         # appliquer l'effet (hit, spawn, etc.)
         cmd.remove_component(entity, C_XxxTimer)
```

### Règle d'or "ordre porteur → timer"

> Un timer ne survit jamais à l'ordre qui l'a déclenché.
> Si l'ordre disparaît, le timer doit disparaître aussi.

Cette invariante est garantie par un **observer dédié** par couple
ordre↔timer. Voir §5 pour le cas attaque.

Cas futurs concernés :
- `C_BuildOrder` ↔ `C_BuildTimer` (si introduit)
- `C_GatherOrder` ↔ `C_GatherTimer`
- etc.

---

## 5. Application au combat (refactor à venir)

### Sémantique du timer d'attaque

Aujourd'hui, `s_attack.gd` applique le hit **instantanément** au
déclenchement et pose `cooldown_remaining` comme cooldown post-attaque.
Le refactor inverse l'ordre : le timer devient un **délai pré-hit** (windup
monobloc).

- **Au déclenchement** : pose `C_AttackTimer` avec
  `duration = cap.windup_duration`. **Pas de hit immédiat.**
- **Pendant le windup** : l'attaquant est **figé** (sauf contre-ordre
  joueur — voir invariant observer). **Aucune vérification de cible** —
  on ne re-scrute pas l'environnement chaque frame (coûteux).
- **En fin de windup** (vérification unique) :
  - Cible d'origine toujours à portée → hit sur elle.
  - Sinon, retargeting : ennemi le plus proche à portée → hit sur lui.
  - Personne à portée → **pas de hit**, le timer est retiré.
  - Dans tous les cas, `C_AttackTimer` retiré ; si `C_AttackOrder`
    persiste, le prochain tick repose un nouveau timer.

### Composants impactés

| Composant | Changement |
|---|---|
| `C_AttackCapability.cooldown_remaining` | **supprimé** (état porté par la présence de `C_AttackTimer`) |
| `C_AttackCapability.cooldown_duration` | **renommé** `windup_duration` |
| `C_AttackTimer extends TimerComponent` | **nouveau** dans `ecs/components/c_attack_timer.gd` |

### Sub-systems de `s_attack.gd`

```
sub_systems():
  [with_all([C_AttackOrder, C_AttackCapability, C_GridNode, C_Locatable])
   .with_none([C_AttackTimer]),
   _trigger_attack]    # pose le timer, pas de hit

  [with_all([C_AttackOrder, C_AttackTimer, C_AttackCapability,
             C_GridNode, C_Locatable]),
   _tick_attack_timer] # tick + revalidation/hit à zéro
```

`_tick_attack_timer` :
```
for entity in entities:
    var timer := entity.get_component(C_AttackTimer)
    if TimerUtils.tick(timer, delta):
        # fin du windup — vérification unique
        var target := _resolve_target(entity, ...)  # retargeting si besoin
        if target != null:
            _apply_hit(entity, target, cap)   # mêlée ou projectile
        cmd.remove_component(entity, C_AttackTimer)
```

### Observer `o_attack_order_removed`

Fichier : **`res://ecs/observers/o_attack_order_removed.gd`**

Déclenché quand `C_AttackOrder` est retiré d'une entité (contre-ordre
joueur dans `s_behaviour.gd._handle_move` / `_handle_flee`, ou perte de
cible dans `s_attack.gd:56`). Purge `C_AttackTimer` si présent.

Pattern à confirmer au moment du dev en se basant sur les observers
existants (`o_damage_event.gd`, `o_terminate_animation.gd`, etc.) et la
doc locale `docs/gecs/OBSERVERS.md`.

---

## 6. Manipulation du temps (pause, accélération)

- **`Engine.time_scale`** modifie le `delta` passé aux systèmes via
  `_process` / `_physics_process`. Tous les timers en cumul-delta
  accélèrent automatiquement. C'est pourquoi `SceneTreeTimer` (qui
  ignore `time_scale`) est inadapté.
- **`SceneTree.paused`** met le World GECS en pause si son `process_mode`
  est `INHERIT` ou `PAUSABLE` (à vérifier au cas par cas).
- **Animations Godot** : `AnimationPlayer` suit `time_scale` par défaut
  sauf si `process_callback == PROCESS_MANUAL`.

**Limite** : ces mécanismes sont **locaux au client**. En mode
authoritative-server multi, l'accélération doit être orchestrée par le
serveur (variation du tick rate). Cette archi n'est pas concernée — le
pattern delta-cumul est déjà compatible avec un tick variable côté
serveur.

---

## 7. Cas futurs

### Timers concurrents sur une même entité

Plusieurs status effects en parallèle (`C_BurningTimer`,
`C_PoisonTimer`, …) cohabitent sans conflit puisque ce sont des
composants de classes distinctes. Aucun travail d'archi supplémentaire.

### Timer détaché (one-shot sans entité porteuse naturelle)

Cas potentiel : production de bâtiment qui doit spawn une unité dans
N secondes, sans qu'aucune entité existante ne porte naturellement le
timer. **Pattern à introduire le jour où ça se présente** : entité
éphémère portant `C_XxxTimer extends TimerComponent` + un composant
action (`C_DelayedSpawn`, `C_DelayedEffect`…). Un système query l'archetype,
tick, exécute à zéro, retire l'entité. À ne pas prévoir d'avance.

---

## 8. Règles d'or

1. **Décrémentation toujours via `TimerUtils.tick`** — pas de
   `comp.remaining -= delta` à la main.
2. **À zéro → on retire le composant.** Pas de timer "fini mais encore
   présent".
3. **Une classe de timer = un cycle de vie.** Pas de polymorphisme
   dans les queries — toujours query la classe concrète.
4. **`TimerComponent` jamais instanciée directement.** Le garde-fou
   `push_error` dans `_init()` attrape l'erreur en runtime.
5. **Un timer ne survit jamais à l'ordre porteur.** Toute disparition
   de l'ordre purge le timer — garanti par un observer dédié par
   couple ordre↔timer.
6. **`SceneTreeTimer` interdit pour le gameplay.** Autorisé pour les
   VFX/UI client purement décoratifs.
