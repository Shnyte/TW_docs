# Migration de l'identité d'entité sur le wire — `instance_id` Godot → `entity.id` GECS

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§5.2**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : LIVRÉE.** Migration `instance_id` Godot → `entity.id` GECS (String UUID) en place — cf. ARCHITECTURE.md §1.3 / §7.4 / §10. Document conservé comme spec de référence.
> Jalon ARCHITECTURE.md §10 — préalable au branchement réseau.
> Décision de type tranchée : **String UUID** (Option A). Voir §5.

---

## 1. Objet

Aujourd'hui, l'identité d'entité qui transite dans les `Intent` (client → sequencer)
est l'**`instance_id` Godot** (`Object.get_instance_id()` / `instance_from_id()`),
un `int64` **local au process** et **non déterministe entre machines**. Inutilisable
tel quel pour un serveur autoritaire.

Cible : remplacer cette identité par l'**`entity.id` GECS** — identité **stable,
unique-dans-le-World, résolvable via registre**, posée à `add_entity`.

## 2. Fait vérifié central — divergence avec la doc existante

`entity.id` GECS est une **`String`**, pas un `int`.

- `addons/gecs/ecs/entity.gd` : `@export var id: String` — *« This must be unique
  within a World. If left blank, a UUID will be generated when the entity is added
  to a world. »*
- `addons/gecs/ecs/world.gd` (`add_entity`) :
  `entity_id = GECSIO.uuid() if not entity.id else entity.id ; entity.id = entity_id`.

Or **ARCHITECTURE.md §1.3 et §7.4 documentaient `entity_id: int`** et tous les champs
`Intent` sont typés `int`/`Array[int]`. L'hypothèse `int` est **fausse** : migrer vers
`entity.id` impose de passer le type wire de `int` à **`String`**. La doc §1.3/§7.4 sera
corrigée en fin d'implémentation.

## 3. Sémantique de `entity.id` (vérifiée dans l'addon, non supposée)

| Propriété | Constat |
|---|---|
| Type | `String` (UUID v4 généré par `GECSIO.uuid()`, ou clé custom si pré-assignée) |
| Peuplé quand | À `World.add_entity()` — UUID si `id` vide, sinon conservé |
| Stable | Oui, immuable sur toute la vie de l'entité une fois en monde |
| Unique | Oui, garanti par le World (registre) dans un World donné |
| Sérialisable | Trivialement (String) |
| Avant `add_entity` | `""` (vide) — sans risque ici : tous les sites concernés lisent des entités **déjà en monde** (issues de queries), donc `id` toujours peuplé |

## 4. Résolveur `entity_id → Entity` — existe déjà dans GECS

Inutile d'en créer un. `world.gd` expose :

```gdscript
func get_entity_by_id(id: String) -> Entity:   # entity_id_registry.get(id, null) — O(1)
func has_entity_with_id(id: String) -> bool:
```

Registre `entity_id_registry: Dictionary[String, Entity]`, peuplé à `add_entity`,
purgé (`.erase`) à `remove_entity`. Sécurité équivalente à `instance_from_id` : une
entité retirée/freed → `null` (gérée par les null-checks existants).

**Helpers de frontière (à ajouter dans `shared/ecs_helpers.gd`, classe statique)** —
rendent le boundary unique et auditable, garantissent « aucun `instance_id` ne fuit » :

```gdscript
## Résout un entity.id GECS en Entity vivante, ou null (world absent / id inconnu).
static func resolve_id(id: String) -> Entity:
	if ECS.world == null:
		return null
	return ECS.world.get_entity_by_id(id)

## Extrait les entity.id GECS d'une liste d'entités.
static func ids_of(entities: Array) -> Array[String]:
	var out: Array[String] = []
	var typed: Array[Entity] = entities   # typer l'Array, pas la variable de boucle (§2.3)
	for e in typed:
		out.append(e.id)
	return out
```

## 5. Décision de type — Option A (String UUID)

