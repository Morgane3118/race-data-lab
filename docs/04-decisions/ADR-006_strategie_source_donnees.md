# ADR-006 — Stratégie d'accès aux données IBU (domaine biathlon)

- Statut : Proposée
- Date : 30/11/2026
- Décideuse : Morgane

## Contexte

Le test d'accès du 30/11/2026 a établi que :

- l'API du Datacenter IBU expose librement la liste des saisons ;
- les points d'accès des étapes, courses et résultats renvoient une erreur 401 en appel direct : ils sont réservés à l'application du Datacenter ;
- les métadonnées de course sont très riches (nombre et ordre des tirs, pénalité en secondes, balles de pioche, nombre de relayeurs, mode de départ).

Les conditions d'utilisation de l'IBU (version 03/2025) précisent que les contenus ne peuvent être reproduits ni utilisés au-delà des plateformes de l'IBU sans autorisation écrite préalable (§3.2 et §3.3). Un pipeline qui extrait ces données pour les stocker dans un entrepôt sort de l'usage autorisé, même pour un projet non commercial. *Analyse non juridique.*

L'audit des sources ouvertes (`docs/01-cadrage/audit_sources_ouvertes.md`) montre qu'aucune source ouverte ne fournit le classement complet ni les temps de ski : seul le top 10 est disponible, ce qui ne répond pas à l'ambition du domaine.

## Options étudiées

| Option | Avantages | Inconvénients |
|---|---|---|
| A. Extraction automatisée sans autorisation | Données complètes | Contraire aux conditions d'utilisation ; incompatible avec la démarche de gouvernance |
| B. Demande d'autorisation écrite à l'IBU | Conforme ; meilleur scénario | Délai et issue incertains |
| C. Sources ouvertes (top 10 Wikipédia) | Licence ouverte | Périmètre trop pauvre pour l'analyse visée ; biais de sélection au-delà du top 10 |
| D. Attendre la réponse en construisant sur des données synthétiques | Aucun risque | Pas de données réelles pendant plusieurs mois |

## Décision

**Option B.** La demande d'autorisation a été envoyée le 30/11/2026. Le biathlon devient le **domaine 2** de la plateforme, développé uniquement si l'IBU accorde son autorisation. Les options A et C sont écartées. L'option D est remplacée par le démarrage de la plateforme sur la Formule 1 (ADR-007).

## Conséquences

- Relance de l'IBU mi-janvier 2027 sans réponse ; décision sur le domaine biathlon fin février 2027.
- Les spécifications, le catalogue des KPI et le dictionnaire biathlon sont conservés comme documents du domaine 2.
- Les échanges avec l'IBU sont archivés dans `docs/01-cadrage/` comme pièce de gouvernance.
