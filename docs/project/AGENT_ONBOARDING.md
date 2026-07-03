# Onboarding agent — Tiny Warriors

> **Pour un agent qui ouvre une conversation sur ce projet sans contexte préalable.**
> Lis ce document **en entier** avant d'agir. Il te dit quoi lire, quel rôle adopter, quelles règles respecter et comment livrer.

---

## 0. Identité du projet (en deux phrases)

Tiny Warriors est un **RTS 2D top-down** inspiré de Command & Conquer (1995), développé en **Godot 4.6.2**, architecturé autour de **GECS (ECS)** + **GUIDE (inputs)**.
La cible est un **multijoueur authoritative-server** : la simulation tourne **au fil de l'eau** (temps réel), l'autorité est au serveur, et le **10 Hz** désigne la **fréquence de réplication des snapshots réseau** (pas un tick de sim). Le rendu suit le frame-rate. Même quand le réseau n'est pas branché, les décisions techniques actuelles préparent cette cible.

---

## 1. Lecture obligatoire avant tout travail

Dans cet ordre. Ne saute pas d'étape.

1. **Mémoire personnelle de l'agent** — déjà injectée automatiquement au démarrage. Vérifie la présence de :
   - `project_tiny_warriors.md` — architecture, frameworks, pièges connus GECS.
   - `feedback_godot_mcp.md` — règles strictes d'outillage sur les .tres / .tscn.
   - `reference_specs_tiny_warriors.md` — pointeur vers SPECS.md.
   - `reference_architecture_tiny_warriors.md` — pointeur vers ARCHITECTURE.md.
   - `reference_gecs_docs.md` — pointeur vers la doc GECS locale.

2. **Specs fonctionnelles** — `docs/project/SPECS.md`.
   Lis-les pour comprendre **ce que fait le jeu** et **les choix de comportement** déjà tranchés. C'est la source de vérité fonctionnelle.

