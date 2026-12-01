# Charte de gouvernance des données — Race Data Lab

| | |
|---|---|
| Version | 0.1 — brouillon |
| Date | 30/11/2026 |

---

## 1. Finalité

Garantir que chaque chiffre publié par Race Data Lab, quel que soit le domaine (Formule 1, biathlon), est **défini**, **traçable**, **contrôlé** et **accompagné de son niveau de confiance**.

## 2. Principes

1. **Une définition unique par indicateur.** Un KPI n'existe que s'il figure au catalogue de son domaine ([F1](catalogue_kpi_f1.md), [biathlon](catalogue_kpi_biathlon.md)).
2. **L'absence n'est pas zéro.** Une donnée non fournie n'est jamais remplacée par 0 (RG-Q01).
3. **La qualité est mesurée, pas supposée.** Chaque chargement produit des résultats de tests visibles.
4. **La source fait foi.** En cas d'écart avec les résultats officiels, l'officiel prime et l'écart est documenté.
5. **Toute décision structurante est tracée** dans une ADR.
6. **Transparence envers l'utilisateur** : couverture et confiance sont affichées à côté des indicateurs.

## 3. Rôles (RACI)

| Activité | Data Owner | Data Steward | Data Engineer | Claude |
|---|---|---|---|---|
| Définir un KPI | **R/A** | C | I | C (proposition) |
| Implémenter un KPI | A | C | **R** | R (binôme) |
| Certifier une mesure Power BI | **A** | R | C | — |
| Maintenir le dictionnaire | A | **R** | C | R (génération) |
| Traiter une anomalie qualité | I | **A** | R | C |
| Valider une ADR | **A** | C | R | C (rédaction) |

R = réalise · A = approuve · C = consulté · I = informé. Tous les rôles humains sont tenus par Morgane ; leur distinction structure les décisions.

## 4. Dimensions de qualité suivies

| Dimension | Question | Exemple de contrôle |
|---|---|---|
| Complétude | La donnée est-elle présente ? | % de tours avec un temps (F1) ; % de résultats avec temps de ski (biathlon) |
| Unicité | Y a-t-il des doublons ? | Un résultat par pilote ou athlète et par course |
| Exactitude | La donnée est-elle juste ? | Classement recalculé = classement officiel |
| Cohérence | Les données concordent-elles entre elles ? | Sessions OpenF1 rapprochées de Jolpica ; somme des composantes = écart total |
| Fraîcheur | La donnée est-elle à jour ? | Dernier chargement < 48 h après une course |
| Validité | La donnée respecte-t-elle son format ? | Position > 0, temps au tour positif |

## 5. Indice de confiance

Chaque indicateur affiché porte un indice de confiance calculé à partir de sa couverture :

| Niveau | Règle (proposition, à valider au POC) |
|---|---|
| Élevé | Couverture ≥ 95 % et au moins 5 observations |
| Moyen | Couverture entre 70 % et 95 %, ou 3 à 4 observations |
| Faible | Couverture < 70 % ou moins de 3 observations — valeur masquée (RG-C03) |

## 6. Cycle de vie d'un KPI

```
Proposé ──► Défini (catalogue) ──► Implémenté (dbt / DAX) ──► Testé ──► Certifié ──► (Déprécié)
```

- **Certifié** : définition validée, tests en place, mesure documentée dans le modèle sémantique, résultat vérifié sur au moins une course de référence.
- Seules les mesures certifiées sont exposées au copilote IA.

## 7. Gestion des anomalies

| Étape | Action |
|---|---|
| Détection | Test dbt en échec ou signalement |
| Enregistrement | Issue GitHub avec l'étiquette `qualité` |
| Analyse | Cause : source, ingestion, transformation, règle métier |
| Correction | Correctif ou documentation de la limite |
| Clôture | Test ajouté pour éviter la régression |

## 8. Conformité

- **Licences des sources** : chaque source a sa fiche (licence, conditions, limites) dans les spécifications techniques. Jolpica impose un usage non commercial, l'attribution et le partage à l'identique des données dérivées publiées (CC BY-NC-SA 4.0). Les données IBU ne sont utilisées qu'avec une autorisation écrite (ADR-006).
- **Données personnelles** : noms, nationalités et dates de naissance de pilotes et d'athlètes, personnes publiques, traités à des fins statistiques non commerciales ; seules les données nécessaires sont conservées.
- **Marques** : aucun logo ni élément de marque officiel (F1, IBU) n'est utilisé.
- **Mentions** : la source est citée sur chaque page de restitution.
