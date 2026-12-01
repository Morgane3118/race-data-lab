---
name: redaction-adr
description: Rédiger une décision d'architecture (ADR) pour Race Data Lab quand un choix technique structurant est pris ou discuté.
---

# Rédaction d'une ADR

À utiliser quand un choix technique structurant est pris ou discuté dans Race Data Lab : outil, modèle de données, sécurité, architecture IA, changement d'une décision existante.

## Étapes

1. **Lire `docs/04-decisions/README.md`** pour trouver le prochain numéro et vérifier qu'aucune ADR existante ne couvre déjà le sujet. Si c'est le cas, proposer une nouvelle ADR qui la remplace plutôt que de la modifier.
2. **Clarifier le contexte** : problème à résoudre, contraintes (une journée par semaine, budget faible, montée en compétence, vitrine pour des postes de direction Data, plateforme multi-domaines). Poser au plus deux questions si nécessaire.
3. **Présenter au moins trois options**, dont une option simple, avec avantages et inconvénients honnêtes.
4. **Recommander une option** mais laisser la décision à Morgane. Statut « Proposée » tant qu'elle n'a pas validé, « Acceptée » ensuite.
5. **Rédiger le fichier** `docs/04-decisions/ADR-XXX_titre_court.md` selon le modèle du README :
   - Statut, date, décideuse : Morgane
   - Contexte
   - Options étudiées (tableau)
   - Décision (une phrase, puis la justification)
   - Conséquences, y compris les points négatifs acceptés
6. **Mettre à jour l'index** dans `docs/04-decisions/README.md` et, si une ADR est remplacée, changer son statut en « Remplacée par ADR-XXX ».
7. **Mettre à jour les spécifications techniques** si la décision modifie la stack ou l'architecture.

## Exigences

- Une ADR tient sur une page.
- Justifier par le contexte du projet, pas par la popularité d'un outil.
- Rédiger en français.
