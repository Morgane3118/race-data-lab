# Décisions d'architecture (ADR)

Une ADR (Architecture Decision Record) trace une décision structurante : son contexte, les options étudiées, le choix et ses conséquences. Une ADR acceptée n'est jamais modifiée : si la décision change, une nouvelle ADR la remplace.

| N° | Décision | Statut | Date |
|---|---|---|---|
| [ADR-001](ADR-001_entrepot_snowflake.md) | Snowflake comme entrepôt de données | Proposée | 30/11/2026 |
| [ADR-002](ADR-002_poc_local_duckdb.md) | POC en local avec DuckDB avant Snowflake | Proposée | 30/11/2026 |
| [ADR-003](ADR-003_transformations_dbt.md) | dbt Core pour les transformations | Proposée | 30/11/2026 |
| [ADR-004](ADR-004_orchestration_github_actions.md) | GitHub Actions pour l'orchestration | Proposée | 30/11/2026 |
| [ADR-005](ADR-005_restitution_power_bi.md) | Power BI comme restitution principale de la V1 | Proposée | 30/11/2026 |
| [ADR-006](ADR-006_strategie_source_donnees.md) | Stratégie d'accès aux données IBU | Proposée | 30/11/2026 |
| [ADR-007](ADR-007_plateforme_multi_domaines_f1.md) | Plateforme multi-domaines, Formule 1 en premier domaine | Proposée | 30/11/2026 |
| [ADR-008](ADR-008_sources_meteo.md) | Sources de données météo | Proposée | 01/12/2026 |

Statuts possibles : Proposée · Acceptée · Remplacée par ADR-XXX · Abandonnée.

## Modèle

```markdown
# ADR-XXX — Titre

- Statut :
- Date :
- Décideuse : Morgane

## Contexte
Quel problème, quelles contraintes ?

## Options étudiées
| Option | Avantages | Inconvénients |

## Décision
Ce qui est retenu, en une phrase, puis la justification.

## Conséquences
Ce que la décision implique, y compris les points négatifs acceptés.
```
