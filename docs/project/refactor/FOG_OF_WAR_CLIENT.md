# Fog-of-war client — rendu tri-état (moitié client du fog-of-war)

> **⟳ Évolution 2026-06-17 (uniformisation inter-specs).** Sections modifiées depuis la version
> d'origine : **§5, §6**. Détail dans `NET_SPECS_REVIEW.md §8`.

> **Statut : LIVRÉ (lot 6, 2026-06-28).** Rendu tri-état client implémenté et validé
> observationnellement (1 serveur + 2 clients ; `refs_validate_project`=0). Façade
> `FogManager` (`map/fog_manager.gd`, modèle + vue shroud) + `FogSystem`
> (`ecs/systems/s_fog.gd`, groupe client-only `fog` tiqué par `RemoteSequencer` hors
> `RENDER_GROUPS`). Câblage : shroud `TileMapLayer` + install/dispose dans
> `net/client_main.gd`. Voir le journal `NET_SPECS_REVIEW.md §9 (g)`.
> **Moitié CLIENT / rendu** du fog-of-war. La **moitié SERVEUR / anti-triche**
> (interest management, composants `C_Vision` / `C_Net_Vision`, contrat) est
> `NET_FOG_OF_WAR.md` (LIVRÉ lot 2).

> **⚠ À RETRAVAILLER (finitions, non engagé).** Le rendu v1 est **fonctionnel mais
> volontairement brut** : tileset shroud construit au runtime (carré noir opaque +
> carré gris translucide). À reprendre en phase de finition : **dessiner des tuiles
> de shroud plus appropriées** (bords, raccords entre cells, identité visuelle) et
> **revoir leur disposition** (mapping état→tuile, transitions). Le découpage
> modèle/vue/occultation (§4.0) isole déjà la **vue** : seul `FogManager.repaint_shroud()`
> + le tileset sont à retoucher, sans toucher au modèle ni à l'occultation. Le **shader**
> (bords doux, §4.1) reste l'autre option de polish différée.

---

## 1. Objet

Réaliser ce que le **joueur voit** : une couche de **fog-of-war** superposée à la
carte et aux entités, qui révèle progressivement le monde au fil de la vision des
unités/bâtiments du joueur, et masque le reste.

C'est un travail **purement client / rendu** : il ne touche ni le réseau ni la sim.
Il consomme la visibilité **locale** calculée à partir des `C_Vision` des entités
**possédées par le joueur** (présentes sur les répliques via `define_components`).

