# Ownership, anti-triche et cycle de vie session — serveur autoritaire

> **Statut : LIVRÉ (lot 1).** Ownership par peer + roster 2 slots
> `{team, color, spawn_cell}`, `assign_faction(peer_id, choice)` (seam lobby),
> spawn d'unités de départ taguées `CN_NetworkIdentity(peer_id)` à la connexion,
> purge + libération de slot à la déconnexion, anti-triche v1 dans
> `AuthoritativeSequencer._apply` (hook ownership permissif + garde validité
> catalogue/cible active) — cf. ARCHITECTURE.md §7.7/§10 et NETWORK_GECS.md §10.2.
> Document conservé comme spec de référence. Décisions actées : voir §2.
> Lot suivant le squelette réseau M0–M2 (`SERVER_SKELETON.md`, **LIVRÉ**).
> Préalables livrés : transport eNet maison, handle compact, réplication
> spawn/despawn/snapshot, `AuthoritativeSequencer` fil-de-l'eau, `entity.id` wire,
> Lot 6 relations.

---

## 1. Objet

Le squelette répliquait **une** entité possédée par un peer **hardcodé** (`STARTER_OWNER_PEER = 1`) et **une** faction unique pré-spawnée indépendamment des connexions. `AuthoritativeSequencer._ownership_ok()` retourne `true` en dur. Il n'existe donc :

