# Roadmap — Race Data Lab

Rythme : une journée par semaine (J1, J2…). Environ 25 journées sur six mois, marge comprise.

| Statut | Légende |
|---|---|
| ⬜ | À faire |
| 🟦 | En cours |
| ✅ | Terminé |

---

## Jalon 0 — Cadrage · décembre 2026

| Statut | Journée | Livrable |
|---|---|---|
| ✅ | J0 | Structure du dépôt, cadrage, spécifications, gouvernance, ADR-001 à ADR-007 ; demande d'autorisation envoyée à l'IBU |
| 🟦 | J1 | ✅ Dépôt GitHub et environnement Python · ✅ Intégration de la météo (ADR-008) · ⬜ Validation du cadrage et des ADR |

## Jalon 1 — POC données F1 · décembre 2026 – janvier 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J2 | Jolpica : exploration de l'API et des exports CSV, chargement local DuckDB |
| ⬜ | J3 | OpenF1 : tours, relais, arrêts, direction de course, météo sur quelques Grands Prix ; test des prévisions archivées Open-Meteo |
| ⬜ | J4 | Rapprochement des deux sources, rapport de couverture, contrat de données |

**Critère de sortie** : on sait quels indicateurs sont calculables sur 2023–2026 et avec quel taux de rapprochement.

## Jalon 2 — Fondations · janvier 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J5 | Snowflake : bases, schémas, rôles, moniteur de ressources |
| ⬜ | J6 | Ingestion Python vers RAW (exports Jolpica + API OpenF1), journalisation, idempotence |
| ⬜ | J7 | dbt : sources, STAGING, premiers tests |
| ⬜ | J8 | dbt : CORE (référentiels, correspondances) et MART_F1 (`fait_resultat`, `fait_tour`, dimensions) |
| ⬜ | J9 | GitHub Actions : planification et intégration continue |

**Critère de sortie** : la chaîne se recharge seule et les tests passent.

## Jalon 3 — Race Analyzer · février 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J10 | Modèle sémantique Power BI, mesures du catalogue |
| ⬜ | J11 | Vue course : positions tour par tour, stratégies de pneus, neutralisations |
| ⬜ | J12 | Rythme comparé et décomposition du résultat |
| ⬜ | J13 | Page Data Quality, indice de confiance |

**Critère de sortie** : une démonstration de 3 minutes est enregistrable.

## 🔀 Décision biathlon · fin février 2027

Selon la réponse de l'IBU (relance mi-janvier) : planification du domaine biathlon, ou mise en attente prolongée.

## Jalon 4 — Form & Predictions · mars – avril 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J14 | Indices de forme pilote et écurie |
| ⬜ | J15 | Jeu d'entraînement (dbt), prédiction naïve de référence |
| ⬜ | J16 | Modèle de probabilité de podium, validation par saison |
| ⬜ | J17 | Restitution, calibration et score de Brier ; mise à jour avec la saison 2027 |

## Jalon 5 — Copilote IA · avril – juin 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J18 | ADR : architecture du copilote, choix du LLM |
| ⬜ | J19 | Catalogue de métriques exposé au copilote |
| ⬜ | J20 | Service Python : appel de fonctions, requêtes paramétrées |
| ⬜ | J21 | Interface Streamlit |
| ⬜ | J22 | Jeu d'évaluation (50 questions) et mesure |
| ⬜ | J23–J24 | Itérations jusqu'à 85 % de réussite |

## Jalon 6 — Bilan · juin 2027

| Statut | Journée | Livrable |
|---|---|---|
| ⬜ | J25 | Retour d'expérience, vidéo de démonstration, publication |

## Domaine 2 — biathlon

À planifier après la décision de fin février. Objectif : l'ajouter sans modifier le socle (OG6), idéalement pour la saison 2027/28.

## Plan de communication

| Jalon | Publication LinkedIn envisagée |
|---|---|
| 0 | Mon projet biathlon a buté sur les droits des données : comment j'ai décidé |
| 1 | Deux sources F1, deux systèmes de clés : le référentiel avant tout |
| 2 | Une plateforme de données gouvernée avec Snowflake et dbt |
| 3 | Parti 12e, arrivé 4e : décomposer un résultat de Grand Prix |
| 4 | Mon modèle prédit-il mieux que la grille de départ ? |
| 5 | Un copilote IA qui n'invente pas de chiffres |
| 6 | Bilan : six mois de projet |
