# F3 · Gestion des expéditions — OBLIGATOIRE

> *« For every order, a shipment that is planned and followed with a recommended transport option, balancing cost, delivery time and (for sensitive products) the safety of the cold chain and drawing first on the stock closest to its expiry date. The rule may be simple, but it must be explained. Sites and suppliers can consult their orders and incoming deliveries. »* — [The_Project.pdf](../../00_Sujet/The_Project.pdf)

| UC | Rôle dans la fonctionnalité | Périmètre |
|---|---|---|
| [UC07 Manage Shipment](UC07_Manage_Shipment/) | Planifier, recommander, suivre, livrer | Obligatoire, sans revue ni ajustement (option O2) |
| [UC09 View Incoming Deliveries](UC09_View_Incoming_Deliveries/) | Livraisons entrantes d'un site | Obligatoire |
| [UC06 View Orders](UC06_View_Orders/) | Commandes du fournisseur et du site | Obligatoire (la vue transporteur relève de l'option O9) |

## Points à trancher

- **D'où viennent les commandes ?** Le réapprovisionnement est optionnel (O1). Sans lui, les commandes viennent du script d'initialisation et d'un formulaire de saisie simple. À consigner dans le journal des modifications.
- **La règle de recommandation** doit être écrite noir sur blanc. Exemple : éliminer les modes incompatibles avec la chaîne du froid ou trop lents pour la date souhaitée, puis prendre le moins cher.
