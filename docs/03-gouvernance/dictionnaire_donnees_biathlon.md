# Dictionnaire des données — Domaine biathlon (domaine 2, en attente)

> Version initiale rédigée à partir des spécifications. Elle sera complétée après le POC, puis générée depuis la documentation dbt (`dbt docs`) pour rester synchronisée avec le code.

Légende de disponibilité : **O** obligatoire · **F** facultatif selon la source · **N/A** non applicable selon le format.

---

## fait_resultat

Granularité : un athlète × une course.

| Colonne | Type | Description | Disponibilité | Règles |
|---|---|---|---|---|
| id_course | texte | Identifiant IBU de la course | O | |
| id_athlete | texte | Identifiant IBU de l'athlète | O | RG-Q02 |
| rang | entier | Rang à l'arrivée ; vide si non classé | F | RG-M06 |
| statut | texte | Classé, DNS, DNF, DSQ, LAP | O | RG-M06 |
| temps_total_s | décimal | Temps total en secondes | F | |
| ecart_vainqueur_s | décimal | Écart au vainqueur en secondes | F | |
| nb_fautes | entier | Nombre total de fautes | F | RG-Q01 |
| points | entier | Points Coupe du monde attribués | O | RG-Q03 |
| temps_ski_s | décimal | Temps de ski (définition à confirmer au POC) | F | RG-C02 |
| rang_ski | entier | Rang au temps de ski | F | |
| temps_pas_de_tir_s | décimal | Temps passé sur le pas de tir | F | |
| temps_penalites_s | décimal | Temps des tours de pénalité ou pénalités fixes | F | RG-M01, RG-M02 |
| date_chargement | horodatage | Date du chargement ayant produit la ligne | O | |

## fait_tir

Granularité : un athlète × une course × un passage au tir.

| Colonne | Type | Description | Disponibilité | Règles |
|---|---|---|---|---|
| id_course | texte | Identifiant de la course | O | |
| id_athlete | texte | Identifiant de l'athlète | O | |
| numero_passage | entier | 1 à 4 | O | |
| position | texte | Couché ou debout | O | RG-M05 |
| cibles_touchees | entier | 0 à 5 | O | |
| fautes | entier | 0 à 5 | O | |
| balles_pioche | entier | 0 à 3, relais uniquement | N/A | RG-M04 |
| temps_tir_s | décimal | Durée du passage au tir | F | |

## dim_course

| Colonne | Type | Description |
|---|---|---|
| id_course | texte | Identifiant IBU |
| format | texte | Individuel, individuel court, sprint, poursuite, mass start, relais… |
| sexe | texte | Hommes, femmes, mixte |
| distance_km | décimal | Distance officielle |
| nb_tirs | entier | Nombre de passages au tir |
| ordre_tirs | texte | Ex. « CDCD » (C = couché, D = debout) |
| type_penalite | texte | Temps fixe ou tour de pénalité |
| date_course | date | |
| id_etape | texte | Étape de rattachement |

## dim_athlete

| Colonne | Type | Description |
|---|---|---|
| id_athlete | texte | Identifiant IBU, clé métier stable |
| nom, prenom | texte | |
| sexe | texte | |
| code_nation | texte | Nation sur la période de validité |
| date_naissance | date | Donnée personnelle, usage limité au calcul de l'âge |
| valide_du, valide_au | date | Période de validité (SCD 2) |
| est_version_courante | booléen | |

*Les tables `dim_etape`, `dim_nation`, `dim_date` et `fait_intermediaire` seront documentées après le POC.*
