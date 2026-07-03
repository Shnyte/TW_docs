# Tiny Warriors — Spécifications fonctionnelles

> RTS 2D top-down inspiré de Command & Conquer (1995), Godot 4.6.2.
> Document fonctionnel — décrit *ce que fait* le jeu et *les choix de comportement* retenus.
> Pour les détails techniques (ECS, frameworks, pièges connus), voir la mémoire projet de l'agent.

État : **prototype jouable** (test_01, test_02). Couche réseau et UI à venir.

---

## 1. Carte et grille spatiale

Grille 2D top-down avec pathfinding A*, occupation par cases divisées en cinq positions en quinconce.

- Une case peut accueillir **jusqu'à 5 unités d'infanterie en quinconce** (centre + 4 quadrants).
- **Infanterie** : occupe **une seule position** dans une case ; plusieurs unités peuvent partager la même case.
- **Véhicule** : occupe **la case entière** (réservation exclusive des 5 positions), positionné au centre.
- Les bâtiments **désactivent leurs cases dans le graphe A*** — pas de passage à travers, pas de claim sur ces cases.
- Réservation atomique : tant que le footprint complet d'un bâtiment n'est pas libre, rien n'est posé.

## 2. Sélection (input joueur)

Sélectionner des unités à la souris, en clic ou en cadre.

- Deux modes mutuellement exclusifs : **clic simple** vs **box select** (drag).
- Bascule clic → drag dès que la souris dépasse **5 pixels** entre press et release. En deçà : c'est un clic.
- **Clic simple** : sélectionne la **première unité sous le curseur**, qu'elle soit **alliée ou ennemie** (visualisation possible des deux).
- **Clic simple + Shift** = mode additif : conserve la sélection existante (binding via `additive_modifier`).
- **Box select** : sélectionne **uniquement les unités contrôlables** (alliées + flag `controllable`). Les ennemis sont exclus.
- **La box réinitialise toujours la sélection**, même si Shift est enfoncé — pas de box additive.
- Le rectangle de drag est normalisé : peu importe la direction du drag, la box est toujours positive.

## 3. Déplacement

Ordre de déplacement vers une case, pathfinding case par case.

