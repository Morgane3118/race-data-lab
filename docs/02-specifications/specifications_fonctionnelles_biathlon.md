# Spécifications fonctionnelles — Domaine biathlon (domaine 2)

> **Statut : en attente.** Ce domaine sera développé si l'IBU autorise l'usage de ses données (voir ADR-006). Les règles RG-M, RG-C et RG-Q de ce document restent la référence pour le biathlon.

| | |
|---|---|
| Version | 0.1 — brouillon |
| Date | 30/11/2026 |
| Référence | [Note de cadrage](../01-cadrage/note_de_cadrage.md) |

---

## 1. Vue d'ensemble

| Module | Question métier | Version |
|---|---|---|
| M1 — Season Center | Où en est la saison ? | V1 |
| M2 — Athlete Insights | Quel est le profil et la dynamique de cet athlète ? | V1 |
| M3 — Race Analyzer | Pourquoi ce résultat dans cette course ? | V1 |
| M4 — Form & Predictions | Qui est en forme, qui peut monter sur le podium ? | V2 |
| M5 — Biathlon AI | Je pose ma question en langage naturel | V2 |
| M0 — Data Quality | Puis-je faire confiance à ces chiffres ? | V1 (transverse) |

Les user stories suivent le format : *En tant que [persona], je veux [action] afin de [bénéfice].* Chaque story a des critères d'acceptation vérifiables. Les priorités suivent la méthode MoSCoW (Must, Should, Could, Won't).

---

## 2. M1 — Season Center

### User stories

**US-101 — Classement général** · Must
En tant que passionné, je veux consulter le classement général de la Coupe du monde à date, par sexe, afin de suivre la lutte pour le gros globe.
- Le classement affiche rang, athlète, nation, points, écart au leader.
- Il est filtrable par saison et par étape (classement « après l'étape N »).
- Les totaux correspondent au classement officiel IBU (contrôle RG-Q03).

**US-102 — Classements par discipline** · Must
En tant que passionné, je veux les classements des petits globes (sprint, poursuite, individuel, mass start).

**US-103 — Évolution du classement** · Should
En tant que passionné, je veux voir l'évolution du rang des 10 premiers étape après étape afin de visualiser la dynamique de la saison.

**US-104 — Résultats d'une course** · Must
En tant que passionné, je veux consulter le résultat complet d'une course avec les tirs par passage.

**US-105 — Performances par nation** · Should
En tant que créateur de contenu, je veux comparer les nations (victoires, podiums, points, réussite au tir) afin d'illustrer un sujet.

---

## 3. M2 — Athlete Insights

**US-201 — Fiche athlète** · Must
En tant que passionné, je veux une fiche par athlète regroupant identité, nation, résultats de la saison et indicateurs clés.
- Indicateurs : rang moyen, top 10, podiums, réussite au tir (globale, couché, debout), rang ski moyen.
- Chaque indicateur affiche sa couverture (nombre de courses ou de tirs pris en compte).

**US-202 — Profil ski / tir** · Must
En tant que pronostiqueur, je veux situer un athlète selon sa vitesse relative à ski et sa réussite au tir afin d'identifier son profil (skieur, tireur, complet).

**US-203 — Forme récente** · Should
En tant que pronostiqueur, je veux un indicateur de forme sur les 5 dernières courses.

**US-204 — Historique pluriannuel** · Should
En tant que passionné, je veux comparer les indicateurs d'un athlète sur 3 saisons afin de mesurer sa progression.

**US-205 — Comparaison de deux athlètes** · Must
En tant que passionné, je veux comparer deux athlètes sur leurs courses communes.
- La comparaison ne porte que sur les courses disputées par les deux athlètes (RG-C01).

---

## 4. M3 — Race Analyzer

**US-301 — Décomposition de l'écart au vainqueur** · Must
En tant que passionné, je veux voir l'écart d'un athlète au vainqueur décomposé en temps de ski, temps au pas de tir et coût des pénalités, afin de comprendre où la course s'est jouée.
- La somme des composantes égale l'écart total, à la tolérance près (RG-Q05).
- Le calcul des pénalités dépend du format (RG-M01, RG-M02).
- Si une composante n'est pas disponible, elle est affichée comme « non disponible », jamais comme zéro (RG-Q01).

**US-302 — Classements partiels** · Should
En tant que passionné, je veux voir le classement ski, le classement au pas de tir et le temps de tir de chaque concurrent.

**US-305 — Conditions de course** · Should
En tant que passionné, je veux voir les conditions de la course (vent au pas de tir, température, chutes de neige) afin de comprendre une réussite au tir inhabituelle ou des écarts de ski importants.
- Le vent au pas de tir est le facteur clé du tir ; la température et la neige influencent la glisse et donc les temps de ski.

**US-206 — Profil selon les conditions** · Could
En tant que pronostiqueur, je veux la réussite au tir d'un athlète par vent faible ou fort, et son rang ski par neige froide ou humide, afin d'identifier les spécialistes de certaines conditions.

**US-303 — Impact des fautes** · Must
En tant que passionné, je veux estimer le classement qu'aurait obtenu un athlète sans ses fautes, afin de mesurer leur coût.
- L'estimation est présentée comme une simulation et non comme un résultat.

**US-304 — Évolution au fil des tours** · Could
En tant que passionné, je veux suivre le rang des athlètes à chaque point intermédiaire.

---

## 5. M0 — Data Quality (transverse)

**US-001 — Tableau de bord qualité** · Must
En tant que Data Steward, je veux une page affichant la date du dernier chargement, le nombre de courses intégrées, la complétude par indicateur et les anomalies ouvertes.

**US-002 — Indice de confiance** · Should
En tant qu'utilisateur, je veux qu'un indicateur affiche son niveau de confiance (élevé, moyen, faible) calculé à partir de sa couverture.

---

## 6. M4 — Form & Predictions (V2, à détailler)

- Détection des athlètes en progression ou en difficulté.
- Volatilité des performances.
- Probabilité de top 10 ou de podium, et comparaison aux résultats réels (calibration).

## 7. M5 — Biathlon AI (V2, à détailler)

- Questions sur les statistiques à partir du catalogue de KPI.
- Comparaison d'athlètes et analyse de course rédigées automatiquement.
- Chaque réponse indique son périmètre, ses sources et sa couverture.
- Le copilote refuse de répondre plutôt que d'inventer (RG-IA01).

---

## 8. Règles de gestion

### Règles métier biathlon

| Code | Règle |
|---|---|
| RG-M01 | À l'individuel, chaque faute ajoute une pénalité de temps fixe (1 min ; 45 s à l'individuel court). Il n'y a pas de tour de pénalité. |
| RG-M02 | En sprint, poursuite et mass start, chaque faute entraîne un tour de pénalité, dont la durée dépend de l'athlète. |
| RG-M03 | En poursuite, l'ordre et les écarts de départ découlent du sprint : l'écart à l'arrivée n'est pas une performance du jour. Le temps de course propre est utilisé pour les comparaisons. |
| RG-M04 | En relais (V2), chaque athlète dispose de 3 balles de pioche par tir : il faut distinguer balles tirées et cibles manquées. |
| RG-M05 | Les distances et les ordres de tir (couché, debout) dépendent du format et du sexe ; ils sont portés par la dimension course, jamais codés en dur dans les mesures. |
| RG-M06 | Les athlètes non partants, abandons, disqualifiés et retardés (DNS, DNF, DSQ, LAP) sont conservés avec leur statut et exclus des moyennes de classement. |

