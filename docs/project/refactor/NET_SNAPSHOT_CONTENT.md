# Contenu de snapshot étendu — HP, état d'animation, orientation, couleur de faction

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§3.4, §10**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : LIVRÉ (2026-06-19, lot 4), validé fonctionnellement solo + networked, `refs_validate_project`=0.**
> Réplication étendue au-delà de la position sur le format par-champ (bitmask)
> `PStateSnapshot` v2 du lot 3 : bits **HP** (`current_hp` absolu) et **ANIM**
> (action/facing/carry/depleted quantifiés). État d'animation **dérivé sim-side**
> (`AnimResolver` → `AnimResolveSystem`, groupe LOGIC `capture`, hors `C_Display`)
> et matérialisé dans `C_ResolvedAnim`, consommé uniformément par `AnimationSystem`.
> Au spawn (`PEntitySpawn`) : baseline **statique** `max_hp`/`faction_color` +
> baseline **dynamique** `current_hp`/anim/facing (réplique correcte/animée dès la
> 1ère frame). `team` **dérivé client** de l'owner (jamais sur le wire) ;
> `is_selected` strictement local ; `faction_color` = 1er champ du seam skinning
> (placeholder `BLUE`).
> **Investigation OUVERTE** : lag « stop-go » périodique en networked lancé depuis
> l'éditeur (non résolu, suspecté environnemental) — voir `NET_SPECS_REVIEW.md §9` (e).

---

## 1. Objet

Aujourd'hui le canal `STATE_SNAPSHOT` ne porte que la **position** (`handle + x + y`,
format v1 positionnel — `res://net/packets/p_state_snapshot.gd`). Le client ne peut donc
rendre que des points qui se déplacent : ni barre de vie, ni animation correcte
(attaque / récolte / construction), ni orientation, ni couleur de camp.

Ce lot définit **quels champs de présentation/état** entrent dans le snapshot étendu,
**où ils sont produits** (serveur autoritaire vs statique au spawn), et **comment ils
sont encodés** dans le bitmask par-champ. Il ne réécrit pas le mécanisme delta+ack : il
en remplit les bits.

### 1.1 Le constat structurant (vérifié dans le code)

Les quatre familles demandées n'ont **pas la même nature** — le mélange naïf « ajouter
quatre champs au snapshot » est faux :

| Famille | Source réelle | Nature | Canal |
|---|---|---|---|
| HP | `C_Health{max_hp, current_hp}` | `current_hp` dynamique ; `max_hp` quasi-statique | `current_hp` → delta ; `max_hp` → spawn |
| Orientation | `C_AnimationState.facing` (Vector2 normalisé) | **continu**, MAJ chaque frame en mouvement | delta, **quantifié** |
| État d'animation | `DisplayState.Action` (enum 7 valeurs) | **dérivé**, jamais stocké (§3) | delta, **dérivé serveur** |
| Couleur de faction | `FactionColor{BLUE,RED,YELLOW,PURPLE}` | **statique**, cosmétique, orthogonale à l'hostilité | spawn |

Deux pièges adressés par cette spec :