- **aucun modèle d'ownership réel** (qui possède quoi est figé au boot, pas dérivé des peers connectés) ;
- **aucune partie multi-joueur** symétrique (le 2ᵉ peer ne possède rien) ;
- **aucune validation autoritaire** des ordres entrants (un client hostile peut forger un Intent pour un handle qu'il ne possède pas).

Ce lot pose les **trois fondations interdépendantes** qui débloquent le reste (fog-of-war, partie réelle) :

1. **Modèle d'ownership** — chaque peer connecté se voit attribuer une **faction** ; ses entités portent son `peer_id` (`CN_NetworkIdentity`). Attribution par **défaut** aujourd'hui, dirigée par un **lobby** (faction + couleur choisies par le joueur) à terme.
2. **Anti-triche v1 actif** — l'`AuthoritativeSequencer` valide chaque Intent : **validité catalogue/cible** (active), **hook d'ownership** câblé sur la donnée réelle (politique d'enforcement différée, §6.3). Clamping timestamp / rate-limit **hors périmètre** (§10).
3. **Cycle de vie session** — handshake → attribution faction → spawn des unités de départ possédées → réplication ; **late-join** = état-monde courant ; **déconnexion** = purge des entités du peer + libération du slot. Reconnexion-reprise **différée** (§10).

---

## 2. Décisions actées (par l'utilisateur)

| # | Décision | Détail |
|---|---|---|
| D1 | **Acquisition de faction = lobby (cible), défaut (maintenant)** | Le joueur choisira faction + couleur dans un **lobby** ; pour ce lot, le serveur attribue une faction par défaut au peer à la connexion. Le point d'attribution est un **seam lobby** (§5.2). |
| D2 | **Politique d'enforcement ownership des Intents = différée** | « Pas de sécurité pour l'instant » sur l'arbitrage rejet/filtre d'un Intent mixte. On construit **le modèle + le hook + la donnée**, mais l'enforcement reste **permissif** en v1 (fork ouvert §6.3 / §9-F1). |
| D3 | **Anti-triche v1 actif = ownership (modèle) + validité catalogue/cible** | Validité **active** ; clamping timestamp + rate-limit **différés** (l'ordre vient du seq serveur monotone, pas du `client_ts` — cf. ARCHITECTURE §7.4). |
| D4 | **Cycle session = late-join + déconnexion seulement** | Reconnexion-reprise différée à un lot ultérieur. |

---

## 3. État de départ (vérifié dans le code livré)

**Déjà en place — à ne pas refaire :**

- **Donnée d'ownership de bout en bout.** `ENTITY_SPAWN` porte `owner_peer_id` (`p_entity_spawn.gd`) ; côté client `_spawn_replica` tague la réplique `CN_NetworkIdentity.new(owner_peer_id)` et **ajoute `C_Controllable` ssi `owner_peer_id == my_peer_id`** (`client_gateway.gd`). Le box-select filtrant `C_Controllable`, **un client honnête ne commande déjà que ses unités**.
- `my_peer_id` / `session_id` stockés au WELCOME (`client_gateway.gd`).
- **Purge à la déconnexion** : `ServerReplication.purge_peer(peer_id, world)` retire les entités dont `CN_NetworkIdentity.peer_id == peer_id` ; déjà branché sur `NetworkServer.peer_disconnected` dans `server_main.gd`. **Inerte aujourd'hui** car une seule entité est ownée (peer 1 hardcodé).
- **Late-join partiel** : post-HELLO, `replicate_all_to(peer_id)` renvoie tous les `ENTITY_SPAWN` existants **avec position courante** (pas de « cold start »).
- **Recyclage peer_id** : `NetworkServer._on_disconnect` remet le `peer_id` dans le pool.

**Trous à combler :**

- `server_main.gd:_spawn_faction` crée **une** faction PLAYER, indépendante des peers. `_spawn_starter` spawne **un** warrior tagué `CN_NetworkIdentity(STARTER_OWNER_PEER=1)` **au boot** (avant toute connexion).
- `server_main.gd:_on_packet` (branche `HELLO`) envoie WELCOME + `replicate_all_to` mais **n'attribue aucune faction** au peer et **ne spawne pas** ses unités de départ.
- `authoritative_sequencer.gd:_ownership_ok` = `return true` (hook mort).
- Validité catalogue/cible : dispersée et **a posteriori** dans `sequencer_translate.gd` (`push_warning` + early-return), pas formalisée comme surface de validation autoritaire.

---

## 4. Le modèle d'ownership

### 4.1 Identités (rappel, ne pas confondre)

| Identité | Espace | Porte |
|---|---|---|
| `peer_id` (u8) | connexion | un **joueur/connexion** ; alloué par `NetworkServer` |
| `entity.id` (UUID) / `handle` (u32) | gameplay | une **entité** |
| **faction** (entité `Faction` + `C_Faction.team`) | gameplay | un **camp** ; porteuse du `C_ResourceStockpile` |

L'ownership relie les trois : un **peer** se voit attribuer une **faction**, et toutes les entités de cette faction portent `CN_NetworkIdentity.peer_id == ce peer`.

### 4.2 Règle d'ownership

- **Source de vérité de l'ownership d'une entité** = `CN_NetworkIdentity.peer_id`, posé **au spawn** par le serveur (factory ou post-`add_entity`), répliqué dans `ENTITY_SPAWN`.
- **Invariant** : `CN_NetworkIdentity.peer_id` d'une entité == le `peer_id` du joueur qui possède sa faction. Posé une fois au spawn ; une entité ne change pas de camp (cohérent avec l'invariant `R_BelongsTo` / `C_Faction.team` immuable, ARCHITECTURE §8.7).
- **`peer_id == 0` = serveur/neutre** (sources de ressources, environnement) — non commandable par aucun client. Les joueurs sont `peer_id ≥ 1`.

### 4.3 Couleur / skinning (seam, hors réplication ce lot)

L'attribution de faction porte une **couleur** (choix lobby à terme). Elle alimente le seam de skinning déjà anticipé (`FactionColor` + `SkinCatalog` résolu au spawn, placeholder `display_house BLUE` — cf. mémoire `project_faction_color_skinning`). **La réplication de la couleur/skin au client relève du lot « contenu de snapshot »**, pas de celui-ci : ici la couleur n'est qu'une **métadonnée d'attribution** côté serveur. À ce stade le client distingue ses unités par `C_Controllable` (déjà en place), pas par la couleur.

---

## 5. Cycle de vie session

### 5.1 Roster de factions (v1 défaut)

Le serveur tient un **roster** : une liste ordonnée de slots de faction `{team, color}`. v1 localhost 2-process → **2 slots** (ex. `{PLAYER, BLUE}`, `{ENEMY, RED}`), attribués dans l'ordre d'arrivée des peers.

> **Note structurante (fork §9-F2)** : l'enum `C_Faction.Team` est binaire/AI-centrique (`PLAYER`/`ENEMY`/`NEUTRAL`). Le réutiliser pour 2 joueurs marche en localhost mais **ne scale pas** à N joueurs symétriques. Généraliser vers un **roster de N factions** (identité de faction découplée de l'axe ami/ennemi, qui devient relatif au peer) est un **suivi** lié au lobby et au skinning — **hors périmètre ici**, mais le roster est conçu comme **point d'extension**.

### 5.2 Attribution à la connexion (seam lobby)

Au traitement du `HELLO` valide (`server_main.gd:_on_packet`), **après** WELCOME, **avant** `replicate_all_to` :

1. **Attribuer une faction au peer** via un point unique `assign_faction(peer_id) -> Faction` :
   - v1 : prend le **prochain slot libre** du roster, instancie (ou réutilise) l'entité `Faction` du slot, l'enregistre dans une table `peer_id → faction`.
   - **Seam lobby** : à terme, le slot/couleur vient du choix du joueur transmis au lobby (avant le `HELLO` de partie). La signature `assign_faction(peer_id, choice := null)` accueille ce paramètre sans refonte.
2. **Spawn des unités de départ** de cette faction, **taguées `CN_NetworkIdentity(peer_id)`**, via le factory, puis `ServerReplication.register_entity(...)` chacune.
3. **`replicate_all_to(peer_id)`** : le nouveau peer reçoit l'état courant complet (ses unités **et** celles des autres peers déjà présents). Les peers déjà connectés reçoivent les `ENTITY_SPAWN` des nouvelles unités via le `broadcast` de `register_entity`.

> **Conséquence** : `_spawn_starter` / `_spawn_faction` au boot **disparaissent** (ou deviennent un cas de test solo) ; le spawn devient **événementiel, par peer**.

### 5.3 Déconnexion

`NetworkServer.peer_disconnected(peer_id)` → `server_main.gd:_on_peer_disconnected` :

1. `ServerReplication.purge_peer(peer_id, world)` (déjà là) — retire les entités ownées → `World.entity_removed` → `ENTITY_DESPAWN` broadcasté (déjà câblé).
2. **Libérer le slot de faction** du peer dans le roster (table `peer_id → faction` purgée ; l'entité `Faction` est retirée du World **ssi** le modèle le veut — décision : la retirer, le stockpile du camp disparaît avec le joueur).
3. Le `peer_id` est déjà recyclé par `NetworkServer`.

### 5.4 Late-join

Couvert par §5.2.3 (`replicate_all_to` renvoie l'état courant). **Pas de snapshot initial séparé nécessaire** : `ENTITY_SPAWN` porte la position courante. Le premier `STATE_SNAPSHOT` 10 Hz suit ≤ 100 ms après.

> **Hors périmètre** : la réplication des **relations** (Lot 6) et de l'**état riche** (HP, stockpile) au late-join relève des lots dédiés. v1 réplique positions + ownership.

---

## 6. Anti-triche dans l'`AuthoritativeSequencer`

### 6.1 Point d'application

Toute validation vit dans `AuthoritativeSequencer._apply(intent, peer_id)` **avant** `_translator.translate(intent)`. `SequencerTranslate` reste **sans validation anti-triche** (partagé avec le solo — ARCHITECTURE §7.7). Ordre : (a) ownership → (b) validité catalogue/cible → (c) translate.

### 6.2 Validité catalogue/cible (ACTIVE v1)

Promouvoir les checks aujourd'hui **a posteriori** dans `translate` en une **garde autoritaire explicite** appliquée avant dispatch (et conservés dans translate comme filet, puisque le solo passe aussi par là) :

| Intent | Garde de validité v1 |
|---|---|
| `MoveIntent` | `destination_cell` existe dans le graphe et n'est pas désactivée (déjà dans `_translate_move`). |
| `AttackIntent` / `GatherIntent` / `AssignBuildersIntent` | la cible (`target_id`/`source_id`) **résout** en entité vivante (`resolve_id != null`). `AssignBuilders` : cible sous `C_UnderConstruction`. |
| `BuildIntent` | `recipe_id` existe dans `BuildingCatalog`. |
| `RecruitIntent` | `building_id` résout, porte `C_ProductionCapability`, et `unit_id ∈ cap.produces`. |
| `CancelIntent` | (cf. note : `_translate_cancel` est un stub `pas encore branché` — **dette pré-existante partagée**, hors périmètre de ce lot). |

> Ces gardes **existent déjà fonctionnellement** dans `sequencer_translate.gd` ; le travail est de les **rendre autoritaires et non-silencieuses** (un Intent invalide est **rejeté + loggué** au niveau sequencer, pas seulement `push_warning` en aval).

### 6.3 Ownership (MODÈLE + HOOK ; enforcement DIFFÉRÉ — D2)

- **Implémenter la donnée dans le hook** : `_ownership_ok(intent, peer_id)` sait extraire, pour chaque entity-handle/`entity.id` d'un Intent, le `CN_NetworkIdentity.peer_id` de l'entité et le comparer à `peer_id`.
- **v1 : permissif** — le hook **calcule** la correspondance et peut **logguer** un mismatch (observabilité de triche), mais **n'applique aucun blocage** : « pas de sécurité pour l'instant » (D2). Le `return true` devient un calcul + log, pas un drop.
- **Fork ouvert (§9-F1)** : la **politique** d'enforcement (rejet total de l'Intent vs filtrage des seules entités ownées vs warn-only) sera tranchée dans un lot ultérieur. La spec **n'engage pas** ce choix ; elle garantit que la donnée et le point d'application sont prêts.

### 6.4 Hors périmètre (différé — D3)

Clamping `client_ts`, détection de rejeu, rate-limit d'Intents par peer/frame, rate-limit de `HELLO`. Hooks possibles dans `_apply` / `_on_packet`, **non implémentés** ici.

---

## 7. Sites de code impactés (sans patcher)

| Fichier | Nature du changement |
|---|---|
| `res://net/server_main.gd` | **Cœur du lot.** Retirer `STARTER_OWNER_PEER` + `_spawn_starter` + le `_spawn_faction` unique au boot. Ajouter un **roster** + table `peer_id → faction`. Brancher l'attribution dans la branche `HELLO` de `_on_packet` (après WELCOME, avant `replicate_all_to`). Étendre `_on_peer_disconnected` : libération du slot. |
| `res://sequencer/authoritative_sequencer.gd` | `_apply` : insérer la garde validité (§6.2) + appel ownership (§6.3) avant `translate`. `_ownership_ok` : calcul réel + log (permissif). |
| `res://sequencer/sequencer_translate.gd` | Aucune nouvelle responsabilité anti-triche (reste partagé solo). Éventuel refactor mineur pour exposer les checks de validité réutilisés par le sequencer (sans dupliquer). |
| `res://shared/ecs_helpers.gd` *(probable)* | Helper(s) : `owner_peer_of(entity) -> int`, et/ou `entities_of_intent(intent) -> Array[Entity]` pour factoriser l'extraction d'entités d'un Intent (utilisé par le hook ownership). |
| `res://shared/unit_factory.gd` *(à vérifier)* | Point de tag `CN_NetworkIdentity(peer_id)` au spawn des unités de départ d'un peer (ou tag post-`add_entity` côté `server_main`, comme le starter actuel). |
| `res://net/server_replication.gd` | `purge_peer` inchangé (déjà correct) ; vérifier qu'il gère le retrait de l'entité `Faction` du peer si on la despawn (sinon laisser au bootstrap). |
| `res://client/client_gateway.gd` | **A priori inchangé** — la donnée d'ownership client (`C_Controllable` sur répliques ownées) est déjà câblée. À confirmer : pas de besoin nouveau côté client pour ce lot (la couleur/skin est hors périmètre). |

> **Aucun fichier `addons/**` touché.** `CN_NetworkIdentity` réutilisé comme donnée (déjà le cas).

---

## 8. Critères d'acceptation testables

1. `refs_validate_project` = 0 issue.
2. **Pas de spawn d'ownership au boot** : aucun `STARTER_OWNER_PEER` ni unité possédée tant qu'aucun peer n'est connecté (grep + observation : monde serveur vide d'entités joueur avant connexion).
3. **Attribution par peer** : à la connexion d'un peer, il reçoit une faction et **≥ 1 unité de départ** taguée `CN_NetworkIdentity(son peer_id)`, répliquée chez tous les peers.
4. **Symétrie 2-joueurs** : avec 2 clients connectés (3 process : 1 serveur + 2 clients), **chaque client ne rend `C_Controllable` que ses propres unités** ; chacun voit les unités de l'autre (non commandables). Box-select de l'un n'attrape pas les unités de l'autre.
5. **Validité catalogue/cible active** : un `BuildIntent` à `recipe_id` inconnu, un `RecruitIntent` à `unit_id` non produite, un `AttackIntent` à cible inexistante sont **rejetés au sequencer** (loggués), sans effet ni crash.
6. **Hook ownership câblé (permissif)** : un Intent forgé pour un handle non possédé par le peer émetteur est **détecté et loggué** par `_ownership_ok` ; v1 ne le bloque pas (D2) — vérifiable par log, pas par blocage.
7. **Déconnexion** : à la déconnexion d'un peer, **ses** entités sont despawnées chez les peers restants (`ENTITY_DESPAWN`), son slot de faction libéré, son `peer_id` recyclé. Les entités des autres peers sont intactes.
8. **Late-join** : un 2ᵉ peer rejoignant après le 1ᵉr reçoit **l'état courant complet** (ses unités + celles du 1ᵉr, positions à jour), sans cold-start.
9. `SPECS.md` **non modifié** (infrastructure, pas de comportement de jeu).

> **Validation = manuelle/observationnelle** (1 serveur + 2 clients, lecture des logs ; cf. `feedback_no_headless_tests`). **Pas de `run_scene_headless`** sur scène interactive.

---

## 9. Forks structurants explicités

| Fork | Statut | Détail |
|---|---|---|
| **F1 — Politique d'enforcement ownership** | **OUVERT (différé, D2)** | Rejet total de l'Intent vs filtrage des entités ownées vs warn-only. Tranché dans un lot ultérieur. Ce lot pose la donnée + le hook + le log, **pas** le blocage. |
| **F2 — Roster de factions vs enum `Team`** | **Posé, non engagé** | v1 réutilise `C_Faction.Team` (2 slots). Généralisation N-factions symétriques (identité de faction découplée de l'axe ami/ennemi) = suivi lié au **lobby** + **skinning**. Le roster est le point d'extension. |
| **F3 — Sort de l'entité `Faction` à la déconnexion** | **Proposé : despawn** | Retirer l'entité `Faction` (et son stockpile) quand le joueur part. Alternative : la garder « en sommeil » pour une reconnexion — mais reconnexion différée (D4), donc despawn par défaut. |
| **F4 — Lobby** | **Hors périmètre, seam posé** | L'attribution faction+couleur par le joueur est un sous-système à part (pré-partie). Ce lot expose `assign_faction(peer_id, choice)` prêt à le recevoir. |

---

## 10. Hors périmètre (conçu pour, non implémenté)

Fog-of-war (filtrage `build_snapshot_for`), delta+ack, contenu snapshot étendu (HP/anim/couleur), quantification fine, réconciliation, prédiction client, clamping timestamp / rate-limit, reconnexion-reprise, relations Lot 6 sur le wire, `LocalSequencer` fil-de-l'eau. Chacun fait l'objet d'un lot dédié.

---

## 11. Impact documentaire (en fin d'implémentation)

- **ARCHITECTURE.md §7.7** : préciser que l'`AuthoritativeSequencer` applique en v1 une garde **validité catalogue/cible** + un **hook d'ownership** (permissif), avant `translate`. Mentionner le roster de factions par peer.
- **ARCHITECTURE.md §10** : ouvrir l'item « ownership + session (livré) » + pointer cette spec ; noter le fork F1 (enforcement) et F2 (roster) restants.
- **NETWORK_GECS.md §10.2** : le matching d'identité + l'ownership `CN_NetworkIdentity.peer_id` sont désormais **exploités côté serveur** (validation), pas seulement transportés.
- **Mémoire** : acter le **roster de factions par peer** + le **seam lobby (faction+couleur)** ; relier à `project_faction_color_skinning`.
- **SPECS.md** : **non touché** (infrastructure).
- **Hygiène** (indépendant, à faire) : retirer le bandeau « pas encore implémentée » de `SERVER_SKELETON.md` et `WIRE_ENTITY_ID_MIGRATION.md` (les deux sont LIVRÉS — cf. ARCHITECTURE §10).