Tranchée après analyse de poids wire (voir §5.1). Option B (réintroduire un allocateur
d'`int` déterministe assignant `entity.id = str(compteur)` dans chaque factory) écartée :
allocateur à écrire/répliquer, conversions int↔String partout, combat le défaut GECS,
relève en réalité de la réplication de spawn auth-server (prématuré).

### 5.1 Analyse de poids wire (justification)

Le coût n'est pas piloté par le nombre de paquets mais par la taille des tableaux
`entity_ids`. Les Intents sont **événementiels** (1 par geste joueur, canal eNet
RELIABLE), pas streamés ; le débit d'ordres est borné par l'APM humain (~3-4 ordres/s
en pic).

Coût par id (`var_to_bytes`, encodage Variant) : `int` ≈ 12 o ; `String` UUID (36 car.)
≈ 44 o → ratio ~3,7×, Δ ~32 o/id.

| N sélection | int | String | Δ |
|---|---|---|---|
| 1 | 12 o | 44 o | +32 o |
| 12 | ~144 o | ~528 o | +384 o |
| 200 (armée max) | ~2,4 Ko | ~8,8 Ko | +6,4 Ko |

Cas pathologique (re-move continu de 200 unités, 4 ordres/s) : int ~75 kbps,
String ~280 kbps → **+200 kbps de pic, ~0 en moyenne**. Sans enjeu sur un canal
commande RELIABLE.

### 5.2 Contrainte de conception associée (handle compact par-tick)

Le **vrai** point de vigilance est le coût par-tick : un UUID String 36 o par entité, à
chaque snapshot, coûterait ~dizaines de Ko/s. **Le trafic par-tick ne réutilise PAS
l'`entity.id` String.** Le squelette réseau (livré) introduit un **handle compact de
session** (`u32`, alloué au spawn par le serveur, mappé `handle ↔ entity.id` via
`res://net/net_handle_registry.gd` / `NetHandleRegistry`, répliqué côté client).

> **Règle figée par cette spec (formulation corrigée à la livraison du squelette).**
> Le critère de choix entre `entity.id` (String UUID) et **handle** (`u32`) sur le wire
> n'est **pas** « reliable vs unreliable », mais : **l'entité est-elle déjà mappée des deux
> côtés (`handle ↔ entity.id`) au moment de l'envoi ?**
> - **`entity.id` String** — seulement là où il faut **amorcer ou résoudre durablement** un
>   mapping pas encore garanti : `ENTITY_SPAWN` (transmet l'UUID **une fois**, pour amorcer
>   le mapping) et la **réplication des relations** (résolution différée d'une cible
>   possiblement pas encore répliquée — `NET_RELATIONS_WIRE`).
> - **handle `u32`** (`NetHandleRegistry`) — partout où l'entité est **déjà connue des deux
>   côtés** : `INTENT` (champs d'identité), `ENTITY_DESPAWN`, `STATE_SNAPSHOT`.
>
> Pattern cohérent avec §1.3 (handle compact par-tick) et avec `ARCHITECTURE.md §1.3`
> (« snapshots **et champs d'identité des Intents** » → handle). Le `spawn_index` de GECS
> Network **n'est pas** utilisé (addon écarté) : c'est `NetHandleRegistry` (maison) qui porte
> le handle.

## 6. Inventaire exhaustif des sites (grep `get_instance_id` / `instance_from_id`, hors addons)

### 6.1 Producteurs d'identité — `get_instance_id()` → `entity.id`

| Site | Détail |
|---|---|
| `client/client_gateway.gd` | `get_selection_snapshot()` → retourne `Array[String]` des `C_Selectable.is_selected` (**source amont** de toute sélection) |
| `input/event_router.gd` | `attack.target_id = enemy.id` ; `assign.target_id = site.id` ; `_all_controllable_movable_ids()` ; `_filter_builders()` (consomme via `resolve_id` **et** repasse les mêmes ids) |
| `client/recruit/production_button.gd` | `_find_first_eligible_producer_id()` → `building_id` (sentinelle `0` → `""`) |
| `tests/test_01,02,04,10` | scènes de test fabriquant Move/Attack/Gather/Assign intents directement (mêmes producteurs) |

### 6.2 Consommateurs — `instance_from_id()` → `EcsHelpers.resolve_id()`

| Site | Détail |
|---|---|
| `sequencer/local_sequencer.gd` | `_translate_move`, `_translate_gather`, `_translate_attack`, `_translate_assign_builders`, `_translate_recruit` (5 sites) |
| `input/event_router.gd` | `_filter_builders()` |

### 6.3 Types `Intent` — retypage des champs identité

`int` → `String`, `Array[int]` → `Array[String]`, sentinelles `-1`/`0` → `""` :

| Classe | Champs identité |
|---|---|
| `move_intent` | `entity_ids` |
| `attack_intent` | `entity_ids`, `target_id` |
| `gather_intent` | `entity_ids`, `source_id` |
| `assign_builders_intent` | `builder_ids`, `target_id` |
| `recruit_intent` | `building_id` |
| `build_intent` | `peon_ids` |
| `cancel_intent` | `entity_ids` |

`intent.gd` : champs `peer_id`/`client_ts`/`server_ts` **inchangés** (ce ne sont pas des
identités d'entité). Mettre à jour les commentaires mentionnant `node_id`/`instance_id`.
`to_dict()` sérialise désormais des `String`/`Array[String]` (déjà JSON-friendly).

### 6.4 Hors périmètre (NE PAS migrer)

- `ecs/systems/s_movement.gd` : `get_instance_id()` y est un **départage de tri local**
  (front-to-back `_compare_front_to_back`, désignation yield `_yield`), jamais sur le wire.
  *Note connexe (backlog, hors de cette tâche)* : c'est un point de **non-déterminisme
  cross-machine** pour la cible auth-server — candidat à basculer sur `entity.id` plus tard.
- `addons/gecs/**` : read-only.

## 7. Stratégie de migration sûre

`instance_id` (int64 Godot) et `entity.id` (String UUID) sont **deux espaces d'ID
disjoints**. Frontière unique : tout passe par `EcsHelpers.resolve_id` / `ids_of` —
aucun `get_instance_id`/`instance_from_id` ne subsiste sur le chemin Intent.

Ordre (chaque couche validée avant la suivante) :

1. Helpers `EcsHelpers.resolve_id` / `ids_of`.
2. Retyper les 7 `Intent` (+ sentinelles `""`, + commentaires).
3. Producteurs : `client_gateway`, `event_router`, `production_button`.
4. Consommateurs : `local_sequencer` (5 `_translate_*`), `event_router._filter_builders`.
5. Scènes de test 01/02/04/10.
6. Doc : ARCHITECTURE.md §1.3 + §7.4 (`int` → `String`, + règle snapshot §5.2), §10
   (retirer le point en suspens).

**Garantie anti-fuite** : après migration, `grep get_instance_id|instance_from_id` sur
`client/intent/**`, `client/client_gateway.gd`, `input/event_router.gd`,
`sequencer/local_sequencer.gd` doit ne **rien** retourner. Résidus admis : `s_movement`
(tri interne) et `addons/**`.

## 8. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. Aucun `get_instance_id`/`instance_from_id` dans `client/intent/**`,
   `client_gateway.gd`, `event_router.gd`, `local_sequencer.gd`
   (hors `s_movement`, hors `addons/**`).
3. Tous les champs identité Intent sont `String`/`Array[String]` ; `to_dict()`
   sérialise des String/`Array[String]`.
4. Fonctionnel inchangé sur `test_10` (pipeline canonique) : sélection → clic droit
   move/attack, geste « rejoindre un chantier », recrutement — vérifiable via
   `run_scene_headless`.
5. Résolution d'un id invalide/retiré → `null`, gérée sans crash (null-checks conservés).
6. `entity.id` lu uniquement sur des entités déjà en monde (jamais d'`id` vide émis).

## 9. Impact documentaire (en fin d'implémentation)

- ARCHITECTURE.md §1.3 : table « Cible \\ source » → type wire `entity_id: String` (UUID
  GECS) ; ajouter la règle snapshot §5.2 (handle compact `spawn_index`, pas l'UUID par tick).
- ARCHITECTURE.md §7.4 : champs Intent `Array[String]` / `String`.
- ARCHITECTURE.md §10 : retirer « migration de l'identité wire `entity_id` ».
- SPECS.md : **non touché** (refactor pur, aucun comportement de jeu modifié).
