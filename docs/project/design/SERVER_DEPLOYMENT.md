# Déploiement du serveur dédié sur machine distante

> **Statut : PROPOSITION D'ARCHITECTURE (non engagée).** Document de réflexion
> rédigé en rôle *Architecte*. **Aucun code livré** : options comparées,
> décisions recommandées, surfaces de code impactées, critères d'acceptation.
>
> **Arbitrages utilisateur (2026-06-29)** : emplacement = ce dossier `design/` ;
> config = **D6 CLI > env > défauts**. Scène d'entrée (D3) et autoloads serveur
> (D4) : **révisés après validation empirique** — voir §3.0.
>
> **⚠ Validation empirique (2026-06-30) — §3.0.** Un test sur Godot 4.6.2 (projet
> jetable + **vrai export `dedicated_server`**) a **invalidé l'override de setting
> par feature tag écrit à la main** : la section `[autoload]` ne le supporte pas, et
> même un override de setting classique ne fusionne pas au runtime. Conséquence :
> **D4 Option A abandonnée** (replis R1/R2/R3) et **D3 bascule sur le check runtime
> `OS.has_feature` (ex-Option B)**.
>
> **➜ Direction actée (2026-06-30) — séparation en projets dédiés.** L'utilisateur a
> décidé de scinder le serveur dans son **propre projet Godot** :
> [CLIENT_SERVER_SPLIT.md](CLIENT_SERVER_SPLIT.md). Cela **supersède** les
> contournements mono-projet de ce doc : **D3 devient sans objet** (chaque projet a sa
> `main_scene` directe, plus de chooser ni d'override) et **D4 est réglé pour `GUIDE`**
> (absent du projet serveur) — seul `agent_tools`/bridge reste (R2, inerte, voulu en
> dev). Le reste de ce doc (bind, `NetConfig`, ports, ops, compat wire, test §9(e))
> **reste valable**, désormais porté par le projet serveur.
>
> **Prolonge** : `../refactor/SERVER_SKELETON.md` (squelette serveur M0–M2 livré),
> `../refactor/NET_SPECS_REVIEW.md §9(e)` (investigation lag éditeur — *ce doc en
> pose le test décisif*) et `§9(c)` (gotcha format wire). Modèle réseau de
> référence : [ECS_SCHEDULING.md §A.6](ECS_SCHEDULING.md).

---

## 1. Objet & cible

Aujourd'hui le serveur autoritaire (`res://net/server_main.tscn`) se lance
**depuis l'éditeur** (F6), en parallèle d'un ou deux clients, eux aussi lancés
depuis l'éditeur. Cible visée : **exécuter le serveur en build exporté headless
sur une machine distante dédiée**, les clients s'y connectant par le réseau.

Quatre motivations convergentes :

1. **Représentativité** : un serveur de prod ne tourne pas dans un éditeur.
2. **Trancher l'investigation lag `§9(e)`** : le stop-go n'apparaît qu'en
   networked *depuis l'éditeur* ; le build exporté est le test décisif (axe 4).
3. **Performance** : pas de rendu, pas d'`EngineDebugger`, pas d'autoloads
   éditeur → le serveur ne paie que la sim.
4. **Topologie réaliste** : adresse publique, NAT/firewall, cycle de vie ops.

**Hors périmètre de ce doc** (seams signalés, non traités) : matchmaking/lobby,
auth forte, hébergeur *listen-server*, carte paramétrable, conteneurisation.

---

## 2. État des lieux (ce qui existe déjà)

| Élément | État constaté |
|---|---|
| **Preset d'export** | `export_presets.cfg` contient **déjà** un preset `Linux`, `platform="Linux"`, `dedicated_server=true`, `binary_format/architecture="x86_64"`, `script_export_mode=2`. `ssh_remote_deploy/enabled=true` avec **placeholder** `host="user@host_ip"`, `run_script` (unzip + exécute) et `cleanup_script` (pkill + rm) déjà rédigés. `export_path=""` (non défini). `customized_files={"res://": "strip"}`. |
| **Scène d'entrée** | `application/run/main_scene = ""` (**vide**). Tout se lance par F6 aujourd'hui. Un build exporté **exige** une scène d'entrée. |
| **Autoloads (globaux)** | `ECS`, `_MCPGameBridge` (= `res://addons/agent_tools/runtime/game_bridge.gd`), `GUIDE`, `ClientGateway`. Tous chargés **quelle que soit la scène**, donc aussi par `server_main`. |
| **Bootstrap serveur** | `server_main.gd` (`extends Node2D`) : World + `AuthoritativeSequencer` (groupes LOGIC seuls), `NetworkServer`, `ServerReplication`, `RelationReplication`, roster 2 factions, 1 unité/faction. `Engine.max_fps = physics_ticks_per_second`. Pas de Camera2D, n'utilise pas `GUIDE`. Construit une `TileMapLayer` 20×15 plate. |
| **Bootstrap client** | `client_main.gd` (`extends Node2D`) : `RemoteSequencer` (rendu seul), `InputManager`/`EventRouter` (via `GUIDE`), `Camera2D`, fog `Shroud`, `ClientGateway.connect_networked`. |
| **Transport** | `NetworkServer.start(port=1984, bind_address="127.0.0.1", max_peers=32, channels=2)`. **Un seul socket UDP**, 2 **canaux** eNet (reliable=0 / unreliable=1). `peer_id` u8 alloué maison (1..255). |
| **Handshake** | `HELLO` porte `protocol_version` ; le serveur **rejette** un `HELLO` dont la version ≠ `NetPacket.PROTOCOL_VERSION` (=1). `WELCOME` renvoie peer_id + `SESSION_ID`. |
| **Décodage** | Borné côté serveur (HELLO/INTENT/ACK rejetés proprement si malformés). |
| **Héritage debug `§9(e)`** | `project.godot` : `network/limits/debugger/max_queued_messages = 16384` (relevé pendant l'investigation lag ; n'a **pas** résolu le lag). `VERBOSE_REPL=false` dans `server_replication.gd`. |

### Constats bloquants pour un déploiement distant

- **B1 — `bind_address` = loopback.** `server_main.gd` appelle `_server.start(PORT)`
  **sans** second argument → le serveur **n'écoute que sur `127.0.0.1`** :
  injoignable depuis une autre machine. Doit binder `0.0.0.0` (ou l'IP publique).
- **B2 — `HOST` client hardcodé `127.0.0.1`.** `client_main.gd const HOST` → le
  client ne sait viser qu'un serveur local.
- **B3 — Pas de scène d'entrée.** `main_scene=""` ⇒ un binaire exporté ne sait
  pas quoi lancer.
- **B4 — `_MCPGameBridge` n'est pas neutralisé hors éditeur** (cf. §3.4). Il ne se
  désactive **que** sur `Engine.is_editor_hint()`, faux en build exporté.

---

## 3. Axe 1 — Build headless exporté & séparation client/serveur

### 3.0 Validation empirique des overrides par feature (2026-06-30) — DÉCISIF

Avant d'engager du code, le point « le moins certain » (désactiver un autoload côté
serveur via un override de feature tag) a été **testé** sur Godot **4.6.2.stable**
(projet jetable + **vrai export `dedicated_server` Windows**). Résultats :

- **La section `[autoload]` n'accepte PAS les overrides par feature tag.** Une clé
  `Nom.feature` n'est **pas** lue comme un override de `Nom` : Godot la traite comme
  un **autoload distinct**. Preuve : avec `TestBridge.windows="*res://alt.gd"`,
  `ROOT_CHILDREN` contient **`TestBridge` ET `TestBridge_windows`** (deux nodes).
- **Override à chaîne vide = pire des deux mondes.** `TestBridge.dedicated_server=""`
  ⇒ l'autoload de base **reste actif** (`HAS_BRIDGE=true`) **et** chaque boot crache
  `ERROR: Failed to instantiate an autoload, can't load from path: .`. Reproduit à
  l'**identique dans un binaire `dedicated_server` réellement exporté**.
- **Même les overrides de setting *classiques* écrits à la main ne fusionnent pas au
  runtime** en 4.6.2 (`config/name.windows="…"` n'a pas écrasé la valeur de base).

> **Leçon transverse** : ne pas se fier aux overrides de project setting par feature
> tag **écrits à la main** dans `project.godot`. Préférer le **check runtime
> `OS.has_feature("dedicated_server")`** — *prouvé fiable* dans le même test — pour
> toute bascule serveur/client. Ceci révise **D3** (§3.3) et **D4** (§3.4).

### 3.1 Mode headless

Un serveur dédié ne rend rien. Deux leviers complémentaires :

- **`--headless`** à l'exécution : pas de fenêtre, driver vidéo « dummy », pas de
  GPU requis. Indispensable sur une VM sans display.
- **`dedicated_server=true`** (déjà dans le preset) : active la *feature tag*
  `dedicated_server`, exploitable au **runtime** via `OS.has_feature` (§3.3) et pour
  l'éviction de ressources visuelles à l'export.

Le serveur cappe déjà sa boucle idle (`Engine.max_fps = physics_ticks_per_second`)
et n'instancie **aucun** groupe RENDER (l'`AuthoritativeSequencer` ne tique que les
LOGIC_GROUPS). Le modèle `§A.6` (sim fil-de-l'eau 60 Hz + egress 10 Hz par
accumulateur) est donc déjà aligné headless. **Rien à dériver côté cadence.**

> *Réserve à vérifier au build* : `run_script` du preset force `export DISPLAY=:0`
> — pensé pour une cible avec serveur X. Pour du vrai headless (VM sans X), retirer
> ce `DISPLAY` et passer `--headless` dans `{cmd_args}`.

### 3.2 Séparation client/serveur — deux presets

Aujourd'hui un seul preset (`Linux` dédié). Recommandation : **deux presets
distincts**, car les surfaces incluses diffèrent.

| Preset | Plateforme | `dedicated_server` | Scène d'entrée | Addons inclus |
|---|---|---|---|---|
| **Serveur dédié** (existant, à compléter) | Linux x86_64 | `true` | chooser → `server_main.tscn` | **ni `agent_tools`, ni `guide`** (§3.4 R1) |
| **Client** (à créer) | Windows/Linux desktop | `false` | chooser → `client_main.tscn` | `guide` requis ; `agent_tools` optionnel |

La séparation est le point d'extension naturel d'une future scène `game_main`
(solo/hébergeur) — non traité ici.

### 3.3 Choisir la scène d'entrée (B3) — **D3 = Bootstrap chooser (révisé §3.0)**

Un projet n'a qu'un `application/run/main_scene`, mais deux binaires (serveur,
client) veulent deux scènes.

- **Bootstrap *chooser* → RETENUE (révision post-§3.0).** `main_scene` pointe une
  scène/`main.gd` unique qui, au `_ready`, branche sur le **runtime**
  `OS.has_feature("dedicated_server")` pour charger `server_main.tscn` ou
  `client_main.tscn` (`change_scene_to_file`). C'est le mécanisme **prouvé fiable**
  (§3.0) ; il lit aussi `NetConfig` (§6) avant de charger. Coût : une indirection +
  un petit `main.gd`. (C'était l'« Option B » initiale, désormais préférée.)
- **Override `main_scene.dedicated_server` (ex-Option A) → ÉCARTÉE.** Non testée
  directement sur `main_scene`, mais §3.0 a montré que les overrides de feature
  écrits à la main ne fusionnent pas de façon fiable en 4.6.2 → trop risqué pour le
  point d'entrée. (Si un jour confirmé fonctionnel **via l'UI ProjectSettings** — pas
  à la main — peut redevenir candidat.)
