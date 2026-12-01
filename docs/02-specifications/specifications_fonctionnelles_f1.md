# Spécifications fonctionnelles — Domaine Formule 1 (domaine 1)

| | |
|---|---|
| Version | 0.2 — brouillon |
| Date | 30/11/2026 |
| Références | [Note de cadrage](../01-cadrage/note_de_cadrage.md) · [Catalogue des KPI F1](../03-gouvernance/catalogue_kpi_f1.md) |

---

## 1. Vue d'ensemble

| Module | Question métier | Version |
|---|---|---|
| F1 — Race Analyzer | Pourquoi ce pilote a-t-il gagné ou perdu ce Grand Prix ? | V1 |
| F2 — Form & Predictions | Qui est en forme, qui peut monter sur le podium ? | V1 |
| F3 — Contexte saison | Où en est le championnat ? | V1, minimal (support des deux modules) |
| M0 — Data Quality | Puis-je faire confiance à ces chiffres ? | V1 (transverse) |
| M5 — Copilote IA | Je pose ma question en langage naturel | V2 (transverse, tous domaines) |

Périmètre : Championnat du monde de Formule 1, saisons 2023 à 2026, courses et sprints, avec les qualifications comme point de départ. Les données de télémétrie (vitesse, freinage, position GPS) sont hors périmètre de la V1.

User stories au format *En tant que [persona], je veux [action] afin de [bénéfice]*, priorisées en MoSCoW.

---

## 2. F1 — Race Analyzer

### Le principe

Le résultat d'un Grand Prix se décompose en contributions successives :

```
Position de départ (qualifications)
  ± positions gagnées ou perdues au premier tour
  ± rythme en course sur les tours représentatifs
  ± stratégie (nombre d'arrêts, temps perdu aux stands, timing des arrêts)
  ± neutralisations (voiture de sécurité, VSC, drapeau rouge) et opportunités saisies
  ± conditions météo (pluie, température de piste) et choix de pneus associés
  ± pénalités et incidents
= Position à l'arrivée
```

### User stories

**US-F101 — Fiche de course** · Must
En tant que passionnée, je veux pour chaque Grand Prix le résultat complet (grille, arrivée, statut, points, écart) afin d'avoir la base de l'analyse.
- Les abandons, disqualifications et non-partants sont affichés avec leur statut (RG-F06).

**US-F102 — Évolution des positions tour par tour** · Must
En tant que passionnée, je veux visualiser la position de chaque pilote à chaque tour, avec les arrêts et les neutralisations marqués, afin de voir où la course a basculé.

**US-F103 — Stratégie de pneus** · Must
En tant que passionnée, je veux voir les relais de chaque pilote (composé, tour de début et de fin, âge des pneus) afin de comparer les stratégies.

**US-F104 — Rythme de course comparé** · Must
En tant que passionnée, je veux comparer le rythme des pilotes sur les tours représentatifs, globalement et par composé, afin de savoir qui était réellement le plus rapide.
- Seuls les tours représentatifs sont pris en compte (RG-F03).
- Le rythme est exprimé en relatif au meilleur rythme de la course (RG-F04).

**US-F105 — Décomposition du résultat** · Must
En tant que passionnée, je veux un tableau qui explique l'écart entre la position de départ et la position d'arrivée d'un pilote : premier tour, rythme, stratégie, neutralisations, pénalités.
- Chaque composante est calculée selon le catalogue des KPI (KPI-F01 à KPI-F07).
- Les composantes estimées sont signalées comme telles avec leur indice de confiance.

**US-F106 — Temps perdu aux stands** · Should
En tant que passionnée, je veux comparer les temps passés dans la voie des stands entre pilotes et écuries.

**US-F107 — Dégradation des pneus** · Should
En tant que passionnée, je veux estimer la perte de temps par tour due à l'usure des pneus sur chaque relais.

**US-F108 — Undercut et overcut** · Could
En tant que passionnée, je veux identifier les arrêts qui ont permis de gagner ou de perdre une position face à un rival direct.

