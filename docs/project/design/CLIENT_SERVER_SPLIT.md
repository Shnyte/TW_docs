# Migration — séparation client / serveur en projets dédiés

> **Statut : PROPOSITION DE MIGRATION (non engagée).** Rédigé en rôle *Architecte*.
> **Aucun code déplacé** : inventaire, mécanisme de partage, layout cible, étapes
> incrémentales, critères d'acceptation, risques.
>
> **Décision actée (utilisateur, 2026-06-30)** : scinder le code serveur dans son
> **propre projet Godot**, pour que le serveur soit **démuni des addons inutiles**
> (au premier chef `GUIDE`, et tout le code client). Companion de
> [SERVER_DEPLOYMENT.md](SERVER_DEPLOYMENT.md) — qu'il **simplifie** (voir §9).
>
> **Mécanisme de partage tranché (2026-06-30)** : **sous-module git** (l'utilisateur
> écarte le Developer Mode Windows requis par les symlinks). Layout 2 dépôts +
> workflow GitHub Desktop : voir §5. **Procédure d'extraction depuis `master` : §8b.**
>
> **Nommage** : le dépôt/sous-module commun est **`common`** (et non `shared`, pour
> éviter la collision avec le dossier `res://shared/` existant, qui devient
> `res://common/shared/`). Dans ce doc, `tw-shared` désigne ce dépôt `common`.

---

## 1. Le gain réel — et ce que ça ne résout PAS

**Ce que la séparation apporte proprement :**
- Le projet **serveur n'installe pas** `addons/guide` → l'autoload `GUIDE` n'existe
  pas, aucun input, aucune dépendance UI. Idem pour **tout le code client**
  (`ClientGateway`, rendu, fog, placement…). C'est l'objectif « démuni des addons
  inutiles », atteint **structurellement** (pas par exclusion d'export bricolée).
- Chaque projet a sa **propre `main_scene`** → **plus besoin du bootstrap chooser**
  (D3 de SERVER_DEPLOYMENT devient sans objet) ni d'aucun override de feature.
- Le projet serveur n'a plus que l'autoload `ECS` (+ `agent_tools` en dev, cf.
  ci-dessous). Surface minimale, démarrage propre.

**Ce que ça ne résout PAS (à assumer) :**
- **`agent_tools` reste voulu en dev** sur le projet serveur aussi (sinon plus
  d'outillage MCP pour piloter/inspecter le serveur depuis l'éditeur). Donc le projet
  serveur **installe `agent_tools` en dev**, et son **export** retombe sur le même
  traitement qu'avant : bridge **inerte** en export (R2, erreur cosmétique
  `res://.godot`) ou exclusion (R1). La séparation **n'élimine pas** ce point — elle
  l'isole. C'est cohérent : `agent_tools` est **utile** (dev), `GUIDE` est **inutile**
  (serveur) → seul l'inutile disparaît.

> En clair : le split règle `GUIDE` + tout le client « pour de bon » ; `agent_tools`
> reste un addon de dev présent dans les deux projets, neutre à l'export.

---

## 2. Le vrai défi : le code partagé

Le serveur **rejoue la quasi-totalité de la simulation**. Concrètement, la part
**commune** des deux projets, c'est ~la majorité du dépôt : ECS (composants,
systèmes, observers, relations), couche **wire** réseau, modèle spatial, helpers,
catalogues, prefabs d'entités, Intents. Seuls les **bootstraps** et quelques modules
sont exclusifs.

> **Règle absolue** (sinon la migration est un piège) :
> le code partagé doit rester une **source de vérité unique** — symlink, sous-module,
> jamais une **copie**. Deux copies de `net/` ou `ecs/` = réintroduction permanente
> de la gotcha **§9(c)** (format wire serveur ≠ client → **corruption silencieuse**),
> de façon insidieuse et non détectée.

---

## 3. Inventaire — partagé / client-only / serveur-only / dev-only

Établi sur la structure réelle du dépôt (2026-06-30).

### 3.1 PARTAGÉ (source unique, vu par les deux projets)

