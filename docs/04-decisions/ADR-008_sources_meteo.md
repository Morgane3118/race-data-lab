# ADR-008 — Sources de données météo

- Statut : Proposée
- Date : 01/12/2026
- Décideuse : Morgane

## Contexte

La météo pèse fortement sur les deux sports :

- **Formule 1** : la température de piste influe sur l'usure des pneus et les temps au tour ; la pluie impose le choix des pneus intermédiaires ou pluie et augmente la probabilité de voitures de sécurité et de drapeaux rouges.
- **Biathlon** : le vent au pas de tir influence la réussite au tir ; la température et la neige influencent la glisse et donc les temps de ski.

Deux usages sont à distinguer :

1. **Expliquer** une course : la météo réellement observée pendant la course.
2. **Prédire** une course : seules les informations disponibles avant le départ sont admises. Utiliser la météo observée pendant la course serait une fuite d'information, qui rendrait le modèle trompeusement bon sur l'historique et inutilisable en réel.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| OpenF1 seul | Mesures sur le circuit, précises dans le temps | Uniquement F1 ; uniquement l'observé, pas de prévisions |
| Open-Meteo seul | Tous domaines ; prévisions archivées ; licence ouverte | Maille de quelques kilomètres, moins précise qu'une station sur le circuit |
| **OpenF1 pour l'observé F1 + Open-Meteo pour les prévisions et le biathlon** | Chaque usage a la source adaptée ; prédictions sans fuite | Deux sources à rapprocher par lieu et par heure |
| Service météo payant | Précision | Coût, licence commerciale |

## Décision

- **OpenF1** fournit la météo observée des sessions de F1 (explication).
- **Open-Meteo** fournit les prévisions archivées, émises avant chaque course (prédiction), et une estimation des conditions pour le biathlon quand aucun relevé officiel n'est disponible.
- La séparation « observé pour expliquer, prévu pour prédire » est une règle de gestion (RG-F11), contrôlée par un test dbt sur la date de disponibilité de chaque variable.

## Conséquences

- Nouveaux objets : `fait_meteo`, `fait_prevision_meteo`, conditions de session dans `dim_session`, météo à l'heure du tour dans `fait_tour`.
- Coordonnées géographiques à porter par les circuits et les sites.
- Attribution d'Open-Meteo (CC BY 4.0) sur les pages de restitution.
- Les estimations Open-Meteo pour le biathlon sont affichées avec un indice de confiance faible (RG-C04).
- La numérotation de l'ADR du modèle prédictif passe à ADR-009.