**US-F109 — Comparaison de deux pilotes sur une course** · Should
En tant que passionnée, je veux superposer les temps au tour et la stratégie de deux pilotes afin de comprendre leur duel.

**US-F110 — Météo pendant la course** · Must
En tant que passionnée, je veux voir l'évolution de la météo (pluie, température de piste et d'air, vent) sur la frise des tours, avec les changements de pneus, afin de comprendre les courses qui basculent.
- Chaque session est qualifiée : sèche, mixte ou mouillée (RG-F12).
- Les moments où la pluie arrive ou s'arrête sont mis en regard des arrêts et du passage aux pneus intermédiaires ou pluie.

**US-F111 — Effet de la température sur l'usure des pneus** · Should
En tant que passionnée, je veux relier la dégradation des pneus à la température de piste afin de comprendre pourquoi une stratégie fonctionne un jour et pas un autre.

**US-F112 — Météo et neutralisations** · Could
En tant que passionnée, je veux comparer la fréquence des voitures de sécurité et des drapeaux rouges selon les conditions (sèche, mixte, mouillée).

---

## 3. F2 — Form & Predictions

**US-F201 — Indice de forme pilote** · Must
En tant que pronostiqueuse, je veux un indice de forme sur les 5 dernières courses (résultats et rythme relatif) afin d'identifier les pilotes en progression ou en difficulté.

**US-F202 — Indice de forme écurie** · Must
En tant que passionnée, je veux suivre le rythme relatif de chaque écurie au fil de la saison afin de visualiser le rapport de force et les évolutions techniques.

**US-F203 — Probabilité de podium** · Must
En tant que pronostiqueuse, je veux, après les qualifications, la probabilité de podium et de points de chaque pilote.
- Le modèle s'appuie sur la position de départ, la forme récente du pilote, le rythme de l'écurie et l'historique du circuit.
- La probabilité est affichée avec son incertitude et la date de la dernière mise à jour du modèle.

**US-F204 — Fiabilité des prédictions** · Must
En tant que Data Owner, je veux comparer les prédictions aux résultats réels (calibration, score de Brier) afin de mesurer la qualité du modèle.
- Une page dédiée montre la calibration sur chaque saison.

**US-F206 — Performance selon les conditions** · Should
En tant que pronostiqueuse, je veux connaître le rythme relatif de chaque pilote et écurie sur piste mouillée, et par forte ou faible température de piste, afin d'identifier les spécialistes de certaines conditions.
- Le seuil d'affichage tient compte du faible nombre de courses mouillées (RG-C03) ; l'indice de confiance est affiché.

**US-F207 — Prévision météo dans les prédictions** · Should
En tant que pronostiqueuse, je veux que la probabilité de podium tienne compte de la météo **prévue** pour la course, afin d'anticiper les courses sous la pluie.
- Seules des prévisions émises avant la course sont utilisées (RG-F11).

**US-F205 — Fiabilité mécanique** · Could
En tant que passionnée, je veux le taux d'abandon par écurie et par cause.

---

## 4. F3 — Contexte saison (minimal)

**US-F301 — Classements** · Must
Classements pilotes et constructeurs après chaque Grand Prix, utilisés comme contexte des deux modules.

**US-F302 — Calendrier et circuits** · Should
Calendrier de la saison et caractéristiques des circuits.

---

## 5. M0 — Data Quality

**US-001 — Tableau de bord qualité** · Must
Date du dernier chargement, nombre de sessions intégrées, complétude par source et par indicateur, anomalies ouvertes, taux de rapprochement entre les deux sources (RG-F08).

**US-002 — Indice de confiance** · Should
Chaque indicateur affiche son niveau de confiance selon sa couverture.

---

## 6. Règles de gestion — Formule 1

### Règles métier

