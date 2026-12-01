---
name: regles-metier-biathlon
description: Règles métier du biathlon (formats, tirs, pénalités, statuts) à appliquer avant de modéliser, de calculer un KPI ou d'interpréter un résultat dans le projet Race Data Lab.
---

# Règles métier du biathlon

Référentiel à appliquer dans Race Data Lab. Les valeurs marquées « à vérifier » doivent être confirmées dans le règlement IBU en vigueur ou dans les données ; en cas de doute, le signaler à Morgane plutôt que de supposer.

## Formats de course individuels (Coupe du monde)

| Format | Distance H / F | Tirs | Ordre | Pénalité par faute |
|---|---|---|---|---|
| Individuel | 20 km / 15 km | 4 | C-D-C-D | 1 min ajoutée au temps |
| Individuel court | 15 km / 12,5 km | 4 | C-D-C-D | 45 s ajoutées au temps |
| Sprint | 10 km / 7,5 km | 2 | C-D | 1 tour de pénalité |
| Poursuite | 12,5 km / 10 km | 4 | C-C-D-D | 1 tour de pénalité |
| Mass start | 15 km / 12,5 km | 4 | C-C-D-D | 1 tour de pénalité |

C = couché, D = debout. Distances à vérifier pour chaque saison : l'IBU les ajuste parfois.

## Relais (V2)

- Relais : 4 × 7,5 km (H), 4 × 6 km (F) ; 2 tirs par relayeur (C puis D).
- Relais mixte et relais simple mixte : formats et distances à vérifier.
- 3 balles de pioche par tir, chargées à la main ; un tour de pénalité par cible restant debout après les pioches.
- Conséquence : distinguer balles tirées, balles de pioche utilisées et cibles manquées.

## Points clés pour l'analyse

1. **Pénalité de temps ou tour de pénalité** : à l'individuel, le coût d'une faute est fixe ; ailleurs, il dépend de la vitesse de l'athlète sur le tour de pénalité (environ 150 m, longueur à vérifier).
2. **Poursuite** : départ en différé selon les écarts du sprint (60 premiers). L'écart à l'arrivée inclut l'écart de départ ; pour juger la performance du jour, utiliser le temps de course propre.
3. **Mass start** : 30 partants, départ groupé ; les écarts reflètent souvent la tactique de fin de course.
4. **Temps de ski** : vérifier dans la source s'il inclut ou non les tours de pénalité et le pas de tir avant de l'utiliser.
5. **Comparer des temps de ski entre courses** n'a de sens qu'en relatif (écart au meilleur temps de la course), à cause des parcours, de la neige et du vent.
6. **Tir** : 5 cibles par passage ; couché = cible de 45 mm, debout = 115 mm de diamètre (le tir debout est plus difficile à cause de la position, non de la cible).

## Conditions météo

- Le **vent au pas de tir** est le premier facteur externe de la réussite au tir.
- La température de l'air et de la neige, et les chutes de neige, influencent la glisse et donc les temps de ski : raison de plus pour comparer les temps de ski en relatif.
- Source prioritaire : relevés officiels IBU (sous réserve d'autorisation). À défaut, estimation Open-Meteo à confiance faible : elle ne distingue pas le pas de tir du reste du site (RG-C04).

## Statuts de résultat

| Statut | Signification | Traitement |
|---|---|---|
| Classé | A terminé la course | Inclus |
| DNS | Non partant | Exclu des moyennes de classement |
| DNF | Abandon | Exclu des moyennes, compté comme participation si pertinent |
| DSQ | Disqualifié | Exclu |
| LAP | Doublé et retiré de la course | Exclu des moyennes de classement |

## Coupe du monde

- Points attribués selon le barème IBU en vigueur (40 premiers en course individuelle ; à vérifier pour la mass start et les relais).
- Gros globe : classement général ; petits globes : classement par discipline.
- Saisons de fin novembre à fin mars, à cheval sur deux années civiles (saison 2026/27).

## Quand utiliser cette compétence

- Avant de créer ou modifier `dim_course`, `fait_resultat`, `fait_tir`.
- Avant de rédiger une fiche du catalogue des KPI.
- Pour vérifier qu'une analyse ou une réponse du copilote est cohérente avec le règlement.