1. **`DisplayState.action` n'existe nulle part en données.** Il est recalculé chaque tick
   par `AnimationSystem._build_display_state` (`res://ecs/systems/s_animation.gd`) à partir
   de `C_UnderConstruction` / `C_Path` / `C_BuildOrder` / `C_GatherOrder` / `C_RepairOrder`
   / `C_AttackOrder` (+ `R_Attacks` pour l'override de facing). Or `AnimationSystem` est
   **gated `with_all([C_Display, C_AnimationState])`**, et **`C_Display` est client-only**
   (« n'existe que sur les clients, pas sur le serveur headless »). Le système **ne tourne
   donc pas sur le serveur** → l'action doit être **dérivée explicitement côté serveur**
   (§3, décision D2).

2. **`C_Faction.team` (PLAYER/ENEMY) est relatif au client local**, pas une identité
   absolue (« PLAYER = unité contrôlable par le joueur local »). Inutilisable tel quel sur
   un serveur multi-joueurs. Le wire porte le **propriétaire** (`owner_peer_id`, **déjà**
   dans `PEntitySpawn`) ; le client dérive ami/ennemi par rapport à lui-même. La **couleur**
   (`FactionColor`) est un **axe orthogonal cosmétique** (confirmé dans `shared/faction_color.gd`,
   « AXE ORTHOGONAL à C_Faction.Team »). `team` n'est **pas** répliqué (§4, D5).

---

## 2. Décisions actées

| # | Décision | Origine |
|---|---|---|
| **D0** | **Dépendance de séquencement** : ce lot suppose le format `PStateSnapshot` v2 par-champ (bitmask) de `NET_DELTA_ACK` D4 **déjà en place**. Si `NET_DELTA_ACK` n'est pas encore implémenté au moment d'attaquer ce lot, son scaffold de format v2 (bitmask + boucle encode/décode bornée) est un **préalable**, pas une duplication. Les deux lots partagent `field_mask` et `last_values`. | Fork D0, §8 |
| **D1** | **Découpage statique / dynamique.** Champs **statiques** (posés au spawn, immuables ou quasi) → `PEntitySpawn`, **jamais** en delta : `max_hp`, `faction_color`, (`owner_peer_id` déjà présent). Champs **dynamiques** → bits du `field_mask` du snapshot : `position` (existant), `current_hp`, `anim` (action+facing+carry+depleted). | §1.1 |
| **D2** | **L'état d'animation est dérivé côté AUTORITAIRE par un système sim-side.** Un `AnimResolveSystem` (groupe sim-side, après `physics`/`simulation`) appelle le static partagé `AnimResolver.resolve(entity)` et **matérialise** le résultat dans un composant `C_ResolvedAnim` (§3). Il tourne là où la sim tourne (**serveur + solo**), jamais sur une réplique. `AnimationSystem` devient un **consommateur uniforme** de `C_ResolvedAnim` (zéro branche LOCAL/NETWORK). **Aval utilisateur 2026-06-14** (locus serveur) **+ raffinement 2026-06-14** (système sim-side plutôt que branche dans `AnimationSystem`). | Fork F-A (tranché) |
| **D3** | **Orientation quantifiée** : `facing` (Vector2 normalisé) encodé en **u8 angle** (256 pas ≈ 1,4°, 1 octet). Pas de Vector2 brut par tick. Défaut tranché ; granularité ajustable (§8 F-C). | §1.1, perf |
| **D4** | **`anim` est un champ composite atomique** sous un seul bit du mask : 1 octet packé (`action` 3 b | `carrying_kind+1` 2 b | `source_depleted` 1 b | 2 b spare) + 1 octet `facing` angle = **2 octets**. Émis/détecté en bloc (un changement de n'importe quel sous-champ marque `anim` changé). | §5.2 |
| **D5** | **`C_Faction.team` n'est PAS répliqué.** Le client le **dérive** : `PLAYER` si `owner_peer_id == mon peer_id`, sinon `ENEMY` (extensible alliés/neutres via le lot ownership). La couleur cosmétique (`faction_color`) est répliquée séparément au spawn et **orthogonale** à `team`. | §1.1, `NET_OWNERSHIP_SESSION` |
| **D6** | **`is_selected` reste strictement client-local.** C'est l'état de sélection du joueur local (UI) — jamais sur le wire (un ennemi ne voit pas ma sélection). Le client l'ajoute au `DisplayState` après application du snapshot. | `s_animation.gd` |
| **D7** | **Paliers de priorité = métadonnée réservée, pas de throttling.** Chaque champ est tagué d'un tier statique (§6) dans le format, mais aucun ordonnanceur de bande passante n'est implémenté : le delta+ack rend déjà tout événementiel. Optimisation à la mesure. **Aval utilisateur 2026-06-14.** | Fork F-E (tranché) |
| **D8** | **`current_hp` en valeur absolue u16** (roundi, clampé `[0, max_hp]`) ; `max_hp` u16 au spawn. Le client calcule le ratio de barre. Exact (supporte tooltips), 2 o/tick **seulement quand le HP change** (combat). | §8 F-D |

---

## 3. Dérivation serveur de l'état d'animation (cœur de D2)

### 3.1 Le problème

`AnimationSystem._build_display_state` produit un `DisplayState` complet
(`action`, `facing`, `carrying_kind`, `source_depleted`, `is_selected`). Mais :

- il est **gated `C_Display`** (client-only) → absent du serveur ;
- `is_selected` est **local** (D6) — ne doit pas remonter dans la dérivation partagée ;
- en **solo** (LocalSequencer, pas de serveur), le client **doit** continuer à dériver
  localement — on ne peut pas simplement « déplacer » la logique sur le serveur.

### 3.2 La solution — production sim-side, consommation uniforme

**Principe (raffinement 2026-06-14)** : la dérivation n'est **pas** faite dans
`AnimationSystem` (qui devrait alors brancher solo/netplay), ni appelée ad hoc par
`ServerReplication`. Elle est faite **là où la sim autoritaire tourne**, par un **système
ECS sim-side** qui matérialise le résultat dans un composant. `AnimationSystem` n'est plus
qu'un **consommateur uniforme** de ce composant. C'est l'incarnation idiomatique GECS de
« le séquenceur (local ou serveur) produit l'anim » : itérer toutes les entités pour
résoudre est le métier d'un System (query + process), pas du séquenceur (qui ordonne des
intents).

**Trois pièces :**

```gdscript
## res://shared/anim_resolver.gd (nouveau, static — SSOT pure)
## Dérive l'état d'animation NON-PRÉSENTATIONNEL d'une entité, sans dépendre de C_Display.
class_name AnimResolver
static func resolve(entity: Entity) -> Dictionary:   ## { action, facing, carrying_kind, source_depleted }
    ## Reprend EXACTEMENT la priorité de _build_display_state :
    ##   UNDER_CONSTRUCTION > MOVING(Path) > BUILDING > GATHERING > REPAIRING > ATTACKING > IDLE
    ##   + override facing vers cible (GATHERING via C_GatherOrder.resource_target,
    ##     ATTACKING via R_Attacks, gardes is_instance_valid AVANT assignation typée — cf. s_animation §8.1)
    ##   + carrying_kind (C_GathererCapability.current_load>0 → current_kind)
    ##   + source_depleted (C_ResourceSource.amount_remaining<=0)
```

```gdscript
## res://ecs/systems/s_anim_resolve.gd (nouveau, groupe SIM-SIDE)
## Tourne après physics (facing) + simulation (orders/relations), avant le rendu.
## Écrit C_ResolvedAnim depuis AnimResolver.resolve. Gated sur C_AnimationState,
## PAS sur C_Display → tourne sur SERVEUR + CLIENT SOLO, jamais sur une réplique.
class_name AnimResolveSystem
```

```gdscript
## res://ecs/components/c_resolved_anim.gd (nouveau)
## État d'animation NON-présentationnel matérialisé. Rempli par AnimResolveSystem
## (sim-side) OU par l'application de snapshot (réplique netplay). Source unique pour
## AnimationSystem. is_selected n'y est PAS (local, lu de C_Selectable).
class_name C_ResolvedAnim   ## { action:int, facing:Vector2, carrying_kind:int, source_depleted:bool }
```

| Composants lus par `resolve` | Présent côté sim (serveur + solo) ? |
|---|---|
| `C_UnderConstruction`, `C_Path`, `C_BuildOrder`, `C_GatherOrder`, `C_RepairOrder`, `C_AttackOrder` | oui (orders sim) |
| `R_Attacks` (relation), `C_GatherOrder.resource_target` | oui (Lot 6 relations en mémoire) |
| `C_GathererCapability`, `C_ResourceSource`, `C_AnimationState`, `C_Locatable` | oui |
| `C_Display` | **non requis** ✅ |

**Qui écrit `C_ResolvedAnim`, par contexte (mutuellement exclusif par construction) :**

| Contexte | Producteur de `C_ResolvedAnim` | `AnimationSystem` (consommateur) |
|---|---|---|
| **Solo** | `AnimResolveSystem` (sim-side, par frame) | lit `C_ResolvedAnim` + `is_selected` |
| **Serveur (netplay)** | `AnimResolveSystem` (sim-side) ; `ServerReplication` **lit** le composant pour l'encoder | *(serveur ne rend pas)* |
| **Réplique (netplay)** | application de snapshot écrit `C_ResolvedAnim` ; `AnimResolveSystem` **ne tourne pas** (pas de sim) | lit `C_ResolvedAnim` + `is_selected` |

La réplique ne tourne pas les groupes sim → aucune collision entre les deux producteurs.

### 3.3 Refactor de `s_animation.gd` — devient uniforme

`AnimationSystem` ne dérive plus rien : il lit `C_ResolvedAnim`, y ajoute `is_selected`
(de `C_Selectable`, local — D6), construit le `DisplayState`, le pousse au display.
**Zéro branche LOCAL/NETWORK** — c'est le bénéfice du raffinement. La query passe de
`with_all([C_Display, C_AnimationState])` à `with_all([C_Display, C_ResolvedAnim])`.

Pipeline de bout en bout :
`MovementSystem → C_AnimationState.facing → AnimResolveSystem → C_ResolvedAnim → AnimationSystem → display`.

> **Iso-comportement en solo** : `AnimResolver.resolve` reproduit à l'identique la priorité
> et les overrides de facing de l'actuel `_build_display_state`. `AnimResolveSystem` tourne
> dans un groupe sim-side **par frame** en solo (l'intégration sim est déjà par frame ;
> l'ordonnancement d'intents du `LocalSequencer` n'est **plus** bufferisé 10 Hz depuis
> `LOCAL_SEQUENCER_FILDELEAU.md` — traduction immédiate dans `submit()`) → **pas de régression
> de cadence du facing**. Critère §7.4.

### 3.4 Ordonnancement (contrainte de groupe)

`AnimResolveSystem` doit tourner **après** `physics` (`MovementSystem` écrit
`C_AnimationState.facing`) et **après** toute la chaîne de décision/domaine (orders,
`R_Attacks`, `C_GathererCapability`, `C_ResourceSource`), et **avant** le groupe `animation`.

**Placement (aligné sur `SYSTEM_GROUPS_CADENCE_RENDER §2.3`)** : il se loge dans le **groupe
LOGIC `capture`**, en fin de clock logique, **après `gathering`** (tous les intrants sont
alors figés). Ce groupe `capture` héberge déjà `PositionCapture` (producteur de
`C_RenderInterp`) : `AnimResolveSystem` et `PositionCapture` sont **le même moment** — « fin
de tick logique, dériver l'état rendu depuis les composants autoritaires » — et **partagent
le groupe**. *(La formulation antérieure « groupe `derive` entre `simulation` et `animation` »
est caduque : `SYSTEM_GROUPS` dissout le groupe `simulation` en pipeline de domaine.)*

Le **serveur tique les groupes LOGIC mais pas `animation`/`render`** ; la **réplique tique
`animation`/`render` mais pas les groupes LOGIC** — c'est ce contrat de groupes (classement
de `capture` en LOGIC, cf. `SERVER_SKELETON §9`) qui rend le producteur unique par contexte.
Asymétrie : `AnimResolveSystem` **doit** tourner sur le serveur (alimente l'encodage) ;
`PositionCapture` y est inutile (gaté `is_server` ou no-op — `SYSTEM_GROUPS §6`).

> **Hors périmètre — l'animation de mort/terminaison.** Elle **ne passe pas** par
> `C_ResolvedAnim`/`Action` : c'est un node FX **détaché** instancié par
> `TerminateAnimationObserver` sur ajout de `C_Terminate` (`ecs/observers/o_terminate_animation.gd`).
> `AnimResolver` n'a donc **pas** d'état `DYING` à gérer, et l'ordre de `capture` vs `run-last`
> reste **cosmétique** pour ce cas. Sa **réplication** est traitée par le protocole de despawn
> (`NET_FOG_OF_WAR §4.0`, `reason=REMOVED` → le client pose `C_Terminate` sur la réplique),
> **pas** par ce lot.

---

## 4. Intégration dans le pipeline delta+ack

### 4.1 Détection de changement (extension de `NET_DELTA_ACK` §4.3)

Le tuple `last_values[handle]` passe de `position` seule à un **tuple multi-champs** :

```
v = {
  position      : Vector2i (quantifiée px, existant),
  current_hp    : int       (roundi),
  anim_packed   : int        (1 octet : action|carry|depleted),
  facing_q      : int        (u8 angle),
}
```

- Les champs `anim_packed`/`facing_q` sont lus depuis **`C_ResolvedAnim`** (déjà
  matérialisé par `AnimResolveSystem` à ce stade du tick) — `ServerReplication` **n'appelle
  pas** `AnimResolver` lui-même, il lit le composant. `current_hp` est lu de `C_Health`.
- La détection reste **par comparaison** (D-défaut de `NET_DELTA_ACK` F1, zéro intrusion
  sim) : `changeset_ring[T]` marque le handle dès qu'**un** champ du tuple diffère.
- Le `field_mask` émis pour ce handle ne porte **que les bits effectivement changés**
  (un déplacement sans dégât → bit `POSITION`+`ANIM`(facing) mais pas `HP`).
- **Seed au spawn / purge au despawn** : étendre l'init/erase de `last_values` aux
  nouveaux champs (sinon faux « changé » au 1er tick — `NET_DELTA_ACK` §4.3).

### 4.2 Côté client — stockage des valeurs répliquées

Les champs dynamiques répliqués atterrissent sur des composants de la **réplique** :
- `current_hp` → `C_Health.current_hp` de la réplique (via le setter — émet
  `property_changed`, requis Observer ; ne pas contourner).
- `anim` (action/facing/carry/depleted) → **`C_ResolvedAnim`** (le **même** composant
  qu'écrit `AnimResolveSystem` côté sim — §3.2), ici rempli par l'application de snapshot.
  `AnimationSystem` le lit sans savoir d'où il vient. Sur la réplique, `AnimResolveSystem`
  ne tourne pas (pas de sim) → pas de double producteur.

### 4.3 Champs statiques — extension de `PEntitySpawn`

`PEntitySpawn` (`res://net/packets/p_entity_spawn.gd`) gagne :
- `max_hp : u16` (dénominateur de barre de vie ; `0` si l'entité n'a pas de `C_Health`),
- `faction_color : u8` (`FactionColor` ; valeur cosmétique résolue au spawn — aujourd'hui
  source unique `display_house._faction_color()` → `BLUE`, cf. seam skinning).

`owner_peer_id` est **déjà** présent (aucun changement ownership). Le client applique
`max_hp`/`faction_color` à l'instanciation de la réplique, **avant** `add_entity`.

> **Seam skinning (mémoire « skinning couleur de faction »)** : `faction_color` est le
> **premier** champ concret de ce seam sur le wire. `visual_id` + `SkinCatalog` complet
> restent **hors périmètre** (§9) — `scene_file_path` identifie déjà le prefab ; seule la
> couleur manque. Quand le SkinCatalog arrivera, il consommera `faction_color` + un
> `visual_id` ajouté ici.

---

## 5. Format `PStateSnapshot` v2 — champs de ce lot

### 5.1 `field_mask` (bits)

```
bit 0  POSITION   x:s32, y:s32                 (existant, NET_DELTA_ACK v1)
bit 1  HP         current_hp:u16               (ce lot)
bit 2  ANIM       anim_packed:u8, facing:u8    (ce lot, composite — D4)
                  ## anim_packed = action(3b) | (carrying_kind+1)(2b) | source_depleted(1b) | spare(2b)
                  ## facing      = u8 angle, atan2(facing) mappé sur [0,256)
(bits 3+ réservés : futurs champs — mana, état de buff, etc.)
```

### 5.2 Encodage `anim_packed`

| Sous-champ | Bits | Domaine |
|---|---|---|
| `action` | 3 | `DisplayState.Action` (0..6, 7 valeurs) |
| `carrying_kind + 1` | 2 | `-1..2` → `0..3` (rien / WOOD / FOOD / GOLD) |
| `source_depleted` | 1 | bool |
| spare | 2 | réservé |

`facing` : `int(round(atan2(facing.y, facing.x) / TAU * 256)) & 0xFF` ; décodage inverse
en `Vector2(cos θ, sin θ)`. Le `Vector2.ZERO` (pas de direction) ne survient pas —
`facing` est conservé après l'arrêt (dernière direction connue, `C_AnimationState`).

### 5.3 Décodage borné (rappel `SERVER_SKELETON` §5 / `NET_DELTA_ACK` §5)

Valider `count`, `field_mask` (bits inconnus → ignorés, pas d'erreur — tolérance
ascendante), et **chaque champ avant lecture** ; paquet malformé → `null`, pas de crash.

---

## 6. Paliers de priorité (métadonnée réservée — D7, pas implémenté)

Tag statique par champ, **documentaire** pour un futur throttling sous congestion :

| Tier | Champs | Sémantique |
|---|---|---|
| **S** (statique) | `max_hp`, `faction_color`, `owner_peer_id`, `scene_path`, `entity_id` | spawn-only, jamais en delta |
| **0** (continu) | `position`, `facing` | haute fréquence quand en mouvement |
| **1** (événementiel) | `action`, `current_hp`, `carrying_kind`, `source_depleted` | change sur événement, naturellement épars via delta |

Aucun ordonnanceur n'agit sur ces tiers dans ce lot. Réservé : sous congestion mesurée,
dégrader la cadence des tiers > 0 (cf. `NET_DELTA_ACK` §9, `SERVER_SKELETON` doctrine
« encode-once / fan-out-by-interest »).

---

## 7. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. **HP répliqué** : en infligeant des dégâts à une entité dans `known(P)`, P reçoit un
   delta avec bit `HP` et applique `current_hp` (barre de vie cliente reflète le serveur) ;
   une entité dont le HP ne change pas **n'émet pas** de bit `HP`.
3. **Anim dérivée sim-side** : une unité passant `MOVING → ATTACKING` (à l'arrivée à portée)
   émet un delta `ANIM` avec `action=ATTACKING` et `facing` pointant vers la cible
   (override `R_Attacks`). `AnimResolveSystem` produit `C_ResolvedAnim` **sans** `C_Display`
   (grep : aucune référence `C_Display` ni dans `s_anim_resolve.gd` ni dans le chemin
   serveur de snapshot ; `AnimResolveSystem.query()` n'inclut pas `C_Display`).
4. **`AnimationSystem` uniforme** : grep — `s_animation.gd` ne contient **aucune** branche
   solo/netplay ni appel à `AnimResolver` ; il lit `C_ResolvedAnim` et ne fait qu'ajouter
   `is_selected`. Sa query est `with_all([C_Display, C_ResolvedAnim])`.
5. **Iso-comportement solo** : sur `test_10` (pipeline canonique) en solo, le rendu
   d'animation (idle/move/attack/gather/build, carry, source épuisée, sélection) est
   **identique** avant/après le refactor (extraction `AnimResolver` + `AnimResolveSystem`) —
   vérifié à l'œil sur scène interactive, **facing fluide** (par-frame, pas de régression à
   10 Hz). Pas de `run_scene_headless`.
6. **Orientation quantifiée** : `facing` répliqué se décode en une direction visuellement
   correcte (BlendSpace directionnel) ; l'erreur angulaire ≤ ~1,5° (u8).
7. **Couleur de faction (spawn)** : la réplique s'instancie avec la bonne `faction_color`
   (aujourd'hui `BLUE` partout) ; `faction_color` n'apparaît **jamais** dans un delta.
8. **`team` dérivé, non répliqué** : grep — `C_Faction.team` n'est ni encodé ni décodé sur
   le wire ; le client le dérive de `owner_peer_id` (`PLAYER` ssi `owner == mon peer_id`).
   Une unité ennemie est rendue hostile sans champ `team` transmis.
9. **`is_selected` local** : grep — `is_selected` n'est ni encodé ni décodé ; sélectionner
   une unité côté client A ne modifie aucun snapshot reçu par client B.
10. **Seed/purge** : une entité fraîchement spawnée n'émet un delta `HP`/`ANIM` qu'**après**
    un changement réel (pas de faux « changé » au 1er tick) ; despawn → purge de tous les
    champs de `last_values`.
11. **Tolérance ascendante** : un client décodant un `field_mask` avec un bit inconnu
    (futur champ) ignore ce bit sans crash et applique les champs connus.
12. `SPECS.md` **non modifié** (infrastructure de réplication ; aucun comportement de jeu
    nouveau — l'animation/HP/couleur existaient déjà en solo).

> **Validation = manuelle / observationnelle** (1 serveur + clients ; logs de
> contenu/taille de snapshot, inspection visuelle du rendu répliqué). **Pas de
> `run_scene_headless`.**

---

## 8. Forks

| Fork | Statut |
|---|---|
| **F-A — Locus de dérivation anim** | **TRANCHÉ : serveur dérive** (`AnimResolver` partagé, client réplique consomme). Aval 2026-06-14. Alternative écartée : répliquer les orders bruts + `R_Attacks` pour re-dérivation cliente (wire lourd, logique dupliquée, recoupe le Lot 6). |
| **F-C — Granularité `facing`** | **Défaut : u8 angle (256 pas, 1 o).** Options : 16 directions (4 b, si l'art est 8/16-dir mirroré et que 256 est gâché) ; ou s8×2 (Vector2 quantifié, 2 o, si l'angle pur introduit un artefact de wrap). Ajustable à l'œil sur les BlendSpace réels. |
| **F-D — Encodage HP** | **Défaut : `current_hp` u16 absolu + `max_hp` u16 au spawn (D8).** Option : ratio u8 (0..255) si seule la barre compte et que `max_hp` n'est jamais affiché — plus léger (1 o) mais lossy et inadapté aux tooltips de valeur exacte. |
| **F-E — Paliers de priorité** | **TRANCHÉ : réservé en métadonnée, pas de throttling** (D7). Aval 2026-06-14. |
| **F-D0 — Séquencement vs NET_DELTA_ACK** | **Défaut : `NET_DELTA_ACK` (format v2 bitmask) implémenté d'abord**, ce lot le remplit. Option : ce lot co-introduit le scaffold v2 si l'ordre d'implémentation l'impose — mais `field_mask`/`last_values` restent **partagés**, jamais dupliqués. |

---

## 9. Hors périmètre (conçu pour, non implémenté)

- **SkinCatalog complet** (`visual_id` + résolution texture par (visual_id, color)) : lot
  skinning séparé. Ce lot pose **`faction_color`** au spawn (premier champ du seam) ; il
  n'ajoute pas `visual_id` (le `scene_file_path` identifie déjà le prefab).
- **Relations sur le wire (Lot 6)** : `R_Attacks` est lu **côté serveur** par `AnimResolver`
  pour dériver l'override de facing — il n'est **pas** répliqué par ce lot. La sérialisation
  des relations est le lot suivant (`{r, tt, t}`).
- **Quantification fine / bit-packing** des valeurs (au-delà des choix u8/u16 ici) : lot
  séparé (`NET_DELTA_ACK` §9).
- **Interpolation cliente** des champs continus (`position`, `facing`) : relève du rendu
  client (`FOG_OF_WAR_CLIENT` / pipeline de rendu), hors de ce lot de protocole.
- **`max_hp` dynamique** (buffs modifiant le plafond de vie) : non géré ; `max_hp` est
  traité comme statique-au-spawn. Si un buff de PV max apparaît, le promouvoir en champ
  delta (bit dédié) — réservé.

---

## 10. Sites de code impactés (sans patcher)

| Fichier | Nature |
|---|---|
| `res://shared/anim_resolver.gd` *(nouveau, static)* | SSOT de la dérivation action+facing+carry+depleted, sans `C_Display`. Extraction de la logique de `_build_display_state`. |
| `res://ecs/systems/s_anim_resolve.gd` *(nouveau, groupe LOGIC `capture`)* | `AnimResolveSystem` : appelle `AnimResolver.resolve` → écrit `C_ResolvedAnim`. Tourne serveur + solo, jamais réplique. Ordonné dans `capture` (après `gathering`, avant `animation`), aux côtés de `PositionCapture` (§3.4, `SYSTEM_GROUPS §2.3`). |
| `res://ecs/components/c_resolved_anim.gd` *(nouveau)* | `C_ResolvedAnim{action, facing, carrying_kind, source_depleted}`. Écrit par `AnimResolveSystem` (sim) **ou** par l'application de snapshot (réplique). |
| `res://ecs/default_systems.tscn` | Enregistrer `AnimResolveSystem` dans le **groupe `capture`** (introduit par `SYSTEM_GROUPS`), pas un groupe ad hoc. **Via MCP `scene_*`, jamais Edit** (règle projet `.tscn`). Dépendance d'ordre : ce lot suppose le split de groupes de `SYSTEM_GROUPS` déjà livré (lot fondateur). |
| `res://ecs/systems/s_animation.gd` | **Devient uniforme** : lit `C_ResolvedAnim` + ajoute `is_selected` (de `C_Selectable`). Query `with_all([C_Display, C_ResolvedAnim])`. Plus aucune dérivation ni branche solo/netplay. |
| `res://net/packets/p_state_snapshot.gd` | Format v2 par-champ : bits `HP`, `ANIM` ; encode/décode bornés ; `anim_packed` + `facing` u8 (§5). |
| `res://net/packets/p_entity_spawn.gd` | Ajout `max_hp:u16`, `faction_color:u8` (statiques) ; `owner_peer_id` inchangé. |
| `res://net/server_replication.gd` | `build_snapshot_for` **lit** `C_Health.current_hp` + `C_ResolvedAnim` (pas d'appel à `AnimResolver`) → bits `HP`/`ANIM` ; `last_values` multi-champs (détection §4.1) ; seed/purge étendus ; `_spawn_packet` ajoute `max_hp`/`faction_color`. |
| `res://client/client_gateway.gd` (ou couche d'application snapshot cliente) | Application par bitmask : `current_hp` (via setter), composant `C_ResolvedAnim`, dérivation `team` depuis `owner_peer_id`, application `faction_color`/`max_hp` au spawn. |
| `res://shared/faction_color.gd` | Inchangé (enum source) ; consommé au spawn. |

> **Aucun `addons/**`.** Réutilise `known(P)` (fog), `last_values`/`changeset_ring`
> (`NET_DELTA_ACK`), `NetHandleRegistry`, `owner_peer_id` (ownership).

---

## 11. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §7.x (réplication)** : le snapshot étendu porte HP/anim/orientation par
  bits du `field_mask` ; l'état d'animation est **dérivé sim-side** (`AnimResolveSystem`,
  groupe autoritaire, hors `C_Display`) et matérialisé dans `C_ResolvedAnim`, consommé
  uniformément par `AnimationSystem` (réplique : composant rempli par snapshot) ; `team`
  est **dérivé client** de `owner_peer_id`, jamais répliqué ; `faction_color`/`max_hp` au spawn.
- **ARCHITECTURE.md §1.3** : `PEntitySpawn` gagne `max_hp`/`faction_color` ; `PStateSnapshot`
  v2 bits HP/ANIM.
- **NETWORK_GECS.md** : acter que la dérivation de présentation (anim) reste **serveur-side
  sans coupler la sim au réseau** (le résolveur lit la sim, n'y écrit pas) — cohérent avec
  « logique ECS indépendante du réseau ».
- **SPECS.md** : **non touché** (infrastructure ; aucun comportement de jeu nouveau).
- **Mémoire projet** : compléter le seam skinning (`faction_color` = premier champ wire),
  et acter le modèle « anim dérivée serveur via `AnimResolver`, `team` dérivé client de
  l'owner, `is_selected` local ».