| Code | Règle |
|---|---|
| RG-F01 | Points en course : 25-18-15-12-10-8-6-4-2-1 pour les 10 premiers. Point du meilleur tour attribué de 2019 à 2024 (top 10), supprimé à partir de 2025. Points en sprint : 8 à 1 pour les 8 premiers. *À vérifier dans le règlement de chaque saison.* |
| RG-F02 | Un pilote est classé s'il a parcouru au moins 90 % de la distance du vainqueur, même s'il n'a pas franchi l'arrivée. |
| RG-F03 | **Tour représentatif** : exclus le premier tour, les tours d'entrée et de sortie des stands, les tours sous voiture de sécurité, VSC ou drapeau rouge, et les tours supérieurs à 107 % du temps médian du pilote sur la course. |
| RG-F04 | Le rythme est comparé en relatif (écart en % au meilleur rythme médian de la course), jamais en temps bruts entre deux circuits. |
| RG-F05 | Le temps perdu aux stands est la durée dans la voie des stands, à distinguer du temps d'immobilisation, qui n'est pas toujours disponible. |
| RG-F06 | Statuts conservés : classé, tour(s) de retard, abandon (avec cause si connue), disqualifié, non-partant. Les non-classés sont exclus des moyennes de position. |
| RG-F07 | En course sur piste sèche, au moins deux composés de pneus sec différents doivent être utilisés, sauf usage de pneus intermédiaires ou pluie. *Exceptions ponctuelles à vérifier par saison.* |
| RG-F08 | Les pilotes sont identifiés par l'identifiant stable de Jolpica. Le numéro de voiture, utilisé par OpenF1, peut changer d'une saison à l'autre : une table de correspondance par session est obligatoire. |
| RG-F09 | Les écuries changent de nom (ex. AlphaTauri, puis RB, puis Racing Bulls) : l'identité de l'écurie est historisée. |
| RG-F10 | La saison 2026 inaugure une nouvelle réglementation technique : les comparaisons de rythme entre 2025 et 2026 sont signalées comme non comparables. |
| RG-F11 | **Pas de fuite d'information dans les prédictions** : la météo observée pendant la course sert uniquement à l'explication. Le modèle prédictif n'utilise que des informations disponibles avant le départ (météo des qualifications, prévisions émises avant la course). |
| RG-F12 | Une session est **mouillée** si l'indicateur de pluie est actif ou si des pneus intermédiaires ou pluie sont utilisés sur plus de 25 % des tours ; **mixte** si ces conditions concernent entre 5 % et 25 % des tours ; **sèche** sinon. *Seuils à valider au POC.* |
| RG-F13 | La météo OpenF1 provient d'une seule station par circuit : elle ne décrit pas les différences entre secteurs. L'indicateur de pluie ne mesure pas l'intensité. |

### Règles de qualité et de calcul

Les règles transverses s'appliquent : l'absence n'est pas zéro (RG-Q01), une moyenne n'est affichée qu'à partir de 3 observations (RG-C03).

| Code | Règle |
|---|---|
| RG-FQ01 | Un seul résultat par pilote et par session. |
| RG-FQ02 | Le nombre de tours par pilote dans `fait_tour` correspond au nombre de tours de son résultat, à ± 1 tour près. |
| RG-FQ03 | Les points recalculés correspondent aux classements officiels publiés par Jolpica. |
| RG-FQ04 | Chaque session OpenF1 est rapprochée d'une course Jolpica (saison, manche, type de session) ; un taux de rapprochement inférieur à 100 % ouvre une anomalie. |

---

## 7. Matrice de traçabilité

| Objectif | User stories |
|---|---|
| OM1 — Expliquer un résultat | US-F102 à US-F112 |
| OM2 — Dynamique des pilotes et écuries | US-F201, US-F202 |
| OM3 — Comparer équitablement | US-F104, RG-F03, RG-F04 |
| OM4 — Prédire et mesurer la fiabilité | US-F203, US-F204, US-F207, RG-F11 |
| OM2 / OM3 — Conditions | US-F206 |
| OG2 — Qualité visible | US-001, US-002 |
