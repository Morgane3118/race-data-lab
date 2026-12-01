---
name: journal-de-bord
description: Clôturer une journée de travail sur Race Data Lab : entrée du journal de bord, mise à jour de la roadmap et idée de publication LinkedIn.
---

# Journal de bord de fin de journée

À utiliser à la fin de chaque journée de travail sur le projet Race Data Lab, ou quand Morgane dit « on clôture », « fin de journée », « journal ».

## Étapes

1. **Reconstituer la journée** à partir de la conversation, des fichiers modifiés et des commits du jour. Si des éléments manquent, poser au plus deux questions courtes.
2. **Rédiger l'entrée** en haut de `docs/05-pilotage/journal_de_bord.md`, sous le titre du journal, avec ce format :

   ```markdown
   ## Jn — JJ/MM/AAAA — Thème de la journée

   **Réalisé**
   - …

   **Décisions**
   - … (renvoyer vers l'ADR si une décision structurante a été prise)

   **Appris**
   - 2 à 4 notions que Morgane doit savoir réexpliquer en entretien

   **Difficultés**
   - … (omettre si aucune)

   **Questions ouvertes**
   - …

   **Prochaine journée**
   - …
   ```

   Le numéro Jn suit la dernière entrée. Rester factuel et bref.

3. **Mettre à jour `docs/05-pilotage/roadmap.md`** : passer les livrables terminés en ✅, ceux commencés en 🟦. Signaler tout décalage par rapport au jalon prévu.
4. **Vérifier les traces de gouvernance** : si un KPI a été créé sans fiche au catalogue, ou une décision prise sans ADR, le signaler et proposer de les rédiger.
5. **Proposer une idée de publication** si la journée clôt un jalon ou contient un apprentissage intéressant : un titre et trois points clés, que Morgane réécrira dans sa voix.
6. **Proposer un commit** `docs(pilotage): journal Jn` sans l'exécuter sans validation.

## Ton

Français, phrases courtes, sans superlatifs.
