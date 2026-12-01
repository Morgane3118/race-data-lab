# Note de cadrage — Race Data Lab

| | |
|---|---|
| Version | 0.2 — brouillon |
| Date | 30/11/2026 |
| Porteuse | Morgane |
| Statut | À valider |

---

## 1. Contexte

Les résultats sportifs sont publics, mais ils racontent mal les courses. Un pilote qui finit 6e après être parti 15e a peut-être réalisé la meilleure course du jour ; un biathlète classé 15e a peut-être signé le meilleur temps de ski. Les supports existants affichent des classements ; ils expliquent rarement **pourquoi**.

Race Data Lab est une plateforme d'analyse des courses, conçue pour accueillir plusieurs sports :

| Domaine | Statut | Source |
|---|---|---|
| **Formule 1** (domaine 1) | En cours — V1 | Jolpica et OpenF1, données ouvertes |
| **Biathlon** (domaine 2) | En attente de l'autorisation de l'IBU | Datacenter IBU (voir ADR-006) |

Le biathlon reste la passion d'origine du projet. La Formule 1 passe en premier parce que ses données sont ouvertes et riches, ce qui permet de construire la plateforme sans attendre (ADR-007).

## 2. Problématique

> Comment permettre à un passionné de **comprendre** une performance en course, et pas seulement de la consulter, à partir de données fiables dont la qualité est connue ?

## 3. Objectifs

### Objectifs métier (domaine F1)

| N° | Objectif | Mesure de réussite |
|---|---|---|
| OM1 | Expliquer le résultat d'un Grand Prix | L'écart entre départ et arrivée est décomposé (premier tour, rythme, stratégie, neutralisations, pénalités) pour 100 % des courses 2023–2026 |
| OM2 | Suivre la dynamique des pilotes et des écuries | Indices de forme disponibles après chaque Grand Prix |
| OM3 | Comparer de façon équitable | Rythme calculé sur des tours représentatifs et exprimé en relatif |
| OM4 | Prédire et mesurer la fiabilité des prédictions | Probabilité de podium publiée après les qualifications ; calibration suivie (score de Brier) |
| OM5 | Répondre en langage naturel (V2) | Le copilote répond correctement à au moins 85 % du jeu d'évaluation |

### Objectifs de gouvernance

| N° | Objectif | Mesure de réussite |
|---|---|---|
| OG1 | Une définition unique par indicateur | 100 % des mesures publiées figurent au catalogue des KPI |
| OG2 | Qualité mesurée et visible | Page Data Quality actualisée à chaque chargement |
| OG3 | Traçabilité de bout en bout | Lignage dbt de la source au rapport |
| OG4 | Décisions tracées | Une ADR par décision structurante |
| OG5 | Référentiels maîtrisés entre sources | 100 % des sessions et pilotes OpenF1 rapprochés de Jolpica |
| OG6 | Plateforme multi-domaines | Ajout d'un domaine sans modifier le socle (conventions, qualité, sécurité communes) |

### Objectifs personnels

- Monter en compétence sur l'ingénierie de données (Python, Snowflake, dbt), la modélisation prédictive et l'IA appliquée.
- Constituer une vitrine pour des postes de Head of Data, Lead BI ou responsable gouvernance des données chez des clients finaux.

## 4. Parties prenantes et personas

### Rôles

| Rôle | Responsabilité | Tenu par |
|---|---|---|
| Sponsor / Product Owner | Arbitre le périmètre et les priorités | Morgane |
| Data Owner | Valide les définitions métier des KPI | Morgane |
| Data Steward | Surveille la qualité, maintient les référentiels et le dictionnaire | Morgane, assistée par Claude |
| Data Engineer | Construit les pipelines | Morgane, en binôme avec Claude |
| Utilisateurs testeurs | Retours sur le produit | Entourage passionné (à identifier) |

### Personas

**La passionnée éclairée** — regarde chaque Grand Prix, connaît les pilotes et les stratégies. *Besoin : « Il partait 12e et finit 4e : c'est la stratégie ou le rythme ? »*

**La pronostiqueuse** — joue aux pronostics ou à un jeu de fantasy F1. *Besoin : « Après les qualifs, qui a vraiment une chance de podium ? »*

**Le créateur de contenu** — journaliste, podcasteur, compte de statistiques. *Besoin : « Un chiffre fiable et sourcé pour illustrer mon analyse. »*