- **Édition manuelle du preset par export** : fragile, écartée.

### 3.4 Neutraliser `_MCPGameBridge` et `GUIDE` côté serveur (B4) — **D4 = repli (Option A INVALIDÉE §3.0)**

`game_bridge.gd` ne s'auto-désactive **que** sur `Engine.is_editor_hint()` (faux
en export). En build serveur exporté, il **s'initialise** : `Timer` 20 Hz + un
`OS.add_logger` qui tente d'écrire `res://.godot/agent_tools/bridge/logs.json`
(read-only en export → échoue silencieusement). **Pas de crash**, mais coût résiduel
et, surtout, **il fausserait le test `§9(e)`** (on veut un serveur SANS bridge pour
isoler la cause). `GUIDE` est inutile au serveur (aucun input).

Contrainte : **fichiers d'addon non modifiables** (garde-fou onboarding §4) — pas de
patch du guard du bridge.

> **⚠ Option A (override autoload par feature) INVALIDÉE par §3.0.** Poser
> `autoload/_MCPGameBridge.dedicated_server=""` **ne désactive pas** l'autoload : il
> reste actif **et** provoque une erreur de boot. À NE PAS faire.

Replis (par préférence ; **chacun à valider empiriquement** — leçon §3.0) :

- **R1 (recommandé) — exclure le plugin + l'entrée autoload via un état projet dédié
  au build serveur.** Le plugin éditeur `agent_tools` **gère lui-même** son autoload
  (`add/remove_autoload_singleton` sur `_enter_tree`/`_exit_tree`). Un export serveur
  produit depuis un état où **`agent_tools` (et `guide`) sont désactivés** dans
  `[editor_plugins]` n'aura **pas** l'entrée autoload, et les dossiers addon sont
  exclus (`exclude_filter`). En CI : copier le projet, retirer les autoloads
  `_MCPGameBridge`/`GUIDE` + désactiver les deux plugins, puis exporter. Déterministe,
  découplé du dev. *À valider : comportement de l'export CLI vis-à-vis des plugins
  éditeur (ils peuvent se recharger pendant l'export).*
- **R2 (déblocage court terme) — ne rien faire de spécial.** Le bridge se charge mais
  **ne crashe pas** (il n'a pas de chemin vide). Le serveur exporté fonctionne ; coût
  = `Timer` 20 Hz + écritures `res://` ratées. Acceptable pour un **premier** serveur
  exporté, mais **invalide l'isolation `§9(e)`** (cf. T3, §7).
- **R3 — guard upstream.** Proposer à l'addon `if not OS.has_feature("editor"): return`
  dans `game_bridge._ready`. Meilleure solution de fond, hors de notre contrôle court
  terme.

> Garder le bridge **dans le client** (utile aux screenshots/logs agent en dev).

### 3.5 Assets chargés côté serveur

Le serveur `preload` le tileset, `e_warrior.tscn`, les catalogues. En headless, les
display children des prefabs s'instancient sans rendu (coût mémoire, pas GPU). Seam
documenté **non engagé** : entités serveur *display-less*. Pas un blocant.

---

## 4. Axe 2 — Topologie & réseau

- **Ports.** Un **seul port UDP** (défaut 1984), deux **canaux** eNet sur le même
  socket — pas de second port à ouvrir. Firewall : autoriser **UDP entrant** sur le
  port choisi. NAT : redirection de port (ou IP publique directe / bind sur l'IP de
  l'interface).
- **Bind (B1).** Le serveur doit `start(port, "0.0.0.0", max_peers)` pour écouter sur
  toutes les interfaces (ou l'IP publique). Aujourd'hui hardcodé loopback → à
  paramétrer (§6).
- **Adresse publique côté client (B2).** `HOST` doit devenir un paramètre (§6) ; le
  client résout `IP:port` du serveur dédié.
- **Versionnage / compat.** Le handshake `HELLO` gate déjà `protocol_version`. C'est
  le **bon garde-fou réseau** : un client de version incompatible est **refusé
  proprement** (pas de corruption). → voir §5.2 pour la discipline de bump.
- **Auth / sécurité.** v1 = **ouvert** : quiconque atteint le port et envoie un
  `HELLO` valide obtient un slot (roster plein → refus). Décodage déjà borné (anti
  paquet hostile). Seam auth (token/clé partagée dans `HELLO`, allowlist d'IP, rate
  limit des connexions) : **non engagé**, mais le `HELLO` est le point d'insertion.
- **Montée en charge.** `max_peers=32` (cap connexions) vs `ROSTER` 2 slots (cap
  factions jouables). Pour un dédié multi-parties il faudra dissocier *connexions* et
  *sièges de faction*. L'interest management (`NET_FOG_OF_WAR`) borne déjà le volume
  snapshot par-peer. Dimensionner `max_peers` selon la cible ; mesurer le coût egress
  (déjà instrumenté, cf. `§9(e)` : tick/interest/poll < 50 ms en localhost).

---

## 5. Axe 3 — Cycle de vie & ops

### 5.1 Lancement

- **Dev / itération** : le `ssh_remote_deploy` du preset (déjà rédigé) pousse, dézippe
  et exécute via SSH depuis l'éditeur — pratique pour boucler vite. Renseigner `host`,
  `port`, et corriger `DISPLAY`/`--headless` (§3.1).
- **Prod** : **service `systemd`** exécutant le binaire `--headless` + args (§6),
  `Restart=on-failure`, `WorkingDirectory` dédié, user non-root. (Équivalent Windows :
  service / tâche planifiée — la machine cible décidera.)

### 5.2 Redémarrage & gotcha format wire (`§9(c)`) — **règle ops critique**

> *« Après tout changement de format wire, redémarrer le serveur ET les clients
> ensemble. Un serveur périmé vs clients neufs = corruption silencieuse, pas une
> erreur. »* (`NET_SPECS_REVIEW §9(c)`, `[[net-protocol-format-restart-gotcha]]`.)

Le déploiement distant **aggrave** ce risque : serveur et clients vivent sur des
machines/cycles de release différents. Deux mesures recommandées :

1. **Discipline de bump `PROTOCOL_VERSION`** : **incrémenter `NetPacket.PROTOCOL_VERSION`
   à chaque modification de format** (snapshot, intent, spawn, relations). Aujourd'hui
   les évolutions v2 du snapshot (lots 3–4) n'ont **pas** bumpé la version (toujours 1)
   → la corruption silencieuse intra-version reste possible. Bumper transforme un
   mismatch en **refus propre au HELLO** (déjà câblé) au lieu d'un décalage d'octets.
2. **Déploiement atomique** : versionner le build (serveur + client issus du **même
   commit/tag**), et au déploiement, refuser un client dont la version ≠ serveur (le
   gate `HELLO` le fait si la version est bumpée).

### 5.3 Logs & supervision

- **Logs** : en export, le `BridgeLogger` écrit dans `res://` (read-only) → échoue ;
  les `print()` partent quand même sur **stdout/stderr** (logger par défaut) →
  rediriger vers `journald`/fichier. Garder `VERBOSE_REPL=false` en prod.
- **Healthcheck** : port UDP ouvert + heartbeat log périodique (nb peers, tick time).
  Le tick est déjà instrumenté (`§9(e)`).
- **Métriques** : frame/tick time serveur, nb peers, volume egress/peer. Réutiliser
  l'instrumentation existante.

### 5.4 Pipeline de déploiement (CI)

```
export headless en ligne de commande
  godot --headless --export-release "Linux" <export_path>
→ upload (scp/rsync) vers la machine dédiée
→ restart du service (systemctl restart tiny-warriors-server)
```

Le preset a déjà `script_export_mode=2` et un `ssh_remote_deploy` ; pour la CI,
préférer l'export **CLI** + un déploiement explicite (le remote-deploy éditeur reste
pour le dev). Définir `export_path` dans le preset (vide aujourd'hui). Si repli **R1**
(§3.4) retenu, c'est ici que vit la transformation du projet (strip autoloads +
désactivation plugins) avant l'export serveur.

---

## 6. Axe 5 — Configuration sans hardcode & modes — **D6 = CLI > env > défauts (validé)**

État : `HOST`, `PORT`, `MAP_W/H`, `SESSION_ID`, `ROSTER` sont des `const` codés des
**deux** côtés. Pour un dédié, host/port/bind doivent être **externes**.

**Source de configuration retenue (priorité décroissante) :**

1. **Arguments CLI utilisateur** : `OS.get_cmdline_user_args()` (tout ce qui suit
   `--`). Ex. serveur : `binaire --headless -- --bind 0.0.0.0 --port 1984` ; client :
   `binaire -- --host 203.0.113.7 --port 1984`.
2. **Variables d'environnement** (`OS.get_environment("TW_PORT")`…) — pratique en
   service/conteneur.
3. **Défauts** (les const actuelles) pour le développement local.

**Surface proposée** : un petit `res://net/net_config.gd` (`RefCounted` ou autoload
léger, **hors `addons/`**) parsant args+env, exposant `bind/host/port/headless`.
`server_main` et `client_main` lisent `NetConfig` au lieu de leurs const ; le chooser
`main.gd` (D3) peut aussi forcer le mode via un flag CLI (`-- --role server`) en
complément du feature tag.

**Trois modes à garder distincts** (le wire ne change pas, seul le bootstrap diffère) :

| Mode | Bootstrap | Transport |
|---|---|---|
| **Solo (loopback)** | `LocalSequencer` + `ClientGateway.connect_loopback` | aucun (en mémoire) — *existant* |
| **Hébergeur (listen-server)** | 1 process = serveur autoritaire + client local | eNet, bind local — *seam, non implémenté* |
| **Dédié** | `server_main` headless, **aucun** client local | eNet, bind `0.0.0.0` — *cible de ce doc* |

> **Couplage carte à signaler** : client et serveur génèrent aujourd'hui la **même**
> grille plate 20×15 par code (« cartes identiques garanties »). Toute carte
> paramétrable devra rester **déterministe et partagée** des deux côtés (sinon
> désync pathfinding/positions). Paramétrage de carte = **backlog hors scope**.

---

## 7. Axe 4 — Protocole de test décisif du lag `§9(e)`

Rappel `§9(e)` : stop-go ~1–1,6 s périodique, **uniquement en networked lancé depuis
l'éditeur**, sur le process **serveur**. Écarté : le code des lots (paquets sains,
sections serveur < 50 ms) ; **solo fluide**. `max_queued_messages` porté 2048→16384
→ l'**erreur** de débordement `EngineDebugger` a disparu **mais le lag persiste**.
Suspects environnementaux : `EngineDebugger` + `_MCPGameBridge` + 2 éditeurs ouverts.
**Test décisif jamais fait** : exécuter le serveur **exporté hors éditeur**.

Ce déploiement **est** ce test. Protocole proposé (matrice) :

| Cas | Serveur | Clients | Ce qu'on isole |
|---|---|---|---|
| **T0 (baseline)** | éditeur (F6) | 2× éditeur | reproduit le lag actuel |
| **T1** | **exporté headless** (sans `agent_tools`, §3.4 R1) | 2× éditeur | retrait `EngineDebugger`+bridge **serveur** |
| **T2** | exporté headless | 2× **exporté** | retrait éditeur de bout en bout |
| **T3 (contrôle bridge)** | exporté **avec** `agent_tools` inclus (R2) | 2× exporté | isole `_MCPGameBridge` seul vs `EngineDebugger` |

> Note : « sans `agent_tools` » (T1/T2) suppose le repli **R1** opérationnel ; à
> défaut, T3 (bridge inclus, **R2**) reste exécutable immédiatement et isole déjà
> l'`EngineDebugger`.

**Variables à contrôler** : présence d'`EngineDebugger` (absent en export sans
`--remote-debug`), présence de `_MCPGameBridge` (piloté par l'inclusion de l'addon,
§3.4 → d'où l'intérêt de T3), nombre d'éditeurs ouverts (fermer pour T2).

**Mesure** : réutiliser l'instrumentation existante (tick_logic / interest+broadcast /
poll ENet) + journaliser le **frame time** serveur ; observer le stop-go visuel côté
clients. Lancer chaque cas ≥ 60 s.