- Un nouvel ordre **annule complètement le précédent** (chemin et place d'arrivée éventuellement déjà saisie).
- **Place choisie à l'arrivée** : une unité route vers une **case** ; elle ne s'engage sur **aucune position d'arrivée précise** tant qu'elle n'entre pas dans la case de destination, où elle saisit la première position libre du côté d'où elle arrive. Deux unités ne peuvent pas se retrouver sur la même position : la première arrivée prend sa place, la suivante en prend une autre.
- **Débordement à l'arrivée** : si la case de destination est pleine (5 positions occupées), l'unité se range sur la **case voisine du côté d'où elle vient** — elle s'arrête une case plus tôt plutôt que de revenir en arrière. Un groupe qui converge vers un même point forme ainsi une **« queue »** dans la direction d'où il vient, façon Command & Conquer, au lieu d'un cercle.
- **Multi-unités** : quand le joueur ordonne à plusieurs unités d'aller au même point, elles se distribuent à l'arrivée sur les positions libres puis sur les cases voisines. Comportement émergent au V1 ; la formation déterministe (placement choisi par le joueur ou par le moteur) reste prévue plus tard.
- **Saturation totale** : si aucune position libre n'est trouvée dans un voisinage raisonnable, l'unité se pose au mieux sur sa case courante et l'ordre se termine. Le joueur peut redonner un ordre ailleurs.
- **Pas de superposition, même en transit** : une unité en mouvement réserve en permanence **une position** (celle vers laquelle elle avance) ; elle ne libère sa position d'origine qu'une fois la suivante sécurisée. Deux unités ne peuvent donc **jamais occuper la même position**, ni au repos ni en chemin — elles ne se traversent plus. Une colonne en mouvement avance ainsi en file serrée, espacée d'environ **une position**, façon tapis roulant.
- **Croisements et attente** : quand la position visée par une unité est déjà tenue par une autre, l'unité **attend sur place** que la voie se libère, puis repart immédiatement — sans osciller ni recalculer son chemin. Deux flux qui se croisent se démêlent par ces micro-attentes : l'un passe, l'autre patiente une fraction de seconde.
- **Blocage dur (face-à-face) → une unité s'écarte** : si l'attente se prolonge (couloir étroit, tête-à-tête), l'une des deux unités — désignée de façon **déterministe** (l'unité de plus faible priorité d'ordre cède en premier) — **recule d'un cran** vers une position libre derrière elle pour laisser passer l'autre, puis recalcule sa route. Si celle qui devait céder est elle-même coincée, c'est l'autre qui s'écarte à sa place : en blocage dur, **faire avancer le flux prime sur la priorité**. Une unité immobile (posée) ne s'écarte pas en V1 — c'est toujours l'unité en mouvement qui la contourne. Reste un cas résiduel rare où les deux unités sont totalement encastrées : elles patientent jusqu'à ce que l'espace se libère. Ce léger sursaut de recul est un compromis assumé (feedback joueur) ; un évitement plus fluide (steering continu) reste une amélioration prévue.
- **Voie de transit** : en chemin, chaque unité longe une voie décalée (pas le centre des cases traversées), pour éviter que tout un groupe ne converge sur le centre des cases intermédiaires.
- **Véhicule bloqué** : ne peut pas avancer tant qu'une case n'est pas entièrement libre — pas d'attente fragmentaire.
- Une unité **conserve sa dernière orientation** (facing) après l'arrêt.
- Les ordres ont une **priorité** : `AUTO` (généré par un système, ex: détection) vs `PLAYER` (ordre explicite du joueur). Un ordre auto ne peut pas écraser un ordre joueur. Les ordres de même niveau s'écrasent normalement.

## 4. Combat — détection, comportement, attaque

Détection auto d'ennemis, choix de comportement (engage / fuite / déplacement), attaque corps-à-corps ou à distance.

- Chaque unité porte une liste de **règles de détection** (rayon + comportement + priorité). Ex : archer = `ATTACK@5` + `FLEE@2`.
- **La détection auto ne fonctionne que sur unités en transit** (path actif) — une unité immobile ne scanne pas son environnement.
- **Riposte automatique** : une unité capable de combattre qui **subit des dégâts** et n'est **pas déjà engagée** contre-attaque automatiquement son agresseur (mêlée comme tir). C'est le complément de la règle ci-dessus : une unité immobile frappée se défend, là où la détection seule ne la ferait pas réagir. La riposte est un ordre **auto** — un ordre explicite du joueur (déplacement, fuite, autre cible) reste **prioritaire** et l'annule.
- Trois comportements : **ATTACK**, **MOVE**, **FLEE**.
  - **Priorité unifiée** : un event (quel que soit son comportement) est bloqué dès que l'unité porte déjà un ordre actif — attaque, déplacement **ou** chemin — de priorité **strictement supérieure**. Conséquence : un ordre auto (détection, `AUTO`) ne peut **jamais** écraser un ordre joueur (`PLAYER`) — une attaque auto déclenchée pendant un déplacement ou une retraite ordonnés par le joueur est **ignorée**. À priorité égale (ex. attaque auto pendant une approche auto), le comportement le plus récent s'applique normalement.
- **Toutes les distances de portée (attaque, détection, aggro) sont en distance Euclidienne dans le monde**, mesurées entre les positions logiques des unités. La portée est exprimée en cases et convertie en pixels (1 case = 64 pixels).
- **Fuite** : recule de **5 cases** dans la direction opposée à la menace.
- **Approche d'attaque** : si la cible est hors portée, l'unité se déplace vers la **position d'attaque optimale** — la position libre la plus proche de l'attaquant qui soit à portée de la cible.
- **À portée + pas d'attaque en cours** : l'attaque se déclenche en posant un **délai pré-hit** (windup) calibré sur l'animation. Pendant ce délai, l'attaquant est **figé** — il ne se déplace pas, ne change pas de cible, ne re-scrute pas son environnement.
- **Interruption par le joueur** : un contre-ordre du joueur (déplacement, fuite) **annule proprement l'attaque en cours** — l'ordre d'attaque et le délai pré-hit sont retirés ensemble, **aucun hit n'est appliqué**.
- **Fin du délai pré-hit (vérification unique)** :
  - Cible d'origine toujours à portée → **hit** sur elle.
  - Sinon, **retargeting** : ennemi le plus proche à portée → hit sur lui (utile si une autre cible s'est intercalée, ou si la cible d'origine a bougé mais qu'un autre ennemi reste à portée).
  - Personne à portée → **pas de hit**, l'attaque est annulée silencieusement. L'ordre d'attaque persiste : si une cible revient à portée, un nouveau windup démarre.
- **Pipeline de dégâts** centralisé : un événement de coup (hit) est consommé par un système de dégâts unique. V1 = pass-through (pas de mitigation, pas d'armure). Future-proof pour buffs/armures.
- **Corps à corps** : événement de coup posé à la fin du délai pré-hit.
- **À distance** : à la fin du délai pré-hit, projectile lancé avec trajectoire parabolique. L'impact frappe **l'entité présente sur la case visée à l'arrivée** — si la case est vide à l'arrivée, c'est un **MISS** sans dégâts.
- **Splash damage** : préparé (rayon en cases), aucune unité ne l'utilise encore.
- **Anti-triche** : côté serveur, validation par horodatage de la dernière attaque (prévu) ; côté client, le délai pré-hit donne le feedback visuel via l'animation.

## 5. Construction de bâtiments

Poser un chantier, peons qui construisent, finalisation, annulation, destruction.

- Une **recette** définit footprint, coût (bois), travail requis, HP max, prérequis (autres bâtiments terminés), composants ajoutés à la fin, scène display.
- **Footprint non-rectangulaire** autorisé (L, T, U…).
- **Validation atomique** au placement : recette + faction + bois suffisant + footprint libre + cases dans le graphe A*. Si une condition échoue, **rien ne se passe** (event silencieusement consommé).
- **Démarrage à 1 HP** : le bâtiment apparaît en chantier avec 1 HP, monte linéairement jusqu'à HP max au fur et à mesure de la construction.
- **Chantier posé vide, peons rejoignent ensuite** : la pose d'un bâtiment ne désigne aucun peon. Le chantier apparaît avec 1 HP et attend. Le joueur sélectionne ses peons et clique droit sur le chantier pour leur ordonner de rejoindre. N'importe quel peon avec capacité de construction peut rejoindre n'importe quel chantier de sa faction, à n'importe quel moment, et plusieurs peons peuvent travailler simultanément.
- **Cadence de construction** : modèle aligné sur le combat — chaque peon émet un **hit unitaire** toutes les `1 / work_per_second` secondes, **uniquement quand il est adjacent** (Chebyshev = 1) à au moins une case du footprint.
- **Approche automatique** : si le peon est hors d'atteinte, un ordre de déplacement est posé vers la position libre la plus proche d'une case adjacente au footprint. Si le chantier est totalement enclavé, le peon attend.
- **Annulation par le joueur** : possible **tant que le bâtiment est en chantier**. Le joueur sélectionne le chantier et presse **Delete**. Effet : libération du footprint, **remboursement à 100 %** du coût bois, détachement de tous les peons, destruction du chantier. Sans effet sur un bâtiment terminé.
- **Destruction par l'ennemi** : **aucun remboursement**, qu'il s'agisse d'un chantier ou d'un bâtiment terminé. Les peons rattachés sont automatiquement libérés.
- **Finalisation** : à `progress >= work_required`, le marqueur de chantier est retiré, les composants de "bâtiment fonctionnel" sont ajoutés (chacun **dupliqué** pour ne pas partager l'instance entre bâtiments d'une même recette), peons libérés.

### Flow joueur (UI → placement → construction)

- **Panneau de production** permanent dans le HUD, un bouton par recette disponible. Chaque bouton montre l'icône, le nom et le coût. Un bouton est **grisé** quand le stockpile de bois est insuffisant ou qu'un prérequis manque (rafraîchi en continu). Une **hotkey** dédiée par recette ouvre directement le mode placement (équivalent à cliquer le bouton actif).
- **Mode placement** : entrée par clic sur un bouton actif ou hotkey. Le curseur est remplacé par un **fantôme** du footprint qui suit la cellule sous la souris (l'ancre du footprint = la cellule pointée). Le fantôme se met à jour à chaque frame.
- **Validation visuelle temps réel** (trois états) :
  - **Vert** : toutes les cases du footprint sont dans le graphe A* et libres, bois suffisant, prérequis satisfaits — pose autorisée.
  - **Rouge** : au moins une case hors graphe ou occupée — le terrain rejette.
  - **Jaune** : terrain OK mais bois insuffisant ou prérequis manquant — il manque autre chose que de l'espace.
  La validation finale est faite côté serveur au moment du clic ; si l'état change entre le hover et le clic, la pose est silencieusement rejetée.
- **Pose** : clic gauche sur cellule valide. Le mode se referme, le chantier apparaît à 1 HP, le bois est débité. Clic gauche sur cellule invalide : ignoré, on reste en mode placement.
- **Sortie sans poser** : clic droit ou Escape ferment le mode sans rien débiter ni poser.
- **Suivi visuel du chantier** : animation dédiée "construction" pendant le travail, animation "idle" une fois fonctionnel. Les HP croissent linéairement de 1 vers `max_hp` au fur et à mesure de la progression — la barre de vie sert d'indicateur de progression.

## 6. Économie / ressources

Stockpile par faction, trois ressources (bois, nourriture, or).

- Le **bois** est la seule ressource opérationnelle aujourd'hui (coût des bâtiments, collecte sur arbres).
- **Nourriture et or** : présents dans le modèle, pas encore consommés/produits. Prévus pour les recrutements d'unités (basiques / avancées). La nourriture couvre aussi la viande (`meat`) — un mouton produit de la `food`, pas une ressource distincte.
- **Sources de ressources** : entités physiques avec une réserve finie (`amount_remaining`).
  - **Arbre** : source de bois, réserve typique de quelques hits, claim exclusif des 4 quadrants de sa case (la case reste traversable au centre — la souche restante reste contournable). Aucune régénération.
  - **Gisement d'or** *(prévu)* : footprint multi-cases, peons hidden pendant l'extraction puis visibles avec leur charge. Aucune régénération.
  - **Mouton** *(prévu)* : occupe une case, ne bloque pas A*, produit de la `food`.
- **Modèle de collecte** : *charge transportée* (style C&C / Warcraft, pas Dune II). Le peon reste à portée, frappe à cadence régulière, accumule une charge en mains, retourne au dépôt vider, repart.
  - **Cadence et payload dictés par la source** : chaque source porte sa propre période entre deux hits et la quantité prélevée par hit. L'arbre fait beaucoup de petits hits, la mine fait un seul gros hit. Le peon ne porte qu'un multiplicateur de cadence (1.0 par défaut, prévu pour des upgrades).
  - **Cooldown par peon** : plusieurs peons sur une même source travaillent indépendamment (throughput ~linéaire avec le nombre de peons).
  - **Charge** : entière, capacité fixe par peon. Un peon ne mélange pas les types de ressources — il vide avant de charger autre chose.
  - **Source épuisée pendant la collecte** : l'ordre du peon est libéré silencieusement, le peon devient idle. Le joueur redonne un ordre. Aucune ressource n'est gaspillée.
- **Dépôt** : *charge transportée → dépôt physique*. En option A, un seul bâtiment par faction sert de dépôt (le Castle, qui accepte les trois ressources). Plus tard : entrepôts spécialisés possibles. Le peon résout son dépôt paresseusement quand sa charge devient pleine ; si aucun dépôt n'existe, il attend avec la charge dans les mains.
- **Règle de remboursement** : intégral sur annulation volontaire d'un chantier, **aucun** sur destruction ennemie.

## 7. Factions

Opposition PLAYER vs ENEMY, séparation contrôlable / non contrôlable.

- **Deux factions** : `PLAYER` et `ENEMY`. Enum extensible (alliés, neutres prévus).
- Une **entité Faction** par camp porte le **stockpile** ; chaque unité porte aussi son appartenance (redondance transitoire, refactor relationnel prévu).
- **Le flag contrôlable est indépendant de la faction** : c'est ce flag — pas l'appartenance au camp — qui détermine qui reçoit des ordres du joueur local. Une unité alliée peut être non-contrôlable.
- **Ciblage** : amis/ennemis par comparaison de `team`. La détection auto ignore les unités du même camp.
- **Brouillard de guerre (multijoueur)** : un joueur ne voit que les entités révélées par la vision de ses unités et bâtiments. Le terrain non encore exploré est masqué (noir) ; une zone déjà vue mais hors de portée de vision reste affichée en mémoire, assombrie. Un **bâtiment** déjà vu reste affiché (fantôme grisé, à sa dernière position connue) jusqu'à un nouveau regard sur son emplacement ; une **unité** ennemie hors vision disparaît et réapparaît quand elle rentre dans le champ de vision. En solo, tout est visible.

## 8. Unités

Système de **recettes** qui instancie des unités avec stats configurables.

- Modèle **recette → factory → entité** : la recette ne touche pas au monde, elle produit un agrégat. La factory parente le display, réserve la place, enregistre l'entité.
- **Échec gracieux** : si la case est pleine au spawn, le display est nettoyé et rien n'est créé.
- Unités présentes :
  - **Warrior** (Knights) : infanterie contrôlable, càc, hp=100, vitesse=80, portée=1, windup=1.0, aggro=3.
  - **Torch** (Goblins) : infanterie, càc, profil "harceleur" — plus rapide (100), plus fragile (60), windup plus court (0.8), dégâts plus faibles (8).
- Une recette peut servir **indifféremment** pour le joueur ou l'IA — c'est le contexte de spawn qui décide du camp.
- **Recrutement d'unités depuis bâtiments** : disponible. Un bâtiment terminé portant une capacité de production expose dans le HUD un bouton par unité produisible. Le clic spawne instantanément l'unité à un point fixé par la recette du bâtiment (typiquement à la porte / sortie visuelle), puis l'envoie automatiquement vers une zone de rassemblement (rally) définie sur la même recette. Le rally se **remplit de façon groupée, case par case** : les recrues bouchent d'abord les places d'une case avant de passer à la suivante, dans un ordre fixe autour du point de rassemblement — elles se regroupent au lieu de s'éparpiller, et les trous laissés par des unités reparties sont recomblés par les recrues suivantes. En cas de saturation totale de la zone, l'unité reste immobile à son point de spawn (aucune superposition créée). L'ordre de déplacement vers le rally est de priorité auto — un clic droit du joueur l'écrase normalement. Le bouton n'apparaît dans le HUD que tant qu'au moins un bâtiment éligible existe (modèle "apparition à la disponibilité", pas de bouton grisé). V1 : Castle → Warrior. Durée de production et coût en ressources non encore implémentés (instantané et gratuit).

## 9. Mort et destruction

Suppression propre des entités quand HP atteint 0.

- **Toute modification de HP** passe par un setter unique : déclenche l'événement de dégâts (animation) puis marque l'entité pour suppression si HP ≤ 0.
- **Cleanup centralisé** selon les composants présents : libération de la place occupée (unité) ou du footprint (bâtiment), suppression du display, détachement des peons attachés à un chantier détruit.
- **Animation terminale** : à la suppression d'une entité (mort d'unité, destruction de bâtiment), une animation décorative configurée par recette est jouée à la dernière position connue. L'entité logique est cleanup immédiatement — l'animation est un FX détaché qui s'auto-supprime à la fin. Une entité sans animation configurée disparaît silencieusement.
- **Déplétion d'une source de ressource** (voie distincte de la mort par HP) : quand la réserve d'une source tombe à zéro, l'entité **survit en tant que décor passable** (souche d'arbre, mine inactive, etc.). Les places qu'elle occupait sont libérées, la source n'est plus une cible valide pour un ordre de collecte, et sa machine d'état d'animation transite naturellement vers son état terminal (ex. Cut pour l'arbre) — pas de FX détaché, pas de cleanup. La souche reste indéfiniment sur le terrain.
- **Soin** : pas d'événement de dégât si la variation de HP est positive.

## 10. Rendu et animation

Séparation stricte logique (modèle) / vue (display), animation pilotée par état.

- **Source de vérité** : la position logique de l'unité. Le système de rendu pousse cette valeur vers la scène display. **Aucun autre code** ne doit modifier la position d'affichage directement.
- **État d'affichage** calculé à partir des composants présents, dans un **ordre de priorité strict** :
  ```
  UNDER_CONSTRUCTION > BUILDING > GATHERING > REPAIRING > MOVING > ATTACKING > IDLE
  ```
- **MOVING écrase ATTACKING** : tant qu'un path existe, l'unité court vers la cible. L'animation d'attaque ne démarre qu'une fois immobile à portée.
- **Facing override en ATTACKING** : l'unité regarde **vers la cible**, pas vers sa dernière direction de mouvement.
- **Modifier "carrying"** *(orthogonal à l'action)* : quand un peon a une charge en mains, la ressource apparaît visuellement sur lui. Ce modifier coexiste avec les actions IDLE et MOVING (le peon se déplace ou attend avec sa charge), mais est ignoré pendant GATHERING ou BUILDING (anim dédiée).
- **Cadence** : simulation/logique **au fil de l'eau** (temps réel), rendu au frame-rate. Pas de tick de simulation à 10 Hz. Le 10 Hz est la fréquence de réplication des snapshots réseau (serveur → clients) ; l'interpolation des entités distantes entre snapshots (côté client) n'est pas encore implémentée.

## 11. Réseau et autorité serveur (architecture en place, non branchée)

Architecture authoritative-server prévue dès la base. Le pipeline d'entrée
côté client est en place et fonctionne en boucle locale (loopback) ; la
couche réseau elle-même n'est pas encore branchée.

Pipeline complet, du joueur au monde :

```
   Joueur ──► Périphériques ──► Acteur d'entrée
                                       │
                                       ▼
                              Routeur d'événements
                                       │
                              ┌────────┼────────┐
                              ▼        ▼        ▼
                         Action     UI        Intention
                         locale     directe   (réseau-able)
                              │                  │
                              └────► Passerelle ◄┘
                                     client
                                       │
                                       ▼
                                (réseau ou loopback)
                                       │
                                       ▼
                              Séquenceur autoritaire
                                       │
                                       ▼
                                Monde du jeu
                               (fil de l'eau)
                                       │
                                       ▼
                                  Diffusion
                                   filtrée
                                       │
                                       ▼
                              Passerelle client
                                       │
                                       ▼
                                Monde répliqué
                                       │
                                       ▼
                                 Rendu 60 Hz
```

1. **Le périphérique** émet une action brute (clic, touche, drag).
2. **L'acteur d'entrée** qualifie le geste (drag vs clic, modifier actif).
3. **Le routeur** interprète l'action selon le contexte de jeu courant
   (sélection, ce qui est sous le curseur, mode UI) et produit soit une
   **action locale** (sélection, caméra, mode UI), soit une **intention**
   de gameplay (déplacement, attaque, collecte, construction).
4. **La passerelle client** est le point unique d'écriture du monde répliqué.
   Les actions locales sont appliquées immédiatement. Les intentions sont
   envoyées au serveur (ou rebouclées en mode solo) avec un horodatage client
   (debug / future lag-comp) ; l'ordre d'application est fixé par le serveur.
5. **Le séquenceur autoritaire** valide (rejet des intentions invalides),
   ordonne par **numéro de séquence serveur monotone** attribué à l'arrivée
   (traitement au fil de l'eau), journalise (append-only pour **audit /
   anti-triche / débogage**), injecte
   dans le monde autoritaire.
6. **La diffusion** retournera aux clients le résultat observable, filtré
   par la visibilité de chaque joueur (brouillard de guerre). Ne contient
   jamais d'intentions brutes — uniquement leurs conséquences.

- **La sélection ne transite jamais par le réseau** : elle vit dans l'action
  locale et reste confinée au client.
- **Positions de gameplay sur le wire** : une destination de déplacement est
  transmise sous forme de **case** (coordonnées entières de grille), jamais en
  coordonnées flottantes ; une cible d'attaque ou de collecte est transmise par
  **identifiant d'entité**, la position d'engagement étant recalculée par la
  simulation. Cela évite toute divergence de flottants sur le wire (représentation
  canonique) — ce n'est **pas** une garantie de re-simulation à l'identique (la
  sim est fil-de-l'eau, non déterministe).
- **Anti-triche cooldown** : client = feedback visuel, serveur = validation
  par horodatage.
- **Replay** : par **enregistrement du flux de snapshots** (serveur, ou POV client
  filtré par le brouillard de guerre), rejoué via le chemin d'application client —
  **pas** de re-simulation à partir du journal d'intents (la sim est fil-de-l'eau,
  non déterministe). Non implémenté.

## 12. Scènes de test (état actuel jouable)

- **test_01** : un warrior, sélection au clic, déplacement au clic droit.
- **test_02** : spawn dynamique — **Ctrl+clic** = warrior allié, **Shift+clic** = torch ennemi. **Clic droit intelligent** : si un ennemi est sur la case, c'est un ordre d'attaque ; sinon c'est un déplacement. Permet de tester la cohabitation de plusieurs unités sur une même case et le combat.
- **test_04** : collecte de bois — **Ctrl+clic** = peon contrôlable, **Shift+clic** = arbre. **Clic droit intelligent** : si une source est sur la case, c'est un ordre de collecte ; sinon c'est un déplacement. Au démarrage, un Castle PLAYER sert de dépôt et la faction démarre avec un stockpile vide. Permet de tester le cycle complet source ↔ dépôt et l'épuisement des sources.
- **test_07** : pose de bâtiments — un House présélectionné, mode placement actif au démarrage. **Ctrl+clic** = warrior allié, **Shift+clic** = warrior ennemi (pour tester les collisions de footprint). **Clic gauche** sur cellule valide = pose. **Clic droit / Escape** = sort du mode placement. **F1** = ré-entre en mode placement. Le House se pose à 1 HP (chantier vide, sans peons attachés).
- **test_08** : pipeline d'entrée G.U.I.D.E complet — première scène à exercer la chaîne `InputManager → EventRouter → ClientGateway → LocalSequencer → ECS`. **Ctrl+clic gauche** = spawn warrior allié (debug, `_input` direct hors pipeline). **Clic gauche** = sélection, **Shift+clic** = sélection additive (via `additive_modifier`), **drag** = box select. **Clic droit** = ordre contextuel move/attack. **Ctrl+clic droit** = patrouille (stub côté EventRouter, via `patrol_modifier`). Sert de référence d'intégration pour les scènes suivantes.
- **test_09** : intégration des quatre fonctionnalités déjà validées isolément dans une seule scène — pose de bâtiment, spawn d'unités, sélection, ordres de mouvement et d'attaque — augmentée du **recrutement d'unités depuis bâtiment**. Au démarrage, un Castle PLAYER déjà terminé est présent (dépendance temporaire — il n'y a pas encore de peon pour construire un chantier dans cette scène). Trois boutons en bas d'écran : **Castle** entre en mode placement (fantôme 2×2 vert/rouge qui suit la souris, clic gauche pose, pose successive, clic droit ou Escape sort) ; **Warrior** est désormais un bouton de **recrutement** — visible tant qu'au moins un bâtiment Castle terminé existe pour le joueur, son clic spawne un Warrior à la porte du Castle qui se dirige automatiquement vers le rally point ; **Torch** conserve son mode click-to-spawn debug et spawne une unité ennemie non contrôlable à chaque clic gauche. Les modes placement et spawn Torch sont mutuellement exclusifs (le bouton Warrior, lui, émet directement un Intent et n'entre dans aucun mode). En dehors d'un mode actif, les contrôles standards s'appliquent : clic gauche = sélection, drag = box select, shift+clic = additive, clic droit = ordre contextuel de mouvement ou d'attaque selon ce qui est sous le curseur. Les chantiers posés via le bouton Castle restent à 1 HP (pas de peon dans la scène).

---

## Fonctionnalités prévues mais non implémentées

- **Collecte de bois** opérationnelle ; collecte d'or et de nourriture (mine, mouton) à brancher selon le même modèle.
- **Réparation** d'unités/bâtiments (ordre posé, système absent).
- **Recettes archer + projectile** : capabilities et displays prêts (flèche, dynamite, TNT), pas de recette `Archer` ni `Pawn`.
- **Splash damage** : structure en place, aucune unité ne l'utilise.
- **Formation de groupe** : placement déterministe en quinconce pour un ordre multi-unités (aujourd'hui : chaque unité prend la première place libre à l'arrivée, ordre dépendant de l'arrivée).
- **Évitement fluide en transit (steering)** : aujourd'hui l'évitement est discret (attente sur place puis, en blocage dur, recul d'une position). Une déflexion latérale plus fluide et le déplacement d'une unité posée bloquante restent prévus.
- **Couche réseau** : sequencer existe, transports ENet / Steam disponibles, mais pas branchés.
- **Interpolation client 60 Hz** sur snapshots serveur 10 Hz.
- **Replay** par enregistrement et relecture du flux de snapshots (pas de re-simulation).
- **UI de jeu** : barres de vie, panneaux d'inspection des bâtiments sélectionnés, indicateurs de ressources globales (les boutons de production d'unités depuis bâtiments existent au V1 sous forme minimale — apparition/masquage à la disponibilité, un bouton par couple unité×bâtiment ; un HUD dynamique listant les productions du bâtiment sélectionné est prévu en V2). Le panneau de production de **bâtiments** est couvert par la spec construction.
- **Pipeline d'inputs G.U.I.D.E sur les autres scènes test** : exercé sur `test_08` uniquement à ce jour. Les autres scènes (`test_01` à `test_07`) utilisent encore l'input direct dans `_input`. Migration progressive prévue.
- **IA ennemie** : pas de comportement scripté ni de directeur de partie.
- **Conditions de victoire / défaite** : non définies.
