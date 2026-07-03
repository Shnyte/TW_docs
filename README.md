# TW_Docs — Documentation Tiny Warriors

Documentation de conception, specs et architecture du projet **Tiny Warriors**
(RTS 2D top-down, Godot 4.6.2, ECS via GECS, multijoueur authoritative-server).

Ce dépôt est **dédié aux docs** (pas un projet Godot). Le code vit dans trois
dépôts issus du split client/serveur (2026-07) :

- **`TW_common`** — bibliothèque de code partagé (ECS, wire réseau, modèle spatial,
  helpers, prefabs), montée en sous-module `res://common` dans chaque coquille.
- **`TW_client`** — coquille cliente (rendu, input GUIDE, fog, gateway).
- **`TW_server`** — coquille serveur autoritaire headless (sans GUIDE).

## Points d'entrée

- `docs/project/AGENT_ONBOARDING.md` — onboarding agent (rôles, règles d'outillage).
- `docs/project/SPECS.md` — source de vérité **fonctionnelle**.
- `docs/project/ARCHITECTURE.md` — conventions et API internes.
- `docs/project/design/` — source de vérité **architecturale** par thème (dont
  `CLIENT_SERVER_SPLIT.md`, la spec de la migration client/serveur).
