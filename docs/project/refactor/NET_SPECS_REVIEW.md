# Revue de cohérence croisée — couche réseau (specs `refactor/`)

> **Rôle : Architecte.** Passe de cohérence inter-lots sur la couche réseau, qui a grossi
> sur plusieurs lots (squelette → ownership → fog → delta → contenu snapshot → relations →
> fil-de-l'eau → groupes/rendu). Ce document porte : findings, verdicts par invariant,
> questions arbitrées, ordre d'implémentation.
>
> **Mise à jour 2026-06-17 — phase d'UNIFORMISATION exécutée.** Après arbitrage, les specs
> ont été **harmonisées entre elles** (réécriture en place) pour appliquer les décisions et
> findings. Voir **§8 — Uniformisation appliquée** (journal des éditions par spec). La revue
> n'est donc plus en lecture seule : les corrections sont **dans les specs**, ce document en
> tient le registre.
>
> Méthode : lecture des 10 specs réseau + `NETWORK_GECS.md` + `SYSTEM_GROUPS_CADENCE_RENDER.md`,
> matrice invariant × spec, recoupements avec le code livré (`net/`, `ecs/`) et
> `ARCHITECTURE.md` §1.3. Session éditeur « Tiny_Warriors » (pid 15160, Godot 4.6.2) confirmée.

---

## 1. Périmètre revu

| Spec | État déclaré | Rôle dans la couche |
|---|---|---|
| `SERVER_SKELETON.md` | **LIVRÉ (M0–M2)** | Transport eNet maison, handle compact, spawn/despawn/snapshot, `AuthoritativeSequencer` fil-de-l'eau |
| `WIRE_ENTITY_ID_MIGRATION.md` | **LIVRÉ** | Identité wire `instance_id` → `entity.id` String ; règle de répartition durable/par-tick (§5.2) |
| `CELL_ROUTING_MIGRATION.md` | **LIVRÉ** | Routing cell + occupation spot ; `MoveIntent.destination_cell`, `spot_id` dans les snapshots |
| `NET_OWNERSHIP_SESSION.md` | **LIVRÉ (lot 1)** | Roster factions par peer, anti-triche v1 (validité active, ownership permissif), cycle session |
| `NET_FOG_OF_WAR.md` | **LIVRÉ (lot 2, moitié serveur)** | Interest management serveur (`C_Net_Vision`), état `known`/`ghosted` par peer, contrat client |
| `FOG_OF_WAR_CLIENT.md` | **LIVRÉ (lot 6)** | Rendu tri-état (shroud), révélation locale via `C_Vision`, occultation entités (vue brute à retravailler en finitions) |
| `NET_DELTA_ACK.md` | SPEC (non impl.) | Ring de changesets + `acked_tick` par peer, format `PStateSnapshot` v2 bitmask, resync |
| `NET_SNAPSHOT_CONTENT.md` | SPEC (non impl.) | Bits HP/ANIM ; `AnimResolver`/`AnimResolveSystem`/`C_ResolvedAnim` ; `team` dérivé, `faction_color` spawn |
| `NET_RELATIONS_WIRE.md` | **LIVRÉ (lot 5, A+B)** | Canal reliable dédié `{src,rt,tt,t}`, owner-scoped, `R_BelongsTo` exclu |
| `LOCAL_SEQUENCER_FILDELEAU.md` | **LIVRÉ (2026-06-28)** | `LocalSequencer` solo : traduction immédiate dans `submit()`, suppression buffer 10 Hz |
| `SYSTEM_GROUPS_CADENCE_RENDER.md` | **LIVRÉ (lot 0)** | **Fondateur.** Split des groupes par domaine, driver fil-de-l'eau 60 Hz + egress 10 Hz par accumulateur, contrat de rendu interpolé `C_RenderInterp`/`snap` |
| `NETWORK_GECS.md` | Référence | Synthèse addon GECS Network (écarté) + tensions avec la cible auth-server |

Code recoupé : `net/net_handle_registry.gd`, `net/packets/p_intent.gd`, `net/packets/p_entity_spawn.gd`,
`shared/constants.gd`, `ecs/default_systems.gd`, `sequencer/local_sequencer.gd`, `ARCHITECTURE.md` §1.3.

> **Addendum 2026-06-17 — `SYSTEM_GROUPS_CADENCE_RENDER.md` ajouté à la revue.** Cette spec
> fondatrice restructure les groupes ECS et le contrat de rendu ; elle **périme la formulation
> de l'arbitrage Q4** (le groupe `simulation` disparaît) et introduit deux findings inter-lots
> (**F8, F9**). Voir §3 (F8/F9), §5 (Q4 révisé) et §6 (ordre révisé).

---

## 2. Verdict de cohérence par invariant transverse

| # | Invariant | Verdict | Synthèse |
|---|---|---|---|
| 1 | **Identité wire** (`entity.id` durable vs handle compact par-tick) | ⚠️ **À clarifier** | Le **comportement livré est cohérent** (ARCHITECTURE §1.3 + code), mais la **règle écrite** `WIRE_ENTITY_ID §5.2` est contredite par le livré sur deux points (ordres en handle, pas entity.id ; `spawn_index` abandonné). Ripple sur `NET_RELATIONS_WIRE` D3 qui la cite. → **F1, F2**. |
| 2 | **Format `PStateSnapshot` v2 bitmask** (posé par delta, étendu par contenu) | ✅ **OK** | `field_mask`, `last_values`, seed/purge décrits de façon cohérente et non dupliquée ; dépendance de séquencement D0 explicite. Un détail d'intégration delta×fog sur le *seed* → **F3b**. |
| 3 | **Fog `known(P)`** (produit par fog, consommé par delta ET relations) | ⚠️ **À clarifier** | `known(P)` cohérent comme structure. Mais (a) `NET_DELTA_ACK` se présente « indépendant » du fog tout en en dépendant ; (b) `NET_RELATIONS_WIRE §6` attend des **transitions d'intérêt** que `NET_FOG_OF_WAR` n'expose pas comme surface serveur. → **F3, F4**. |
| 4 | **Ownership** (`owner_peer_id`, `team` dérivé, relations owner-scoped) | ✅ **OK** | `owner_peer_id` présent (confirmé `p_entity_spawn.gd`), `team` dérivé client, relations owner-scoped, cohérent avec le roster `NET_OWNERSHIP_SESSION`. Extension N-factions (F2 du lot) documentée. |
| 5 | **Anim dérivée sim-side** (`AnimResolver` → `C_ResolvedAnim`, serveur ne re-dérive pas) | ✅ **OK** | Modèle cohérent et unique ; aucune spec ne suppose une dérivation client ni un `C_Display` serveur. Un point d'intégration sur la **répartition de groupes par rôle** du nouveau groupe `derive` → **F5**. |
| 6 | **Fil-de-l'eau / 10 Hz** (sim continue, 10 Hz = synchro réseau) | ✅ **OK** | Cohérent de bout en bout ; l'unique incohérence (commentaire `Constants.SERVER_TICK_RATE`) est **connue, confirmée en code, et adressée** par `LOCAL_SEQUENCER_FILDELEAU` D7. → **F6 (rappel)**. |
| 7 | **Anti-triche par construction** (ne pas répliquer l'invisible ni l'info privée) | ✅ **OK** | Aucune fuite dans les specs : fog borne les données, `R_BelongsTo` exclu (privacy Faction), `team`/stockpile non répliqués, broadcast-all écarté. La fuite *actuelle* (squelette non filtré, ownership permissif) est un **état intermédiaire assumé et documenté**. |
| 8 | **Périmètre addon** (transport maison, addon = référence) | ✅ **OK** | Transport maison partout ; `SyncRelationshipHandler` = référence de conception. Seul accroc : `WIRE_ENTITY_ID §5.2` cite `spawn_index` (champ addon) — couvert par **F2**. |

---

## 3. Findings détaillés

### F1 — Règle d'identité wire `WIRE_ENTITY_ID §5.2` contredite par le livré
**Sévérité : à trancher** (non bloquant — le comportement réel est cohérent ; c'est la *règle écrite* qui induit en erreur les lots non implémentés).
**Specs/sections : `WIRE_ENTITY_ID_MIGRATION.md §5.2` ; `ARCHITECTURE.md §1.3` ; `SERVER_SKELETON.md §6/§7` ; code `net/packets/p_intent.gd`, `net/net_handle_registry.gd`.**

`WIRE_ENTITY_ID §5.2` (« règle figée par cette spec ») énonce :
> « l'`entity.id` (String UUID) est l'identité durable, utilisée dans les messages **reliable
> (ordres / spawn / despawn)**. Le flux snapshot par-tick utilisera le `spawn_index` (int)… »

Or le livré (postérieur, `SERVER_SKELETON`) dit le contraire pour les **ordres** :
- `PIntent.encode_intent` sérialise les identités d'entités en **handles u32** (`_put_handles`,
  `registry.handle_of_id`) — un `INTENT` est reliable mais **ne porte pas d'`entity.id`**.
- `ENTITY_DESPAWN` (reliable) ne porte **que le handle** (`SERVER_SKELETON §5`).
- `ARCHITECTURE §1.3` (ligne 44) le formalise explicitement : le trafic par-tick **« snapshots
  serveur→client, champs d'identité des Intents »** utilise le handle, jamais l'UUID.

Le **vrai critère** n'est donc pas *reliable vs unreliable*, mais : **l'entité est-elle déjà
mappée des deux côtés (`handle ↔ entity.id`) au moment de l'envoi ?**
- `entity.id` String : uniquement là où il faut **amorcer ou résoudre durablement** un mapping
  encore incertain → `ENTITY_SPAWN` (transmet l'UUID une fois) et **relations** (résolution
  différée d'une cible possiblement pas encore répliquée).
- handle u32 : partout où l'entité est garantie connue des deux côtés → `INTENT`, `ENTITY_DESPAWN`,
  `STATE_SNAPSHOT`.

**Recommandation.** Reformuler `WIRE_ENTITY_ID §5.2` (spec livrée, à corriger en hygiène) pour
remplacer le critère « reliable → entity.id » par le critère de **mapping garanti**. Aligner la
justification de `NET_RELATIONS_WIRE` D3 sur ce critère réel (voir F2).

### F2 — `spawn_index` (GECS) cité comme handle par-tick alors que `NetHandleRegistry` maison a été livré
**Sévérité : cosmétique** (pointeur périmé ; aucune incidence sur le comportement).
**Specs/sections : `WIRE_ENTITY_ID_MIGRATION.md §5.2` ; ripple `NET_RELATIONS_WIRE.md` D3 ; code `net/net_handle_registry.gd`.**

`WIRE_ENTITY_ID §5.2` dit « GECS fournit `CN_NetworkIdentity.spawn_index: int` — handle réseau
compact destiné au streaming d'état » et « le flux snapshot par-tick utilisera le `spawn_index` ».
Le livré n'utilise **pas** `spawn_index` : c'est un **handle maison** alloué par compteur
(`NetHandleRegistry._next_handle`, u32), dont le docstring pointe lui-même `SERVER_SKELETON §6` +
`ARCHITECTURE §1.3`. `spawn_index` appartient au module addon écarté (cohérent avec l'invariant 8 :
ne pas dépendre de l'addon).

**Recommandation.** Dans la correction d'hygiène de `WIRE_ENTITY_ID §5.2`, remplacer la référence
`spawn_index` par `NetHandleRegistry`. `NET_RELATIONS_WIRE` D3 cite la « règle figée §5.2 » : une
fois §5.2 reformulée (F1), vérifier que D3 invoque le **bon motif** (résolution différée par clé
durable, non « tous les reliable = entity.id »). La conclusion de D3 (`entity.id` pour les
relations) reste **correcte** — seule la prémisse citée est imprécise.

### F3 — `NET_DELTA_ACK` se présente « indépendant » du fog mais dépend de `known(P)`
**Sévérité : à trancher** (ordre d'implémentation / dégradation non spécifiée).
**Specs/sections : `NET_DELTA_ACK.md` (chapeau §intro, §4.1, §4.2, §6) ; `NET_FOG_OF_WAR.md §3.4`.**

Le chapeau de `NET_DELTA_ACK` annonce une optimisation « **indépendante de**, mais complémentaire à,
l'interest management ». Mais §4.2 construit le delta par `to_send = gap ∩ known(P)` et §4.1 précise
« `known(P)` est déjà tenu par le lot fog ». `known(P)` **n'existe que si `NET_FOG_OF_WAR` est
implémenté.** L'« indépendance » est donc conceptuelle (les mécanismes ring/ack et interest sont
orthogonaux), mais il y a une **dépendance d'implémentation réelle** non explicitée : que vaut
`known(P)` si le fog n'est pas encore là ?

**Recommandation.** Expliciter dans `NET_DELTA_ACK` soit (a) que le fog (`known(P)`) est un
**préalable** (ordre §5), soit (b) la **dégradation** si delta est implémenté avant fog : `known(P)`
= « toutes les entités enregistrées » (broadcast non filtré du squelette), `gap ∩ known(P)` se
réduit alors à `gap`. Trancher l'ordre (voir §5 de ce document : fog avant delta recommandé).

#### F3b — Seed de `last_values` au `register_entity` vs `ENTITY_SPAWN` par-peer (fog)
**Sévérité : cosmétique / à clarifier.**
**Specs/sections : `NET_DELTA_ACK.md §4.3` ; `NET_FOG_OF_WAR.md §4.1`.**

`NET_DELTA_ACK §4.3` dit « seed au spawn : `register_entity` initialise `last_values[handle]` à la
valeur du `ENTITY_SPAWN` ». Mais `NET_FOG_OF_WAR §4.1` **retire le broadcast de `register_entity`**
(« alloue le handle seulement ») : l'`ENTITY_SPAWN` devient **par-peer et différé** (décidé par la
passe d'interest). Or `last_values` est **global** (détection de changement une fois par tick, §4.3),
indépendant du moment où chaque peer reçoit son spawn. Le seed reste correct (initialiser
`last_values` à la valeur **courante** au `register_entity`), mais la formulation « à la valeur du
`ENTITY_SPAWN` » devient ambiguë une fois le fog en place.

**Recommandation.** Reformuler le seed comme « valeur **courante** de l'entité à `register_entity` »
(décorrélé de l'émission `ENTITY_SPAWN`, qui est par-peer sous fog).

### F4 — Trou de contrat : `NET_RELATIONS_WIRE` attend des « transitions d'intérêt » non exposées par `NET_FOG_OF_WAR`
**Sévérité : à trancher** (non bloquant en v1 — `NET_RELATIONS_WIRE` borne explicitement son v1 sans
ces transitions ; mais la **cible** des deux lots en dépend).
**Specs/sections : `NET_RELATIONS_WIRE.md §6 + §4.3 + F-E ; `NET_FOG_OF_WAR.md §4, §5`.**

`NET_RELATIONS_WIRE §6` pose un contrat où « le lot fog **fournit** : transition **entrée** d'intérêt
(cible T entre dans `known(P)`) / transition **sortie** » et s'y appuie pour (ré)émettre/retirer les
relations quand la cible (re)devient visible (§4.3). Il renvoie pour cela à `NET_FOG_OF_WAR §5`.

Or `NET_FOG_OF_WAR §5` est le **contrat avec le lot rendu CLIENT**, pas une API serveur-serveur. La
boucle d'interest (`NET_FOG_OF_WAR §4`) calcule bien les diffs `net_visible \ known` en interne et
émet spawn/despawn, mais **n'expose aucun hook/signal de transition réutilisable** par une couche
serveur sœur (`RelationReplication`). Le lot relations attend donc une surface que le lot fog ne
spécifie pas.

`NET_RELATIONS_WIRE` est lucide là-dessus (F-E : « (ré)émission sur transition = **cible**, s'active
avec le contrat fog ») et son **v1 borné** (owner-scope + garde fog cible à l'émission + bundle
late-join + purge au despawn) tient **sans** ces transitions. Le trou est sur la **cible**, pas la v1.

**Recommandation.** Ajouter au lot `NET_FOG_OF_WAR` une **surface de transitions d'intérêt par peer**
explicite (ex. signaux `interest_gained(peer, handle)` / `interest_lost(peer, handle)` émis par la
passe §4), consommable par `RelationReplication`. À défaut, le lot relations ne pourra jamais
dépasser son v1 « correct sans révélation dynamique ». Décision d'architecte : faire porter ce hook
par le lot fog (recommandé, c'est lui qui calcule la transition) ou par le lot relations (re-scan).

### F5 — Répartition par rôle du groupe `derive` (hébergeant `AnimResolveSystem`) non recoupée avec `SERVER_SKELETON §9`
**Sévérité : à trancher** (cohérence inter-lots snapshot ↔ squelette).
**Specs/sections : `NET_SNAPSHOT_CONTENT.md §3.4 + D2 + §10 ; `SERVER_SKELETON.md §9`.**

`NET_SNAPSHOT_CONTENT` introduit `AnimResolveSystem` dans « un groupe sim-side ordonné en fin de sim
(réutiliser `run-last`, ou un groupe dédié `derive` entre `simulation` et `animation`) » (§3.4), et
l'enregistre dans `default_systems.tscn` (§10). Le contrat de production unique repose sur : « le
serveur tique les groupes sim-side mais pas `animation`/`render` ; la réplique tique
`animation`/`render` mais pas les groupes sim » (§3.4).

Mais c'est `SERVER_SKELETON §9` qui **définit la répartition des groupes par rôle de sequencer**
(`AuthoritativeSequencer` = groupes logiques seuls ; `RemoteSequencer` = `animation`/`render` seuls ;
`LocalSequencer` = complet). Si `derive` est un **nouveau groupe**, il faut explicitement le classer
côté `AuthoritativeSequencer` (sim) **et l'exclure du `RemoteSequencer`** — sinon, soit la réplique
le tique (double producteur de `C_ResolvedAnim`, collision avec l'application de snapshot), soit le
serveur ne le tique pas (pas de `C_ResolvedAnim` à encoder). `NET_SNAPSHOT_CONTENT` suppose ce
classement sans l'inscrire dans la liste de `SERVER_SKELETON §9`.

**Recommandation.** Préciser dans `NET_SNAPSHOT_CONTENT` (ou en note de `SERVER_SKELETON §9`) que le
groupe portant `AnimResolveSystem` est un **groupe LOGIC/sim-side** : instancié par
`Authoritative`/`Local`, **non** instancié par `Remote`. Si `run-last` est réutilisé plutôt qu'un
groupe `derive` dédié, vérifier que `run-last` est bien dans le sous-ensemble « logique » du rôle
serveur.

### F6 — Commentaire périmé de `Constants.SERVER_TICK_RATE` (déjà adressé — rappel)
**Sévérité : cosmétique** (déjà tracé dans une spec ; signalé pour fermeture).
**Specs/sections : `LOCAL_SEQUENCER_FILDELEAU.md` D7 + crit. §4.7 ; code `shared/constants.gd`.**

Confirmé en code : `shared/constants.gd` documente `SERVER_TICK_RATE` comme « Détermine la cadence de
la **simulation et du Séquenceur** » — formulation de l'ancien modèle batché, périmée depuis le
fil-de-l'eau (`SERVER_SKELETON` D5). `LOCAL_SEQUENCER_FILDELEAU` D7 la pointe et prévoit sa correction
(in-code, dans le lot). **Aucune action de revue requise** au-delà de s'assurer que ce lot est bien
celui qui porte la correction (pas de double correction concurrente).

### F7 — Note fonctionnelle SPECS.md du fog : porteur non tranché (anti-doublon)
**Sévérité : cosmétique** (risque de doublon documentaire).
**Specs/sections : `NET_FOG_OF_WAR.md §8 (F5) + §10 ; `FOG_OF_WAR_CLIENT.md §6`.**

Les deux moitiés du fog se renvoient la responsabilité de la note SPECS.md : `NET_FOG_OF_WAR §8`
(« à écrire avec le **lot rendu**… ou en fin de ce lot — à confirmer lequel porte la note pour éviter
un doublon ») et `FOG_OF_WAR_CLIENT §6` (« une seule des deux specs porte la note SPECS — anti-doublon
à trancher »). Boucle non résolue.

**Recommandation.** Trancher : la note fonctionnelle « ressenti joueur » est portée par
`FOG_OF_WAR_CLIENT` (c'est lui qui réalise le visuel), `NET_FOG_OF_WAR` ne touchant pas SPECS.md
(infra pure). Décision mineure mais à acter pour fermer la boucle.

### F8 — Contrat `C_RenderInterp`/`snap` non câblé par les lots fog / delta / snapshot
**Sévérité : à trancher** (intégration inter-lots ; non bloquant tant que `SYSTEM_GROUPS` n'est pas
livré, mais à poser avant le câblage client réseau).
**Specs/sections : `SYSTEM_GROUPS_CADENCE_RENDER.md §3.1–3.3 ; `NET_DELTA_ACK.md §4.6 ; `NET_FOG_OF_WAR.md §4 ; `NET_SNAPSHOT_CONTENT.md §4.2`.**

`SYSTEM_GROUPS §3` pose un rendu **interpolé uniforme** : sur client réseau, le **producteur de
`C_RenderInterp {p0,t0,p1,t1,snap}` est le récepteur de snapshots**, qui doit armer le flag `snap`
(discontinuité, pas de trajet) sur : **spawn**, **correction/resync serveur**, **réapparition après
brouillard**. Or les lots qui produisent ces événements l'ignorent :
- `NET_DELTA_ACK §4.6` (application client) écrit la position sur la réplique **sans** mentionner
  `C_RenderInterp` ni `snap` ; le **fallback resync** (§4.5) est une discontinuité → doit armer `snap`.
- `NET_FOG_OF_WAR §4` : l'entrée d'une entité dans `known(P)` (ENTITY_SPAWN par-peer) et la
  réapparition d'un fantôme sont des discontinuités → `snap`.
- `NET_SNAPSHOT_CONTENT §4.2` route `current_hp`/`anim` vers leurs composants mais ne dit rien de
  la position vers `C_RenderInterp`.

**Recommandation.** Définir le **point d'application client unique** (`ClientGateway.drain_inbound`
/ couche d'application snapshot) comme **le** producteur `C_RenderInterp` : pour chaque update de
position → `push(now, position, snap)` avec `snap=true` sur spawn / resync / réapparition fog,
`false` sinon. À inscrire dans `SYSTEM_GROUPS §3.1` (ligne « producteur = récepteur de snapshots »
à expliciter) **et** en note d'intégration dans `NET_DELTA_ACK §4.6` / `NET_FOG_OF_WAR §4`. La
vérité autoritaire reste `C_Locatable` (écrite par le snapshot) ; `C_RenderInterp` est dérivé.

### F9 — `AnimResolveSystem` (`NET_SNAPSHOT_CONTENT`) et `PositionCapture` (`SYSTEM_GROUPS`) = même moment, non coordonnés ; **arbitrage Q4 périmé**
**Sévérité : à trancher** (les deux specs introduisent indépendamment une étape « dérivation
d'état rendu en fin de tick logique »).
**Specs/sections : `NET_SNAPSHOT_CONTENT.md §3.4 + D2 + §10 ; `SYSTEM_GROUPS_CADENCE_RENDER.md §2.3 (groupe `capture`) + §3.1`.**

`SYSTEM_GROUPS §2.3` dissout l'ancien groupe `simulation` en pipeline de domaine
(`physics → perception → decision → combat → construction → gathering → **capture** → run-last`) et
ajoute un groupe **`capture`** (système `PositionCapture`, « en fin de tick, après que les positions
sont figées ») qui pousse dans `C_RenderInterp`. C'est **le même moment** que `AnimResolveSystem`
(`NET_SNAPSHOT_CONTENT`, fin de tick logique, dérive `C_ResolvedAnim` depuis l'état autoritaire).

**Conséquence sur Q4** : l'arbitrage « groupe `derive` **entre `simulation` et `animation`** » est
**périmé** — `simulation` n'existe plus comme groupe. Le bon placement est désormais **dans (ou
adjacent à) le groupe `capture`**, en fin de clock LOGIQUE, après `gathering` (tous les intrants
d'`AnimResolver` — facing, ordres, `R_Attacks`, build/gather — sont alors figés).

Asymétrie serveur à acter : `AnimResolveSystem` **doit** tourner sur le serveur (produit
`C_ResolvedAnim` que `ServerReplication` encode) ; `PositionCapture` y est **inutile** (pas de rendu,
`SYSTEM_GROUPS §6` : gaté `is_server` ou laissé no-op). Les deux restant en clock LOGIQUE, la réplique
(qui ne tique pas la logique) n'exécute **ni l'un ni l'autre** → producteur unique préservé des deux
côtés. Sous-point ouvert hérité (F5) : l'**animation de mort/terminaison** (`C_TerminateAnimation`,
`run-last`) ne passe pas par la liste de priorité d'`AnimResolver` → si elle doit être répliquée, c'est
un trou de `NET_SNAPSHOT_CONTENT`, et le placement de `capture` **relativement à `run-last`** cesse
d'être cosmétique.

**Recommandation.** Fusionner conceptuellement `derive`/`capture` : un **seul groupe LOGIC de
dérivation rendu** en fin de tick contenant `AnimResolveSystem` + `PositionCapture`. À acter
conjointement dans `NET_SNAPSHOT_CONTENT §3.4/§10` et `SYSTEM_GROUPS §2.3`. Reconfirmer l'ordre
vs `run-last` une fois tranché le sort de l'animation de mort (voir Q-anim ci-dessous).

---

## 4. Points cohérents confirmés (revue positive)

Pour ne pas surpondérer les findings, les points suivants ont été **vérifiés cohérents** :

- **Format v2 bitmask (invariant 2)** : `NET_DELTA_ACK §5` pose `field_mask`/bit POSITION,
  `NET_SNAPSHOT_CONTENT §5.1` étend bits HP/ANIM sans redéfinir le mécanisme ; `last_values` passe
  proprement de scalaire (position) à tuple multi-champs (`NET_SNAPSHOT_CONTENT §4.1`) ; D0 explicite
  la dépendance de séquencement et le **partage** (non-duplication) de `field_mask`/`last_values`.
- **Ownership (invariant 4)** : `owner_peer_id` confirmé dans `p_entity_spawn.gd` ; dérivation `team`
  client (`NET_SNAPSHOT_CONTENT` D5) et `C_Controllable` ssi owner (`NET_OWNERSHIP_SESSION §3`)
  cohérentes ; relations owner-scoped (`NET_RELATIONS_WIRE` D7) cohérentes avec `CN_NetworkIdentity.peer_id`.
- **Anim dérivée sim-side (invariant 5)** : chaîne `MovementSystem → C_AnimationState.facing →
  AnimResolveSystem → C_ResolvedAnim → AnimationSystem` unique ; serveur **lit** `C_ResolvedAnim`
  (n'appelle pas `AnimResolver`) ; `NET_RELATIONS_WIRE §1.1` confirme que l'anim n'a plus besoin de
  la réplication des relations (déjà dérivée serveur). Aucune dérivation client ni `C_Display` serveur
  supposée nulle part.
- **Anti-triche (invariant 7)** : `R_BelongsTo` exclu du wire (`NET_RELATIONS_WIRE` D2), entité Faction
  jamais répliquée, `C_ResourceStockpile`/`team` non répliqués, owner-scope strict, broadcast-all
  écarté (`NET_DELTA_ACK` to_send borné, `NET_FOG_OF_WAR §4.1` retire le broadcast global). Le seam
  allié (D8) est inactif par construction.
- **Périmètre addon (invariant 8)** : aucune spec ne réintroduit `@rpc` ni `addons/gecs/network`.
  `CN_NetworkIdentity` réutilisé comme **donnée** seule (autorisé par son docstring), pas le module RPC.
- **Fil-de-l'eau (invariant 6)** : la chaîne de réserves est cohérente — `SERVER_SKELETON §9` anticipe
  le refactor solo, `NET_SNAPSHOT_CONTENT §3.3` note la réserve « buffer 10 Hz », `LOCAL_SEQUENCER_FILDELEAU`
  la lève. Pas de spec ne décrit encore le 10 Hz comme cadence de **sim/séquenceur** (hors le commentaire
  de constante, F6).

---

## 5. Questions ouvertes — arbitrées par l'architecte (2026-06-14 / 2026-06-17)

Q1–Q5, Q7, Q8 sont **tranchées et appliquées dans les specs** (§8). Seul **Q6** reste à planifier
(faible enjeu, acté binaire en v1).

| # | Question | Lié à | **Décision — appliquée §8** |
|---|---|---|---|
| Q1 | Reformuler la règle d'identité wire `§5.2` ? | F1, F2 | ✅ **`WIRE_ENTITY_ID §5.2` corrigée** — critère « mappé des deux côtés » + `NetHandleRegistry`. Prémisse `NET_RELATIONS_WIRE` D3 alignée. |
| Q2 | Transitions d'intérêt fog (`interest_gained/lost`) vs re-scan ? | F4 | ✅ **v1 borné** — pas de nouvelle API fog ; relations en v1 (owner-scope + garde + late-join + purge). Transitions = item futur. |
| Q3 | Ordre fog ↔ delta ? | F3 | ✅ **Fog d'abord** — `NET_DELTA_ACK` déclare le fog préalable, pas de mode dégradé. |
| Q4 | Groupe portant `AnimResolveSystem` ? | F5, F9 | ✅ **Groupe `capture` (LOGIC)** partagé avec `PositionCapture`, après `gathering`. Acté dans `SERVER_SKELETON §9` + `SYSTEM_GROUPS §2.3` + `NET_SNAPSHOT_CONTENT §3.4`. |
| Q5 | Porteur de la note SPECS.md du fog ? | F7 | ✅ **`FOG_OF_WAR_CLIENT`** la porte ; `NET_FOG_OF_WAR` ne touche pas SPECS.md. |
| Q7 | Réplication de l'animation de mort/terminaison ? | F5, F9, Q7 | ✅ **Despawn qualifié par raison** — `ENTITY_DESPAWN` porte `FOG_EXIT`/`REMOVED` ; client pose `C_Terminate` (FX détaché) sur `REMOVED`. Pas un état `AnimResolver`. |
| Q8 | Producteur `C_RenderInterp` côté client ? | F8 | ✅ **`ClientGateway.drain_inbound`** = producteur unique, arme `snap` sur spawn/resync/réapparition. Contrat dans `SYSTEM_GROUPS §3.1`. |
| Q6 | Roster N-factions vs enum `C_Faction.Team` ? | Inv. 4, 7 | ⏸ **Non tranchée** — binaire PLAYER/ENEMY acté en v1 ; généralisation = lot lobby/skinning futur. |

### Conséquences des arbitrages sur les findings

- **F1/F2** → **action actée** : correction de `WIRE_ENTITY_ID §5.2` à porter en passe d'hygiène
  (hors ce document de revue, lecture seule). Une fois faite, vérifier que `NET_RELATIONS_WIRE` D3
  invoque le motif « résolution différée par clé durable » et non « tous les reliable = entity.id ».
- **F3** → **résolu** : l'ordre est figé (fog avant delta) ; le paragraphe « dégradation » de F3
  devient sans objet — `NET_DELTA_ACK` peut simplement **déclarer `NET_FOG_OF_WAR` en préalable**
  (au lieu de « indépendant »). F3b (seed `last_values`) reste à reformuler dans le lot delta.
- **F4** → **reporté (v1 borné)** : aucune surface de transitions à ajouter au fog maintenant ;
  le trou de contrat est **assumé** et requalifié en *item futur* (révélation dynamique des
  relations). À rouvrir si/quand la cible relations dépasse le v1.
- **F5** → **résolu** : groupe `derive` dédié à inscrire explicitement dans `SERVER_SKELETON §9`
  (répartition par rôle) lors de l'implémentation de `NET_SNAPSHOT_CONTENT`.

---

## 6. Ordre d'implémentation suggéré (au vu des dépendances)

Les dépendances déduites des specs (préalables explicites + consommation de structures) :

```
NET_OWNERSHIP_SESSION  ──┬─► NET_FOG_OF_WAR ──┬─► NET_DELTA_ACK ──► NET_SNAPSHOT_CONTENT
   (ownership par peer)   │   (known/ghosted)  │   (gap ∩ known)     (bits HP/ANIM, D0 sur v2)
                          │                    │                          │
                          │                    └─► FOG_OF_WAR_CLIENT       │ (AnimResolveSystem
                          │                        (rendu, dépend C_Vision)│  requis aussi par…)
                          └────────────────────────────────────────────► NET_RELATIONS_WIRE
                                                  (owner-scope + garde known + transitions cible)

LOCAL_SEQUENCER_FILDELEAU : indépendant (solo-only) — à tout moment.
```

| Rang | Lot | Justification de position |
|---|---|---|
| 0 | **`SYSTEM_GROUPS_CADENCE_RENDER`** *(fondateur)* | Restructure les groupes ECS (pipeline de domaine + groupe `capture`) et pose le contrat de rendu `C_RenderInterp`/`snap` + le driver fil-de-l'eau/egress 10 Hz. **Établit le squelette de groupes** où `AnimResolveSystem` (lot 4) se loge (F9) et le buffer rendu que le client réseau (lots 3–4) doit alimenter (F8). Largement orthogonal à ownership/fog → parallélisable tôt, mais **doit précéder le câblage de 4** et idéalement de 3. |
| 1 | **`NET_OWNERSHIP_SESSION`** | Fonde l'ownership par peer + roster. `NET_FOG_OF_WAR` (auto-vision/viewers par peer), `NET_SNAPSHOT_CONTENT` (`team` dérivé) et `NET_RELATIONS_WIRE` (owner-scope) en dépendent tous. |
| 2 | **`NET_FOG_OF_WAR`** | Fonde `known(P)`/`ghosted` + interest. Préalable **dur** de delta (Q3 : fog avant delta), relations et rendu client. Dépend de 1. **Q2 tranchée** : pas de surface de transitions à ajouter ici (v1 borné). Câbler `snap` à l'entrée d'intérêt / réapparition fantôme (F8). |
| 3 | **`NET_DELTA_ACK`** | Consomme `known(P)` ; **Q3 : fog (2) en préalable** — pas de mode dégradé. Pose le format v2 bitmask (D4) que 4 remplit. À l'impl. : déclarer `NET_FOG_OF_WAR` préalable (au lieu de « indépendant ») ; câbler l'application client vers `C_RenderInterp` + `snap` au resync (F8). |
| 4 | **`NET_SNAPSHOT_CONTENT`** | D0 : suppose le format v2 de 3. Introduit `AnimResolveSystem`/`C_ResolvedAnim` dans le **groupe `capture` de 0** (Q4 révisé / F9), pas un groupe ad hoc. Doit précéder 5 (l'anim dérivée serveur **supprime** le besoin de répliquer les relations pour l'anim — `NET_RELATIONS_WIRE §1.1`). **Trancher Q7** (anim de mort) avant d'attaquer. |
| 5 | **`NET_RELATIONS_WIRE`** | Dépend de 1 (ownership) + 2 (`known`) ; bénéficie de 4 (anim déjà dérivée → périmètre relations réduit aux affordances UI). **Ship en v1 borné** (Q2) : owner-scope + garde fog à l'émission + bundle late-join + purge despawn, **sans** révélation dynamique. |
| 6 | **`FOG_OF_WAR_CLIENT`** | **LIVRÉ (2026-06-28).** Dépend de 2 (composants `C_Vision`/`C_Net_Vision` + contrat §5). Pur rendu client. Voir §9 (g). |
| — | **`LOCAL_SEQUENCER_FILDELEAU`** | **LIVRÉ (2026-06-28).** Solo-only, rayon = `local_sequencer.gd` + un commentaire de constante. **Sans dépendance** — inséré après les lots réseau ; lève la dernière réserve 10 Hz (F6 fermé). Voir §9 (h). |

**Notes de séquencement :**
- `NET_DELTA_ACK` D0 est cité **par** `NET_SNAPSHOT_CONTENT` (3 avant 4) — cohérent.
- `NET_SNAPSHOT_CONTENT` avant `NET_RELATIONS_WIRE` (4 avant 5) est **important** : sinon on
  serait tenté de répliquer `R_Attacks` pour l'animation, ce que le périmètre relations exclut
  justement parce que l'anim est déjà dérivée serveur (`NET_RELATIONS_WIRE §1.1 + D2`).
- L'ordre 1→2 est **dur** (`NET_FOG_OF_WAR` chapeau : « lot suivant `NET_OWNERSHIP_SESSION` »).

---

## 7. Synthèse

La couche réseau est **structurellement cohérente** : 5 des 8 invariants transverses sont
intégralement respectés, et les 3 restants (1, 3) relèvent de **formulations à clarifier et de
surfaces d'API à poser**, non de contradictions de conception bloquantes. Le seul point où une
spec livrée diverge du livré (`WIRE_ENTITY_ID §5.2`, F1/F2) est sans incidence comportementale —
le code et `ARCHITECTURE §1.3` sont alignés ; c'est la spec figée qui doit rattraper la réalité.

Les arbitrages des 2026-06-14 / 2026-06-17 ferment Q1–Q4 + Q7 : **fog avant delta** (Q3),
**groupe LOGIC `capture` partagé** (`AnimResolveSystem` + `PositionCapture`) pour la dérivation
d'état rendu (Q4 révisé / F9), **`WIRE_ENTITY_ID §5.2` corrigée** (critère « mappé des deux
côtés »), **relations en v1 borné** (Q2 transitions reportée), et **despawn qualifié par raison**
(Q7 : `FOG_EXIT`/`REMOVED`, le FX de mort étant un node détaché sur `C_Terminate`, hors
`C_ResolvedAnim`). Ces décisions sont désormais **appliquées dans les specs** (§8).

Restent ouverts, faible enjeu : **Q6** (roster N-factions, lié au lobby/skinning, acté binaire en
v1). **Q5/Q8 sont résolus** dans l'uniformisation (note SPECS.md → `FOG_OF_WAR_CLIENT` ;
producteur `C_RenderInterp` → `ClientGateway.drain_inbound`).

> **F9 requalifié.** La vérification du code (`o_terminate_animation.gd`) montre que l'animation de
> mort/terminaison est un **node FX détaché** déclenché par `C_Terminate`, **pas** un état
> `C_ResolvedAnim`/`Action`. Le « trou » n'était donc pas dans `NET_SNAPSHOT_CONTENT` (pas de `DYING`
> à ajouter, ordre `capture`/`run-last` cosmétique) mais dans le **protocole de despawn** — traité
> par la raison de despawn `NET_FOG_OF_WAR §4.0` (Q7).

---

## 8. Uniformisation appliquée (2026-06-17)

Décisions de méthode : **réécriture en place** des specs (pas d'errata) ; périmètre **large** (tous
les arbitrages + recommandations claires). Éditions réalisées :

| Finding | Specs éditées | Nature de la correction | Statut |
|---|---|---|---|
| **F1** | `WIRE_ENTITY_ID §5.2` | Règle d'identité wire reformulée sur le critère « entité déjà mappée des deux côtés ? » (vs reliable/unreliable). | ✅ appliqué |
| **F2** | `WIRE_ENTITY_ID §5.2`, `NET_RELATIONS_WIRE` D3 | `spawn_index` (addon) → `NetHandleRegistry` ; D3 ré-argumenté sur la **résolution différée** (clé durable), pas « tous les reliable = entity.id ». | ✅ appliqué |
| **F3** | `NET_DELTA_ACK` (chapeau) | « indépendant du fog » → **`NET_FOG_OF_WAR` préalable dur**, pas de mode dégradé `known(P)=tout`. | ✅ appliqué |
| **F3b** | `NET_DELTA_ACK §4.3` | Seed `last_values` = **valeur courante au `register_entity`** (décorrélé de `ENTITY_SPAWN` devenu par-peer). | ✅ appliqué |
| **F4** | — | **Reporté (Q2)** : trou de transitions d'intérêt assumé comme item futur ; relations en v1 borné (déjà cohérent dans `NET_RELATIONS_WIRE`). | ⏸ item futur |
| **F5 / F9 / Q4** | `NET_SNAPSHOT_CONTENT §3.4/§10`, `SERVER_SKELETON §9`, `SYSTEM_GROUPS §2.3` | `AnimResolveSystem` logé dans le **groupe `capture`** (LOGIC) aux côtés de `PositionCapture` ; `SERVER_SKELETON §9` pointe `SYSTEM_GROUPS §2.3` et classe `capture` en LOGIC. | ✅ appliqué |
| **F6** | — | Commentaire `Constants.SERVER_TICK_RATE`/`SERVER_TICK_INTERVAL` : correction **in-code** portée par le lot `LOCAL_SEQUENCER_FILDELEAU` (cadence de synchro réseau, ni sim ni séquenceur). | ✅ fait (lot `LOCAL_SEQUENCER`) |
| **F7** | `FOG_OF_WAR_CLIENT §6`, `NET_FOG_OF_WAR §7` | Note SPECS.md portée par **`FOG_OF_WAR_CLIENT`** ; `NET_FOG_OF_WAR` ne touche pas SPECS.md. | ✅ appliqué |
| **F8** | `SYSTEM_GROUPS §3.1`, `NET_DELTA_ACK §4.6`, `NET_FOG_OF_WAR §4` | `ClientGateway.drain_inbound` = **producteur unique** de `C_RenderInterp` ; arme `snap=true` sur spawn / resync / réapparition fog. Table de contrat dans `SYSTEM_GROUPS §3.1`. | ✅ appliqué |
| **Q7** | `NET_FOG_OF_WAR §4.0/§4.1/§4.2/§6/§7`, `SERVER_SKELETON §5`, `FOG_OF_WAR_CLIENT §5`, `NET_SNAPSHOT_CONTENT §3.4` | `ENTITY_DESPAWN` gagne `reason:u8` (`FOG_EXIT`/`REMOVED`) ; client rejoue le FX de mort (pose `C_Terminate`) seulement sur `REMOVED`. | ✅ appliqué |

**Invariants 1 et 3** (les deux « à clarifier ») sont désormais **levés** : la règle d'identité est
cohérente et explicite (inv. 1), et les consommateurs de `known(P)`/despawn déclarent leurs
préalables et contrats (inv. 3, hors transitions dynamiques reportées). Les **8 invariants** sont
soit OK soit harmonisés.

**Reste non couvert par l'uniformisation** (volontairement) : F4 (transitions fog, item futur),
Q6 (roster N-factions, lot lobby/skinning). F6 est **fermé** (commentaire corrigé au lot
`LOCAL_SEQUENCER`, voir §9 (h)). Le jeu de specs est cohérent et **prêt pour l'implémentation**
dans l'ordre §6.

> Corrections **in-code** à ne pas oublier au fil des lots — **toutes faites** :
> - commentaire `Constants.SERVER_TICK_RATE` (F6) → **fait lot 0** (cadence de synchro réseau, pas de sim) ;
>   **raffiné lot `LOCAL_SEQUENCER`** (exclut aussi explicitement « séquenceur », D7 — le `LocalSequencer` traduit en immédiat).
> - ajout `reason:u8` à `p_entity_despawn.gd` (Q7) → **fait lot 2** (`FOG_EXIT`/`REMOVED`).
> - champ producteur `C_RenderInterp` + flag `snap` dans `client_gateway.gd` (F8) → **fait au pont 0b**
>   (décision de séquencement : tirée en avant pour restaurer le rendu réseau cassé par le lot 0 ;
>   version minimale — snap resync au lot 3, fog-réapparition au-delà du spawn couverte par
>   l'`ENTITY_SPAWN` par-peer du lot 2).

---

## 9. Addendum — exécution des lots réseau (2026-06-18)

État réel après livraison des lots 0, 0b, 1, 2. Deux décisions de séquencement / mécanisme non
prévues telles quelles dans le plan §6 sont actées ici.

### (a) Pont 0b — producteur client `C_RenderInterp` tiré en avant

Le lot 0 a rendu `RenderSystem` dépendant de `C_RenderInterp`. Côté client réseau la réplique ne
tique **pas** `PositionCapture` (groupe LOGIC) → sans producteur client, le rendu réseau était
cassé. Plutôt que d'attendre le lot 3 (delta/ack), le producteur client a été tiré en avant
(« pont 0b »), réalisant le contrat **F8 / Q8** :

- `ClientGateway.drain_inbound` est le **producteur unique** client de `C_RenderInterp`.
- `_spawn_replica` arme `C_RenderInterp` avec `snap=true` au spawn.
- `_apply_snapshot` pousse l'échantillon avec `snap=false` (glissement) à chaque update, tout en
  conservant l'écriture autoritaire de `C_Locatable`.

Version minimale assumée : **pas encore** de snap resync (lot 3) ni de fog-réapparition explicite
au-delà du spawn (couverte par l'`ENTITY_SPAWN` par-peer du lot 2). F8/Q8 restent donc « câblés en
v1 », à compléter au lot 3.

### (b) Helper partagé `EcsHelpers.free_entity_display` (teardown display)

Défaut corrigé après le lot 2 : le node display d'une réplique (reparenté sous `Units`, sibling de
l'entité) n'était pas libéré au despawn — `TerminateSystem` le fait en solo/serveur mais **ne tourne
pas** sur la réplique → doublons visuels au churn du fog. Fix : helper
**`EcsHelpers.free_entity_display(entity)`** (mécanisme de teardown display **partagé**), appelé par
`TerminateSystem` (solo/serveur) **et** `ClientGateway._despawn_replica` (réplique). La politique
`FOG_EXIT`/`REMOVED` reste portée par le gateway ; seul le teardown du node display est mutualisé.

### (c) Lot 3 — NET_DELTA_ACK livré (2026-06-19)

Réplication incrémentale livrée et validée (audit + `refs_validate_project`=0 + observation runtime).
Conforme à la spec ; décision de séquencement actée : le **resync** (§4.5) est porté par un **flag
`resync:u8` dans le header v2** (`NET_DELTA_ACK §5`, pas de type de paquet dédié ni d'inférence du
canal). F8/Q8 **complétés** : `_apply_snapshot` arme `snap=true` sur resync (le « à compléter au
lot 3 » de l'addendum (a) est résolu). Détection par **comparaison** (`last_values`, pas de
`C_NetDirty`), ack **par-peer** dédié unreliable, fallback resync reliable.

**Gotcha de validation rencontré (non-bug code)** : un lag sévère stop-go (1-2 s, identique sur les 2
clients) a été observé puis disparu au **redémarrage du serveur** — l'instance serveur tournait encore
avec l'**ancien format de snapshot** pendant que les clients avaient rechargé le **décodeur v2** →
décalage d'octets → positions corrompues. **Règle** : après tout changement de format wire, redémarrer
le serveur ET les clients ensemble (un serveur périmé vs clients neufs = corruption silencieuse, pas
une erreur). Voir [[net-protocol-format-restart-gotcha]].

**Observation mineure (comportement spec, non corrigé)** : sur lien **totalement inactif**, ENet
cesse de délivrer les acks unreliable → l'ack se fige et le **resync reliable** se déclenche ~toutes
les `RESYNC_THRESHOLD` ticks. Inoffensif (unités immobiles, ré-affichage de la même position) ;
candidat d'optimisation future (ack idle reliable, ou piggyback fork F2).

### (d) Lot 4 — NET_SNAPSHOT_CONTENT livré (2026-06-19)

Réplication de contenu étendue au-delà de la position, sur le format wire par-champ (bitmask)
`PStateSnapshot` v2 du lot 3. Livré en 3 temps, `refs_validate_project`=0, validé fonctionnellement
solo + networked. Conforme à la spec ; deux points d'architecture/séquencement actés ici.

- **Dérivation d'animation sim-side (nouveau)** : la dérivation de l'état d'animation, jusqu'ici
  enfouie dans `AnimationSystem._build_display_state` (rendu, donc absente de la réplique qui ne tique
  pas les groupes LOGIC), est extraite en SSOT `AnimResolver.resolve(entity)` (`res://shared/anim_resolver.gd`),
  **sans dépendre de `C_Display` ni `is_selected`**. Elle est calculée par `AnimResolveSystem`
  (`res://ecs/systems/s_anim_resolve.gd`), placé dans le **groupe LOGIC `capture`** (aux côtés de
  `PositionCapture`), gaté `with_all([C_AnimationState])` → tourne **serveur + solo, jamais sur la
  réplique cliente**, et écrit `C_ResolvedAnim` (`res://ecs/components/c_resolved_anim.gd` :
  `{action:int, facing:Vector2, carrying_kind:int, source_depleted:bool}`). `AnimationSystem` devient
  **consommateur uniforme** (`with_all([C_Display, C_ResolvedAnim])` + `is_selected` lu localement
  depuis `C_Selectable`), sans plus aucune branche solo/netplay. Pipeline :
  `MovementSystem → C_AnimationState.facing → AnimResolveSystem → C_ResolvedAnim → AnimationSystem → display`.
  Sur la réplique, `C_ResolvedAnim` est rempli par l'**application de snapshot**. Côté serveur,
  `ServerReplication` **lit** `C_ResolvedAnim` (il n'appelle jamais `AnimResolver`).
- **Bits HP/ANIM sur le format v2** : ajout de `FIELD_HP=1<<1` (`current_hp:u16` absolu, clampé
  `[0,max_hp]`) et `FIELD_ANIM=1<<2` (`anim_packed:u8` = action 3b | (carrying_kind+1) 2b |
  source_depleted 1b | 2b spare, + `facing:u8` = angle `atan2` quantifié sur 256) au `FIELD_POSITION=1<<0`
  existant. Helpers statiques partagés `pack_anim`/`unpack_anim`/`quantize_facing`/`dequantize_facing` ;
  décodage borné, bits inconnus (≥3) ignorés (tolérance ascendante). Détection serveur : `_last_values`
  multi-champs `{pos,hp,anim,facing}` (sentinelle -1 si absent), `_changeset_ring` en `handle→mask`,
  delta = OR des masks des seuls bits réellement changés ET présents, resync = tous champs présents.
- **Baseline statique + dynamique au spawn (`PEntitySpawn`)** : champs **statiques** `max_hp:u16` /
  `faction_color:u8`, et **baseline dynamique** `current_hp:u16` / `has_anim:u8` / `anim_packed:u8` /
  `facing_q:u8`. **Décision de séquencement** : la baseline dynamique est tirée dans `PEntitySpawn`
  (et non laissée au 1er delta) pour corriger l'**absence d'anim à l'entrée d'intérêt** — typiquement
  une unité sortant du fog en ligne droite, qui apparaissait figée jusqu'au premier changement de champ.
- **Décisions actées** : `team` **dérivé client** de l'owner (`C_Faction.Team.PLAYER` ssi
  `owner_peer_id == my_peer_id`, sinon `ENEMY`) — jamais sur le wire ; `is_selected` strictement local ;
  `faction_color` au spawn seulement = **premier champ concret du seam skinning** (placeholder `BLUE`
  aujourd'hui, pas encore de SkinCatalog ni de sink display) ; anim de mort = FX `C_Terminate` (lot 2),
  hors `C_ResolvedAnim`.

### (e) Investigation OUVERTE — lag éditeur networked (en cours / à reprendre)

Un **lag « stop-go » (~1–1,6 s périodique)** est observé **uniquement en networked lancé depuis
l'éditeur**, sur le process serveur. **Non résolu à ce jour** — diagnostic mené, cause non confirmée.

- **Écarté** : le code du lot 4 (paquets sains — ni corruption, ni resync intempestif, ni volume ;
  sections serveur `tick_logic` / interest+broadcast / poll ENet toutes mesurées <50 ms) ; le **solo
  est fluide**.
- L'erreur moteur `Too many messages … network/limits/debugger/max_queued_messages` (débordement de la
  file `EngineDebugger`) a été observée ; la limite a été portée **2048 → 16384** dans `project.godot`
  → l'**erreur a disparu mais le lag persiste**.
- **Conclusion provisoire** : cause suspectée **environnementale** (exécution depuis l'éditeur :
  `EngineDebugger` + autoload `_MCPGameBridge` du plugin + 2 éditeurs ouverts), **pas le code jeu** —
  mais le **test décisif en build exporté / standalone hors éditeur N'A PAS encore été fait**.
- **État courant** : `network/limits/debugger/max_queued_messages` = 16384 (`project.godot`) ;
  `VERBOSE_REPL=false` dans `server_replication.gd`.
- **Prochaine étape** : reproduire (ou non) le lag sur un **build exporté hors éditeur** pour trancher
  environnement vs code. Statut : **EN COURS / À REPRENDRE**.

### (f) Lot 5 — NET_RELATIONS_WIRE **sous-lot A** livré (2026-06-25)

Lot 5 découpé en 2 sous-lots (orientation `NET_RELATIONS_WIRE §8.1` : O1 couche cliente dédiée,
O2 découpage, O3 late-join keyé `_pending`). **Sous-lot A = protocole + émission serveur** livré et
validé observationnellement (1 serveur + 2 clients ; `refs_validate_project`=0).

- **Protocole** : `RelationWireCatalog` (ensemble fermé `{R_Attacks:1, R_BuildsFor:2}` ; `R_BelongsTo`
  absent → `code_of==0` → jamais émis, D2 privacy). `PRelationAdd`/`PRelationRemove` `{src,rt,tt,t}`
  reliable, décodage borné (`get_string(64)`, rejet `tt∉{E,N}`). Types `RELATION_ADD=0x30`/
  `RELATION_REMOVE=0x31`. `CODES` en **`static var`** (un `const` n'accepte pas une réf de `class_name`
  en clé) — keying par `relation.get_script()`.
- **Émission serveur** : `RelationReplication` (sœur de `ServerReplication`), branchée sur
  `World.relationship_added/removed`. **Owner-scoped strict** (D7) : émet au seul `owner_peer_of(SOURCE)`
  (0 = server-owned → personne) + **garde fog cible** (`peer_knows(owner, handle_of(cible))`). Bundle
  late-join `bundle_to(peer)` drainé **après la 1re passe d'interest** (known peuplé), keyé `_pending`
  client pour l'ordre spawn↔relation (O3). Accesseur public `ServerReplication.peer_knows`.
- **Client** : stub de réception (log `[STUB-A]`), aucune application (sous-lot B).
- **2 bugs corrigés en revue Superviseur** : (1) `RelationReplication` instanciée dans `server_main`
  **avant** `_server`/`_replication` (réf null capturées → crash au 1er event) → déplacée après ;
  (2) `_on_removed` : `target is Entity` **avant** `is_instance_valid` → en Godot 4 l'opérateur `is`
  lève sur une **instance freed** (cible morte en fin de combat) → garde réordonnée
  `is_instance_valid(target) and target is Entity` (3 sites) ; cible libérée tombe en `tt='N'`.

**Sous-lot B = application client** livré et validé (2026-06-25). Nouvelle couche dédiée
`res://client/client_relation_applier.gd` (`ClientRelationApplier`, possédée par `ClientGateway`,
O1) : application via `world.entity_id_registry`, **résolution différée** (file `_pending` rejouée
sur `World.entity_added`, clé `entity.id` D3), **retrait** (fallback cible libérée = `matches()`
joker sur target null, §5.3), **purge des liens entrants** au despawn (`_despawn_replica` →
`purge_entity` avant libération). Gateway : routing `RELATION_*` + teardown au disconnect.
`refs_validate_project`=0 (451 fichiers). **Validation observationnelle** (1 serveur + 2 clients) :
R_Attacks posé/retiré conforme aux logs `[RelApplier]`, **owner-scope confirmé** (zéro `[RelApplier]`
cross-faction), **purge conforme** (debug GECS : relations et entités nettoyées), **aucune erreur
serveur** sur la session (log propre). `VERBOSE` repassé à `false` après validation.

- **Résiduel non bloquant** : le chemin **résolution différée** (§7-4) n'a **pas eu d'occurrence au
  runtime** lors du test (les spawns précèdent les relations dans ce scénario minimal) — vérifié par
  lecture de code, à exercer plus tard en **provoquant un retard** (ex. relation dont la cible n'est
  pas encore répliquée). Repasser `ClientRelationApplier.VERBOSE=true` pour le tracer.
- **Limite v1 assumée** (hors périmètre, item futur **F-E/F4**) : pas de **révélation dynamique**
  d'une relation quand sa cible (re)devient visible après purge — nécessite les transitions
  d'intérêt fog que `NET_FOG_OF_WAR` n'expose pas en v1.

> **Lot 5 — NET_RELATIONS_WIRE : COMPLET (A+B livrés et validés).** `SPECS.md` non touché (infra).
> Doc : ARCHITECTURE §8.9 + §10 (puce lot 5), NETWORK_GECS §8/§10.2 (réimplémentation maison actée),
> mémoire projet mise à jour.

### (g) Lot 6 — FOG_OF_WAR_CLIENT livré (2026-06-28)

Moitié **CLIENT / rendu** du fog-of-war livrée et validée observationnellement (1 serveur + 2 clients ;
`refs_validate_project`=0, 453 fichiers). Rendu tri-état **100 % client**, sur l'horloge RENDU, sans
toucher sim ni réseau (aucun nouveau composant wire). Conforme au contrat §5 de `NET_FOG_OF_WAR` et au
design consolidé §4 de `FOG_OF_WAR_CLIENT`.

- **Découplage modèle/vue/occultation (§4.0)** respecté : `FogManager` (`map/fog_manager.gd`, façade
  statique miroir de `MapManager`) porte le **modèle** (mémoire d'exploration `PackedByteArray` monotone
  + visibilité du frame = union des disques `C_Vision` des répliques **possédées**, `owner_peer_of ==
  ClientGateway.my_peer_id`, Euclidien² sans `sqrt`) **et** la **vue** isolée (`repaint_shroud()` sur une
  2ᵉ `TileMapLayer`). `FogSystem` (`ecs/systems/s_fog.gd`) porte l'**occultation** des entités
  (`C_Display.display` : visible=normal / exploré+bâtiment=`modulate` gris / unité hors-vue=`visible=false`).
- **Cadence client-only** : groupe `fog` dans `default_systems.tscn` **hors** des constantes
  `LOGIC/RENDER/BACKGROUND_GROUPS` ; tiqué uniquement par `RemoteSequencer.tick` (`ECS.process(delta,
  &"fog")` après `RENDER_GROUPS`) → le solo (`LocalSequencer`) ne l'exécute jamais (pas de fog en solo).
  `process_empty=true` + garde `Engine.get_process_frames()` → recompute/repaint global une fois/frame,
  occultation par lot d'archétype.
- **Câblage** : `net/client_main.gd` crée la `TileMapLayer` « Shroud » (enfant de `Map` après le terrain →
  au-dessus du terrain, sous `Units`) + `FogManager.install/dispose`. FX de mort (lot 2) intact : node
  détaché, hors `C_Display` → jamais masqué.
- **F7 tranché** : la note fonctionnelle SPECS.md est portée par **ce** lot (`SPECS.md §7 Factions`) ;
  `NET_FOG_OF_WAR` (infra) n'y touche pas. Doc : `ARCHITECTURE §6.1` + §10 (puce lot 6) ; `FOG_OF_WAR_CLIENT`
  passé LIVRÉ ; mémoire projet mise à jour.
- **⚠ Résiduel non bloquant — vue à retravailler en finitions** : le tileset shroud v1 est **brut**
  (construit au runtime : carré noir opaque + carré gris translucide). À reprendre : **tuiles dédiées**
  (raccords/bords/identité) + **revue de leur disposition** (mapping état→tuile). Le découpage isole la
  vue (`repaint_shroud()` + tileset) → retouche sans toucher modèle ni occultation. Shader (bords doux)
  = option de polish alternative, toujours différée.

### (h) Lot LOCAL_SEQUENCER_FILDELEAU livré (2026-06-28)

Refactor **solo-only**, sans dépendance, dernier lot spécifié restant. Le `LocalSequencer`
(`res://sequencer/local_sequencer.gd`) **traduit l'Intent immédiatement dans `submit()`** (fil-de-l'eau)
au lieu de le bufferiser jusqu'à la frontière 10 Hz. `refs_validate_project`=0 (453 fichiers). Conforme
à la spec `LOCAL_SEQUENCER_FILDELEAU.md` (D1–D7), aucune déviation.

- **Suppression du mécanisme de tick (D2)** : `const TICK_INTERVAL`, `_pending`, `_tick_number`,
  `_elapsed`, `tick()`, `_run_tick()`, `_process()` retirés. Le `LocalSequencer` n'a plus de notion de
  temps ni de buffer.
- **`configure` à l'injection via flag `_configured` (D3)** : chaque `set_*` invalide `_configured` ;
  `submit()` (re)configure le translator paresseusement avant le 1er `translate`, plus à chaque Intent.
  FIFO préservé (traduction par-`submit` dans l'ordre de soumission).
- **Rayon minimal (D4/D6)** : `ClientGateway` (loopback `submit_intent` → `_sequencer.submit` inchangé),
  `SequencerTranslate`, `AuthoritativeSequencer`/`RemoteSequencer`, systèmes/composants ECS et les
  scènes de test **intouchés**. Vérifié : aucun appelant externe de `tick()`/`_run_tick()` (les tests
  ajoutaient le sequencer en child et s'appuyaient sur `_process` ; la traduction immédiate les rend
  iso-fonctionnels, juste plus réactifs). Sûreté d'itération = précédent existant
  `ClientGateway._apply_selection_action` (D5).
- **F6 fermé (D7)** : commentaire de `Constants.SERVER_TICK_RATE`/`SERVER_TICK_INTERVAL` raffiné =
  cadence de **synchro réseau**, ni sim ni séquenceur.
- `SPECS.md` **non touché** (aucune règle de jeu ne change — réactivité ressentie uniquement).
- **Validation = statique + observationnelle** (pas de `run_scene_headless`).