**Critères de conclusion :**

- **T1/T2 fluides** alors que **T0 lague** ⇒ cause **environnementale (éditeur)
  confirmée** → clore `§9(e)` côté code ; documenter « ne pas profiler le réseau
  depuis l'éditeur ».
- **T2 lague encore** ⇒ cause **code/réseau** → rouvrir l'analyse (boucle
  `connection.service()`, volume egress, ENet) ; le déploiement n'aura pas suffi.
- **T1 fluide mais T3 lague** ⇒ le coupable est `_MCPGameBridge` (et non
  `EngineDebugger`) → conforter §3.4 (exclusion systématique côté serveur, R1).

---

## 8. Options & décisions recommandées (synthèse)

| # | Sujet | Décision | Statut |
|---|---|---|---|
| D1 | Mode headless | `--headless` + `dedicated_server=true` ; corriger `DISPLAY` du run_script | reco |
| D2 | Presets | **Deux** presets (serveur dédié / client) | reco |
| D3 | Scène d'entrée | **Bootstrap chooser** (`OS.has_feature("dedicated_server")`) — override de feature écarté | **révisé** (§3.0) |
| D4 | `_MCPGameBridge`/`GUIDE` serveur | Option A (override autoload) **INVALIDÉE** → repli **R1** (état projet serveur sans plugins), **R2** pour déblocage, **R3** upstream | **révisé** (§3.0) |
| D5 | Bind | `0.0.0.0` (ou IP publique) via config — corrige **B1** | reco |
| D6 | Config | **CLI args > env > défauts** (`NetConfig`) — corrige **B1/B2** | **validé** |
| D7 | Compat wire | **Bumper `PROTOCOL_VERSION` à chaque changement de format** + déploiement atomique serveur+client | reco |
| D8 | Auth v1 | Ouvert + décodage borné ; seam token/allowlist dans `HELLO` (non engagé) | reco |
| D9 | Lag `§9(e)` | Trancher via la matrice T0–T3 (§7) ; serveur de test **sans** `agent_tools` | reco |

