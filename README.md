# Race Data Lab

> Plateforme d'analyse et de compréhension des courses : de la collecte des données jusqu'à l'interrogation en langage naturel, avec une gouvernance des données conçue dès le départ. Premier domaine : la Formule 1. Domaine suivant : le biathlon.

**Auteure** : Morgane · **Statut** : cadrage · **Démarrage** : décembre 2026

---

## Pourquoi ce projet

Les résultats sportifs sont publics, mais ils racontent mal les courses. Un pilote parti 12e et arrivé 4e a-t-il gagné ses places grâce à son rythme, à sa stratégie de pneus ou à une voiture de sécurité bien tombée ? Les classements ne le disent pas.

Race Data Lab répond à cette question avec un produit Data complet, construit comme un projet d'entreprise :

- un **besoin métier** formalisé et des indicateurs de succès ;
- des **spécifications fonctionnelles et techniques** ;
- une **plateforme de données** en couches (Python, Snowflake, dbt), commune à plusieurs sports ;
- une **restitution** Power BI avec un modèle sémantique certifié ;
- un **modèle prédictif** dont la fiabilité est mesurée et publiée ;
- un **copilote IA** qui répond à partir de métriques gouvernées, jamais de chiffres inventés ;
- une **gouvernance** visible : catalogue de KPI, dictionnaire, référentiels, contrôles qualité, licences des sources, décisions tracées.

## Domaines

| Domaine | Statut | Sources |
|---|---|---|
| Formule 1 — saisons 2023 à 2026 | V1 en construction | Jolpica, OpenF1 (données ouvertes) |
| Biathlon — Coupe du monde IBU | En attente de l'autorisation de l'IBU | Datacenter IBU |

L'histoire de cette organisation est elle-même un cas de gouvernance : le projet est né autour du biathlon, mais les conditions d'utilisation de l'IBU exigent une autorisation écrite. Plutôt que de contourner ou d'attendre, la plateforme a été conçue multi-domaines et démarre sur la F1 ([ADR-006](docs/04-decisions/ADR-006_strategie_source_donnees.md), [ADR-007](docs/04-decisions/ADR-007_plateforme_multi_domaines_f1.md)).

## Ce que le projet démontre

| Dimension | Démonstration |
|---|---|
| Pilotage Data | Cadrage, priorisation, roadmap, arbitrages documentés |
| Gouvernance | Rôles, catalogue de KPI, qualité, référentiels, licences, certification |
| Architecture | Plateforme multi-domaines en couches, ADR, sécurité, coûts maîtrisés |
| BI | Modèles en étoile, DAX, couche sémantique, page Data Quality |
| Data Engineering | Ingestion Python, dbt, orchestration, rapprochement de sources |
| Data Science | Modèle prédictif, calibration, comparaison à une référence naïve |
| IA | Copilote contrôlé par un catalogue de métriques, jeu d'évaluation |

## Documentation

| Document | Contenu |
|---|---|
| [Note de cadrage](docs/01-cadrage/note_de_cadrage.md) | Besoin, objectifs, personas, périmètre, risques |
| [Audit des sources](docs/01-cadrage/audit_sources_ouvertes.md) | Sources par domaine, licences, conclusions |
| [Spécifications fonctionnelles F1](docs/02-specifications/specifications_fonctionnelles_f1.md) | Modules, user stories, règles de gestion |
| [Spécifications fonctionnelles biathlon](docs/02-specifications/specifications_fonctionnelles_biathlon.md) | Domaine 2, en attente |
| [Spécifications techniques](docs/02-specifications/specifications_techniques.md) | Architecture, sources, modèle de données, conventions |
| [Charte de gouvernance](docs/03-gouvernance/charte_gouvernance.md) | Rôles, qualité, certification, conformité |
| [Catalogue des KPI F1](docs/03-gouvernance/catalogue_kpi_f1.md) | Définitions métier et formules |
| [Dictionnaire des données F1](docs/03-gouvernance/dictionnaire_donnees_f1.md) | Tables et colonnes |
| [Décisions d'architecture](docs/04-decisions/) | ADR numérotées |
| [Roadmap](docs/05-pilotage/roadmap.md) | Jalons et avancement |
| [Journal de bord](docs/05-pilotage/journal_de_bord.md) | Une entrée par journée de travail |
| [Méthode de travail avec Claude](docs/05-pilotage/methode_travail_claude.md) | Usage encadré de l'IA dans le projet |

## Architecture cible

```
Sources ─────────► Ingestion Python ──► Snowflake ─────────────────────────────────► Power BI
Jolpica, OpenF1    (extraction,         RAW ► STAGING ► CORE ► MART_F1               (modèle sémantique,
(IBU en V2)         historisation)            transformations dbt   MART_BIATHLON      rapports, Data Quality)
                                                                    MART_COMMUN
                                                          │
                                                          └──► Modèle prédictif · Copilote IA
```

## Arborescence

```
race-data-lab/
├── CLAUDE.md                 Instructions de travail pour Claude
├── docs/                     Cadrage, spécifications, gouvernance, ADR, pilotage
├── src/ingestion/            Collecte Python (un module par source)
├── dbt/                      Transformations et tests
├── powerbi/                  Rapport et documentation du modèle sémantique
├── ia/                       Modèle prédictif, copilote IA, jeu d'évaluation
├── tests/                    Tests Python
└── .claude/skills/           Compétences Claude propres au projet
```

## Sources et licences

- **Jolpica** — données sous licence CC BY-NC-SA 4.0 : usage non commercial, attribution, partage à l'identique.
- **OpenF1** — projet non officiel, données historiques gratuites.
- Ce projet n'est pas affilié à la Formule 1 ni à l'IBU. Les marques citées appartiennent à leurs propriétaires.
