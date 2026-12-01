# Spécifications techniques — Race Data Lab

| | |
|---|---|
| Version | 0.2 — brouillon |
| Date | 30/11/2026 |
| Références | [Spécifications fonctionnelles F1](specifications_fonctionnelles_f1.md) · [ADR](../04-decisions/) |

---

## 1. Architecture

```
┌──────────────┐   ┌────────────────┐   ┌──────────────────────────────────────────┐   ┌──────────────┐
│ Sources      │   │ Ingestion      │   │ Snowflake                                │   │ Restitution  │
│              │   │ Python         │   │                                          │   │              │
│ Jolpica      ├──►│ un module par  ├──►│ RAW ──► STAGING ──► CORE ──► MART_F1     ├──►│ Power BI     │
│ OpenF1       │   │ source         │   │ (JSON)   (dbt)      (dbt)   MART_BIATHLON│   │ Data Quality │
│ (IBU, V2)    │   │ journalisation │   │                             MART_COMMUN  │   │              │
└──────────────┘   └────────────────┘   └────────────────────────────┬────────────┘   └──────────────┘
                                                                    │
                     GitHub Actions (planification)                 └────────────►  Copilote IA (V2)
```

### Principes

1. **Socle commun, domaines indépendants** : ingestion, conventions, qualité, sécurité et orchestration sont partagées ; chaque sport a ses propres modèles et sa propre couche MART (ADR-007).
2. **Séparation des responsabilités** : ingestion, transformation, exposition et consommation sont indépendantes.
3. **Données brutes immuables** : RAW conserve chaque réponse telle quelle, avec sa date d'extraction.
4. **Idempotence** : relancer un chargement ne crée jamais de doublon.
5. **Tout est code** : transformations, tests, documentation et configuration sont versionnés.
6. **Gouvernance intégrée** : tests dbt, documentation et lignage sont produits par la chaîne elle-même.

## 2. Stack technique

| Brique | Choix | ADR |
|---|---|---|
| Ingestion | Python 3.12 | — |
| POC et exploration | DuckDB + fichiers locaux | ADR-002 |
| Entrepôt | Snowflake | ADR-001 |
| Transformations | dbt Core | ADR-003 |
| Orchestration | GitHub Actions | ADR-004 |
| Restitution | Power BI | ADR-005 |
| Météo | OpenF1 (observée, F1) + Open-Meteo (prévisions archivées et estimations, tous domaines) | ADR-008 |
| Modèle prédictif | Python (scikit-learn), résultats écrits dans Snowflake | ADR-009 (à rédiger) |
| IA (V2) | API LLM + appel de fonctions | ADR à rédiger |
| Versionnement | Git + GitHub | — |

## 3. Sources — domaine F1

### Jolpica (successeur communautaire d'Ergast)

| Élément | Détail |
|---|---|
| Accès | API REST compatible Ergast, sans authentification ; exports CSV de la base pour l'historique |
| Couverture | 1950 à aujourd'hui |
| Contenu utilisé | Saisons, calendrier, circuits, pilotes, écuries, résultats, qualifications, sprints, tours, arrêts aux stands, statuts, classements |
| Licence | CC BY-NC-SA 4.0 : non commercial, attribution, partage à l'identique |
| Limites | Limites de requêtes définies par le guide du service, à respecter (valeurs à relever au POC) ; service bénévole sans garantie |
| Stratégie | Chargement initial par les exports CSV, puis mise à jour par l'API après chaque Grand Prix |

### OpenF1

