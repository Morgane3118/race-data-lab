# ADR-004 — GitHub Actions pour l'orchestration

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

La chaîne doit tourner automatiquement après chaque course (le dimanche ou le lundi après un Grand Prix de F1 ; du jeudi au dimanche en biathlon), sans serveur à administrer et sans coût.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| GitHub Actions (cron) | Gratuit, intégré au dépôt, historique visible | Planification moins fine qu'un orchestrateur |
| Airflow / Dagster | Standards de l'orchestration | Infrastructure à héberger, disproportionné ici |
| Tâches Snowflake | Natif | Ne couvre pas l'ingestion Python |
| Planificateur Windows local | Simple | Dépend du PC allumé, invisible dans le portfolio |

## Décision

GitHub Actions planifie l'ingestion puis `dbt build`. Le même outil exécute l'intégration continue sur les pull requests.

## Conséquences

- Les secrets (Snowflake, API LLM) sont stockés dans les secrets du dépôt.
- La fréquence suit le calendrier : le lendemain de chaque Grand Prix, et hebdomadaire hors saison.
- Si les besoins deviennent plus complexes, une ADR pourra introduire Dagster.