---

## 9. Surfaces de code impactées (sans patcher)

- `export_presets.cfg` — compléter le preset serveur (`exclude_filter` addons,
  `export_path`, `DISPLAY`/`--headless`) ; **créer** le preset client.
- `project.godot` — `main_scene` → scène chooser (D3) ; **pas** d'override autoload
  par feature (invalidé §3.0) ; pour le build serveur, **état projet dédié** sans les
  autoloads `_MCPGameBridge`/`GUIDE` et sans les plugins `agent_tools`/`guide` (R1) ;
  reconsidérer `max_queued_messages=16384` (héritage debug, inutile hors éditeur).
- `res://net/main.gd` (+ scène) — **nouveau** : chooser `OS.has_feature` →
  `server_main`/`client_main` (D3).
- `res://net/server_main.gd` — bind paramétré (B1) ; lecture `NetConfig` au lieu des
  const.
- `res://net/client_main.gd` — `HOST`/`PORT` via `NetConfig` (B2).
- `res://net/net_config.gd` — **nouveau** (parse CLI/env). Hors `addons/`.
- `res://net/net_packet.gd` — **process**, pas patch : politique de bump
  `PROTOCOL_VERSION` (D7).
- `res://addons/agent_tools/` — **NON modifiable** : traité par exclusion d'export +
  désactivation de plugin (D4 R1), jamais par patch.