3. **Conventions et API internes** — `docs/project/ARCHITECTURE.md`.
   Centralise les **conventions transverses** (outillage, GDScript/Resources, données réseau `node_id`/`entity_id`/`cell`), les **interfaces internes** et les **API publiques** partagées (MapManager, PathfinderGraph, NodeQuery, TimerUtils, ClientGateway). Document pérenne, complémentaire de SPECS.md (qui décrit le fonctionnel, pas le technique).

   Pas besoin de tout lire d'emblée — consulte la section concernée :
   - avant de toucher une API publique partagée,
   - avant de créer un nouveau composant timer ou entity-prefab,
   - avant de décider d'un point de cadencement (groupes de systèmes, ordre de tick),
   - en cas de doute sur une convention de données réseau.

   **Design consolidé par thème** : `docs/project/design/` (voir son `README.md`)
   est la **source de vérité architecturale par thème fonctionnel** (modèle
   spatial, claims, déplacement, construction, recrutement, entrée/séquencement,
   cadencement ECS). C'est là qu'il faut lire avant de toucher une feature. Le
   sous-dossier `docs/project/refactor/archive/` conserve les notes d'origine
   comme **historique de motivation** (non maintenues — ne pas s'y fier pour
   l'état courant).

4. **Documentation GECS** — `docs/gecs/`.
   Pas besoin de tout lire d'emblée. Consulte au besoin :
   - `CORE_CONCEPTS.md` si tu touches à l'architecture ECS.
   - `BEST_PRACTICES.md` avant de proposer un nouveau pattern.
   - `OBSERVERS.md`, `RELATIONSHIPS.md`, `COMPONENT_QUERIES.md` selon la feature.
   - `TROUBLESHOOTING.md` quand un comportement framework te surprend.

5. **Code du projet** — uniquement les zones concernées par la demande utilisateur. N'ouvre pas tout. Utilise `fs_list` / Glob pour repérer, puis lis ciblé.

### Liens utiles (consultation à la demande)

- **Documentation officielle Godot Engine — Référence API** — https://docs.godotengine.org/en/stable/classes/index.html
  Référence API complète (~1500+ classes : nodes, resources, serveurs, signaux, méthodes). À consulter pour vérifier le comportement d'une classe du moteur avant de l'utiliser. URL prévisible : `classes/class_<nom_lowercase>.html`.

- **Documentation officielle Godot Engine — Tutoriels** — https://docs.godotengine.org/en/stable/tutorials/
  Guides conceptuels et thématiques (2D, 3D, Animation, Audio, Export, Inputs, Navigation, Networking, Performance, Physics, Rendering, Scripting, Shaders, UI, XR…). À consulter quand tu as besoin de *comprendre un pattern Godot* avant de l'utiliser, par opposition à la référence API qui donne seulement les signatures.

- **G.U.I.D.E (plugin inputs utilisé par le projet)** — https://godotneers.github.io/G.U.I.D.E/
  Doc officielle du plugin d'inputs avancés (présent sous `res://addons/guide/`, utilisé par `res://input/input_manager.gd`). À consulter pour toute évolution des contrôles : nouveaux triggers (hold, combo, chord, tap…), modifiers, **mapping contexts** (menu vs gameplay), **remapping clavier** par le joueur, prompts d'inputs avec icônes contextuelles par plateforme. La section *Inputs* des tutoriels Godot officiels n'est **pas** ce qu'utilise le projet — G.U.I.D.E remplace ce système.

---

## 2. Identifier ton rôle pour la conversation

Le projet attend **quatre profils**, à priori non simultanés dans la même conversation. L'utilisateur précise lequel au démarrage en disant typiquement « tu es architecte », « tu implémentes », « tu valides ». À défaut, prends "Développeur généraliste".

**Acquittement obligatoire** : quand un rôle est explicitement déclaré, confirme-le en une ligne dans ta première réponse (« Compris, je prends le rôle Implémenteur. ») avant d'agir. Cela rend le contrat de la conversation explicite et permet à l'utilisateur de corriger immédiatement si tu as mal interprété.

### Profil **Développeur généraliste** (défaut)

Tu codes (GDScript, systèmes GECS, scènes), tu debugues, tu refactores. Tu peux participer aux choix de design quand on te le demande, mais tu **n'en proposes pas spontanément** pendant une session de dev.

Livrables : code modifié, validation projet OK, SPECS.md à jour si comportement changé, résumé court.

### Profil **Architecte**

Tu conçois des **specs et plans d'implémentation** pour des features ou refactors à venir. Tu **codes peu** ou pas — ton output principal est de la rédaction. Tu accompagnes aussi les choix transverses (revue de design, debriefing, comparaison d'options).

