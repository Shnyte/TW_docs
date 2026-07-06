# Historique & refactors

> Section **discrète** regroupant l'historique d'ingénierie : notes de lots
> livrés, travaux planifiés et archives de motivation. Ce n'est **pas** la source
> de vérité courante — pour l'état actuel du projet, voir
> [Spécifications](../SPECS.md), [Conventions & API](../ARCHITECTURE.md) et
> [Design gameplay](../design/README.md).

Le contenu réseau et spatial autrefois éclaté en une dizaine de notes de lot a
été **consolidé** dans les docs vivantes ([Architecture réseau](../NETWORK_ARCHITECTURE.md),
[Réplication](../NETWORK_REPLICATION.md), et la section design). Ne subsistent
ici que les notes qui gardent une valeur historique propre.

## Lots livrés

Refactors terminés, conservés comme trace de conception (leur vérité vivante est
dans `design/` ou `ARCHITECTURE.md`) :

- [Groupes de systèmes & cadence](SYSTEM_GROUPS_CADENCE_RENDER.md) — découpage
  `LOGIC` / `RENDER` / `BACKGROUND`, cadence fil-de-l'eau 60 Hz + egress 10 Hz.
- [Migration cell-routing](CELL_ROUTING_MIGRATION.md) — passage du graphe A\*
  quinconce au graphe **1 node = 1 cell** + couche spot.
- [Séquenceur fil-de-l'eau (solo)](LOCAL_SEQUENCER_FILDELEAU.md) — traduction
  Intent immédiate en solo, sans buffer 10 Hz.

## Travaux à venir

Backlog et specs non encore engagés :

- [Backlog spatial](SPATIAL_MIGRATION_BACKLOG.md) — évolutions restantes
  (timer de production, steering, véhicules).
- [Steering — évitement en transit](STEERING.md) — spec Phase 1 (bump-and-wait)
  + comparaison d'options, non livrée (B-EVO-6).

## Archives

Notes de motivation antérieures, condensées par thème et **non maintenues** —
voir le [panorama des archives](archive/README.md). Les originaux exhaustifs
restent dans le dépôt Godot du jeu.