- Ops (hors repo) : unité `systemd`, script CI de transform-projet (R1) +
  export+upload+restart.

> Rappel garde-fou : toute édition `.tscn`/`.tres` (presets de scène, câblage) via
> MCP `scene_*`/`resource_*` ; `project.godot` via `project_set_setting` /
> `autoload_*`. `export_presets.cfg` est un `.cfg` éditable en texte (hors `res://`
> indexé scène/resource), mais à manipuler avec soin (format Godot).

---

## 10. Critères d'acceptation testables

**Build & séparation**
1. Le binaire serveur exporté **démarre en `--headless`** sans display, log
   `[NetworkServer] démarré sur 0.0.0.0:<port>`, et **n'instancie aucun groupe
   RENDER** (aucune fenêtre, aucune Camera2D).
2. Dans le build serveur (repli R1), **ni `_MCPGameBridge` ni `GUIDE`** ne sont actifs
   et **aucune erreur `Failed to instantiate an autoload`** au boot (vérifiable :
   aucun `Timer` du bridge, aucun fichier tenté sous `.godot/agent_tools/bridge/`, pas
   de mapping context GUIDE).
3. Le binaire client exporté lance `client_main` (via le chooser) et garde `GUIDE`
   fonctionnel (inputs OK).

**Réseau distant**
4. Un client **sur une autre machine** se connecte au serveur dédié via son
   **IP publique:port** (handshake `HELLO`/`WELCOME`, peer_id assigné) — prouve que
   le bind n'est plus loopback (**B1**) et que `HOST`/port sont configurables (**B2**).
