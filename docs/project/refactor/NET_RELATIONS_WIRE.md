# Relations sur le wire — réplication du graphe ECS (Lot 6)

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **D3 (§2)**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : SPEC (rôle Architecte). Pas encore implémentée.**
> Réplique les **relations GECS** (liens entité↔entité) du serveur autoritaire vers les
> clients, via un **canal technique dédié** (paquets maison reliable, sur événement),
> **distinct du snapshot d'état gameplay** (`NET_SNAPSHOT_CONTENT.md` / `NET_DELTA_ACK.md`).
> Relations **LIVRÉES en mémoire** (ARCHITECTURE §8 ; `shared/rels.gd`, `ecs/relations/`).
> Préalables : squelette M0–M2 (`SERVER_SKELETON.md`), `entity.id` durable
> (`WIRE_ENTITY_ID_MIGRATION.md`).

---

## 1. Objet

Une relation GECS est un `Relationship(relation: R_*, target: Entity)`. La cible est un
`var target: Entity` — une **référence d'objet locale au process, non sérialisable** (le
piège qui justifie le Lot 6, cf. `NETWORK_GECS.md` §8 / §10.2). Pour qu'un client
reconstruise le graphe, il faut transmettre une **« recette »** : *quelle* relation, vers
*quelle* entité (désignée par une clé d'identité durable), avec **résolution différée** si
la cible n'est pas encore répliquée.

**Cadrage (aval utilisateur 2026-06-14)** : les relations sont une donnée **purement
technique** de gestion de l'ECS, **pas** un état de logique métier. Elles ne transitent
**pas** dans le snapshot gameplay (positions/HP/anim) mais dans un **paquet technique
dédié**, lié au cycle de vie du graphe d'entités.

### 1.1 Pourquoi (et lesquelles) — la présentation est déjà dérivée serveur

Depuis `NET_SNAPSHOT_CONTENT.md` (D2), la présentation qui *dépendait* des relations
(animation `ATTACKING`/`BUILDING`, override de facing vers la cible) est **déjà dérivée
côté serveur** dans `C_ResolvedAnim`. Répliquer les relations n'est donc **plus nécessaire
pour l'animation** — seulement là où le **client a besoin du lien lui-même** : affordances
UI (réticule de cible, surbrillance du chantier en cours), fidélité du graphe répliqué,
prédiction future. Périmètre tranché en conséquence (§2 D2).

### 1.2 L'ensemble fermé des relations (vérifié dans le code)

| Relation | `shared/rels.gd` | Source → cible | Nature | Sur le wire ? |
|---|---|---|---|---|
| `R_Attacks` | `attacks(target)` | attaquant → cible | dynamique, événementielle | **oui** |
| `R_BuildsFor` | `builds_for(building)` | peon → chantier | dynamique, événementielle | **oui** |
| `R_BelongsTo` | `belongs_to(faction)` | unité/bâtiment → entité Faction | structurelle | **non** (§2 D2) |

Les `R_*` sont des **marqueurs purs** (aucun `@export`, aucune donnée — vérifié :
`r_attacks.gd`, `r_builds_for.gd`). La recette (relation + cible) les décrit **entièrement** ;
aucune synchronisation de propriété de relation n'est requise (§2 D6).

---

## 2. Décisions actées

| # | Décision | Origine |
|---|---|---|
| **D1** | **Canal technique dédié, reliable, sur événement.** Paquets maison `PRelationAdd` / `PRelationRemove`, émis quand `World.relationship_added` / `relationship_removed` se déclenchent (signaux vérifiés `world.gd:31-33`). Canal **reliable** : les relations changent sur événement d'ordre (pas en continu) → épars, pas de perte → **pas de réémission** (contraste avec le snapshot unreliable). **Distinct du snapshot.** | Aval 2026-06-14 |
| **D2** | **Périmètre = `R_Attacks` + `R_BuildsFor`. `R_BelongsTo` EXCLU.** `team` est déjà dérivé client de `owner_peer_id` (`NET_SNAPSHOT_CONTENT` D5) et la couleur vient de `faction_color` au spawn ; répliquer `R_BelongsTo` forcerait à exposer l'**entité Faction** (porteuse de `C_ResourceStockpile`, ressources **privées**) → **fuite anti-triche**. | Aval 2026-06-14 |
| **D3** | **Cible keyée `entity.id`** (String UUID durable), résolue via `world.entity_id_registry` (déjà peuplé — `WIRE_ENTITY_ID_MIGRATION`). Motif (critère `WIRE_ENTITY_ID §5.2`) : la **cible peut ne pas être encore répliquée** chez le récepteur → **résolution différée** par clé **durable** qui survit au réordonnancement spawn/relation, là où un handle ne serait pas encore mappé. C'est le cas-type « entité **pas** garantie mappée des deux côtés → `entity.id` », identique au shape `SyncRelationshipHandler` addon (référence). | `WIRE_ENTITY_ID_MIGRATION` §5.2 |
| **D4** | **Forme recette maison = `{src, rt, tt, t}`** : le chemin de script `r` du shape addon `{r, tt, t}` est **interné en `rt: u8`** via un catalogue fermé (`RelationWireCatalog`) — plus compact (1 o vs ~30 o) et **aucun chemin de script sur le wire** (réduit la surface de confiance vs l'addon, qui doit valider les `res://` entrants). `tt` limité à `E` (Entity) / `N` (null). Shape conceptuel `{r, tt, t}` préservé. | §3, perf/sécurité |
| **D5** | **Server-authoritative strict.** **Seul le serveur** émet des paquets relation. Les clients n'en émettent **jamais** : ils envoient des `Intent`, et l'`AuthoritativeSequencer` pose/retire les relations. Pas de chemin client→serveur (contrairement à l'addon, qui autorise le owner). | ARCHITECTURE §7, anti-triche |
| **D6** | **Aucune sync de propriété de relation** (les `R_*` sont des marqueurs sans données — §1.2). La recette suffit. Si une relation acquiert des champs un jour → fork §9. | §1.2 |
| **D7** | **Owner-scoped (anti-triche + anti-intel par construction).** Une relation n'est répliquée qu'au peer qui **possède l'entité SOURCE** (`CN_NetworkIdentity.peer_id`), **et** seulement si la **cible ∈ `known(P)`** (garde fog ceinture-bretelles). Chaque client ne reçoit donc que les liens de **ses propres** unités → **zéro fuite cross-faction** (ni ennemi ni allié). Émission = **un seul `send_to(owner)`** (pas de boucle sur tous les peers). Une relation portée par une entité **server-owned** (`peer_id==0`, IA/neutre) ne va à **personne** (aucun client ne la possède). | Aval 2026-06-14 |
| **D8** | **Seam allié opt-in (futur, non activé).** Si un mode **allié à vision/contrôle partagés** arrive, étendre l'émission à `send_to(owner) + send_to(alliés de owner)` sous une politique de team. Point d'extension documenté (§6.1), **inactif par défaut**. Aucune relation cross-faction n'est répliquée tant qu'il n'est pas activé. | Aval 2026-06-14 |

---

## 3. Format wire

### 3.1 Catalogue d'internement (`RelationWireCatalog`)

Ensemble **fermé** relation ↔ code u8. Source unique, partagée serveur/client :

```gdscript
## res://net/relation_wire_catalog.gd (nouveau)
## Mappe les relations répliquables à un code wire compact (u8). Ensemble fermé.
## rt=0 réservé "inconnu/non-répliquable". Étendre ICI pour activer une relation.
const CODES := {
    R_Attacks:   1,
    R_BuildsFor: 2,
    ## R_BelongsTo volontairement ABSENT (D2) — non répliquable.
}
static func code_of(relation: Component) -> int        ## 0 si non listée → paquet supprimé
static func relation_new(code: int) -> Component       ## instancie R_*.new(), ou null si inconnu
```

> Une relation **absente** du catalogue (ex. `R_BelongsTo`) produit `code=0` → le hook
> serveur **n'émet rien**. C'est le point d'activation unique (D2/D7-safe).

### 3.2 Paquets

```
PRelationAdd / PRelationRemove   (canal RELIABLE, S→C)
  type : u8        ## RELATION_ADD | RELATION_REMOVE (ajoutés au catalogue NetPacket.Type)
  src  : string    ## entity.id de l'entité SOURCE (porteuse de la relation)
  rt   : u8        ## code relation (RelationWireCatalog) ; décodage rejette rt inconnu/0
  tt   : u8        ## 'E' (cible Entity) | 'N' (cible nulle)
  t    : string    ## entity.id de la CIBLE si tt='E', sinon "" (borné get_string(64))
```

Décodage **borné** (rappel `SERVER_SKELETON` §5) : `rt` inconnu → paquet ignoré (pas de
crash) ; `src`/`t` longueur bornée ; `tt` hors `{E,N}` → rejet.

---

## 4. Couche serveur — `RelationReplication`

Nouvelle couche serveur (sœur de `ServerReplication`), branchée sur les signaux du World.

### 4.1 Émission sur événement

```
World.relationship_added(entity, relationship)   → _on_added(entity, relationship)
World.relationship_removed(entity, relationship) → _on_removed(entity, relationship)

_on_added(S, rel):
    rt = RelationWireCatalog.code_of(rel.relation)
    si rt == 0: return                              ## non-répliquable (ex. R_BelongsTo)
    owner = S.get(CN_NetworkIdentity).peer_id        ## D7 : propriétaire de la SOURCE
    si owner == 0: return                            ## server-owned (IA/neutre) → personne
    T = rel.target (Entity) ; t_id = T.id si Entity sinon ""
    si tt=='E' ET t_id ∉ known(owner): return        ## garde fog sur la cible (ceinture-bretelles)
    send_to(owner, PRelationAdd{S.id, rt, tt, t_id}, RELIABLE)   ## un seul destinataire
    ## D8 (futur, inactif) : + pour ally in allies_of(owner): si t visible de ally → send_to(ally)
```

`_on_removed` : symétrique avec `PRelationRemove` (même destinataire = propriétaire de la
source). **Garde anti-echo** : ne pas réémettre en traitant un changement provoqué par
l'application réseau (n/a côté serveur autoritaire, mais garder le pattern si un jour le
serveur applique des relations d'une autre source).

### 4.2 Late-join (bundle)

`replicate_all_to(peer_id)` (`ServerReplication`) est **étendu** : après avoir renvoyé les
`ENTITY_SPAWN`, parcourir les entités **possédées par `peer_id`** (D7) et émettre un
`PRelationAdd` pour chaque relation **répliquable** (`code_of != 0`) dont la **cible ∈
`known(peer_id)`**. Ordre garanti : spawns d'abord, relations ensuite (la résolution client
trouve les deux extrémités ; sinon la file différée §5 rattrape).

### 4.3 Despawn / sortie de fog de la cible

La **source** étant toujours possédée par P (donc visible de P), seule la **cible** peut
disparaître du champ de P. Quand la cible quitte `known(P)` (despawn réel, ou passage en
fog — `NET_FOG_OF_WAR`), la relation correspondante doit être retirée chez P :
- **Despawn réel** de la cible : le `PEntityDespawn` existant fait disparaître l'entité ;
  le client purge les relations qui la référencent (§5).
- **Passage en fog** de la cible (elle existe encore ailleurs) : émettre `PRelationRemove`
  ciblé P — piloté par les **transitions d'intérêt** du lot fog (§6).
- **Despawn de la source** (ma propre unité meurt) : `PEntityDespawn` de la source → purge
  client de ses relations sortantes.

---

## 5. Couche client — application + résolution différée

### 5.1 Application

```
PRelationAdd reçu :
    S = entity_id_registry.get(src)            ## la source doit exister (sinon file différée)
    rel = RelationWireCatalog.relation_new(rt) ## R_*.new() ; null si rt inconnu → drop
    T = entity_id_registry.get(t) si tt=='E'
    si S et (tt=='N' OU T) : S.add_relationship(Relationship.new(rel, T))
    sinon (cible/source absente) : enfiler dans _pending[src]   ## résolution différée
```

### 5.2 Résolution différée (file `_pending`)

Reprend le pattern addon (`try_resolve_pending`) côté maison : à chaque
`World.entity_added(E)`, rejouer les recettes en attente dont `src` ou `t` correspond à
`E.id`. Clé durable = `entity.id` (D3) → robuste au réordonnancement spawn/relation. Purge
d'une source disparue.

### 5.3 Retrait

`PRelationRemove` : retirer la relation matchée (`src`, `rt`, `t`). **Fallback cible
libérée** (reprend l'addon) : si la cible est déjà freed, matcher par `(rt, src)` + cible
nulle/invalide et retirer. À la réception d'un `PEntityDespawn(handle)` : purger toutes les
relations (portées **par** ou **vers** cette entité) côté client — évite les liens
pendants vers un fantôme.

---

## 6. Intégration fog (contrat avec `NET_FOG_OF_WAR`)

Avec l'owner-scoping (D7), la **source est toujours possédée et visible** de P ; le fog ne
joue donc que sur la **cible**. Contrat réduit :

| Le lot fog fournit | Le lot relations consomme |
|---|---|
| `known(P)` (ensemble d'intérêt par peer) | garde fog sur la **cible** à l'émission (`§4.1`) |
| transition **entrée** d'intérêt (cible T entre dans `known(P)`) | (ré)émettre les relations **possédées par P** dont la cible est T |
| transition **sortie** d'intérêt (cible T quitte `known(P)`) | émettre `PRelationRemove` ciblé P pour les relations vers T |

> **Bornage v1** (avant câblage fin des transitions d'intérêt) : owner-scope à l'émission +
> garde fog cible + bundle late-join + purge au despawn suffisent à un état **correct mais
> sans révélation dynamique** d'une relation quand sa cible (re)devient visible. La
> (ré)émission sur transition d'intérêt est la **cible** ; elle s'active avec le contrat
> fog `NET_FOG_OF_WAR` §5.

### 6.1 Seam allié opt-in (D8, futur — non activé)

Point d'extension unique : dans `_on_added`/`_on_removed` et le bundle late-join, là où on
fait `send_to(owner)`, ajouter `send_to(ally)` pour chaque allié de `owner` (politique de
team), sous garde fog `known(ally)` sur la cible. **Inactif par défaut** : tant que le mode
allié partagé n'existe pas, aucune relation ne quitte le périmètre du propriétaire. Aucune
fuite cross-faction n'est possible sans activer explicitement ce seam.

---

## 7. Critères d'acceptation testables

1. `refs_validate_project` = 0.
2. **Réplication `R_Attacks` (owner-scoped)** : une unité **du joueur A** qui commence à
   attaquer une cible visible de A → **A** (le propriétaire) reçoit `PRelationAdd{rt=R_Attacks}`
   et le lien existe sur sa réplique (`has_relationship(Rels.attacks(replica_cible))`). Fin
   d'attaque → `PRelationRemove`, lien retiré.
3. **Réplication `R_BuildsFor` (owner-scoped)** : un peon de A assigné à un chantier de A →
   **A** reçoit `PRelationAdd`, lien présent ; chantier terminé/annulé → retrait.
4. **Owner-scope strict — zéro fuite cross-faction** : capture du flux côté **B** pendant
   que les unités de **A** attaquent/construisent → **B ne reçoit aucune** relation de A
   (ni ennemi ni allié, D8 inactif). Les relations d'une entité **server-owned** (`peer_id==0`)
   ne sont émises à personne.
5. **`R_BelongsTo` jamais sur le wire** : grep + capture — aucun `PRelationAdd/Remove`
   ne porte `R_BelongsTo` ; `RelationWireCatalog.code_of(R_BelongsTo.new()) == 0` ;
   l'entité Faction n'est pas répliquée du fait des relations.
6. **Server-authoritative** : grep — aucun code client n'émet de `PRelation*` ; un paquet
   relation forgé par un client est ignoré côté serveur (pas de chemin d'entrée).
7. **Résolution différée** : un `PRelationAdd` reçu **avant** le `ENTITY_SPAWN` de sa cible
   est mis en attente puis appliqué dès le spawn (ordre inversé toléré, pas de perte).
8. **Garde fog cible** : une relation possédée par P dont la **cible** est **hors
   `known(P)`** n'est **pas** émise à P (capture). Une cible qui despawn purge côté client
   les relations qui la référencent (pas de lien pendant).
9. **Late-join** : un client qui rejoint reçoit, après les spawns, les relations courantes
   de **ses propres** entités (cibles ∈ `known(P)`) ; son graphe est complet en une passe.
10. **Compacité** : la recette wire porte `rt:u8` (pas de chemin de script) ; un `rt`
    inconnu est ignoré sans crash (tolérance ascendante).
11. **Iso-comportement solo** : en solo, rien ne change (aucune couche relation réseau
    active) — `test_10` inchangé. Vérifié à l'œil (pas de `run_scene_headless`).
12. `SPECS.md` **non modifié** (infrastructure ; les relations existaient déjà en mémoire).

> **Validation = manuelle / observationnelle** (1 serveur + clients ; logs/captures du flux
> relation, inspection du graphe répliqué). **Pas de `run_scene_headless`.**

---

## 8. Sites de code impactés (sans patcher)

| Fichier | Nature |
|---|---|
| `res://net/relation_wire_catalog.gd` *(nouveau)* | Ensemble fermé relation↔`rt:u8` ; `code_of` / `relation_new`. Point d'activation unique (D2/D4). |
| `res://net/packets/p_relation_add.gd` *(nouveau)* | `PRelationAdd{src, rt, tt, t}` ; encode/décode bornés ; reliable. |
| `res://net/packets/p_relation_remove.gd` *(nouveau)* | `PRelationRemove{src, rt, tt, t}` ; idem. |
| `res://net/net_packet.gd` | Ajout des types `RELATION_ADD` / `RELATION_REMOVE` au catalogue. |
| `res://net/relation_replication.gd` *(nouveau)* | Couche serveur : branchée sur `World.relationship_added/removed` ; **owner-scope** (`send_to(owner)`) + garde fog cible (D7) ; émission `PRelation*` ; seam allié D8 (inactif, §6.1). |
| `res://net/server_replication.gd` | `replicate_all_to` étendu : bundle des relations des entités **possédées par le peer** (cible ∈ `known(P)`) au late-join (§4.2). |
| `res://net/server_main.gd` | Instancier/brancher `RelationReplication` (connexion aux signaux du World serveur). |
| `res://client/client_relation_applier.gd` *(nouveau)* | **Couche d'application cliente DÉDIÉE** (`ClientRelationApplier`), possédée/pilotée par `_ClientGateway` — sœur cliente de `RelationReplication`. Porte la machine à états : application, file `_pending` (résolution différée), écoute `World.entity_added` pour rejouer (§5.2), retrait, purge sur despawn. Voir §8.1 (O1). |
| `res://client/client_gateway.gd` | **Route** les paquets `RELATION_*` vers `ClientRelationApplier` (`_dispatch_downlink`) et l'appelle à la purge (`_despawn_replica`). Instancie/détruit l'applier (`connect_networked`/`disconnect_gateway`). N'héberge PAS la logique relation (déléguée — O1). |
| `res://shared/rels.gd`, `res://ecs/relations/*` | **Inchangés** (source des relations) ; consommés par le catalogue. |

> **Aucun `addons/**`.** Réutilise `entity_id_registry` (résolution durable), `known(P)`
> (fog), `World.relationship_added/removed` (hooks), `PEntityDespawn` (purge). Le
> `SyncRelationshipHandler` addon sert de **référence de conception**, pas de dépendance
> (transport maison — addon écarté).

### 8.1 Orientation d'implémentation (actée 2026-06-21, rôle Superviseur)

Deux décisions d'orchestration prises **avant délégation**, sur recommandation du Superviseur
et aval utilisateur :

**O1 — Couche d'application cliente DÉDIÉE.** L'application downlink des relations (réception,
file `_pending`, écoute `World.entity_added`, retrait, purge) est portée par une **classe sœur
dédiée** `res://client/client_relation_applier.gd` (`ClientRelationApplier`, `RefCounted`),
**possédée et pilotée par `_ClientGateway`** : instanciée dans `connect_networked`, détruite dans
`disconnect_gateway`, alimentée par le `World` et le registre d'identité du gateway. Le gateway se
borne à **router** les paquets `RELATION_*` vers l'applier (`_dispatch_downlink`) et à l'appeler à
la purge (`_despawn_replica`). **Motif** : symétrie avec la couche serveur (`RelationReplication`
est déjà sœur de `ServerReplication` — on n'inline pas l'émission dans `ServerReplication`),
isolation de la machine à états différée, et point d'extension propre pour `FOG_OF_WAR_CLIENT` et la
révélation dynamique future (F-E/§6). L'invariant « la couche gateway est l'unique écrivain de la
réplique » est **préservé** : l'applier est un sous-composant du gateway, pas un écrivain tiers.

**O2 — Livraison en 2 SOUS-LOTS** (chacun `refs_validate_project`=0 + audit + validation
observationnelle ; **doc mise à jour à chaque sous-lot** : cette spec + journal `NET_SPECS_REVIEW §9`) :

- **Sous-lot A — Protocole + émission serveur** : `relation_wire_catalog.gd`, `p_relation_add.gd`,
  `p_relation_remove.gd`, types `NetPacket.Type`, `relation_replication.gd` (owner-scope + garde fog
  cible, D7), branchement `server_main.gd`, bundle late-join `server_replication.gd`. **+ stub client**
  (simple log de réception des `RELATION_*`) pour rendre A observable sans dépendre de B et éviter le
  spam `push_warning` de la branche `_:` du dispatch. Couvre les critères §7-{4,5,6} (owner-scope,
  `R_BelongsTo` exclu, server-authoritative) et partiellement {2,8}.
- **Sous-lot B — Application client + résolution différée** : `ClientRelationApplier` (O1), remplace le
  stub par le routing réel + purge dans `client_gateway.gd`. Couvre §7-{2,3,7,9} (application, différé,
  purge, late-join complet en une passe).

Le découpage **isole le changement de format wire** (nouveaux types de paquets) au sous-lot A → un
seul cycle « redémarrer serveur ET clients ensemble » (gotcha format, §9 journal), régression
localisable (émission vs application).

**O3 — Late-join keyé `_pending`.** Le bundle late-join (§4.2) s'appuie sur la **file de résolution
différée** côté client : aucune dépendance d'ordre dure spawns↔relations au wire — si une cible n'est
pas encore répliquée chez le peer au moment du bundle, `ClientRelationApplier._pending` + l'écoute
`World.entity_added` rattrapent au spawn. Décision 2026-06-21.

---

## 9. Forks

| Fork | Statut |
|---|---|
| **F-A — Transport** | **TRANCHÉ : paquets maison reliable sur événement** (D1). Alternative écartée : repli dans le bitmask snapshot (canal unreliable + polling, inadapté à des liens événementiels). Aval 2026-06-14. |
| **F-B — Périmètre** | **TRANCHÉ : `R_Attacks` + `R_BuildsFor` ; `R_BelongsTo` exclu** (D2). Réactivable plus tard *si* un besoin client concret apparaît **et** que la privacy de l'entité Faction est traitée (réplication partielle owner-only). Aval 2026-06-14. |
| **F-F — Portée de réplication** | **TRANCHÉ : owner-scoped** (D7) — relation émise au seul propriétaire de la source + garde fog cible. Alternative écartée : gate fog symétrique (src ET cible visibles, toute faction) → révélait les liens ennemis visibles (fuite micro-intention). **Aucun cas joueur ne justifie de répliquer les relations d'une autre faction** ; les seuls consommateurs cross-faction (spectateur/replay) sont des rôles à visibilité totale, hors chemin joueur. Seam allié (D8) inactif. Aval 2026-06-14. |
| **F-C — Internement `rt`** | **Défaut : `rt:u8` via catalogue fermé** (D4). Option : forme addon `r=<chemin script>` (générique, toute relation, au prix de ~30 o/lien + validation de chemin entrant). Notre ensemble est fermé → internement préféré. |
| **F-D — Relations à données** | Les `R_*` actuels sont des marqueurs (D6). Si une relation gagne des `@export` (ex. priorité de cible), étendre la recette d'un bloc de propriétés (réutiliser le pattern par-champ de `NET_DELTA_ACK`) **ou** dériver la donnée serveur-side comme pour l'anim. Non requis aujourd'hui. |
| **F-E — Granularité fog dynamique** | **Défaut v1 : gate à l'émission + bundle late-join + purge au despawn** (correct, sans révélation dynamique). **Cible** : (ré)émission sur transitions d'intérêt (§6) — s'active avec le contrat `NET_FOG_OF_WAR` §5. |

---

## 10. Hors périmètre (conçu pour, non implémenté)

- **Relations cross-faction chez un joueur** : exclu par owner-scope (D7). Les seuls
  consommateurs légitimes — **spectateur / caster / replay** — sont des **rôles à
  visibilité totale** (ils ont déjà tout l'état serveur) ; à servir par un chemin dédié,
  jamais par le wire joueur.
- **Mode allié à vision/contrôle partagés** (D8 / §6.1) : seam documenté, **non activé**.
- **`R_BelongsTo` / réplication de l'entité Faction** : exclu (D2). Si réactivé, exige une
  réplication **owner-only** de la Faction (ne jamais exposer `C_ResourceStockpile` adverse).
- **Relations client→serveur** : exclu (D5, server-authoritative). Les clients passent par
  les `Intent`.
- **Relations à propriétés** (F-D) : non requis (marqueurs purs).
- **Réémission/robustesse** : inutile (canal reliable, D1) — pas de mécanisme d'ack/ring
  comme pour le snapshot unreliable.

---

## 11. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §8 (relations)** : ajouter la **réplication wire** des relations —
  canal technique reliable dédié, `{src, rt, tt, t}` keyé `entity.id`, résolution différée,
  **owner-scoped** (relation au seul propriétaire de la source + garde fog cible) ;
  périmètre `R_Attacks`+`R_BuildsFor`, `R_BelongsTo` non répliquée (privacy) ; seam allié
  partagé documenté mais inactif.
- **ARCHITECTURE.md §7.x** : nouveaux types paquet `RELATION_ADD`/`RELATION_REMOVE`.
- **NETWORK_GECS.md §8 / §10.2** : acter que le projet **réimplémente maison** le concept
  de recipe du `SyncRelationshipHandler` (addon écarté), même shape `{r,tt,t}` mais `r`
  interné en `rt:u8`, cible `entity.id`, server-authoritative strict, gate fog.
- **SPECS.md** : **non touché** (infrastructure).
- **Mémoire projet** : acter le modèle (canal technique reliable, périmètre, exclusion
  `R_BelongsTo` pour privacy, internement `rt`, résolution différée par `entity.id`).