| Zone | Contenu | Pourquoi partagé |
|---|---|---|
| `ecs/components/` (46) | Définitions de composants | Serveur écrit, client porte l'état répliqué |
| `ecs/systems/` (tous) | Systèmes logiques **et** rendu | `default_systems.tscn` les référence tous (knot #1, §6) |
| `ecs/observers/` (7), `ecs/relations/` (3) | Observers, relations GECS | Sim partagée |
| `ecs/default_systems.gd/.tscn` | Orchestrateur + ordre de tick | Les deux instancient un **sous-ensemble** |
| `ecs/entities/` (`e_*.tscn`) | Prefabs d'entités | Serveur spawne / client réplique (knot #2, §6) |
| **net wire** : `net/net_packet.gd`, `net_reader.gd`, `net_writer.gd`, `net_handle_registry.gd`, `relation_wire_catalog.gd`, `net/packets/*` | Encodage/décodage des paquets | **Format wire — must match bit-à-bit** |
| `map/` (sauf `fog_manager.gd`) | `map_manager*`, `pathfinder_graph`, `default_tileset`, `worlds` | Carte déterministe identique |
| `shared/` | `constants`, `ecs_helpers`, `node_query`, `anim_resolver`, `timer_*`, `faction_color`, `resource_kind`, `spawn_context`, `unit_factory`, `detection_rule`, `behavior`, `display_state`, `rels`, `unit_build_result` | Utilitaires de sim |
| `recipes/` | `building_catalog`, `unit_catalog`, `*_recipe` | Serveur build/spawn ; client catalogue/intents |
| `client/intent/` (→ à **renommer** `shared/intent/`) | `Intent` + sous-classes | **Sérialisées sur le wire** — nécessaires des deux côtés |
| `sequencer/sequencer_translate.gd` | Traduction Intent→ECS | Utilisé par `Authoritative` **et** `Local` |
| `addons/gecs/` | Framework ECS (autoload `ECS`) | Tiers ; requis des deux côtés (cf. §7 — addons ≠ shared/) |

### 3.2 CLIENT-ONLY

- `net/client_main.{gd,tscn}`, `net/network_client.gd`
- `client/` **sauf `intent/`** : `client_gateway`, `client_relation_applier`,
  `placement/`, `recruit/`, `spawn/`, `local_action/`
- `sequencer/remote_sequencer.gd`, `sequencer/local_sequencer.gd` *(solo = bootstrap
  côté client)*
- `input/` (`event_router`, `input_manager`, `guide/`) + `addons/guide/` (autoload `GUIDE`)
- `rendering/` (scènes display) — **mais tirées par les prefabs** (knot #2)
- `map/fog_manager.gd`, `ecs/systems/s_fog.gd`
- Autoloads : `GUIDE`, `ClientGateway`

### 3.3 SERVER-ONLY

- `net/server_main.{gd,tscn}`, `net/network_server.gd`, `net/server_replication.gd`,
  `net/relation_replication.gd`
- `sequencer/authoritative_sequencer.gd`
- Autoload : **`ECS` seul**

### 3.4 DEV-ONLY (les deux projets, jamais en build expédié)

- `addons/agent_tools/` (autoload `_MCPGameBridge`) — présent en dev dans **client ET
  serveur** (outillage MCP) ; export = R2 inerte / R1 exclu (cf. SERVER_DEPLOYMENT §3.4).

---

## 4. Layout cible — **3 dépôts indépendants**

Le mécanisme retenu (§5 = sous-module git) impose que le code commun soit **physiquement
présent sous le `res://` de chaque projet** (pas de symlink). **3 dépôts GitHub**, chacun
son dossier ; `client` et `server` sont des **projets Godot autonomes** qui embarquent
`common` comme **sous-module** :

```
common               (DÉPÔT — bibliothèque de code partagé, §3.1 — SANS ADDONS, cf. §6-6)
  ecs/  net/(wire+packets)  map/(sauf fog)  shared/  recipes/  intent/
  entities/  default_systems.*  sequencer_translate.gd
  (⚠ PAS de project.godot utile / PAS ouvrable seul — édité via client/server, cf. §6-6)

client               (DÉPÔT — projet Godot CLIENT)
  project.godot   (autoloads: ECS, GUIDE, ClientGateway ; +agent_tools dev)
  addons/{gecs, guide, agent_tools(dev)}
  common/   ← SOUS-MODULE → dépôt common        (= res://common)
  client_main, network_client, gateway, input, rendering, fog, remote/local sequencer

server               (DÉPÔT — projet Godot SERVEUR)
  project.godot   (autoload: ECS ; +agent_tools dev)
  addons/{gecs, agent_tools(dev)}   ← PAS de guide
  common/   ← SOUS-MODULE → dépôt common        (= res://common)
  server_main, network_server, replication, authoritative_sequencer
```

Le **même** dépôt `common` est monté comme sous-module dans **client** ET **server**
(`res://common`). Mettre à jour le commun = bumper le pointeur des **deux** côtés (garde-fou
§9(c) : on ne peut pas oublier un côté sans que le bump soit visible). Les **coquilles**
sont **minces** ; `common` est **gros** — forme attendue d'un MP autoritaire.

> **Modèle A tranché (2026-06-30)** : `common` = **code pur, sans addons**, **non ouvrable
> seul** (ses scripts `extends Component/System` ont besoin de `gecs`, qui vit dans la
> coquille hôte). On l'édite **à travers** le projet client ou serveur (`res://common/…`,
> MCP compris) ou via GitHub Desktop. Voir la contrainte §6-6.

---

## 5. Mécanisme de partage — **SOUS-MODULE GIT (tranché)**

**Décision (2026-06-30)** : **sous-module git**. Le symlink (sinon le plus fluide) est
**écarté** car il exige le **Developer Mode Windows** (`mklink` / `core.symlinks`), que
l'utilisateur ne souhaite pas activer. La copie est exclue (dérive). Le sous-module n'a
aucune dépendance symlink, et son « bump-des-deux-côtés » **est** le garde-fou §9(c).

### 5.1 Concept (1 phrase)

Un sous-module = un **pointeur figé** : chaque coquille (client/server) enregistre **un
commit précis** de `tw-shared`. Modifier le commun = (1) committer dans `tw-shared`,
(2) **bumper le pointeur** dans les coquilles.

### 5.2 Réalité GitHub Desktop (à connaître)

GitHub Desktop gère les sous-modules **partiellement** :
- ✅ **clone** récursif (sous-modules inclus), **affiche** le bump de pointeur comme une
  modif du superprojet et te laisse le **committer/pusher** ;
- ✅ tu peux **ajouter `tw-shared` comme dépôt séparé** dans Desktop et y committer/pusher
  tes changements de code commun normalement ;
- ❌ **pas d'UI** pour `git submodule add` (création) ni pour « passer le pointeur au
  dernier commit » (`update --remote` / `pull` dans le sous-module).

→ Ces 2 opérations passent par la **ligne de commande**, atteignable depuis Desktop via
**Repository → Open in Command Prompt** (ou Git Bash). Usage CLI **ponctuel**, pas
quotidien.

### 5.3 Mise en place (une fois, CLI)

```bash
# 1) Créer le dépôt partagé à partir du code commun extrait
#    (pousser tw-shared sur GitHub d'abord, via GitHub Desktop : Add > Create/Publish)

# 2) Dans la coquille client, ajouter le sous-module :
cd <…>/tiny_warriors/client
git submodule add <url-tw-shared> shared

# 3) Idem côté serveur :
cd <…>/tiny_warriors/server
git submodule add <url-tw-shared> shared

# 4) Committer/pusher le superprojet (les 2 .gitmodules + pointeurs)
#    → via GitHub Desktop (il voit les changements)
```

### 5.4 Workflow quotidien (surtout GitHub Desktop)

1. **Éditer le code commun** : ouvre `tw-shared` dans GitHub Desktop (Add Local Repository
   → pointe sur `client/shared`), édite, **commit + push** (tout en Desktop).
2. **Bumper le client** : le superprojet GitHub Desktop affiche `client/shared` modifié →
   **commit + push** ce bump.
3. **Propager au serveur** : `server/shared` doit récupérer le nouveau commit commun. En
   CLI (*Open in Command Prompt* sur le superprojet) :
   ```bash
   cd server/shared && git pull origin main && cd ../..
   ```
   puis **commit + push** le bump de `server/shared` dans GitHub Desktop.
4. **Lancer** : les deux coquilles voient maintenant le même commit commun.

> **Allègement dev local** : tant qu'on n'est pas en release, on peut garder `client/shared`
> et `server/shared` sur la **même branche** et faire un simple `git pull` dans chacun
> avant une session (le « pin » strict d'un commit ne devient critique qu'en release/CI,
> où il garantit serveur+client issus du **même** commun).

### 5.5 Note Godot — addons hors sous-module commun

`res://addons/` est **spécial** (plugins, `class_name` d'addon). Le framework tiers
**`gecs` n'est pas dans `tw-shared`** : il s'installe dans `addons/gecs/` de **chaque**
coquille (vendored, ou son propre sous-module). Seul **notre** code commun vit dans
`tw-shared`.

---

## 6. Nœuds durs (à trancher dans la migration)

1. **`default_systems.tscn` référence TOUS les systèmes** (logiques + rendu). Serveur
   ne tique que LOGIC, client que RENDER, mais la scène les référence tous → **les deux
   projets portent tous les scripts de systèmes** (via `shared/`). 
   - **v1 (recommandé)** : on l'accepte. Les scripts rendu sont **inertes** côté serveur
     (jamais tiqués) — c'est du **code mort, pas un addon** ; l'objectif (retirer les
     *addons* inutiles) est tenu.
   - *Optimisation future* : scinder en `default_systems_server`/`_client` — mais ça
     casse la **source unique** de l'ordre de tick (`LOGIC_GROUPS`/`RENDER_GROUPS`).
     Non engagé.
2. **Prefab d'entité ↔ display.** `e_*.tscn` référencent les scènes `rendering/`. Le
   serveur (headless) les instancie **inertes**. → `rendering/` est **tiré dans
   `common/`** comme dépendance des prefabs.
   - **v1** : accepté (inoffensif headless).
   - *Future* : entités serveur **display-less** (seam déjà documenté). Non engagé.
3. **Les Intents sont partagés** (`client/intent/`) malgré le dossier → **déplacer en
   `common/intent/`**. (Vérifier les refs : `refs_rename`/`refs_find_usages`.)
4. **Le wire est le point de dérive** (§9(c)). La source unique de `common/net` +
   `common/intent` est **non négociable** ; bumper `PROTOCOL_VERSION` à chaque change
   y reste la discipline (SERVER_DEPLOYMENT D7).
5. **`constants.gd`** porte `SERVER_TICK_RATE`/`SERVER_TICK_INTERVAL` (cadence synchro)
   → partagé.
6. **Un addon ne peut exister qu'UNE fois par projet (contrainte structurante).** Godot
   scanne **tout** `res://` (sous-dossiers du sous-module inclus) pour les `class_name`.
   Si `common` portait son propre `gecs` et était embarqué dans `client` (qui a aussi
   `gecs`), on aurait **deux `gecs` → collision `class_name`** (`World`, `Entity`… définis
   deux fois → erreurs de boot). **Décision (Modèle A)** : `common` ne contient **aucun
   addon** ; `gecs`/`guide`/`agent_tools` vivent **uniquement dans les coquilles** (§7).
   Corollaire : `common` **n'est pas ouvrable seul** (ses `extends Component/System` ont
   besoin du `gecs` de l'hôte) → on édite le commun **via** le projet client/serveur
   (`res://common/…`, MCP OK) ou en texte via GitHub Desktop.

---

## 7. Autoloads & addons par projet

> `common` : **aucun autoload, aucun addon** (Modèle A, §6-6). `gecs` est présent
> **une seule fois** dans chaque coquille (`res://addons/gecs`), jamais dans `common`.

| | Autoloads | addons/ |
|---|---|---|
| **client/** | `ECS`, `GUIDE`, `ClientGateway` (+ `_MCPGameBridge` dev) | `gecs`, `guide`, `agent_tools`(dev) |
| **server/** | `ECS` (+ `_MCPGameBridge` dev) | `gecs`, `agent_tools`(dev) — **pas `guide`** |

`ECS` et `ClientGateway`/`GUIDE` pointent du code présent dans chaque projet
(`ECS`/`gecs` en addon ; `ClientGateway` côté client ; le code commun via `shared/`).

---

## 8. Étapes de migration (incrémentales, chacune validable)

> Chaque étape : `refs_validate_project` = 0 **dans le projet concerné** ; le solo
> loopback (client) et le round-trip réseau restent jouables.

0. **Créer `tw-shared`** : extraire le code commun (§3.1) dans son dépôt, le publier
   (GitHub Desktop), puis monter le sous-module `shared/` dans chaque coquille (§5.3).
   Renommer `client/intent` → `shared/intent` côté `tw-shared` (`refs_rename`). Valider
   les refs (UIDs, `.import`). *(Le `git submodule add` = CLI, une fois — §5.2.)*
2. **Monter les 2 `project.godot`** (client/, server/) : autoloads & addons par projet
   (§7), `main_scene` directe (client_main / server_main), `shared/` lié (§5).
3. **Projet client** : boote `client_main`, loopback + networked, rendu OK. *Validation*
   = comportement identique à aujourd'hui (solo + réseau).
4. **Projet serveur** : boote `server_main` headless, **sans `guide`/`gateway`** ;
   accepte une connexion. *Validation* = log `[NetworkServer] démarré`, handshake OK.
5. **Cross-validation** : client (projet A) ↔ serveur (projet B) en localhost →
   **M2 round-trip complet**, wire identique (mêmes fichiers `shared/net`).
6. **Exports** : preset par projet ; vérifier que le build **serveur ne contient pas
   `guide`** ; bridge inerte (R2) ou exclu (R1).

---

## 8b. Extraction depuis `master` — procédure git

> **Principe directeur** : faire le **déplacement + la réécriture des chemins pendant
> que c'est encore UN projet jouable**, valider que le jeu tourne à l'identique, **puis**
> extraire `common`, **puis** scinder les coquilles. C'est le seul moment où la
> réécriture de chemins est validable avec le jeu complet. Scinder d'abord = déboguer à
> l'aveugle.

**Casse de chemins — plus limitée qu'il n'y paraît.** Passer de `res://ecs/` à
`res://common/ecs/` :
- refs par **`class_name`** (majorité de l'ECS : composants, systèmes, `MapManager`,
  `NetPacket`, `Constants`…) = **pas de chemin → survivent** ;
- `.tscn`/`.tres` par **`uid://`** = **survivent** (Godot re-sauve le chemin) ;
- seuls les **`preload()`/`load("res://…")` GDScript** + quelques `ext_resource` non-UID
  sont à réécrire → **greppable** (`res://ecs/`, `res://net/`, `res://shared/`…).

**Mesuré (2026-06-30)** : **11** refs `res://` en GDScript vers les dossiers déplacés (dont
**8** `preload/load`) = réécriture manuelle triviale ; **37** `ext_resource` en `.tscn/.tres`
= **UID-backed, Godot re-sauve** (peu/pas de manuel). Impératif : `git mv` **chaque script
avec ses sidecars `.uid`/`.import`** (garde les `uid://` stables). Vérifier au passage
l'absence d'`ext_resource` **path-only** (sans `uid=`), rare mais à corriger à la main.

### Phases

> **Suivi d'avancement (mis à jour 2026-07-03).** Dépôts réels : **`Shnyte/TW_common`**
> (privé, code partagé), monté en sous-module à `res://common` dans chaque coquille.
> Coquilles **`TW_Client/`** et **`TW_Server/`** = dépôts git autonomes physiquement
> **imbriqués** dans `C:/…/Tiny_Warriors/` (le `.git` monorepo sera archivé en fin de
> parcours). `TW_common/main` = `70e2d73` (fix frontière fog inclus, cf. encadré fog ci-dessous).
>
> **⚠ Résolution du nœud dur §6-1 (fog) — décidée 2026-07-03.** Le v1 « tous les systèmes
> inertes dans `common` » NE tient PAS pour `FogSystem` : `s_fog.gd → FogManager →
> ClientGateway` (autoload **client-only**) ne compile pas côté serveur. Résolution
> (option « sortir fog de common ») : le nœud `fog`/`FogSystem` est **retiré de la scène
> partagée `common/ecs/default_systems.tscn`** ; `s_fog.gd` (FogSystem) + `fog_manager.gd`
> (FogManager) vivent **dans la coquille client** (`res://ecs/systems/`, `res://map/`) ;
> le **`RemoteSequencer` client instancie lui-même** le sous-arbre `fog` dans `setup()`.
> ⚠ Piège : les nœuds `System` ajoutés par code doivent porter `owner = systems_root`,
> sinon `World.initialize()` (`find_children(owned=true)`) ne les découvre pas → groupe
> `fog` vide, aucun FoW. Cadence inchangée (`fog` n'a jamais été dans `LOGIC/RENDER_GROUPS`).
> Cleanup au passage : suppression du cruft mort `common/map/map_manager.tscn` + doublon
> racine `map_manager.gd` (vestiges de l'ex-autoload, déjà signalés dans ARCHITECTURE.md).

- **P0 — filet** ✅ **FAIT** : tag `pre-split` posé, backup zip. (Branche de travail :
  `TW_alpha_0.6.1_split`.)
- **P1 — réorg in-place + réécriture chemins (ENCORE un projet)** ✅ **FAIT** — *seule étape risquée* :
  `git mv` du commun sous `common/` (dont `client/intent`→`common/intent`, wire de `net/`
  →`common/net/`, `sequencer_translate`→`common/sequencer/`, **tous** `ecs/systems`,
  `default_systems.*`, `map/*` sauf `fog_manager`) ; réécrire `res://X`→`res://common/X`
  dans les `.gd`. **Validé** : `refs_validate_project`=0, jeu identique (solo+réseau).
  Commit = point de contrôle sûr.
- **P2 — extraire `common` avec historique (CLI)** ✅ **FAIT (2026-07-03)** :
  `git subtree split --prefix=common -b common-split` → dépôt **`Shnyte/TW_common`** (privé)
  créé → `git push <url> common-split:main` (poussé, `main`=`a597218`). *(Alt. : copie sans
  historique ; `git filter-repo` pour un contrôle fin.)*
- **P3 — coquilles + sous-modules (CLI)** ✅ **FAIT (2026-07-03)** : `TW_Server/` (autoloads
  `ECS`+`_MCPGameBridge` ; addons `gecs`+`agent_tools`, **pas `guide`**) et `TW_Client/`
  (autoloads `ECS`+`GUIDE`+`ClientGateway`+`_MCPGameBridge` ; addons `gecs`+`guide`+`agent_tools`)
  créés comme dépôts git autonomes, `project.godot` + `main_scene` directe (`server_main` /
  `client_main`) + `addons/` par coquille ; `git submodule add <TW_common> common` dans chacune.
  Coquilles **fraîches** (l'historique du code partagé vit dans `TW_common`). Repos GitHub
  `TW_client`/`TW_server` + archivage du `.git` monorepo = **reste à faire** (§coordination user).
- **P4 — configurer & valider** ✅ **LARGEMENT FAIT (2026-07-03)** : `refs_validate_project`=0
  **dans chaque projet** (serveur 248→0, client 441→0) ; **cross-run localhost validé** —
  1 serveur + clients de concert, handshake, spawn répliqué, mouvement, **FoW client OK**
  (après fix `owner` du sous-arbre fog). *Reste* : valider explicitement le solo loopback
  (scène de test `LocalSequencer`) ; exports (§8 étape 6).

### Dossiers qui se scindent **au fichier** (piège)

| Dossier | common | server | client |
|---|---|---|---|
| `net/` | `net_packet`, `net_reader`, `net_writer`, `net_handle_registry`, `relation_wire_catalog`, `packets/*` | `server_main`, `network_server`, `server_replication`, `relation_replication` | `client_main`, `network_client` |
| `sequencer/` | `sequencer_translate` | `authoritative_sequencer` | `remote_sequencer`, `local_sequencer` |
| `map/` | tout | — | `fog_manager` |
| `ecs/systems/` | **tous** (rendu inclus, inertes serveur — §6-1) | — | — |
| `addons/` | **jamais** | `gecs`, `agent_tools`(dev) | `gecs`, `guide`, `agent_tools`(dev) |

---

## 9. Impact sur SERVER_DEPLOYMENT.md

La séparation **simplifie** ce doc :
- **D3 (scène d'entrée)** : sans objet — chaque projet a sa `main_scene` directe, plus
  de chooser, plus d'override de feature.
- **D4 (`GUIDE`/bridge serveur)** : `GUIDE` réglé **structurellement** (absent du
  projet serveur) ; `agent_tools`/bridge inchangé (R2 inerte en dev/export — toujours
  voulu pour l'outillage MCP).
- Le reste (bind `0.0.0.0`, `NetConfig`, ports/firewall, ops, compat wire, test §9(e))
  **reste valable tel quel**, désormais porté par le projet serveur.

---

## 10. Critères d'acceptation testables

1. **Projet serveur sans cruft client** : aucun `addons/guide` ; autoloads = `ECS`
   (+`_MCPGameBridge` dev) **uniquement** ; aucun `ClientGateway`/`GUIDE`. Aucune
   référence à du code client. `refs_validate_project` = 0.
2. **Projet client iso-fonctionnel** : solo loopback **et** réseau identiques à
   aujourd'hui ; `refs_validate_project` = 0.
3. **Source unique prouvée** : `shared/net` + `shared/intent` sont **les mêmes
   fichiers** vus par les deux projets (lien/submodule), pas des copies — un change
   wire édité une fois est vu des deux côtés (la garantie §9(c) devient **structurelle**).
4. **Cross-run** : client(A) ↔ serveur(B) en localhost → M2 round-trip OK, identité en
   aller-retour sans `instance_id`.
5. **Build serveur** : démarre headless ; **aucune** trace `guide` ; bridge inerte
   (erreur cosmétique `res://.godot` seule tolérée).
6. **Anti-dérive** : modifier un paquet sans propager des deux côtés est **détecté**
   (refus au HELLO si `PROTOCOL_VERSION` bumpé) plutôt que corruption silencieuse.

---

## 11. Risques / points de vigilance

- **Dérive du wire** si le mécanisme de partage dégénère en copies → **tout l'intérêt
  perdu**. C'est LE risque ; le mécanisme (§5) doit garantir la source unique.
- **Sous-module (mécanisme retenu)** : GitHub Desktop ne couvre pas `submodule add` ni
  `update --remote` → quelques commandes CLI ponctuelles (§5.2). **Discipline du bump
  des deux côtés** : oublier de propager `tw-shared` vers `server/shared` = serveur sur
  un commun périmé (atténué par le gate `PROTOCOL_VERSION`). En **CI** : cloner
  **récursivement** (`--recurse-submodules`) et pinner le commit commun.
- **Cohérence UID / `.import`** : les `.uid`/`.import` du code commun vivent dans
  `tw-shared` (uniques, partagés) → cohérents par construction entre les deux projets.
- **`default_systems` référence tous les systèmes** → les deux projets portent tous les
  scripts (accepté v1, §6-1).
- **Couplage prefab↔display** → `rendering/` tiré dans `shared/` (accepté v1, §6-2 ;
  display-less serveur = future).
- **`gecs` (addon tiers)** : présent et **à la même version** dans les deux projets
  (`addons/gecs`, hors `shared/`) — un décalage de version GECS casserait la sim
  partagée.
- **Ampleur** : c'est une **restructure de dépôt**, pas un patch. À mener par étapes
  validées (§8), idéalement sur une branche dédiée.