## 5. Périmètre

### Domaine F1 — V1

- Championnat du monde, saisons 2023 à 2026, puis la saison 2027 au fil de l'eau.
- Courses et sprints ; qualifications comme point de départ.
- Résultats, tours, relais de pneus, arrêts aux stands, neutralisations, classements.
- **Météo** observée pendant les sessions (OpenF1) et prévisions archivées (Open-Meteo), facteur clé de l'usure et du choix des pneus, des temps au tour et des neutralisations (ADR-008).
- Modules Race Analyzer et Form & Predictions, avec un contexte saison minimal.

### Hors périmètre de la V1

- Télémétrie (vitesse, freinage, position GPS), radios d'équipe.
- Essais libres.
- Données en temps réel pendant les sessions (payantes chez OpenF1).
- Toute exploitation commerciale (les licences des sources l'interdisent).

### Domaine biathlon — V2, sous condition

Spécifié dans les documents « biathlon » ; développé si l'IBU accorde son autorisation. Décision fin février 2027.

## 6. Contraintes

| Type | Contrainte |
|---|---|
| Temps | Une journée par semaine, environ 25 journées sur six mois |
| Budget | Faible : essai Snowflake puis consommation minimale ; coût LLM limité |
| Licences | Jolpica : CC BY-NC-SA 4.0, usage non commercial, attribution, partage à l'identique des données dérivées publiées. OpenF1 : historique gratuit, projet non officiel, conditions à relire au POC. Marques F1 propriété de Formula One Licensing : pas de logos officiels |
| Sources | Services bénévoles, sans garantie de disponibilité ; limites de requêtes à respecter |
| Juridique | Noms de pilotes = données personnelles de personnes publiques, traitées dans un cadre statistique non commercial |

## 7. Risques

| N° | Risque | Probabilité | Impact | Réponse |
|---|---|---|---|---|
| R1 | Incohérences entre Jolpica et OpenF1 (pilotes, sessions, tours) | Forte | Moyen | Table de correspondance, tests de rapprochement, page Data Quality |
| R2 | Indisponibilité ou évolution d'une API bénévole | Moyenne | Moyen | Conservation des réponses brutes ; utilisation des exports Jolpica pour l'historique |
| R3 | Refus ou silence de l'IBU | Moyenne | Moyen | Le biathlon devient optionnel ; la F1 porte la V1 (ADR-006, ADR-007) |
| R4 | Dérive du planning | Forte | Moyen | Un livrable par journée ; périmètre V1 strict |
| R5 | Modèle prédictif peu fiable | Moyenne | Moyen | Calibration publiée ; comparaison à une prédiction naïve (position de départ) |
| R6 | Copilote IA qui invente des chiffres | Moyenne | Fort | Calculs uniquement en SQL sur des métriques cataloguées ; jeu d'évaluation |
| R7 | Coûts Snowflake | Moyenne | Faible | Entrepôt XS, suspension automatique, plafond mensuel |
| R8 | Rupture de comparabilité en 2026 (nouvelle réglementation) | Certaine | Faible | Règle RG-F10, signalement dans les restitutions |
| R9 | Fuite d'information dans les prédictions (météo de course utilisée pour prédire) | Moyenne | Fort | Règle RG-F11 ; variables datées ; revue du jeu d'entraînement |
| R10 | Peu de courses sous la pluie : statistiques « piste mouillée » fragiles | Forte | Moyen | Seuils d'affichage et indice de confiance |

## 8. Livrables

| Livrable | Jalon |
|---|---|
| Note de cadrage, spécifications, charte de gouvernance, ADR | Décembre 2026 |
| POC données F1 et rapport de couverture | Décembre 2026 – janvier 2027 |
| Plateforme de données (RAW à MART) automatisée | Janvier 2027 |
| Race Analyzer Power BI et page Data Quality | Février 2027 |
| Décision sur le domaine biathlon | Fin février 2027 |
| Form & Predictions | Mars – avril 2027 |
| Copilote IA et jeu d'évaluation | Avril – juin 2027 |
| Bilan de projet | Juin 2027 |

## 9. Décisions attendues

- [ ] Valider le périmètre V1 du domaine F1.
- [ ] Valider les indicateurs de réussite.
- [ ] Accepter les ADR-001 à ADR-008.
