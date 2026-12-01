# ADR-003 — dbt Core pour les transformations

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

Les transformations de STAGING à MART doivent être versionnées, testées, documentées et traçables, conformément à la charte de gouvernance.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| dbt Core | Tests, documentation et lignage intégrés ; standard de l'analytics engineering ; gratuit | Outil supplémentaire à apprendre |
| Scripts SQL orchestrés en Python | Simple | Tests, documentation et lignage à construire soi-même |
| Procédures stockées Snowflake | Tout dans l'entrepôt | Difficile à tester et à versionner |
| Power Query | Maîtrisé | Logique enfermée dans Power BI, non réutilisable par l'IA |

## Décision

dbt Core est retenu. Il rend la gouvernance concrète : chaque règle de qualité devient un test, chaque table a sa documentation, et le lignage relie la source au rapport.

## Conséquences

- Aucune transformation métier n'est faite dans Power Query : Power BI consomme la couche MART telle quelle.
- Le dictionnaire des données est généré à partir de la documentation dbt.
- Les résultats des tests alimentent la page Data Quality.