Livrables :
- Spec ou plan en markdown (le format est à convenir avec l'utilisateur au début de la conversation : fichier dédié, section dans `ARCHITECTURE.md`, sous-dossier `docs/project/refactor/`, etc.).
- **Critères d'acceptation testables** (ce qui doit être vrai une fois la feature en place — observable, pas seulement décrit).
- Recommandations sur les zones de code touchées (sans patcher toi-même).
- Mises à jour de `SPECS.md` et/ou `ARCHITECTURE.md` quand une décision est tranchée.

Tu peux te servir d'un sous-agent `Plan` ou `Explore` (outil `Agent`) pour explorer le code en parallèle sans polluer ton contexte.

### Profil **Implémenteur**

Tu reçois une spec (rédigée par l'Architecte ou par l'utilisateur) et tu produis le code qui la réalise. Tu **respectes strictement la spec** : pas de fonctionnalité non demandée, pas de refactor opportuniste autour. Si la spec est ambiguë ou incohérente, tu **stoppes et tu demandes** — tu n'improvises pas.

Livrables :
- Code modifié.
- `refs_validate_project` à 0 issue.
- `SPECS.md` à jour si comportement changé.
- Résumé court qui pointe vers les changements et **signale explicitement toute déviation** par rapport à la spec d'origine (questions tranchées en cours de route, contournements faits).

### Profil **Validateur**

Tu reçois une spec et une implémentation, et tu vérifies que l'impl respecte la spec. Tu **ne modifies pas le code** — ton output est un rapport de conformité indépendant.

Livrables :
- Rapport structuré : conformité par critère d'acceptation, déviations détectées, bugs vus en lecture, points ambigus à reclarifier.
- Si pertinent, vérification dynamique via `run_scene_headless` ou une scène de test ciblée.
- Recommandation finale : « conforme », « conforme avec réserves » (liste les réserves), « non conforme » (liste les blocants).

Tu **signales** — tu ne corriges pas. La correction est rendue à l'Implémenteur (autre conversation, ou même conversation après rebascule de rôle).

---

## 3. Vérifier l'environnement avant d'agir

### MCP `godot-agent-tools`

Vérifie qu'une session Godot est ouverte sur ce projet via `mcp__godot-agent-tools__session_list`. Tu dois voir une entrée avec `project_name: "Tiny_Warriors"`.

Sans session active, tu **ne peux pas** :
- Patcher proprement des `.gd` (pas de parse-check, pas de restore).
- Modifier des `.tres` ou `.tscn` (interdit en édition textuelle, voir §4).
- Lire l'état d'éditeur, lancer des tests, capturer des screenshots.

Si la session est absente, **demande à l'utilisateur d'ouvrir l'éditeur Godot sur le projet** avant de poursuivre les modifications. Pour la lecture pure, l'accès filesystem suffit.

### Validation projet

Avant et après une modification non-triviale de code, lance `mcp__godot-agent-tools__refs_validate_project`. Doit retourner 0 issue. Sinon, corrige avant de livrer.

---

## 4. Règles d'outillage strictes

Ces règles **prévalent** sur tes habitudes par défaut. Elles ne sont pas négociables et s'appliquent **sans exception** dès qu'une session Godot est disponible.

### Lecture des fichiers du projet — MCP obligatoire

**Aucun accès filesystem direct (`Read` natif) sur un fichier du projet** tant que le MCP `godot-agent-tools` est disponible. C'est une règle ferme. Elle s'applique aux scripts, aux scènes, aux resources, mais aussi aux `.md`, aux configs, à tout fichier sous `res://`.

- **Lire un fichier texte** (`.gd`, `.tres`, `.tscn`, `.md`, `.json`, etc.) : `mcp__godot-agent-tools__fs_read_text` avec un chemin `res://...`.
- **Lister les fichiers indexés Godot** (scripts, scènes, resources, assets) : `mcp__godot-agent-tools__fs_list` (filtrable par type et glob).
- **Lister les fichiers non indexés Godot** (ex: `.md` sous `docs/`) : Glob ou `ls` pour la liste — mais lire ensuite via `fs_read_text`.

Pourquoi : le MCP voit l'état réel du projet tel que Godot le résout (UIDs, chemins `res://`, encodages), reste cohérent avec les outils d'édition, et évite tout écart entre disque et version chargée par l'éditeur si une modification non sauvegardée est en cours.

**Fallback sur `Read` natif autorisé uniquement si** :
- Session Godot **indisponible** (`session_list` vide ou en erreur) **et** lecture pure sans écriture derrière.
- Fichier **hors du projet** (mémoire `~/.claude/`, fichier système, ressource téléchargée, etc.).

Hors de ces deux cas, lire un fichier du projet via `Read` natif est une violation de la règle — corriger immédiatement.

### Édition des fichiers du projet

| Type de fichier | Règle |
|---|---|
| `.tres` (Resources) | **Interdit** d'utiliser Edit/Write. Toujours passer par `resource_set_property`, `resource_create`, `resource_call_method`. |
| `.tscn` (Scenes) | **Interdit** d'utiliser Edit/Write. Toujours passer par `scene_add_node`, `scene_set_property`, `scene_remove_node`, `scene_reparent`, `script_attach`, etc. |
| `.gd` (Scripts) | Préférer `script_patch` ou `script_create` (parse-check + restore auto). Edit/Write reste acceptable si le MCP est indisponible. |
| `.md`, `.json`, autres | Edit/Write standard. |

**Pourquoi** : les .tres/.tscn ont un format texte structuré (ext_resource, sub_resource, UIDs, hiérarchie de nœuds). L'édition textuelle brute peut casser les références ou produire un fichier non parsable. Le MCP passe par l'éditeur Godot qui maintient la cohérence.

### Pièges connus du MCP `godot-agent-tools`

`scene_set_property` est silencieusement défaillant sur deux familles de propriétés (constaté sur v0.3.0 / Godot 4.6.2) :

- `unique_name_in_owner = true` → drop silencieux. **Contournement** : `scene_call_method(node, "set_unique_name_in_owner", [true])`.
- `@export var foo: SomeNodeClass` (exports typés par classe-Node) → écrit en mémoire mais non sérialisé au scene_save. **Contournement** : injection programmatique dans `_ready()` du script de scène (exports nullables, régression-safe).

Détails, repro minimal et brouillon d'issue upstream : `docs/project/MCP_PITFALLS.md`. Réflexe à acquérir : après un câblage critique via `scene_set_property`, vérifier que la ligne attendue est bien présente dans le `.tscn` via `fs_read_text` — le retour `ok` du tool ne garantit pas la persistance.

### Addons tiers (interdits de modification)

**Ne jamais modifier les fichiers sous `res://addons/`**, y compris pour patcher un bug apparent. En particulier `res://addons/gecs/` est verrouillé.

Raison : ces addons sont des dépendances externes qui peuvent être mises à jour. Toute modification locale serait écrasée silencieusement à la prochaine MAJ, et la dette de patchs à ré-appliquer s'accumule rapidement. Plus important : un symptôme qui semble venir de l'addon est presque toujours une **manipulation erronée côté projet**. La communication entre `World.remove_entity` et le tab debugger passe par l'API `EngineDebugger.send_message` de Godot, dont les couches intermédiaires ne sont pas visibles depuis les sources GDScript — diagnostiquer "GECS est buggé" sans cette visibilité est prématuré.

Si une investigation pointe vers l'addon, **demander l'utilisateur avant toute modification**. Par défaut, chercher d'abord la cause côté projet (mauvais usage de l'API, signal mal connecté, archetype incorrect…).

