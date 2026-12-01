# ADR-001 — Snowflake comme entrepôt de données

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

Le volume de données est faible : en Formule 1, environ 120 000 tours et quelques milliers de résultats pour 2023–2026 ; en biathlon, quelques centaines de milliers de lignes au plus. Le choix de l'entrepôt ne se justifie donc pas par la volumétrie, mais par l'objectif de montée en compétence et par la crédibilité du projet auprès de clients finaux qui utilisent des plateformes de données cloud.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| Snowflake | Standard du marché, rôles et sécurité fins, support natif du JSON (`VARIANT`), séparation stockage/calcul | Payant après l'essai |
| DuckDB / MotherDuck | Gratuit, très rapide, idéal en local | Moins présent chez les grands comptes, gouvernance limitée |
| Microsoft Fabric | Cohérent avec Power BI | Licence, écosystème encore mouvant |
| PostgreSQL | Gratuit, polyvalent | Pas un entrepôt analytique cloud, moins valorisant |

## Décision

Snowflake est retenu pour les couches RAW à MART, parce qu'il permet de démontrer une architecture d'entreprise complète (rôles, sécurité, maîtrise des coûts) et qu'il correspond aux compétences recherchées pour les postes visés.

## Conséquences

- L'essai Snowflake n'est ouvert qu'au moment du premier chargement réel (voir ADR-002).
- Un moniteur de ressources plafonne la consommation mensuelle.
- Le code dbt reste compatible DuckDB autant que possible pour garder une solution de repli.
