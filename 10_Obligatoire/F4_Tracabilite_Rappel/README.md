# F4 · Traçabilité et rappel — OBLIGATOIRE

> *« The ability to trace any medicine batch across the entire network, to identify instantly every site that received it, to handle a quality issue and to trigger a network-wide recall. »* — [The_Project.pdf](../../00_Sujet/The_Project.pdf)

| UC | Rôle dans la fonctionnalité | Périmètre |
|---|---|---|
| [UC12 Handle Quality Issue](UC12_Handle_Quality_Issue/) | Traiter un problème qualité sur un lot | Obligatoire |
| [UC11 Trigger Network-Wide Recall](UC11_Trigger_Network_Wide_Recall/) | Tracer le lot et déclencher le rappel | Obligatoire |

**Condition technique :** la traçabilité repose sur `ShipmentLine` (lot × expédition) et `StockMovement`. Ces deux classes sont absentes du diagramme du groupe ; elles sont ajoutées dans [MODELE_DOMAINE.md](../../01_Global/MODELE_DOMAINE.md).
