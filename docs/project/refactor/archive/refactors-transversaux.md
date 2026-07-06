# Archives — Refactors transversaux

!!! abstract "Historique de motivation — non maintenu"
    Ces refactors sont livrés. La source de vérité vivante est
    [Conventions & API](../../ARCHITECTURE.md) pour l'API `MapManager` et
    [Cadencement ECS](../../design/ECS_SCHEDULING.md) pour les groupes de
    systèmes et l'ordre de tick. Les originaux détaillés restent dans le
    dépôt Godot.

## MapManager hors autoload

**Exploré.** La sortie de `MapManager` de l'autoload : chargé au boot du
process, il restait du poids mort dans les contextes sans partie (menu,
lobby, écran de fin). Trois options comparées — façade statique + core
RefCounted, service locator sur `ECS.world`, lazy autoload — sur le coût aux
~45 call sites, le lifecycle et l'adéquation à la cible mono-partie-par-process.

**Décidé.** Façade statique `class_name MapManager extends Object` déléguant
1-pour-1 à une instance runtime `MapManagerCore` (RefCounted), installée par
la scène de jeu via `MapManager.install(layer)` et libérée par
`MapManager.dispose()` au teardown. Les call sites restent inchangés. `extends
Object` (jamais instanciée) rend tout `new()` accidentel visible. Convention
retenue : `install` en `_ready`, `dispose` en `_exit_tree`, une seule
installation à la fois.

**Supersédé / exécuté.** Livré le 2026-05-24, smoke runtime des 4 tests validé
par l'utilisateur. `PathfinderGraph` basculé en `RefCounted` dans la foulée.
Incident notable mémorisé : déclarer `class_name MapManager` échoue au parse
tant que l'ancien autoload vit en mémoire — retirer l'entrée de `project.godot`
puis **redémarrer l'éditeur** avant d'appliquer la façade. L'API vivante est
consignée dans [Conventions & API](../../ARCHITECTURE.md).

*Statut : exécuté 2026-05-24 ; API à fondre dans ARCHITECTURE.md, probe
test_06 supprimable.*

## Groupes de systèmes & helper de tick

**Exploré.** Deux problèmes liés du cadencement GECS : la double source de
vérité du groupe (`group = "..."` dans chaque `_init()` *et* containers dans
la scène), et une répartition dégénérée où 15 systèmes sur 19 vivaient dans un
groupe `physics` fourre-tout — bloquant pour la cible 10 Hz authoritative-server.

**Décidé.** Deux commits. D'abord source unique via le scene tree : le nœud
GECS `SystemGroup` écrase la propriété `group` par le nom du parent, un helper
`DefaultSystems` (attaché à la racine `Systems`) centralise l'ordre de tick via
`LOGIC_GROUPS` / `RENDER_GROUPS`, et les 4 scènes test sont uniformisées sur
`default_systems.tscn` (plus aucun `add_system` manuel). Ensuite redistribution
sémantique en 7 groupes (`input`, `physics`, `simulation`, `background`,
`run-last`, `animation`, `render`), avec `animation` passé en `_process` et
`pathfinding` en `_physics_process`. Les `deps()` cross-group sont préservées
par l'ordre de `LOGIC_GROUPS`.

**Supersédé / exécuté.** Phase 1 + Phase 2 exécutées le 2026-05-22 en une
session ; `refs_validate_project` = 0 issue, runtime laissé à valider par
l'utilisateur. Les conventions vivantes (grille des 7 groupes, ordre de tick)
sont dans [Cadencement ECS](../../design/ECS_SCHEDULING.md).

*Statut : exécuté 2026-05-22 (code + AGENT_ONBOARDING) ; smoke runtime et
référence pérenne ARCHI_SYSTEM_GROUPS restants au moment de l'archive.*
