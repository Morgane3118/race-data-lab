# ADR-002 — POC en local avec DuckDB avant Snowflake

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

La couverture réelle des sources (Jolpica, OpenF1) et la qualité de leur rapprochement ne sont pas encore connues. L'essai Snowflake est limité dans le temps ; l'ouvrir pendant l'exploration risquerait de le consommer avant le premier vrai chargement.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| POC directement dans Snowflake | Pas de double travail | Essai consommé pendant l'exploration |
| POC local (fichiers JSON + DuckDB) | Gratuit, rapide, itératif | Une étape de migration |

## Décision

Le POC est mené en local : extraction Python et exports CSV vers des fichiers locaux, exploration en SQL avec DuckDB, rapport de couverture et de rapprochement des sources.

## Conséquences

- Le POC produit un livrable : le rapport de couverture des données par saison, type de session et indicateur, et le taux de rapprochement entre Jolpica et OpenF1.
- Le modèle de données cible est ajusté selon ce rapport avant la construction dans Snowflake.
- Les requêtes SQL du POC sont réutilisées comme base des modèles dbt STAGING.
