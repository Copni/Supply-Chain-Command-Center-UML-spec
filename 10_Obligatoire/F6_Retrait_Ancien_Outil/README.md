# F6 · Retrait de l'ancien outil de suivi — OBLIGATOIRE, NON SPÉCIFIÉ

> *« Retiring the old tracking tool mentioned above, while proving that every report or process that still depended on it keeps working. »* — [The_Project.pdf](../../00_Sujet/The_Project.pdf)
>
> Contexte : *« An old tracking tool is still quietly feeding a couple of compliance reports that nobody has re-checked in years. »*

⚠️ **Aucun livrable ISM ne couvre cette fonctionnalité.** L'équipe doit la concevoir elle-même et la consigner dans le **journal des modifications** du Report.md.

## Proposition de démarche (à valider en équipe)

1. **Définir l'ancien outil fictif.** Par exemple, un export CSV quotidien des mouvements de lots qui alimente 2 rapports de conformité :
   - **Rapport A** : traçabilité d'un lot (sites ayant reçu le lot, avec dates et quantités) ;
   - **Rapport B** : lots détruits ou retirés pour péremption sur une période.
2. **Faire l'inventaire** des rapports et processus qui dépendent de l'outil, avec leur destinataire et leur fréquence.
3. **Importer l'historique** de l'ancien outil (CSV fictif) dans la nouvelle base. L'import doit pouvoir être relancé sans créer de doublons.
4. **Recréer chaque rapport** dans le SCCC (endpoint REST, export CSV, ou les deux).
5. **Prouver la non-régression.** Des tests automatisés comparent la sortie de l'ancien rapport et celle du nouveau sur le même jeu de données. C'est cette preuve que le sujet attend.
6. **Débrancher l'ancien outil** : un paramètre de configuration le désactive, et la procédure de retour arrière est documentée.

## Livrables

- Le code d'import et des rapports, et les tests de non-régression.
- Une section dédiée dans le Report.md : inventaire, démarche, preuve de non-régression.
- Une entrée dans le journal des modifications : « ajout d'une fonctionnalité absente de la conception ISM ».
