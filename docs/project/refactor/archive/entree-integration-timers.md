# Archives — Entrée, intégration & timers

!!! abstract "Historique de motivation — non maintenu"
    Ce document condense d'anciennes notes de conception, aujourd'hui
    supersédées. La source de vérité vivante est
    [Entrée & séquencement](../../design/INPUT_SEQUENCING.md) pour le pipeline
    d'entrée et [Cadencement ECS](../../design/ECS_SCHEDULING.md) pour les
    timers et le tick. Les originaux détaillés restent dans le dépôt Godot.

## Pipeline d'entrée et séquencement

**Exploré.** L'architecture du chemin joueur → monde, en quatre composants
client (`InputManager` → `EventRouter` → `ClientGateway` → `Sequencer`) plus
un séquenceur côté serveur, avec trois cadences (60 Hz pour l'entrée, 10 Hz
pour la logique, 60 Hz pour le rendu). Types `Intent` (réseau-able, node-id
based) et `LocalAction` (client-only, non sérialisé) sur base `RefCounted`.

**Décidé.** `InputManager` en node de scène émettant des signaux purs (plus
aucune écriture ECS) ; `EventRouter` stateless qui route selon le contexte ;
`ClientGateway` autoload, seul écrivain ECS local ; scission du séquenceur en
`LocalSequencer` (tuyau solo, sans anti-triche) et `AuthoritativeSequencer`
(validation, ordering, log, à créer avec le réseau). Migration en 7 étapes
avec les scènes test comme critère témoin. Refonte majeure ensuite : abandon
du `target_tick` partagé au profit d'un modèle horloge client / horloge
serveur (estampillage `Time.get_ticks_msec()`, calibrage Cristian au
handshake, ordering par `server_ts`) — ce qui a résolu par construction le
bug de rejet silencieux des intents après 100 ms. Sur l'UI G.U.I.D.E, adoption
des modifiers fonctionnels au lieu des actions chordées, après plusieurs
pièges d'input avalé.

**Supersédé.** Le pipeline vivant et son état d'implémentation sont décrits
dans [Entrée & séquencement](../../design/INPUT_SEQUENCING.md).

*Statut : livré (pipeline loopback + refonte horloges), branchement réseau et
G.U.I.D.E complet restant à venir.*

## Intégration scène (test_09)

**Exploré.** La première cohabitation, dans une même scène (`test_09`), des
quatre briques déjà validées isolément : placement de bâtiment, spawn d'unités
debug, sélection, mouvement/attaque. Aucune nouvelle mécanique gameplay —
uniquement la mise en commun des modes UI et du pipeline d'entrée standard
dans une seule boucle d'inputs.

**Décidé.** Modes UI portés par des controllers dédiés (`PlacementController`,
nouveau `UnitSpawnController` parallèle), l'`EventRouter` déléguant en tête de
ses hooks (`try_commit` / `cancel_mode`) sans porter d'état de mode. Boutons
HUD signal-only, exclusivité des modes gérée côté scène. `RecipeCastle`
minimaliste (wood_cost=0, prereqs=[], on_complete=[]), factions PLAYER et ENEMY
au bootstrap. Chantier posé restant à 1 HP faute de peon dans la scène V1 —
volontaire, la construction effective étant hors scope. Plan en 5 étapes plus
une de documentation.

**Supersédé.** L'assemblage réel des scènes et le pipeline d'entrée vivant
sont couverts par [Entrée & séquencement](../../design/INPUT_SEQUENCING.md).

*Statut : spec d'intégration V1 ; peons, construction effective et BuildPanel
canonique renvoyés aux étapes ultérieures.*

## Architecture des timers ECS

**Exploré.** Le pattern de gestion des délais temporels dans l'ECS, en
alternative à `SceneTreeTimer` (jugé non déterministe, non sérialisable et
inadapté au netcode). Comparaison des deux approches sur le déterminisme, la
sérialisation, la pause via `Engine.time_scale` et la visibilité debugger.

**Décidé.** Des composants timer dédiés par cycle de vie (`C_AttackTimer`,
`C_BurningTimer`, …) plutôt qu'un `C_Timer` ubiquitaire, avec superclasse
abstraite `TimerComponent` et helper partagé `TimerUtils` (`tick`, `start`,
`progress_ratio`). Règles d'or : présence du composant = état actif, retrait
à l'expiration, décrémentation toujours via l'helper, query sur la classe
concrète (pas de polymorphisme GECS), et un timer ne survit jamais à son ordre
porteur (garanti par un observer dédié). Application prévue au combat :
`s_attack.gd` bascule d'un hit instantané vers un délai pré-hit (windup) avec
revalidation de cible à l'expiration.

**Supersédé.** Le pattern de timers et le cadencement vivant sont décrits dans
[Cadencement ECS](../../design/ECS_SCHEDULING.md).

*Statut : pattern acté ; refactor combat et fichiers concrets prévus en session
ultérieure.*
