# Référence stabilisée (à consulter)

- **`docs/project/ARCHI_PATHFINDING.md`** — source de vérité de l'archi pathfinding (lots, décisions §5, signature MapManager §3.7, règles d'or §9). Si tu changes d'avis sur un point, c'est là qu'on l'écrit.
- **`docs/project/SPECS.md`** — fonctionnel à jour, vocabulaire "node/quinconce/position", §3 mentionne "Formation de groupe" en hors-scope.
- **`docs/project/ARCHI_TIMERS.md`** — pattern timer ECS, à jour.
- **`docs/project/AGENT_ONBOARDING.md`** — procédure agent, à jour.

# Code en place (source de vérité technique)

- `res://map/pathfinder_graph.gd` — `PathfinderGraph`, build quinconce, lookup id↔world.
- `res://map/map_manager.gd` — API node-id-based, `graph` exposé public.
- `res://shared/node_query.gd` — filters/scorers composables (`free_node`, `enemy_of`, `adjacent_to_footprint`, `in_world_range`, etc.).
- `res://ecs/components/c_grid_node.gd` / `c_node_reserved.gd` / `c_node_blocked.gd` — composants spatiaux.
- `res://ecs/components/c_path.gd` — hybride `node_ids` + `world_positions`.
- `res://debug/pathfinder_overlay.gd` — overlay réutilisable multi-path.
- Systèmes refondus : `s_pathfinding`, `s_movement`, `s_behaviour`, `s_attack`, `s_detection`, `s_gather`, `s_build_order`.

# Mis de côté (n'utilise plus comme référence)

- Toutes les options écartées : cells 32×32, Chebyshev partout, Chebyshev≤2/Euclidien>2, cohabitation transitoire, fusion MapManager+Graph, adressage `Vector2i`/`Vector2`, formation déterministe.
- Itérations intermédiaires du doc (avant figeage §4-§5).
- Nommage historique (`QuincunxPathfinder`, `QuincunxOverlay`, `C_Slot*`, `slot_index`, `target_slot_index`).
- Spike isolé (`res://spikes/` n'existe plus).

# Restes à traiter (non urgents)

- Renommage cosmétique `C_Projectile.target_slot` → `target_cell` (3 fichiers, code uniquement).
- Tests visuels in-game (`test_01/02/04`) à rejouer manuellement.