> **Pourquoi séparé du réseau.** L'interest management serveur (`NET_FOG_OF_WAR.md`)
> décide *quelles données* arrivent ; ce lot décide *ce qui est montré*. Les deux
> n'interagissent qu'à travers le **contrat §3** — une fois celui-ci fixé, ils se
> développent et se valident indépendamment (l'un par logs serveur, l'autre à l'œil).

---

## 2. Modèle tri-état (RTS classique)

Par cell (granularité du shroud), trois états :

| État | Terrain | Entités |
|---|---|---|
| **Non-exploré** | noir | rien (aucune réplique de toute façon, cf. anti-triche serveur) |
| **Exploré, non-visible** | shroud grisé | **bâtiments** déjà vus affichés **grisés** (fantôme, dernière position) ; **unités** cachées |
| **Visible** | plein | tout affiché normalement |

- La **visibilité locale** = union des disques `C_Vision` (Euclidien, cf.
  `NET_FOG_OF_WAR.md` §D4) autour des unités/bâtiments **du joueur**.
- La **mémoire d'exploration** (cells déjà vues) est persistée côté client pour le
  tier « exploré » (terrain + fantômes bâtiments).

---

## 3. Contrat d'intégration (miroir de `NET_FOG_OF_WAR.md` §5)

| Le SERVEUR garantit (lot réseau) | Le CLIENT doit (ce lot) |
|---|---|
| Réplique tout dans `C_Net_Vision` (marge au-delà de `C_Vision`). | **Cacher** toute entité/cell hors de la `C_Vision` locale. Les pré-spawns de la marge tombent **sous** le shroud → invisibles au joueur. |
| Protocole **position-only**, aucun flag `revealed`. | Calculer la FoW **localement** depuis les `C_Vision` des unités possédées ; aucune dépendance à une info serveur de révélation. |
| Garde les répliques de bâtiments **vus** hors-rayon (fantôme). | Afficher ces bâtiments **grisés** (tier exploré) ; les retirer quand le serveur les `ENTITY_DESPAWN` (réconciliation différée). |

**Conséquences** (déjà argumentées) : pas de flicker visuel au bord `C_Vision`
(réplique stable car `Net_Vision > Vision`) ; pop-in masqué (pré-spawn) ; le joueur
ne voit jamais la marge (sous shroud), seul un cheater RAM la « verrait » (fuite
bornée 1–2 cells, assumée — `NET_FOG_OF_WAR.md` D1).

---

## 4. Design d'implémentation (consolidé 2026-06-25, à confirmer à l'engagement)

> **Fait vérifié** : `e_warrior.define_components()` retourne `C_Vision` (`range_cells=6`) **et**
> `C_Net_Vision` (`range_cells=7`) → les **répliques portent `C_Vision`** (define_components est
> appliqué à l'instanciation, comme `C_Health`). Le calcul de FoW **local** est donc possible :
> union des disques `C_Vision` des répliques dont `owner_peer_id == my_peer_id` (filtrer l'owner ;
> ignorer la `C_Vision` des répliques ennemies). Carte actuelle 20×15 = **300 cells** → coût trivial.

### 4.0 Principe directeur — découpler 3 préoccupations orthogonales

Le **choix du renderer de shroud est secondaire** (swappable) si l'on sépare :

1. **Calcul d'état par cell** (le *modèle*) — système client-only qui rasterise les disques
   `C_Vision` des répliques **possédées** → ensemble des cells *visibles* ce frame, unionné dans
   une **mémoire d'exploration** (cells déjà vues). Cœur logique, **indépendant du rendu**.
   Amortissable (pas besoin de 60 Hz : la vision bouge lentement).
2. **Rendu du shroud terrain** (la *vue*) — **seule** préoccupation concernée par TileMapLayer vs
   shader. Doit être remplaçable sans toucher 1 ni 3.
3. **Occultation des entités** — par réplique, `display.visible` / `modulate` piloté par l'état de
   la cell de l'entité. Indépendant du renderer de shroud.

### 4.1 Rendu du shroud — **v1 = TileMapLayer d'obscurité** (shader différé)

- **v1 : 2ᵉ `TileMapLayer`** au-dessus du terrain, 3 tuiles : **noir opaque** (non-exploré),
  **gris translucide** (exploré), **vide/effacée** (visible). Raisons : granularité par cell =
  mapping direct du modèle tri-état (la mémoire d'exploration *est* l'état des tuiles) ; la carte
  **est déjà une `TileMapLayer`** en espace-monde → l'overlay scrolle avec la caméra gratuitement
  (un shader plein écran demanderait de remapper monde→écran via la transform caméra) ; **aucun
  shader** ; look *blocky* assumé et **raccord C&C 1995** ; coût trivial (300 cells).
- **Couches** : terrain → **shroud TileMapLayer** (au-dessus du terrain) → **entités** (y-sortées,
  au-dessus du shroud, visibilité basculée par cell). Le shroud n'assombrit que le terrain ; les
  fantômes de bâtiments restent dessinés par-dessus, grisés.
- **Polish différé (shader)** : si le damier dérange, remplacer **uniquement la vue** par un
  `ColorRect` plein écran + shader échantillonnant une petite `ImageTexture` (MAP_W×MAP_H, 1
  texel/cell, lissage bilinéaire → bords doux circulaires). Ce swap ne touche **ni** §4.0-1 **ni**
  §4.0-3. On ne paie pas le shader en v1 et la porte reste ouverte.
- **Écarté (v1)** : `Light2D`/`CanvasModulate` (révélation par cercles lumineux). Bords doux
  gratuits, mais lumières *live-only* → ne fournit ni le tier « exploré gris » ni les fantômes,
  qu'il faut de toute façon gérer par la mémoire par-cell + l'occultation entité → plus de pièces
  mobiles que la tilemap pour le même modèle.

### 4.2 Occultation des entités

Petit système **client-only** (horloge RENDU, groupe `render` ou un sous-groupe dédié `fog`) qui
lit la grille d'état et, par réplique :
- cell **visible** → `display` normal ;
- cell **explorée non-visible** + **bâtiment** → `modulate` gris (déjà figé : le serveur ne
  snapshote plus les fantômes) ;
- sinon (**unité** hors-vue) → `display.visible = false`.

Conforme au contrat §3 : le client cache localement ce qui est hors `C_Vision`, indépendamment de
la marge `C_Net_Vision` que le serveur a répliquée.

### 4.3 Mémoire d'exploration

Structure par cell (`jamais vu` / `exploré` / `visible-ce-frame`), p.ex. `PackedByteArray` indexé
`y*MAP_W+x` ou `Dictionary`. Le tier « visible » est recalculé chaque passe ; « exploré » est
**monotone croissant** (une cell vue le reste). **Par-partie** (réinitialisée à la session, pas
persistée disque).

### 4.4 Où ça vit dans la cadence ECS

Tout est **client-pur, horloge RENDU** (la réplique ne tique pas les groupes LOGIC). Le calcul
§4.0-1 peut être **amorti** (toutes les N frames). Ne touche **ni la sim ni le réseau** (contrat
§3). Aucun nouveau composant réseau.

---

## 5. Périmètre

**Dans ce lot** : rendu tri-état (shroud), révélation locale via `C_Vision`,
occultation des entités hors-visible, grisé des bâtiments explorés, mémoire
d'exploration.

- **FX de mort répliqué (`NET_FOG_OF_WAR §4.0`)** : à la réception d'un `ENTITY_DESPAWN`
  `reason=REMOVED`, le client pose `C_Terminate` sur la réplique → `TerminateAnimationObserver`
  (qui tourne aussi côté client) instancie le node FX détaché à la dernière position. Un
  `reason=FOG_EXIT` retire la réplique **silencieusement** (aucun FX). C'est le seul câblage
  « mort » côté rendu ; le FX lui-même est l'asset existant (`C_TerminateAnimation.scene`).
  **✅ DÉJÀ CÂBLÉ (lot 2)** : `ClientGateway._despawn_replica(handle, reason)` pose `C_Terminate`
  sur `REMOVED` et retire en silence sur `FOG_EXIT`. **Rien à refaire ici** — ce lot ne fait que
  s'assurer que l'occultation (§4.2) ne masque pas le FX (node détaché, déjà sibling hors-réplique).

**Hors de ce lot** : tout le réseau (`NET_FOG_OF_WAR.md`) ; les rayons/composants
(posés par le lot réseau) ; le contenu de snapshot (HP, skin…) ; les effets fins
(transition douce de shroud, etc. — polish).

---

## 6. Dépendances & impact

- **Dépend de** `NET_FOG_OF_WAR.md` (composants `C_Vision`/`C_Net_Vision` + interest
  serveur livrés, **raison de despawn §4.0**) et de `NET_OWNERSHIP_SESSION.md` (le client
  connaît **ses** unités).
- **SPECS.md** : ✅ **consigné** (§7 Factions) — ce lot **porte** la note fonctionnelle de fog
  (anti-doublon tranché — F7 de `NET_SPECS_REVIEW.md`), `NET_FOG_OF_WAR` n'y touche pas. Note :
  « En multijoueur, un joueur ne voit que les entités révélées par la vision de ses
  unités/bâtiments ; un bâtiment déjà vu reste affiché (fantôme) jusqu'à un nouveau regard sur
  son emplacement. »
- **ARCHITECTURE.md** : ✅ **consigné** (§6 Logique vs rendu — sous-section overlay FoW client).
