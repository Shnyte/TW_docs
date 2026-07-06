# Archives — Construction & recrutement

!!! abstract "Historique de motivation — non maintenu"
    Ces trois notes retracent l'exploration du flow joueur de construction
    de bâtiments et de recrutement d'unités. Elles ne décrivent **pas**
    l'état courant du code. Pour le comportement maintenu, voir
    [Construction](../../design/BUILDING_CONSTRUCTION.md) et
    [Recrutement](../../design/RECRUITMENT.md). Les documents originaux
    complets restent dans le dépôt Godot.

## Flow joueur de construction (BUILD_FLOW)

**Exploré.** Concevoir le flow complet UI → placement → construction en
s'appuyant sur la simulation ECS déjà en place (`PlacementSystem`,
`ConstructionSystem`, `BuildCancelSystem`). Modèle Command & Conquer 1995 :
le joueur pose un **chantier vide**, puis ordonne à des peons de le rejoindre
par clic droit — les deux gestes sont découplés.

**Décidé.** Le mode placement vit dans un `PlacementController` (node de
scène, pas dans l'`EventRouter` qui reste un routeur sans état). Le fantôme
suit la cellule sous la souris (origine = coin haut-gauche du footprint) avec
validation visuelle temps réel (vert / rouge / jaune). Un `BuildingCatalog`
(`Resource` possédée par la scène, **pas** autoload) résout `recipe_id →
BuildingRecipe`, avec séparation conceptuelle catalogue client / serveur.
Deux sequencers distincts sont posés : `LocalSequencer` (tuyau pur, solo /
loopback) et `AuthoritativeSequencer` (futur, multi). Annulation via sélection
du chantier + touche Delete. Catalogue V1 : House, Tower, Castle (Knights).
Nouvel Intent `AssignBuildersIntent { builder_ids, target_id }`.

**Supersédé.** Note de motivation initiale — les décisions structurantes
(catalogue non-autoload, deux sequencers, chantier vide + attachement des
peons) sont passées dans la conception maintenue. Le détail V1 (catalogue à
trois recettes, flag et pseudo-code) est figé ici à titre historique.

*Statut : archivé — motivations reprises dans la doc de conception maintenue.*

## PlacementController V2 (preview via TileMapLayer)

**Exploré.** Refonte ciblée du **rendu** du fantôme de placement, sans
toucher au flow gameplay. Objectif : supprimer le sous-arbre de `ColorRect`
enfants et dessiner le footprint preview directement sur le `TileMapLayer`
existant `UILayers/BuildingLayer` (tuiles OK / KO déjà présentes dans le
tileset).

**Décidé.** Le `PlacementController` passe de `Node2D` à simple `Node` (plus
aucun rendu propre). Rendu cellule par cellule via `set_cell` / `erase_cell`
ciblés — chaque cellule affiche **sa propre validité** (verte si libre, rouge
sinon), et non un état global. La position du curseur est lue en pull-based
via un nouveau getter `InputManager.get_pointer_world_position()`, plus de
`get_global_mouse_position()`. Mode **single-shot** : un commit valide émet le
`BuildIntent` puis sort immédiatement du mode. La revalidation au commit
rappelle `is_footprint_free` pour éviter toute race rendu/commit.

**Supersédé.** Note d'implémentation de refonte — le comportement gameplay
était inchangé (single-shot déjà implicite dans BUILD_FLOW §3). Détails de
rendu et de câblage de scène figés ici à titre historique.

*Statut : archivé — refonte de rendu livrée, comportement gameplay inchangé.*

## Flow de recrutement d'unités (RECRUITMENT_FLOW)

**Exploré.** Permettre au joueur de recruter une unité depuis un bâtiment
terminé de sa faction, en basculant du mode debug click-to-spawn vers une
vraie mécanique de production. Périmètre V1 : Castle → Warrior. L'unité spawne
à un point de sortie défini sur la recette, puis reçoit un ordre automatique
vers un point de rassemblement (rally point).

**Décidé.** Un `UnitCatalog` minimaliste (`StringName → PackedScene`,
`Resource` possédée par la scène) résout l'unité. La recette porte
`produces`, `spawn_offset_world`, `rally_offset_world` (offsets en pixels
relatifs à l'origine du footprint). Un composant `C_ProductionCapability`
transporte ces données ; un observer `o_production_capability_added` résout
les node_ids spawn / rally à la finalisation. Nouvel Intent
`RecruitIntent { building_id, unit_id }`. `UnitFactory.spawn_prefab_at_node`
spawne au node préféré avec fallback sur les autres nodes de la cellule.
Un `ProductionButton` (Button custom) sonde l'éligibilité par polling et se
rend visible seulement si un producteur existe. Recrutement instantané (pas de
durée V1). Un flag temporaire `instant_complete` posait un Castle fonctionnel
sans passer par un chantier.

**Supersédé.** La recherche du node libre au rally et le claim associé,
initialement dans `_translate_recruit`, ont été déplacés dans
`PathfindingSystem` (cf. archives [Claims & occupation](claims.md), Phase 2) —
le sequencer se réduit à spawner puis émettre un `Behavior.emit_command MOVE
AUTO` vers le rally. Le reste des décisions structure la conception maintenue.

*Statut : archivé — claim de rally déplacé dans PathfindingSystem, reste repris en conception.*
