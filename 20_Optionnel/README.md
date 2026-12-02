# Fonctionnalités optionnelles

> *« If your team fully implements a set of 3 optional features, then you are eligible for a bonus. »* — [The_Project.pdf](../00_Sujet/The_Project.pdf)

À commencer seulement une fois les fonctionnalités obligatoires ([10_Obligatoire/](../10_Obligatoire/)) terminées.

## Les 9 options du sujet

| # | Option | Spec ISM disponible | Effort estimé | Remarque |
|---|---|---|---|---|
| [O1](O1_Reappro_Intelligent/) | Réapprovisionnement intelligent : commande automatique en FEFO, et demande exceptionnelle du pharmacien validée par le Regional Planner | UC15 (bonne spec) ; UC01 sans livrable, spec proposée | ~6 j-dev | |
| [O2](O2_Revue_Ajustement_Reco/) | Revue et ajustement de la recommandation de transport par le Regional Planner | UC13, UC10 | ~6,5 j-dev | |
| O3 | Stock partagé entre la pharmacie et le canal en ligne | En partie dans UC14 (réservations) | ~3 j-dev | |
| O4 | Surveillance de la chaîne du froid : alertes de température, chaîne documentée | En partie dans UC05 et UC09 | ~4 j-dev | Ajouter une classe `TemperatureReading` |
| O5 | IA : prévisions, détection de problèmes, assistant conversationnel | — | Élevé | Respecter la règle du cours sur l'IA |
| O6 | Indicateur d'empreinte environnementale par expédition | — | ~1,5 j-dev | |
| O7 | Mode simulation de perturbations | — | Élevé | |
| O8 | Interface multilingue | — | ~2 j-dev | Front-end uniquement |
| O9 | Accès restreint des partenaires fournisseurs et transporteurs | UC06 + rôle PARTNER | ~2 j-dev | Le socle obligatoire en couvre déjà une partie |

**Combinaison la plus réaliste pour le bonus :** O9 + O8 + (O1 ou O2), soit environ 10 j-dev.
