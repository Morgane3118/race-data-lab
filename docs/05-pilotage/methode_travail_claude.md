# Méthode de travail avec Claude

Ce projet est mené en binôme avec Claude, un assistant IA. Ce document explique comment, pour que l'usage de l'IA soit lui-même gouverné et démontrable : quelles tâches lui sont confiées, avec quels garde-fous, et comment la montée en compétence est préservée.

## 1. Principe

Claude produit, Morgane décide. Toute production de Claude est relue, comprise et validée avant d'être intégrée. Les décisions structurantes restent humaines et sont tracées dans les ADR.

## 2. Les outils et leur rôle

| Outil | Rôle dans le projet |
|---|---|
| **Projet Claude « Projet Biathlon »** (Race Data Lab) | Mémoire partagée entre les conversations : cadrage, décisions, avancement |
| **`CLAUDE.md`** (racine du dépôt) | Règles du projet lues automatiquement à chaque session : contexte, conventions, mode binôme |
| **Compétences (skills)** | Procédures récurrentes encapsulées : journal de bord, rédaction d'ADR, règles métier F1 et biathlon |
| **Claude dans l'application de bureau (Cowork)** | Cadrage, documentation, recherche, revues, exploration de données |
| **Claude Code** (terminal ou VS Code) | Développement dans le dépôt : Python, dbt, tests, Git |
| **Serveur MCP Power BI** | Intervention de Claude sur le modèle sémantique ouvert dans Power BI Desktop : création et documentation de mesures, contrôle du modèle |

## 3. Répartition des tâches

| Tâche | Claude | Morgane |
|---|---|---|
| Rédaction des documents | Premier jet structuré | Relecture, arbitrages, validation |
| Code Python et dbt | Écriture, tests, explications | Relecture, exécution, compréhension |
| Définition des KPI | Proposition de fiche | Décision (Data Owner) |
| Règles métier (F1, biathlon) | Rappel et contrôle | Expertise de passionnée, validation |
| Mesures DAX | Proposition via le serveur MCP | Certification |
| ADR | Rédaction des options | Décision |
| Publications LinkedIn | Brouillon | Réécriture dans sa voix |

## 4. Garde-fous

- Aucun commit sans validation.
- Chaque chiffre affiché est calculé par une requête, jamais estimé par l'IA.
- Toute incertitude métier est signalée explicitement plutôt que supposée.
- Les secrets ne sont jamais transmis à Claude dans la conversation.

## 5. Montée en compétence

Le mode binôme accélère la production ; trois pratiques garantissent l'apprentissage :

1. **Section « À retenir »** à la fin de chaque tâche : les notions à savoir réexpliquer.
2. **Exercices ciblés** : Claude signale les tâches formatrices que Morgane peut écrire elle-même.
3. **Journal de bord** : chaque journée se termine par ce qui a été appris, ce qui sert ensuite en entretien.

## 6. Ce que cela démontre

Pour un poste de direction Data, savoir **encadrer l'usage de l'IA** dans une équipe compte autant que savoir l'utiliser : définir ce qu'on lui confie, ce qu'on contrôle et comment on mesure sa fiabilité. Ce projet en est une mise en pratique.
