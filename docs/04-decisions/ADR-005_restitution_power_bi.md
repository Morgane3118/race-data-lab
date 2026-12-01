# ADR-005 — Power BI comme restitution principale de la V1

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

Le cadrage initial prévoyait Power BI et une interface Streamlit. Construire deux interfaces dès la V1 doublerait l'effort de restitution, alors que le temps disponible est d'une journée par semaine.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| Power BI seul en V1 | Expertise existante, modèle sémantique certifié, rapide | Diffusion publique limitée |
| Streamlit seul | Interface web libre, publication facile | Réinventer ce que Power BI fait bien |
| Les deux dès la V1 | Expérience produit complète | Double effort |

## Décision

Power BI est la seule interface de la V1. Streamlit est introduit en V2, uniquement pour le copilote IA.

## Conséquences

- Le modèle sémantique Power BI porte les mesures certifiées ; leur définition renvoie au catalogue des KPI.
- La diffusion de la V1 se fait par démonstration vidéo, captures et, si souhaité, publication du rapport, dans le respect des licences des sources (attribution, usage non commercial).
- Le serveur MCP Power BI permet à Claude d'intervenir sur le modèle sémantique (mesures, descriptions) en binôme.