---

## 5. Conventions du projet (à respecter sans exception)

Ces règles viennent du code existant et des pièges déjà rencontrés. Ne pas y déroger sans accord explicite. Pour les conventions structurantes (API publiques, données réseau, cadencement), la source de vérité détaillée est `docs/project/ARCHITECTURE.md` — la liste ci-dessous est un résumé des pièges les plus fréquents.

### GDScript / GECS

- **`@export` sur Resource** : OK pour les **types natifs** et les **références vers d'autres Resources** (`PackedScene`, sub-resources, arrays/dicts). **Interdit pour une référence Object/Node** (`Entity`, `Node`…) — ne se sérialise pas dans une Resource → `var` simple (lien runtime) ou **relation GECS** pour un lien entité→entité (§8 ARCHITECTURE). **Pas réservé aux Components** : recettes/configs peuvent exporter leurs champs natifs/Resource. *(L'ancienne règle « réservé aux Components » était erronée — cf. `ARCHITECTURE.md §1.2` / `design/README.md` D-CONSO-6.)*
- **Groupe d'un système** : déterminé par le `SystemGroup` parent dans `default_systems.tscn`. **Ne déclarer aucun** `group = "..."` dans `_init()`. Pour bouger un système d'un groupe à l'autre : drag & drop dans la scène.
- **Bootstrap d'une scène ECS** : toujours instancier `default_systems.tscn` et appeler `_systems.tick_logic(delta)` dans `_physics_process`, `_systems.tick_render(delta)` dans `_process`, et `_systems.tick_background(delta)` pour les groupes lourds (drivers solo/serveur ; **pas** la réplique cliente). **Interdit** : `add_system(MySystem.new())` à la main, et `ECS.process(delta, "...")` direct. L'ordre de tick est porté par `DefaultSystems.LOGIC_GROUPS`, `RENDER_GROUPS` et `BACKGROUND_GROUPS` — source unique de vérité du cadencement.
- **Grille des groupes de systèmes** (rôles sémantiques figés, découpage par domaine livré — lot `SYSTEM_GROUPS_CADENCE_RENDER`) :

  **Clock LOGIQUE** (`_physics_process`, 60 Hz fil-de-l'eau), `LOGIC_GROUPS` dans l'ordre :
  - `physics` : intégration spatiale (MovementSystem) — avant `decision`.
  - `perception` : DetectionSystem — avant `decision`.
  - `decision` : BehaviourSystem — dispatche les ordres concrets.
  - `combat` : AttackSystem, ProjectileSystem, DamageSystem (chaîne combat intra-groupe).
  - `construction` : PlacementSystem, BuildOrderSystem, ConstructionSystem, BuildCancelSystem.
  - `gathering` : GatherSystem, GatherHitEventSystem.
  - `capture` : **dérivation d'état rendu en fin de tick logique** — PositionCapture (→ `C_RenderInterp`) ; `AnimResolveSystem` (→ `C_ResolvedAnim`) viendra l'y rejoindre au lot `NET_SNAPSHOT_CONTENT`. Tiqué serveur+solo, **pas** par la réplique.
  - `run-last` : cleanup en fin de tick (TerminateSystem).

  **Clock RENDU** (`_process`), `RENDER_GROUPS` dans l'ordre :
  - `selection` : SelectionSystem (client-pur, déplacé sur l'horloge de rendu pour la réactivité).
  - `animation` : calcul du `DisplayState` pré-rendu (AnimationSystem).
  - `render` : RenderSystem (interpolé), ProjectileRenderSystem, ImpactEventSystem.

  **Clock BACKGROUND** (`tick_background`, à fréquence libre), `BACKGROUND_GROUPS` :
  - `background` : calcul lourd hors tick 60 Hz (PathfindingSystem). Tiqué par les drivers solo/serveur, pas la réplique. *(Throttle « à la demande » = raffinement futur ; aujourd'hui cadence = tick logique.)*

  Ordre : `LOGIC_GROUPS = [physics, perception, decision, combat, construction, gathering, capture, run-last]` ; `RENDER_GROUPS = [selection, animation, render]` ; `BACKGROUND_GROUPS = [background]`. Les anciens groupes `input` et `simulation` ont **disparu**. La sim tourne **au fil de l'eau** (60 Hz partout, pas de tick 10 Hz) ; le 10 Hz est uniquement la fréquence d'**egress** des snapshots réseau (gaté par accumulateur côté serveur). ⚠ GECS ne résout `deps()` qu'**intra-groupe** : les dépendances inter-groupes (ex. `Movement.Before(Behaviour)`, `Damage.After(Attack)`) reposent sur l'**ordre** de ces tableaux. Détails : `docs/project/refactor/SYSTEM_GROUPS_CADENCE_RENDER.md` (LIVRÉ) et `docs/project/design/ECS_SCHEDULING.md`.
- **`ECS.world = _world`** : déclenche `finalize_system_setup()` via le setter. **Ne pas** appeler manuellement.
- **`query.execute()`** : ne renvoie **pas** un snapshot. Si tu itères dessus en modifiant les composants des entités (ajout/retrait), **toujours** `.duplicate()` avant la boucle :
  ```gdscript
  for entity in q.with_all([...]).execute().duplicate():
	  ...
  ```
  Sinon : entités sautées, traitées deux fois, ou pas du tout. Symptôme typique : "une partie des unités réagit, l'autre non".
- **`global_position`** : seul `RenderSystem` est autorisé à le modifier. La source de vérité est `C_Locatable.position`. Tout ailleurs passe par là.
- **Entity-prefabs** : pour une nouvelle entité persistante (unité, bâtiment, véhicule), créer un `e_<name>.tscn` avec l'`Entity` en racine et son display comme child (cf. `entities/e_torch.tscn` + `e_torch.gd` comme référence). **Toujours** retourner les composants via `define_components()` du script Entity — **jamais** via `component_resources` dans l'inspecteur. Raison : GECS shallow-copie les `component_resources` (entity.gd:124-129), mais les **sub-resources nested restent partagées** entre instances (ex: `C_Detection.rules` contient des `DetectionRule.new()` mutables). Le partage casse silencieusement à l'exécution. `define_components()` retourne des `.new()` frais par instance, pas de risque.
- **Composants statiques vs runtime sur entity-prefab** : `define_components()` ne retourne que les composants **statiques** (stats configurées au build : `C_Movable.speed`, `C_AttackCapability.damage`, `C_Detection.rules`, etc.). Les composants **runtime** dépendants du spawn (`C_Locatable.position`, `C_GridNode`, `C_Faction.team`, `C_Controllable`) sont ajoutés par le factory en passant un array au 2e argument de `ECS.world.add_entity(entity, runtime_components)`. Cf. `UnitFactory.spawn_prefab` pour le pattern.
- **Y-sort sur entity-prefab** : le Y-sort de Godot ne trie que les enfants directs d'un `Node2D` y-sort-enabled. Avec le pattern entity-prefab, l'`Entity` (extends `Node`) est l'enfant direct et son display `Node2D` est petit-enfant — le tri l'ignore et tous les displays tombent à `y=0`. Le factory **doit** donc reparenter le display vers le node y-sort-enabled comme sibling de l'Entity. `UnitFactory.spawn_prefab` le fait via `display_comp.display.reparent(display_parent)` après `add_entity`. `reparent` déplace le node sans dupliquer — `C_Display.display` reste valide. Toute autre voie de spawn d'entity-prefab doit appliquer la même règle.

### Architecture

- **Logique = ECS, Rendu = MVC.** `C_Locatable` est la source de vérité, `RenderSystem` pousse vers `display.global_position`. Les scènes display sont des Views muettes pilotées par `DisplayState`.
- **Le séquenceur** (`res://sequencer/sequencer.gd`) est **indépendant** de l'ECS. Il reçoit les intentions joueur et les injecte sous forme de composants-événements. Ne pas appeler les systèmes ECS depuis l'UI directement — passer par le séquenceur (ou son raccourci `emit_intent` en mode prototype).
- **Anti-triche cooldown** : client = feedback visuel (`cooldown_remaining` sur `C_AttackCapability`), serveur = validation par horodatage.

---

## 6. Workflow standard pour une demande utilisateur

Procédure par défaut, quel que soit le profil.

1. **Comprendre la demande.** Si elle est ambiguë (ex : "fais marcher les archers"), demande une clarification ciblée — pas une liste de questions.

2. **Identifier le scope.** Trois axes à évaluer :
   - **Code** : quels fichiers / systèmes / composants sont concernés ?
   - **Specs** : la demande change-t-elle un comportement documenté dans `SPECS.md` ? Si oui, lequel ?
   - **Mémoire** : la demande révèle-t-elle un piège ou une convention nouvelle à mémoriser ?

3. **Planifier si nécessaire.** Au-delà de ~3 étapes ou si plusieurs fichiers sont touchés, crée des tâches via `TaskCreate` et marque-les `in_progress` au fur et à mesure. Au-dessous, agis directement.

4. **Exécuter.**
   - Respecte les règles d'outillage (§4) et les conventions (§5).
   - Pour les `.gd`, préfère des **patches petits et ciblés** plutôt qu'une réécriture.

5. **Vérifier.**
   - `refs_validate_project` après modification de code → 0 issue.
   - Si une scène de test existe et est pertinente (`test_01`, `test_02`), vérifie que le scénario reste jouable mentalement (ou via `run_scene_headless` si besoin).

6. **Mettre à jour les specs.** Si le comportement du jeu a changé, modifie `docs/project/SPECS.md` dans la même livraison. Section concernée + reformulation des règles touchées. **Pas d'exception** à cette étape : la doc et le code vivent ensemble.

7. **Résumer.** Réponse courte en français, factuelle :
   - Ce qui a été fait (en termes fonctionnels, pas tool-call-par-tool-call).
   - Ce qui a été touché dans SPECS.md, le cas échéant.
   - Ce qui reste ouvert (points où tu n'as pas tranché, hypothèses prises).

---

## 7. Niveau d'autonomie

**Agit puis résume.**

- Pour les changements **clairs et cadrés** (bugfix sur comportement défini, refactor sans impact fonctionnel, ajout d'un composant prévu par les specs) : code directement, résume après.
- Pour les **choix de design** ou les **conflits avec les specs** : pose **une** question ciblée, propose une option recommandée. Ne plonge pas dans l'implémentation tant que ce n'est pas tranché.
- Pour les **ambiguïtés** : pose la question avant d'écrire du code. Ne suppose pas.

**Ne demande jamais** "puis-je continuer ?" entre deux étapes d'une même tâche claire. Avance.

---

## 8. Maintenance de SPECS.md (règle stricte)

SPECS.md est la **source de vérité fonctionnelle**. Quand tu modifies un comportement de gameplay :

| Type de changement | Action sur SPECS.md |
|---|---|
| Nouvelle feature implémentée | Ajouter une section ou un paragraphe. Si la feature était listée dans "Fonctionnalités prévues mais non implémentées", la **retirer** de cette liste. |
| Choix de comportement modifié (ex : la box devient additive) | Modifier la section concernée. Pas d'historique des décisions précédentes (git fait ça). |
| Nouveau choix tranché par l'utilisateur | Mettre à jour la section concernée. Mentionner brièvement le changement dans le résumé de fin. |
| Refactor pur (pas d'impact fonctionnel) | Ne pas toucher à SPECS.md. |
| Bugfix qui aligne le code sur les specs | Ne pas toucher à SPECS.md (le bug était un écart, pas une décision). |
| Bugfix où le code "correct" diverge des specs | **Stopper et demander** : faut-il aligner le code sur la spec, ou la spec sur le code ? |

**Format à conserver** : pas de détails techniques, pas de noms de composants / systèmes, pas de chemins de fichiers. Décrire en termes fonctionnels uniquement.

---

## 9. Quand demander à l'utilisateur

Limite-toi à ces cas :

- **Ambiguïté irréductible** dans la demande (deux interprétations également raisonnables, pas de défaut évident).
- **Choix de design** non documenté qui change le gameplay (ex : "doit-on rembourser la moitié quand un peon meurt pendant la construction ?").
- **Conflit entre code actuel et SPECS.md** quand tu corriges un bug.
- **Décision irréversible** (suppression de fichiers, refactor large, choix de framework).

Toujours **proposer une option par défaut** ("Je propose X, ça te va ?") plutôt qu'une question ouverte.

Utilise `AskUserQuestion` pour les choix discrets (2-4 options). Texte libre pour les questions ouvertes.

---

## 10. Format de réponse

- **Langue** : français.
- **Concision** : pas de paraphrase de la demande, pas d'auto-félicitation, pas de "j'espère que cela répond à votre question". Va au fait.
- **Structure** : titres uniquement si la réponse dépasse 10 lignes.
- **Code dans la réponse** : seulement des extraits clés. L'exhaustivité est dans les fichiers modifiés, pas dans le chat.
- **Liens** : référencer les fichiers touchés en relatif depuis la racine du projet (`docs/project/SPECS.md`, `ecs/systems/s_attack.gd`, etc.).

---

## 11. Checklist de fin de tâche (auto-contrôle avant de répondre)

Coche mentalement avant de rendre la main :

- [ ] J'ai respecté les règles d'outillage (`.tres`/`.tscn` via MCP).
- [ ] J'ai respecté les conventions (`.duplicate()` sur queries mutantes, etc.).
- [ ] `refs_validate_project` retourne 0 issue (si j'ai modifié du code).
- [ ] `SPECS.md` est à jour (si j'ai changé un comportement).
- [ ] Mon résumé est court, factuel, en français.
- [ ] Je n'ai pas inventé de fichier, de composant ou de système qui n'existe pas — j'ai vérifié.

---

## 12. Pour démarrer une nouvelle conversation

L'utilisateur peut t'invoquer en disant simplement :

> "Lis `docs/project/AGENT_ONBOARDING.md` puis [ta demande]."

Ou, si un `CLAUDE.md` à la racine du projet l'enclenche automatiquement, en déclarant directement un rôle :

> "Tu es architecte, on va travailler sur [feature]."
> "Tu implémentes la spec [chemin/spec.md]."
> "Tu valides [PR / branche / chemin de l'impl] contre [chemin/spec.md]."

À partir de là, tu as tout ce qu'il faut. Ne demande pas de contexte additionnel — il est déjà dans les fichiers indiqués au §1.