5. Le round-trip M2 (ordre client → mouvement répliqué) fonctionne **à travers le
   réseau réel** (latence non nulle), identité en aller-retour sans `instance_id`.
6. Un firewall n'autorisant que l'UDP du port choisi suffit (aucun autre port requis).

**Config & compat**
7. host/port/bind se règlent **sans recompiler** (CLI args `--` et/ou env), défauts
   conservés en local.
8. Un client de `PROTOCOL_VERSION` différente est **refusé au HELLO** (pas de crash,
   pas de corruption) — et la politique D7 garantit un bump à chaque changement wire.

**Ops**
9. Le serveur tourne en **service** (redémarre sur crash) ; ses logs partent sur
   stdout/journald (pas de tentative d'écriture `res://`).
10. Procédure de déploiement reproductible : (R1 transform-projet →) export CLI →
    upload → restart, serveur et client issus du **même tag**.

**Investigation lag `§9(e)`**
11. La matrice T0–T3 (§7) est exécutée ≥ 60 s/cas, frame time serveur journalisé, et
    aboutit à une **conclusion tranchée** (environnement éditeur **ou** code) consignée
    dans `NET_SPECS_REVIEW §9(e)` (statut passé de « EN COURS » à résolu/ré-ouvert).

---

## 11. Risques / points à vérifier

- **Override d'autoload par feature (D4 Option A)** : **RÉSOLU — invalidé** par test
  empirique (§3.0). Repli **R1** retenu, **lui-même à valider** (comportement des
  plugins éditeur lors de l'export CLI). **R2** disponible immédiatement (bridge inclus,
  non bloquant) si R1 traîne.
- **Overrides de setting par feature écrits à la main** : **non fiables** en 4.6.2
  (§3.0) → toute bascule serveur/client passe par `OS.has_feature` **runtime**, pas
  par `project.godot`. Vaut aussi pour D3.
- **Sémantique `customized_files={"res://":"strip"}`** du preset existant : vérifier
  ce qui est réellement embarqué/strippé avant de se fier au build.
- **`run_script` `DISPLAY=:0`** : incompatible avec une VM sans X → headless explicite.
- **`max_peers` vs roster** : dissocier connexions et sièges de faction avant tout
  usage multi-parties.
- **Couplage carte déterministe** client/serveur : ne pas introduire de génération
  divergente.
