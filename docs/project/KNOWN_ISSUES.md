# Défauts connus — Tiny_Warriors

Registre des **bugs / défauts identifiés à traiter ultérieurement** (hors du scope
de la tâche en cours au moment de leur découverte). Complémentaire de :
- `SPECS.md` — comportement fonctionnel **cible** (ce que le jeu *doit* faire) ;
- `docs/project/design/` — specs design par thème.

Un défaut ici = le **code diverge d'un comportement déjà spécifié** (ou un bug
observé). Une *feature non encore spécifiée* va dans SPECS (« prévues mais non
implémentées »), pas ici.

**Format d'une entrée** : `## KI-<n> — <titre>` + statut, symptôme, comportement
attendu (réf. SPECS), analyse à date, fichiers pertinents, dépendances.

---

## KI-1 — Auto-combat réactif ne se déclenche pas (réseau)

**Statut** : ouvert. Découvert le 2026-07-03 pendant la migration split
client/serveur (`design/CLIENT_SERVER_SPLIT.md`). **Confirmé pré-existant** — pas
causé par le split (toute la logique combat/détection est byte-identique à
`pre-split` ; seul le déplacement de fichiers a eu lieu).

**Symptôme** : en réseau (1 serveur + 2 clients), aucune unité n'attaque
**automatiquement** l'autre. L'attaque **manuelle** fonctionne (corrigée, cf. plus
bas). L'auto-combat, non — y compris quand une unité **immobile est attaquée**.

**Comportement attendu (`SPECS.md §4 Combat`)** :
- La détection auto ne scanne **que les unités en transit** (path actif) — une unité
  immobile n'aggro pas. **C'est intentionnel** → « unité à l'arrêt qui n'initie pas »
  est **conforme**, pas un bug.
- MAIS **riposte automatique** : une unité capable de combattre qui **subit des
  dégâts** et n'est pas déjà engagée **contre-attaque** son agresseur. → une unité
  immobile **attaquée doit riposter**. Si l'ennemi attaqué ne riposte pas → **défaut**.

**Analyse à date** :
- Le serveur tique bien **tous** les groupes LOGIC (`AuthoritativeSequencer` instancie
  le `default_systems` complet, `tick_logic` inclut `perception` + `decision`) → la
  détection tourne côté serveur.
- La détection est **mode-agnostique** (mêmes systèmes solo/serveur). Le gap n'est
  donc probablement **pas** l'auto-détection (transit-gated, intentionnel) mais la
  **riposte** (SPECS §4), ou une interaction spécifique.
- **Non tranché** : le premier pas est de **reproduire en solo** le scénario exact
  (unité immobile attaquée → riposte-t-elle ?). Si identique en solo → défaut
  mode-agnostique (riposte non/mal implémentée). Si OK en solo mais KO en réseau →
  vrai delta réseau à creuser.

**Correctif déjà livré (attaque MANUELLE, connexe — pas ce défaut)** :
`input/event_router.gd::_find_enemy_at_cell` requérait `C_GridSpot` (état spatial
**serveur** non répliqué) → impossible de cibler un ennemi **répliqué** → clic droit =
MoveIntent au lieu d'AttackIntent. Corrigé en query `[C_Faction, C_Movable]` (présents
en solo **et** sur la réplique). L'auto-combat est un défaut **distinct**.

**Fichiers pertinents** :
- `common/ecs/systems/s_detection.gd` — query `with_all([C_Detection, C_Path, C_GridSpot, C_Faction])` (le gate `C_Path` = détection transit-only, intentionnel).
- `common/shared/ecs_helpers.gd::find_closest_enemy`.
- L'implémentation de la **riposte** (à localiser : observer sur dégâts, ou `s_damage`/`s_attack`).
- `SPECS.md §4`.

**Dépendance** : à traiter **après** le commit de la migration split (le code combat
vit désormais sous `common/…`).
