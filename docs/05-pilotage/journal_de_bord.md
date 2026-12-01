# Journal de bord — Race Data Lab

Une entrée par journée de travail, la plus récente en haut. Rédigée en fin de journée avec la compétence Claude `journal-de-bord`.

---

## J1 — 01/12/2026 — Environnement et météo

**Réalisé**
- Dépôt GitHub `race-data-lab` créé et publié ; identité Git et jeton d'accès configurés.
- Environnement Python (`.venv`, `requirements.txt`).
- Intégration de la météo dans les deux domaines : spécifications, modèle de données, KPI, règles métier.

**Décisions**
- ADR-008 : OpenF1 pour la météo observée en F1, Open-Meteo pour les prévisions archivées et l'estimation des conditions en biathlon.

**Appris**
- Fuite d'information : un modèle prédictif ne doit utiliser que des données disponibles avant l'événement prédit. Météo observée pour expliquer, météo prévue pour prédire.
- Un compte Git déjà enregistré sur le poste peut être utilisé à la place du bon : préciser l'utilisateur dans l'adresse du dépôt.

**Questions ouvertes**
- Seuils de classification sèche / mixte / mouillée à valider sur les données.

**Prochaine journée**
- Terminer la relecture du cadrage et accepter les ADR ; démarrer l'exploration Jolpica.

---

## J0 — 30/11/2026 — Cadrage et réorientation

**Réalisé**
- Structure du dépôt, note de cadrage, spécifications, charte de gouvernance, catalogues des KPI, dictionnaires.
- Test d'accès aux données IBU et lecture de leurs conditions d'utilisation.
- Audit des sources ouvertes pour le biathlon et la Formule 1.
- Demande d'autorisation envoyée à l'IBU.
- Réorientation du projet : Race Data Lab, plateforme multi-domaines, F1 en premier.

**Décisions**
- ADR-001 à ADR-005 : Snowflake, POC local DuckDB, dbt, GitHub Actions, Power BI.
- ADR-006 : demande d'autorisation à l'IBU ; pas d'extraction sans accord.
- ADR-007 : plateforme multi-domaines, F1 2023–2026 en premier domaine (Race Analyzer, Form & Predictions).

**Appris**
- Une API techniquement accessible n'est pas pour autant utilisable : les conditions d'utilisation priment.
- Les sources ouvertes du biathlon s'arrêtent au top 10, avec un biais de sélection au-delà.
- En F1, Jolpica et OpenF1 n'ont pas les mêmes clés : le rapprochement des référentiels sera un sujet central.

**Questions ouvertes**
- Réponse de l'IBU (relance mi-janvier, décision fin février).
- Limites de requêtes exactes et conditions d'OpenF1.

**Prochaine journée**
- Relire et valider le cadrage, accepter les ADR, créer le dépôt GitHub `race-data-lab` et l'environnement Python.
