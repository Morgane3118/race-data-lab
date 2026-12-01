# ADR-007 — Plateforme multi-domaines, Formule 1 en premier domaine

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

L'accès aux données du biathlon dépend d'une autorisation de l'IBU dont la réponse peut prendre plusieurs mois (ADR-006). Le projet ne doit pas rester à l'arrêt : il avance à raison d'une journée par semaine et doit produire une vitrine professionnelle en 2027.

La Formule 1 dispose de deux sources ouvertes, riches et documentées :

- **Jolpica** (successeur d'Ergast) : résultats, qualifications, tours, arrêts, classements depuis 1950 ; licence CC BY-NC-SA 4.0 ; exports CSV disponibles ;
- **OpenF1** : tours et secteurs, relais de pneus, arrêts, direction de course, météo depuis 2023 ; historique gratuit.

La question centrale du projet — pourquoi un résultat — s'y pose de la même manière qu'en biathlon (rythme, stratégie, arrêts, incidents au lieu de ski, tir, pénalités).

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| Attendre l'IBU avec des données synthétiques | Reste centré sur le biathlon | Mois sans données réelles ; motivation et vitrine affaiblies |
| Basculer entièrement sur la F1 | Simple | Abandonne la passion d'origine |
| **Plateforme multi-domaines, F1 en premier** | Données réelles immédiates ; biathlon ajouté plus tard sans refonte ; démontre une architecture générique | Conception un peu plus exigeante (socle commun, conventions par domaine) |

## Décision

Construire **Race Data Lab**, une plateforme multi-domaines. La Formule 1 (saisons 2023 à 2026) est le premier domaine et porte la V1, avec les modules Race Analyzer et Form & Predictions. Le biathlon devient le domaine 2, sous réserve de l'autorisation de l'IBU.

## Conséquences

- Le projet est renommé Race Data Lab (dépôt `race-data-lab`).
- Socle commun : ingestion, RAW, conventions, qualité (`MART_COMMUN`), sécurité, orchestration, copilote IA.
- Par domaine : modèles CORE, schéma MART dédié (`MART_F1`, `MART_BIATHLON`), catalogue des KPI, dictionnaire, règles métier.
- Le rapprochement de deux sources F1 aux clés différentes devient un sujet central de gouvernance (référentiel pilotes et sessions).
- Ajouter le biathlon sera la preuve que le socle est réellement générique : c'est un critère de réussite (OG6).
