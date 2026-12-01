# Audit des sources de données

| | |
|---|---|
| Date | 30/11/2026 |
| Objet | Évaluer les sources disponibles pour chaque domaine de Race Data Lab |

---

## 1. Domaine biathlon

| Source | Contenu par course | Licence | Verdict |
|---|---|---|---|
| Datacenter IBU (API, pages de résultats, PDF officiels) | Complet : classement, tirs, temps de ski, temps de tir | Conditions IBU : autorisation écrite requise | **Seule source suffisante** — demande envoyée le 30/11/2026 (ADR-006) |
| Wikipédia allemand — une page par étape | Top 10 + sélection d'athlètes ; écart ; fautes par tir | CC BY-SA | Insuffisant : pas de classement complet ni de temps de ski |
| Wikipédia anglais — page de saison | Podiums ; barème des points | CC BY-SA | Insuffisant |
| Sites de résultats tiers | Parfois complets | Conditions propres, données d'origine IBU | Écarté |

**Biais de sélection** : au-delà du top 10, Wikipédia allemand liste surtout des athlètes germanophones. Toute statistique calculée sur ces lignes serait biaisée.

**Conclusion** : sans autorisation de l'IBU, le domaine biathlon ne peut pas atteindre son objectif (expliquer une course). Il est mis en attente (ADR-006).

## 2. Domaine Formule 1

| Source | Contenu | Couverture | Licence et conditions | Verdict |
|---|---|---|---|---|
| Jolpica (API compatible Ergast + exports CSV) | Calendrier, circuits, pilotes, écuries, résultats, qualifications, sprints, tours, arrêts, statuts, classements | 1950 à aujourd'hui | CC BY-NC-SA 4.0 ; usage non commercial ; limites de requêtes ; service bénévole | **Source de référence** (résultats, référentiels) |
| OpenF1 (API REST) | Sessions, tours et secteurs, relais de pneus, arrêts, positions, intervalles, direction de course, météo, télémétrie | 2023 à aujourd'hui ; temps réel payant | Historique gratuit, sans authentification ; projet non officiel ; conditions à relire au POC | **Source de détail** (stratégie, neutralisations) |

**Conclusion** : les deux sources couvrent intégralement les besoins des modules Race Analyzer et Form & Predictions pour 2023–2026. Le point de vigilance est leur **rapprochement** (clés différentes pour les sessions et les pilotes), traité comme un sujet de gouvernance à part entière (RG-F08, RG-FQ04).

## 3. Météo (commune aux domaines)

| Source | Contenu | Licence | Verdict |
|---|---|---|---|
| OpenF1 — météo | Mesures sur le circuit pendant chaque session F1 (≈ 1 par minute) depuis 2023 | Voir OpenF1 | **Météo observée F1** |
| Open-Meteo | Prévisions archivées (émises avant la course) depuis 2021–2022 ; historique horaire depuis 1940 ; par coordonnées | CC BY 4.0, attribution ; gratuit non commercial | **Prévisions pour les prédictions F1 ; estimation des conditions en biathlon** |
| Relevés IBU | Vent au pas de tir, températures, neige | Conditions IBU | Biathlon, sous réserve d'autorisation |

## 4. À vérifier pendant le POC

- [ ] Valeurs exactes des limites de requêtes de Jolpica et d'OpenF1.
- [ ] Conditions d'utilisation d'OpenF1.
- [ ] Contenu et fréquence des exports CSV de Jolpica.
- [ ] Complétude des tours, relais et arrêts sur les 4 saisons.
- [ ] Taux de rapprochement des sessions et des pilotes entre les deux sources.
- [ ] Complétude de la météo OpenF1 et cohérence de l'indicateur de pluie avec l'usage de pneus intermédiaires ou pluie.
- [ ] Profondeur des prévisions archivées Open-Meteo pour 2023–2026 et horizon disponible (J-1, J-3).
