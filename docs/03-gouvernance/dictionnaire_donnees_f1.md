# Dictionnaire des données — Domaine Formule 1

> Version initiale rédigée à partir des spécifications. Elle sera complétée après le POC, puis générée depuis la documentation dbt.

Légende de disponibilité : **O** obligatoire · **F** facultatif selon la source.

---

## fait_resultat

Granularité : un pilote × une session (course ou sprint).

| Colonne | Type | Description | Source | Dispo. | Règles |
|---|---|---|---|---|---|
| id_session | texte | Identifiant interne de la session | Jolpica | O | |
| id_pilote | texte | Identifiant Jolpica du pilote | Jolpica | O | RG-F08 |
| id_ecurie | texte | Écurie engagée pour cette session | Jolpica | O | RG-F09 |
| position_depart | entier | Position sur la grille (0 = départ des stands dans la source) | Jolpica | O | |
| position_arrivee | entier | Position finale ; vide si non classé | Jolpica | F | RG-F02 |
| statut | texte | Classé, tour(s) de retard, abandon (cause), disqualifié, non-partant | Jolpica | O | RG-F06 |
| est_classe | booléen | Classé au sens du règlement | Calculé | O | RG-F02 |
| points | décimal | Points attribués | Jolpica | O | RG-F01 |
| temps_total_s | décimal | Temps de course du pilote | Jolpica | F | |
| ecart_vainqueur_s | décimal | Écart au vainqueur | Calculé | F | |
| nb_tours | entier | Tours parcourus | Jolpica | O | RG-FQ02 |

## fait_tour

Granularité : un pilote × une session × un tour.

| Colonne | Type | Description | Source | Dispo. | Règles |
|---|---|---|---|---|---|
| numero_tour | entier | | OpenF1 / Jolpica | O | |
| temps_tour_s | décimal | Temps du tour | OpenF1 | F | |
| secteur_1_s, secteur_2_s, secteur_3_s | décimal | Temps des secteurs | OpenF1 | F | |
| position | entier | Position à la fin du tour | Jolpica | F | |
| est_sortie_stand | booléen | Tour de sortie des stands | OpenF1 | O | RG-F03 |
| est_entree_stand | booléen | Tour d'entrée aux stands | Calculé (arrêts) | O | RG-F03 |
| est_sous_neutralisation | booléen | Tour couvert par une voiture de sécurité, un VSC ou un drapeau rouge | Calculé (direction de course) | O | RG-F03 |
| est_representatif | booléen | Tour retenu pour le calcul du rythme | Calculé | O | RG-F03 |
| compose | texte | Composé de pneus utilisé | OpenF1 (relais) | F | |
| age_pneu | entier | Tours parcourus avec ce train de pneus | Calculé | F | |

## fait_relais

| Colonne | Type | Description |
|---|---|---|
| numero_relais | entier | 1 pour le premier relais |
| compose | texte | Tendre, medium, dur, intermédiaire, pluie |
| tour_debut, tour_fin | entier | |
| age_pneu_initial | entier | Pneus neufs = 0 |
| rythme_median_s | décimal | Médiane des tours représentatifs du relais |
| degradation_s_par_tour | décimal | KPI-F05 |

## fait_arret

| Colonne | Type | Description |
|---|---|---|
| numero_arret | entier | |
| tour | entier | Tour de l'arrêt |
| duree_voie_stands_s | décimal | Durée dans la voie des stands (RG-F05) |

## fait_neutralisation

| Colonne | Type | Description |
|---|---|---|
| type | texte | Voiture de sécurité, VSC, drapeau rouge |
| tour_debut, tour_fin | entier | |

## fait_meteo

Granularité : une session × une mesure (environ une par minute). Source : OpenF1.

| Colonne | Type | Description |
|---|---|---|
| horodatage | horodatage | Heure de la mesure (UTC) |
| temp_air_c | décimal | Température de l'air |
| temp_piste_c | décimal | Température de la piste |
| humidite_pct | décimal | Humidité relative |
| pression_hpa | décimal | Pression atmosphérique |
| vent_vitesse_ms | décimal | Vitesse du vent |
| vent_direction_deg | entier | Direction du vent (0–359°) |
| est_pluie | booléen | Indicateur de pluie, sans intensité (RG-F13) |

## fait_prevision_meteo

Granularité : un Grand Prix × un horizon de prévision. Source : Open-Meteo (CC BY 4.0).

| Colonne | Type | Description |
|---|---|---|
| date_emission | horodatage | Date à laquelle la prévision a été émise |
| horizon_j | entier | Nombre de jours entre l'émission et la course |
| proba_pluie_pct | décimal | Probabilité de précipitations prévue à l'heure de la course |
| precipitations_mm | décimal | Cumul prévu |
| temp_air_c, vent_vitesse_ms | décimal | Prévisions à l'heure de la course |

## core_correspondance_pilote

| Colonne | Type | Description |
|---|---|---|
| id_session | texte | |
| numero_voiture | entier | Numéro utilisé par OpenF1 dans cette session |
| id_pilote | texte | Identifiant Jolpica |
| methode_rapprochement | texte | Exact (numéro + code pilote), manuel, etc. |

*Les dimensions (`dim_pilote`, `dim_ecurie`, `dim_grand_prix`, `dim_session`, `dim_circuit`, `dim_pneu`) et `fait_prediction` seront documentées après le POC.*
