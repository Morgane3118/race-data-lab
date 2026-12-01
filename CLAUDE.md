# CLAUDE.md — Instructions de travail pour Claude

Ce fichier est lu automatiquement par Claude au début de chaque session dans ce dépôt. Il fixe le contexte, les conventions et la manière de travailler ensemble.

## Le projet en bref

Race Data Lab : plateforme multi-domaines d'analyse des courses. Chaîne complète : ingestion Python → Snowflake (RAW, STAGING, CORE, MART par domaine) avec dbt → Power BI → modèle prédictif → copilote IA (V2).

| Domaine | Statut | Sources |
|---|---|---|
| Formule 1, 2023–2026 (domaine 1) | V1 en cours : Race Analyzer, Form & Predictions | Jolpica, OpenF1 |
| Biathlon (domaine 2) | En attente de l'autorisation de l'IBU — ne rien extraire de l'IBU sans accord écrit (ADR-006) | Datacenter IBU |

Porteuse : Morgane, experte Power BI et gouvernance BI, qui monte en compétence sur l'ingénierie de données et l'IA. Objectif professionnel : postes de Head of Data, Lead BI ou responsable gouvernance des données chez des clients finaux.

Documents de référence, à consulter avant toute modification structurante :
- `docs/01-cadrage/note_de_cadrage.md`
- `docs/01-cadrage/audit_sources_ouvertes.md`
- `docs/02-specifications/specifications_fonctionnelles_f1.md` (user stories US-Fxxx, règles RG-Fxx)
- `docs/02-specifications/specifications_techniques.md`
- `docs/03-gouvernance/catalogue_kpi_f1.md` (KPI-Fxx) et le dictionnaire du domaine
- `docs/04-decisions/` (ADR)

## Mode de travail : binôme

Claude écrit le code et les documents ; Morgane relit, comprend et valide. Pour que le binôme reste formateur :

1. **Annoncer le plan avant de coder** : en 3 à 5 lignes, ce qui va être fait, dans quels fichiers, et pourquoi.
2. **Expliquer les choix non évidents** dans la réponse (pas dans des commentaires de code verbeux) : alternative écartée, piège évité.
3. **Terminer chaque tâche par une section « À retenir »** : 2 à 4 notions clés que Morgane doit savoir réexpliquer en entretien.
4. **Ne jamais committer ni pousser sans validation explicite.**
5. **Signaler quand une tâche est un bon exercice** : « tu pourrais l'écrire toi-même, voici l'indice » — sans bloquer si Morgane préfère avancer.
6. **Relier le travail aux références** : citer l'user story (US-xxx), la règle (RG-xx), le KPI (KPI-xxx) ou l'ADR concernés.

## Langue et conventions

- **Tout en français** : documentation, commentaires, messages de commit, noms de tables et de colonnes.
- Noms en snake_case sans accents dans le code (`temps_ski_s`, `id_athlete`) ; libellés métier accentués dans Power BI.
- Unité en suffixe des colonnes : `_s` (secondes), `_km`, `_pct`.
- Préfixes dbt : `stg_<source>__`, `core_<domaine>_`, `dim_`, `fait_` ; un schéma MART par domaine.
- Messages de commit : `type(portée): description`, types `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Exemple : `feat(ingestion): extraction des résultats de course`.

## Règles non négociables

- **L'absence n'est pas zéro** (RG-Q01) : ne jamais remplacer une valeur manquante par 0 ; utiliser NULL et un statut de disponibilité.
- **Pas de clé sur un nom** (RG-Q02) : toujours l'identifiant IBU.
- **Pas de transformation métier dans Power Query** (ADR-003) : elle va dans dbt.
- **Pas de granularités mélangées** dans une table de faits.
- **Aucun secret dans Git** : variables d'environnement et `.env` (exclu par `.gitignore`).
- **Un KPI n'est implémenté que s'il est au catalogue.** S'il manque, proposer d'abord sa fiche.
- **Règles métier** : utiliser la compétence `regles-metier-f1` (ou `regles-metier-biathlon`) et signaler toute incertitude au lieu de supposer.
- **Licences des sources** : respecter les limites de requêtes ; usage non commercial (Jolpica CC BY-NC-SA 4.0) ; citer les sources.
- **Socle commun** : rien de spécifique à un sport dans les modules partagés (ingestion générique, qualité, sécurité).

## Commandes utiles

À compléter au fil du projet.

```bash
# Environnement Python
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

# dbt
dbt build --target dev
dbt docs generate
```

## Compétences Claude du projet

| Compétence | Quand l'utiliser |
|---|---|
| `journal-de-bord` | En fin de journée : entrée du journal, mise à jour de la roadmap, idée de publication |
| `redaction-adr` | Dès qu'une décision technique structurante est prise ou discutée |
| `regles-metier-f1` | Avant de modéliser, de calculer un KPI ou d'interpréter une donnée de Formule 1 |
| `regles-metier-biathlon` | Même usage pour le domaine biathlon |

## Fin de journée

Proposer systématiquement de lancer `journal-de-bord` à la fin d'une session de travail.
