# Catalogue des KPI — Domaine biathlon (domaine 2, en attente)

Chaque indicateur publié dans Power BI ou utilisé par le copilote IA doit figurer ici. Statuts : Proposé · Défini · Implémenté · Certifié · Déprécié.

---

## Modèle de fiche

```
### KPI-XXX — Nom
- Définition métier :
- Formule :
- Granularité :
- Source : (table MART)
- Exclusions :
- Seuil d'affichage :
- Règles liées :
- Mesure DAX :
- Statut :
```

---

## Tir

### KPI-001 — Réussite au tir (%)
- **Définition métier** : part des cibles touchées sur l'ensemble des cibles tirées.
- **Formule** : Σ cibles_touchees / Σ (cibles_touchees + fautes) × 100
- **Granularité** : calculable par athlète, course, position, période.
- **Source** : `fait_tir` (à défaut `fait_resultat.nb_fautes` et le nombre de tirs du format).
- **Exclusions** : balles de pioche (relais) exclues du dénominateur.
- **Seuil d'affichage** : 3 courses minimum (RG-C03).
- **Règles liées** : RG-M04, RG-Q01.
- **Statut** : Défini.

### KPI-002 — Réussite au tir couché (%) / KPI-003 — debout (%)
- **Définition métier** : KPI-001 restreint à la position couchée ou debout.
- **Statut** : Défini.

### KPI-004 — Temps de tir moyen (s)
- **Définition métier** : temps moyen entre le premier et le dernier tir d'un passage.
- **Source** : `fait_tir.temps_tir_s`.
- **Statut** : Proposé — dépend de la disponibilité vérifiée au POC.

### KPI-005 — Réussite au tir selon le vent (%)
- **Définition métier** : KPI-001 calculé par classe de vent au pas de tir (faible, moyen, fort).
- **Source** : relevés officiels IBU si autorisés ; sinon estimation Open-Meteo à confiance faible (RG-C04).
- **Statut** : Proposé.

## Ski

### KPI-010 — Écart ski relatif (%)
- **Définition métier** : écart du temps de ski d'un athlète au meilleur temps de ski de la course, en pourcentage.
- **Formule** : (temps_ski_s − min(temps_ski_s de la course)) / min(temps_ski_s de la course) × 100
- **Pourquoi** : rend comparables des courses de distances et de conditions différentes (RG-C02).
- **Statut** : Défini.

### KPI-011 — Rang ski moyen
- **Définition métier** : moyenne des rangs au temps de ski sur la période.
- **Statut** : Défini.

## Performance

### KPI-020 — Rang moyen
- **Exclusions** : DNS, DNF, DSQ, LAP (RG-M06).
- **Statut** : Défini.

### KPI-021 — Nombre de top 10 / KPI-022 — Podiums / KPI-023 — Victoires
- **Statut** : Défini.

### KPI-024 — Points Coupe du monde
- **Source** : `fait_resultat.points`, contrôlé par RG-Q03.
- **Statut** : Défini.

## Analyse de course

### KPI-030 — Décomposition de l'écart au vainqueur
- **Définition métier** : répartition de l'écart au vainqueur entre ski, pas de tir et pénalités.
- **Formule** :
  - écart ski = temps_ski_s − temps_ski_s du vainqueur
  - écart pas de tir = temps_pas_de_tir_s − temps_pas_de_tir_s du vainqueur
  - écart pénalités = temps_penalites_s − temps_penalites_s du vainqueur
- **Règles liées** : RG-M01, RG-M02, RG-M03, RG-Q05.
- **Point d'attention** : la définition exacte de « temps de ski » dans la source (inclut-il les tours de pénalité ?) est à confirmer au POC.
- **Statut** : Proposé.

### KPI-031 — Coût d'une faute (s)
- **Définition métier** : temps perdu par faute. À l'individuel, pénalité fixe ; ailleurs, durée moyenne du tour de pénalité de l'athlète.
- **Statut** : Proposé.

## Régularité et forme

### KPI-040 — Régularité (écart-type du rang)
- **Seuil d'affichage** : 5 courses minimum.
- **Statut** : Défini.

### KPI-041 — Indice de forme
- **Définition métier** : moyenne pondérée d'un score de performance sur les 5 dernières courses, la plus récente pesant le plus.
- **Formule** : à définir — score par course (fonction du rang ou de l'écart relatif), pondérations 5-4-3-2-1.
- **Statut** : Proposé (V2).

## Qualité

### KPI-090 — Taux de couverture (%)
- **Définition métier** : part des résultats pour lesquels l'information est fournie par la source.
- **Statut** : Défini.

### KPI-091 — Indice de confiance
- **Définition métier** : niveau élevé, moyen ou faible selon la couverture et le nombre d'observations (voir la charte de gouvernance).
- **Statut** : Défini.