Ces règles sont détaillées et maintenues dans la compétence Claude `regles-metier-biathlon` et doivent être vérifiées dans le règlement IBU en vigueur.

### Règles de calcul et de comparaison

| Code | Règle |
|---|---|
| RG-C01 | Une comparaison entre deux athlètes porte uniquement sur leurs courses communes. |
| RG-C02 | Les temps de ski sont comparés en relatif (écart au meilleur temps de la course, en %), jamais en temps bruts entre deux courses. |
| RG-C03 | Une moyenne n'est affichée qu'à partir de 3 observations ; en dessous, la valeur est masquée avec un message. |
| RG-C04 | Les conditions de course proviennent en priorité des relevés officiels IBU (sous réserve d'autorisation). À défaut, une estimation Open-Meteo (maille de quelques kilomètres, pas de tir non distingué) est utilisée et affichée avec un indice de confiance faible. |

### Règles de qualité

| Code | Règle |
|---|---|
| RG-Q01 | Trois états sont distingués : valeur nulle (0), valeur non fournie par la source, valeur non applicable. |
| RG-Q02 | Un même athlète a un identifiant IBU unique ; aucune clé n'est construite sur le nom. |
| RG-Q03 | Les points et classements recalculés concordent avec les classements officiels. |
| RG-Q04 | Une course ne peut pas avoir deux résultats pour le même athlète. |
| RG-Q05 | La somme des composantes de l'écart égale l'écart total, à ± 1 seconde. |

### Règles IA

| Code | Règle |
|---|---|
| RG-IA01 | Tout chiffre restitué par le copilote est calculé par une requête sur une métrique du catalogue. |
| RG-IA02 | Le copilote n'accède qu'aux vues de la couche MART autorisées, en lecture seule. |

---

## 9. Matrice de traçabilité

| Objectif | User stories |
|---|---|
| OM1 — Expliquer une course | US-301, US-302, US-303 |
| OM2 — Dynamique d'un athlète | US-201, US-203, US-204 |
| OM3 — Comparer équitablement | US-202, US-205, RG-C01, RG-C02 |
| OM4 — Langage naturel | M5 |
| OG2 — Qualité visible | US-001, US-002 |
