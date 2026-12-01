---
name: regles-metier-f1
description: Règles métier de la Formule 1 (points, classement, pneus, arrêts, neutralisations, pénalités, référentiels) à appliquer avant de modéliser, calculer un KPI ou interpréter une course dans Race Data Lab.
---

# Règles métier de la Formule 1

Référentiel du domaine F1 de Race Data Lab (saisons 2023 à 2026). Les points marqués « à vérifier » doivent être confirmés dans le règlement sportif de la saison concernée ou dans les données ; en cas de doute, le signaler à Morgane plutôt que de supposer.

## Points et classement

| Élément | Règle |
|---|---|
| Points en course | 25-18-15-12-10-8-6-4-2-1 pour les 10 premiers |
| Point du meilleur tour | +1 si le pilote finit dans le top 10, de 2019 à 2024 ; supprimé à partir de 2025 (à vérifier) |
| Points en sprint | 8-7-6-5-4-3-2-1 pour les 8 premiers |
| Classement | Classé si au moins 90 % de la distance du vainqueur, même sans franchir l'arrivée |
| Week-end sprint | Qualifications sprint + sprint + qualifications + course ; environ 6 par saison |

## Pneus

- Composés secs désignés tendre, medium et dur pour chaque Grand Prix, choisis par le manufacturier dans sa gamme (C1 à C5, plus C6 à partir de 2025, à vérifier). Les désignations sont relatives : un « tendre » n'est pas le même composé sur tous les circuits.
- Pneus intermédiaires et pluie pour piste mouillée.
- Course sèche : au moins deux composés secs différents doivent être utilisés. Règles particulières ponctuelles (ex. deux arrêts obligatoires à Monaco en 2025, à vérifier).
- Un relais = une période entre deux changements de pneus.

## Arrêts et neutralisations

- **Temps aux stands** : durée totale dans la voie des stands (dépend de la longueur de la voie et de la limite de vitesse du circuit), à distinguer de l'immobilisation.
- **Voiture de sécurité (SC)** et **voiture de sécurité virtuelle (VSC)** : le peloton ralentit, donc un arrêt coûte moins de temps. Un arrêt sous neutralisation est souvent une opportunité stratégique.
- **Drapeau rouge** : course suspendue ; changement de pneus libre pendant l'interruption.
- **Undercut** : s'arrêter avant un rival pour profiter de pneus neufs ; **overcut** : rester en piste plus longtemps.

## Pénalités

- Pénalités de temps de 5 s ou 10 s (purgées lors d'un arrêt ou ajoutées au temps final), passage par la voie des stands (drive-through), arrêt de 10 s (stop-go).
- Pénalités sur la grille (ex. changement d'éléments du moteur au-delà du quota) : la position de départ peut différer de la position en qualifications.
- Départ des stands : codé position de grille 0 dans les données Jolpica.

## Analyse du rythme

- Exclure des calculs de rythme : premier tour, tours d'entrée et de sortie des stands, tours sous SC, VSC ou drapeau rouge, tours anormalement lents (> 107 % du médian du pilote).
- Comparer en relatif (écart en % au meilleur rythme de la course), jamais en temps bruts entre circuits.
- La baisse du carburant fait mécaniquement baisser les temps au fil de la course : la dégradation apparente des pneus la sous-estime.

## Météo

- La température de piste accélère l'usure des pneus ; la pluie impose les pneus intermédiaires ou pluie et augmente la probabilité de voitures de sécurité et de drapeaux rouges.
- Conditions d'une session : sèche, mixte ou mouillée (RG-F12).
- **Expliquer** = météo observée (OpenF1). **Prédire** = uniquement des informations connues avant le départ : météo des qualifications, prévisions archivées Open-Meteo (RG-F11). Toujours vérifier qu'aucune variable de prédiction ne vient du futur.
- Une seule station par circuit ; l'indicateur de pluie ne mesure pas l'intensité.

## Référentiels et changements

- **Pilotes** : clé = identifiant Jolpica. Le numéro de voiture (clé d'OpenF1) peut changer, notamment avec le numéro 1 du champion.
- **Écuries** : changements de nom à historiser. Ex. AlphaTauri → RB → Racing Bulls ; Alfa Romeo → Kick Sauber → Audi (2026).
- **Saison 2026** : nouvelle réglementation technique (nouveaux moteurs, carburants durables, aérodynamique active) et arrivée d'une 11e écurie (Cadillac). Les comparaisons de performance entre 2025 et 2026 ne sont pas homogènes.

## Spécificités des sources

| Source | Point d'attention |
|---|---|
| Jolpica | Format compatible Ergast ; statuts textuels (« Finished », « +1 Lap », causes d'abandon) à normaliser |
| OpenF1 | Clés `meeting_key`, `session_key`, `driver_number` ; certains temps au tour vides (tour 1, incidents) ; tours de sortie des stands signalés ; relais avec âge des pneus au départ |

## Quand utiliser cette compétence

- Avant de créer ou modifier les modèles du domaine F1.
- Avant de rédiger une fiche du catalogue des KPI F1.
- Pour vérifier qu'une analyse ou une réponse du copilote est cohérente avec le règlement.