| Élément | Détail |
|---|---|
| Accès | API REST, JSON ou CSV, sans authentification pour l'historique |
| Couverture | 2023 à aujourd'hui ; temps réel payant (hors périmètre) |
| Contenu utilisé | Meetings, sessions, pilotes, tours (secteurs, tour de sortie des stands), relais de pneus, passages aux stands, positions, intervalles, direction de course (drapeaux, voiture de sécurité), **météo** (environ une mesure par minute : températures de l'air et de la piste, humidité, pression, vent, indicateur de pluie) |
| Contenu exclu (V1) | Télémétrie voiture, localisation, radios |
| Licence | Projet non officiel, non affilié à la F1 ; conditions à relire au POC |
| Stratégie | Extraction par session, après chaque Grand Prix |

### Open-Meteo (source commune aux domaines)

| Élément | Détail |
|---|---|
| Accès | API REST sans clé ; requête par coordonnées (latitude, longitude) et période |
| Contenu utilisé | **Prévisions archivées** (API « Previous Model Runs » / « Historical Forecast ») : prévision émise N jours avant la course ; **historique horaire** pour estimer les conditions là où la source sportive n'en fournit pas |
| Couverture | Prévisions archivées depuis 2021–2022 selon les modèles ; historique depuis 1940 |
| Licence | CC BY 4.0, attribution obligatoire ; gratuit pour un usage non commercial (environ 10 000 appels par jour) |
| Limites | Maille de quelques kilomètres : ne distingue pas un pas de tir ou un secteur de circuit |
| Usage | F1 : variable de prévision pour le modèle prédictif (RG-F11). Biathlon : estimation des conditions en l'absence de relevé officiel (RG-C04) |

Les coordonnées des circuits et des sites sont portées par `dim_circuit` (et `dim_etape` pour le biathlon).

### Rapprochement des sources

Les deux sources n'utilisent pas les mêmes clés :

| Objet | Jolpica | OpenF1 | Règle de rapprochement |
|---|---|---|---|
| Course | saison + manche | `meeting_key` + `session_key` | Saison, date et nom du Grand Prix |
| Pilote | `driverId` (stable) | `driver_number` (par session) | Table `core_correspondance_pilote` par session (RG-F08) |
| Écurie | `constructorId` | `team_name` | Table de correspondance, historisée (RG-F09) |

Le rapprochement est un modèle dbt testé ; son taux de réussite est affiché sur la page Data Quality.

## 4. Ingestion

| Exigence | Mise en œuvre |
|---|---|
| Extraction | Un module par source et par point d'accès ; délai entre requêtes, respect des limites |
| Erreurs | Nouvelles tentatives avec délai croissant ; arrêt propre sur erreur 429 ; journalisation |
| Historisation | Chaque réponse stockée avec `source`, `point_acces`, `parametres`, `date_extraction`, `empreinte` |
| Incrémental | Seules les sessions nouvelles ou modifiées sont rechargées |
| Journal | Table `audit_chargement` : début, fin, statut, volumes, erreurs |
| Configuration | Fichier de configuration ; secrets en variables d'environnement |

## 5. Couches Snowflake

| Couche | Schéma | Contenu |
|---|---|---|
| RAW | `RAW` | Réponses brutes (`VARIANT`) et métadonnées, toutes sources |
| STAGING | `STAGING` | Une vue par source et par objet : typage, renommage en français, aplatissement |
| CORE | `CORE` | Modèle métier par domaine, dédoublonné ; référentiels et correspondances |
| MART | `MART_F1`, `MART_BIATHLON`, `MART_COMMUN` | Modèles en étoile par domaine ; qualité et audit dans `MART_COMMUN` |

## 6. Modèle de données — MART_F1

### Dimensions

| Table | Granularité | Attributs principaux |
|---|---|---|
| `dim_pilote` | Un pilote | id_pilote (Jolpica), nom, prénom, code (3 lettres), nationalité, date_naissance |
| `dim_ecurie` | Une écurie × période de validité (SCD 2) | id_ecurie, nom, nationalité, valide_du, valide_au |
| `dim_grand_prix` | Un Grand Prix | saison, manche, nom, circuit, pays, date, est_week_end_sprint |
| `dim_session` | Une session | type (course, sprint, qualifications, qualifications sprint), date, nb_tours_prevus, conditions (sèche, mixte, mouillée — RG-F12), temp_piste_moyenne_c, temp_air_moyenne_c |
| `dim_circuit` | Un circuit | nom, pays, longueur_km, latitude, longitude |
| `dim_pneu` | Un composé | libellé (tendre, medium, dur, intermédiaire, pluie) |
| `dim_date` | Un jour | date, saison |

### Faits

| Table | Granularité | Mesures principales |
|---|---|---|
| `fait_resultat` | Pilote × session | id_ecurie, position_depart, position_arrivee, statut, est_classe, points, temps_total_s, ecart_vainqueur_s, nb_tours, positions_gagnees |
| `fait_tour` | Pilote × session × tour | temps_tour_s, secteur_1_s à secteur_3_s, position, est_entree_stand, est_sortie_stand, est_sous_neutralisation, est_representatif, composé, age_pneu, temp_piste_c, est_pluie (météo à l'heure du tour) |
| `fait_relais` | Pilote × session × relais | composé, tour_debut, tour_fin, nb_tours, age_pneu_initial, rythme_median_s, degradation_s_par_tour |
| `fait_arret` | Pilote × session × arrêt | tour, duree_voie_stands_s |
| `fait_neutralisation` | Session × événement | type (voiture de sécurité, VSC, drapeau rouge), tour_debut, tour_fin |
| `fait_meteo` | Session × mesure (≈ 1 par minute) | horodatage, temp_air_c, temp_piste_c, humidite_pct, pression_hpa, vent_vitesse_ms, vent_direction_deg, est_pluie |
| `fait_prevision_meteo` | Grand Prix × horizon de prévision | date_emission, horizon_j, proba_pluie_pct, precipitations_mm, temp_air_c, vent_vitesse_ms (Open-Meteo) |
| `fait_prediction` | Pilote × session × version du modèle | proba_podium, proba_points, date_calcul, version_modele |

Les granularités ne sont jamais mélangées. Le drapeau `est_representatif` matérialise la règle RG-F03 une seule fois, dans dbt.

### Volumétrie estimée (2023–2026)

Environ 95 Grands Prix, 20 à 22 pilotes : quelques milliers de résultats et environ 120 000 tours. Volume faible : le choix de Snowflake n'est pas dicté par la volumétrie (ADR-001).

## 7. Conventions de nommage

| Objet | Convention | Exemple |
|---|---|---|
| Modèles dbt | `stg_<source>__<objet>`, `core_<domaine>_<objet>`, `dim_`, `fait_` | `stg_openf1__tours`, `core_f1_resultat` |
| Colonnes | snake_case français, unité en suffixe | `temps_tour_s`, `longueur_km` |
| Identifiants | `id_` + objet | `id_pilote`, `id_session` |
| Booléens | `est_` / `a_` | `est_representatif` |
| Mesures DAX | Libellé métier en français | `[Rythme relatif %]` |

## 8. Qualité des données

| Règle | Test dbt |
|---|---|
| RG-FQ01 | `unique` sur (`id_pilote`, `id_session`) dans `fait_resultat` |
| RG-FQ02 | Test personnalisé : nombre de tours cohérent avec le résultat |
| RG-FQ03 | Test personnalisé : points recalculés = classement officiel |
| RG-FQ04 | Test personnalisé : taux de rapprochement OpenF1 ↔ Jolpica = 100 % |
| RG-F08 | `relationships` entre correspondance pilote et `dim_pilote` |
| Fraîcheur | `source freshness` sur RAW |

Les résultats des tests sont historisés dans `MART_COMMUN.qualite_resultats_tests`.

## 9. Modèle prédictif (F2)

- Jeu d'entraînement construit dans dbt : une ligne par pilote et par course, variables connues **avant** la course uniquement (position de départ, forme récente, rythme de l'écurie, historique du circuit, météo des qualifications, **prévision météo émise avant la course**), pour éviter toute fuite d'information (RG-F11).
- Chaque variable porte sa date de disponibilité ; un test dbt vérifie qu'aucune n'est postérieure au départ de la course.
- Modèle de référence : prédiction naïve fondée sur la position de départ. Le modèle n'est publié que s'il fait mieux.
- Entraînement en Python, validation par saison (entraîner sur les saisons passées, tester sur la suivante).
- Résultats écrits dans `fait_prediction` avec la version du modèle ; calibration et score de Brier suivis dans Power BI.

## 10. Sécurité

| Rôle Snowflake | Droits |
|---|---|
| `ROLE_INGESTION` | Écriture sur RAW |
| `ROLE_TRANSFORMATION` | Lecture RAW, écriture STAGING, CORE, MART |
| `ROLE_LECTURE_BI` | Lecture MART |
| `ROLE_IA` | Lecture sur une liste de vues MART autorisées |

Authentification par paire de clés pour les comptes de service ; secrets dans GitHub et dans un `.env` local exclu de Git.

## 11. Coûts

| Poste | Maîtrise |
|---|---|
| Snowflake | Entrepôt XS, suspension automatique après 60 s, moniteur de ressources |
| LLM (V2) | Plafond de dépenses, cache des réponses fréquentes |
| Sources | Gratuites pour l'historique ; don possible aux projets bénévoles |

## 12. Copilote IA (V2)

Principes inchangés et communs aux domaines : le LLM choisit une métrique du catalogue et des paramètres ; un service Python valide et exécute une requête paramétrée ; la réponse cite son périmètre, sa source et sa couverture. Un jeu d'évaluation d'environ 50 questions mesure la qualité.

## 13. Domaine biathlon (V2)

Le modèle de données biathlon (`dim_course`, `fait_resultat`, `fait_tir`, `fait_intermediaire`) est décrit dans le [dictionnaire biathlon](../03-gouvernance/dictionnaire_donnees_biathlon.md). Il sera implémenté dans `MART_BIATHLON` si l'IBU donne son accord.
