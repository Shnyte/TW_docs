# Archives — Claims & occupation

!!! abstract "Historique de motivation — non maintenu"
    Ces trois notes retracent l'exploration du modèle d'occupation
    spatiale. Elles ne décrivent **pas** l'état courant du code. Le modèle
    en vigueur est l'**arrival-grab** : une unité ne revendique sa cellule
    de destination qu'à l'arrivée, **sans aucun claim de transit**. Ces
    explorations (registre centralisé, claim de destination, expérience
    drop-transit) ont mené à ce choix. Pour le comportement maintenu, voir
    [Réservations](../../design/SPATIAL_CLAIMS.md). Les documents originaux
    complets restent dans le dépôt Godot.

Fil directeur : le **registre centralisé (Phase 1)** a d'abord unifié tous
les claims sous un index inversé, puis la **Phase 2** a déplacé le claim de
la destination finale dans `PathfindingSystem` pour couvrir tous les ordres
de mouvement. L'**expérience drop-transit** a ensuite testé la suppression
des claims posés pendant le déplacement — et a conduit à **abandonner les
claims de transit** au profit de l'arrival-grab retenu aujourd'hui.

## Registre centralisé des claims (Phase 1)

**Exploré.** Centraliser dans `MapManager` tous les claims spatiaux
(présence, transit, destination, footprint) via un index inversé
`_entity_claims: Entity → Array[int]`, doublé du renommage
`_occupied_nodes → _node_claims`. Objectif : corriger un bug de convergence
au rally (plusieurs unités visant la même cellule) et un bug latent — une
unité tuée en transit laissait un node fantôme réservé, jamais libéré.

**Décidé.** Ajout d'une méthode idempotente `release_all_claims(entity)`
appelée par `TerminateSystem` à la mort d'une entité, couvrant tous les
types de claims d'un coup. Le footprint des bâtiments garde son canal séparé
(`set_node_disabled` sur le graphe). `entity_at_node` retourne désormais
« l'entité qui revendique » (présente ou réservée). Le claim immédiat de la
destination au recrutement rendait obsolètes le cache `_pending_destinations`
et la query `C_Path`, supprimés dans la foulée.

**Supersédé.** Le claim immédiat côté `_translate_recruit` (décision D4) a
été retiré dès la Phase 2, puis tout le modèle de claim de transit a été
abandonné par l'expérience drop-transit. Seuls l'index inversé et
`release_all_claims` ont durablement compté ; le reste a été retravaillé.

*Statut : supersédé — index inversé conservé, claim de recrutement retiré en Phase 2.*

## Claim de la destination dans PathfindingSystem (Phase 2)

**Exploré.** Étendre le claim de la destination finale à **tous** les
ordres de mouvement (joueur, AUTO, approche d'attaque, recrutement) en le
centralisant dans `PathfindingSystem`, seul système transformant un
`C_MoveOrder` en `C_Path`. Toutes les sources d'ordres bénéficiaient ainsi
de l'anti-superposition « par construction », sans dupliquer la logique.

**Décidé.** Le claim de destination vit dans `PathfindingSystem` ; la boucle
d'élargissement de recherche d'un node libre est factorisée dans
`NodeQuery.find_free_near_node`. Le claim manuel de la Phase 1 dans
`_translate_recruit` est supprimé. L'annulation d'un ordre en cours libère
la destination de l'ancien path en plus du next-step. La règle SPECS §3
« position d'arrivée non garantie » est remplacée par « destination
redirigée à la pose de l'ordre, superposition à l'arrivée impossible ».

**Supersédé.** Ce modèle reposait encore sur des claims posés pendant le
transit (node courant + next-step via `MovementSystem`). L'expérience
drop-transit a testé leur suppression, et l'arrival-grab retenu ensuite a
tranché en leur défaveur.

*Statut : supersédé par l'arrival-grab (claims de transit abandonnés).*

## Expérience drop-transit claims

**Exploré.** Sur une branche dédiée (`TW_alpha_0.4.0_exp`, non mergée), tester si
les claims posés **pendant le transit** (node de présence courant +
next-step) sont nécessaires, ou s'ils ne font qu'introduire des contentions
inutiles (pics CPU sur replans en cascade, file indienne figée, explosion de
formation au départ). Modèle cible : au repos, claim sur la cellule de
présence ; en mouvement, claim **uniquement** sur la destination finale.

**Décidé.** `MovementSystem._try_claim_next` cesse de poser un claim et de
libérer le node précédent ; `PathfindingSystem` libère explicitement le node
de présence au traitement d'un MoveOrder. Un risque latent était identifié
(release fantôme d'un `C_NodeReserved` revendiqué par une autre entité au
repos). Les mesures CPU et observations en jeu restaient à collecter par le
joueur — l'agent ne pouvant piloter une session interactive.

**Supersédé.** Cette exploration a acté la direction retenue : **abandonner
les claims de transit**. Le modèle courant (arrival-grab) en est
l'aboutissement — aucune revendication pendant le déplacement, seule la
cellule d'arrivée est revendiquée à destination.

*Statut : expérimental, non mergé — a fondé le choix de l'arrival-grab.*
