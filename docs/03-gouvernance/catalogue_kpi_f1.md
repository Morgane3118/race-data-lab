# Catalogue des KPI — Domaine Formule 1

Chaque indicateur publié dans Power BI ou utilisé par le copilote IA doit figurer ici. Statuts : Proposé · Défini · Implémenté · Certifié · Déprécié. Le modèle de fiche est commun à tous les domaines (voir le catalogue biathlon).

---

## Analyse de course

### KPI-F01 — Positions gagnées
- **Définition métier** : différence entre la position de départ et la position d'arrivée (positif = places gagnées).
- **Formule** : position_depart − position_arrivee
- **Exclusions** : non-classés (RG-F06) ; départ des stands compté comme dernière place de la grille.
- **Statut** : Défini.

### KPI-F02 — Positions au premier tour
- **Définition métier** : places gagnées ou perdues entre le départ et la fin du premier tour.
- **Formule** : position_depart − position à la fin du tour 1
- **Source** : `fait_tour`.
- **Statut** : Défini.

### KPI-F03 — Rythme de course relatif (%)
- **Définition métier** : écart entre le temps au tour médian d'un pilote et le meilleur temps médian de la course, sur les tours représentatifs.
- **Formule** : (médiane(temps_tour_s représentatifs du pilote) − min des médianes de la course) / min des médianes × 100
- **Règles liées** : RG-F03, RG-F04, RG-F10.
- **Seuil d'affichage** : au moins 10 tours représentatifs.
- **Statut** : Défini.

### KPI-F04 — Temps passé aux stands (s)
- **Définition métier** : somme des durées dans la voie des stands sur la course.
- **Source** : `fait_arret.duree_voie_stands_s`.
- **Règles liées** : RG-F05.
- **Statut** : Défini.

### KPI-F05 — Dégradation des pneus (s/tour)
- **Définition métier** : perte de temps moyenne par tour supplémentaire d'usure sur un relais.
- **Formule** : pente de la régression linéaire du temps au tour sur l'âge du pneu, tours représentatifs du relais.
- **Seuil d'affichage** : relais d'au moins 8 tours représentatifs.
- **Point d'attention** : l'effet de la baisse du carburant n'est pas isolé en V1 ; l'indicateur mesure une dégradation apparente.
- **Statut** : Proposé.

### KPI-F06 — Effet des neutralisations (positions)
- **Définition métier** : places gagnées ou perdues entre le début et la fin d'une neutralisation, arrêts compris.
- **Source** : `fait_tour`, `fait_neutralisation`, `fait_arret`.
- **Statut** : Proposé.

### KPI-F07 — Décomposition du résultat
- **Définition métier** : répartition de KPI-F01 entre premier tour (KPI-F02), neutralisations (KPI-F06), arrêts et pénalités, et un reste attribué au rythme en course.
- **Point d'attention** : la part « rythme » est un résidu ; elle est affichée comme estimation avec son indice de confiance.
- **Statut** : Proposé.

## Performance et forme

### KPI-F10 — Points, podiums, victoires
- **Source** : `fait_resultat`, contrôlé par RG-FQ03.
- **Statut** : Défini.

### KPI-F11 — Position moyenne
- **Exclusions** : non-classés.
- **Statut** : Défini.

### KPI-F12 — Indice de forme pilote
- **Définition métier** : moyenne pondérée, sur les 5 dernières courses, d'un score combinant le résultat et le rythme relatif ; la course la plus récente pèse le plus.
- **Formule** : à définir — pondérations 5-4-3-2-1 ; score = 50 % points normalisés + 50 % rythme relatif inversé.
- **Statut** : Proposé.

### KPI-F13 — Rythme relatif écurie (%)
- **Définition métier** : KPI-F03 calculé sur le meilleur des deux pilotes de l'écurie, suivi course après course.
- **Statut** : Proposé.

### KPI-F14 — Taux d'abandon
- **Définition métier** : part des courses terminées par un abandon, par pilote ou par écurie, avec la cause si disponible.
- **Statut** : Défini.

## Météo et conditions

### KPI-F15 — Conditions de la session
- **Définition métier** : sèche, mixte ou mouillée selon RG-F12.
- **Source** : `fait_meteo`, `fait_relais`.
- **Statut** : Défini.

### KPI-F16 — Rythme relatif sur piste mouillée (%)
- **Définition métier** : KPI-F03 restreint aux sessions mouillées ou aux tours sous la pluie ; comparé au rythme relatif sur le sec du même pilote.
- **Seuil d'affichage** : au moins 3 sessions mouillées (RG-C03) ; indice de confiance affiché.
- **Statut** : Proposé.

### KPI-F17 — Sensibilité à la température de piste
- **Définition métier** : variation de la dégradation des pneus (KPI-F05) ou du rythme relatif selon la température de piste, par pilote, écurie ou composé.
- **Point d'attention** : relation observée, pas causale : d'autres facteurs varient avec la température (circuit, saison).
- **Statut** : Proposé.

### KPI-F18 — Fréquence des neutralisations selon les conditions
- **Définition métier** : nombre moyen de voitures de sécurité, VSC et drapeaux rouges par course, selon que la session est sèche, mixte ou mouillée.
- **Statut** : Proposé.

## Prédictions

### KPI-F20 — Probabilité de podium / de points
- **Définition métier** : probabilité estimée, après les qualifications, qu'un pilote termine sur le podium (ou dans les points).
- **Règle liée** : RG-F11 — uniquement des variables disponibles avant le départ, dont la prévision météo.
- **Source** : `fait_prediction` ; modèle versionné (voir spécifications techniques, §9).
- **Statut** : Proposé.

### KPI-F21 — Score de Brier
- **Définition métier** : erreur quadratique moyenne entre probabilités prédites et résultats réels (0 = parfait). Comparé à celui de la prédiction naïve fondée sur la position de départ.
- **Statut** : Proposé.

### KPI-F22 — Calibration
- **Définition métier** : pour chaque tranche de probabilité prédite, fréquence réelle observée.
- **Statut** : Proposé.

## Qualité

### KPI-F90 — Taux de rapprochement des sources (%)
- **Définition métier** : part des sessions et des pilotes OpenF1 rapprochés de Jolpica.
- **Règles liées** : RG-F08, RG-FQ04.
- **Statut** : Défini.

### KPI-F91 — Couverture et indice de confiance
- **Définition métier** : identiques aux définitions transverses de la charte de gouvernance.
- **Statut** : Défini.
