# Tiny Warriors — Documentation

**RTS 2D top-down** inspiré de Command & Conquer (1995), développé en **Godot 4.6.2**,
architecturé autour de **GECS (ECS)** + **G.U.I.D.E (inputs)**, cible **multijoueur
authoritative-server** (simulation au fil de l'eau, autorité serveur, réplication de
snapshots à 10 Hz).

Cette documentation regroupe la **conception**, les **specs fonctionnelles** et
l'**architecture** du projet. Elle est organisée par thème et complétée d'un historique
des lots et refactors.

## Par où commencer

<div class="grid cards" markdown>

-   :material-rocket-launch: **Prise en main**

    ---

    Rôles agent, ordre de lecture, règles d'outillage et workflow.

    [:octicons-arrow-right-24: Onboarding](project/AGENT_ONBOARDING.md)

-   :material-file-document-outline: **Spécifications**

    ---

    Source de vérité **fonctionnelle** : ce que fait le jeu, choix de comportement.

    [:octicons-arrow-right-24: SPECS](project/SPECS.md)

-   :material-sitemap: **Architecture**

    ---

    Conventions transverses, API internes, données réseau, cadencement ECS.

    [:octicons-arrow-right-24: ARCHITECTURE](project/ARCHITECTURE.md)

-   :material-shape-outline: **Design gameplay**

    ---

    Modèle spatial, claims, déplacement, construction, recrutement.

    [:octicons-arrow-right-24: Design](project/design/README.md)

-   :material-lan: **Réseau & multijoueur**

    ---

    Architecture authoritative-server livrée (transport, identité, session, fog)
    et spec de réplication à venir.

    [:octicons-arrow-right-24: Réseau](project/NETWORK_ARCHITECTURE.md)

-   :material-server-network: **Déploiement & infra**

    ---

    Split client / serveur en 3 dépôts (sous-module git) et déploiement du
    serveur headless distant.

    [:octicons-arrow-right-24: Déploiement](project/design/CLIENT_SERVER_SPLIT.md)

</div>

## Organisation du code

Depuis le split client/serveur (2026-07), le code vit dans trois dépôts ;
cette doc dans un quatrième.

| Dépôt | Rôle |
|---|---|
| **TW_common** | Bibliothèque de code partagé (ECS, wire réseau, modèle spatial, prefabs), montée en sous-module `res://common`. |
| **TW_client** | Coquille cliente (rendu, input GUIDE, fog, gateway). |
| **TW_server** | Coquille serveur autoritaire headless (sans GUIDE). |
| **TW_docs** | Cette documentation. |

!!! note "Statut de la doc"
    Documentation **interne de conception** — technique, en français. Les notes de
    lots et de refactor (y compris les archives de motivation) sont regroupées dans la
    section **Historique & refactors**.
