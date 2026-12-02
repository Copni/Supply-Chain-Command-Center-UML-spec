# Supply Chain Command Center — Solvana Pharma

Spécification UML du projet (ISM, EFREI 2026-2027), réorganisée pour l'implémentation en Advanced Programming (ST2APR).

> **Le sujet fait foi :** [00_Sujet/The_Project.pdf](00_Sujet/The_Project.pdf). Partie 1 : le besoin. Partie 2 : le cadre technique (Spring Boot imposé), la notation et les livrables. **Rendu le 20 janvier 2027.**
>
> **Ordre de lecture :**
> 1. ce fichier ;
> 2. [01_Global/MODELE_DOMAINE.md](01_Global/MODELE_DOMAINE.md) ;
> 3. le `README.md` de la fonctionnalité (`F1` à `F6`) ;
> 4. le `README.md` du UC.
>
> **Répartition des tâches (périmètre obligatoire) :** https://claude.ai/artifact/CD1TmqqnKcJJ3FwbaKpWda

> Répartition des tâches :
> - Full : https://claude.ai/artifact/B5UTNgUnfY9ZNT9AHr4WkK
> - Mandatory only : https://claude.ai/artifact/CD1TmqqnKcJJ3FwbaKpWda

---

## 1. Ce qui est obligatoire, ce qui est optionnel

| | Fonctionnalité du sujet | Cas d'utilisation | Dossier |
|---|---|---|---|
| 🟢 | **F1 · Utilisateurs, rôles et accès** | Authentification (sans UC), UC02, UC04 | [10_Obligatoire/F1_Utilisateurs_Acces](10_Obligatoire/F1_Utilisateurs_Acces/) |
| 🟢 | **F2 · Visibilité du stock** + tableau de bord minimal | UC14, UC03, UC08 (réduit) | [10_Obligatoire/F2_Visibilite_Stock](10_Obligatoire/F2_Visibilite_Stock/) |
| 🟢 | **F3 · Gestion des expéditions** | UC07, UC09, UC06 | [10_Obligatoire/F3_Expeditions](10_Obligatoire/F3_Expeditions/) |
| 🟢 | **F4 · Traçabilité et rappel** | UC12, UC11 | [10_Obligatoire/F4_Tracabilite_Rappel](10_Obligatoire/F4_Tracabilite_Rappel/) |
| 🟢 | **F5 · Alertes proactives** (stock bas, péremption proche) | UC05 (réduit) | [10_Obligatoire/F5_Alertes](10_Obligatoire/F5_Alertes/) |
| 🟢 | **F6 · Retrait de l'ancien outil de suivi** | ⚠️ aucun UC ISM | [10_Obligatoire/F6_Retrait_Ancien_Outil](10_Obligatoire/F6_Retrait_Ancien_Outil/) |
| ⚪ | O1 · Réapprovisionnement intelligent | UC01, UC15 | [20_Optionnel/O1_Reappro_Intelligent](20_Optionnel/O1_Reappro_Intelligent/) |
| ⚪ | O2 · Revue et ajustement de la recommandation | UC13, UC10 | [20_Optionnel/O2_Revue_Ajustement_Reco](20_Optionnel/O2_Revue_Ajustement_Reco/) |
| ⚪ | O3 à O9 · stock partagé, chaîne du froid, IA, empreinte, simulation, multilingue, partenaires | sans UC ISM | [20_Optionnel/README.md](20_Optionnel/README.md) |

🟢 obligatoire · ⚪ optionnel. Implémenter **complètement 3 options** donne droit au bonus.

**Plusieurs UC obligatoires contiennent des parties optionnelles.** Le bandeau « Périmètre » en tête de chaque `README.md` de UC indique ce qu'il faut implémenter et ce qui est hors périmètre. Par exemple, l'extension de UC03 vers UC01 est optionnelle, et UC08 se limite à 3 ou 4 indicateurs.

---

## 2. Structure du dossier

```
UML spec/
├── README.md                    ← ce fichier
├── 00_Sujet/                    ← The_Project.pdf (fait foi), répartition des tâches
├── 01_Global/                   ← documents communs
│   ├── MODELE_DOMAINE.md        ← modèle de classes UNIFIÉ (base du journal des modifications)
│   ├── UCD_numerotation_officielle.jpeg, UCD_propre.jpg, UCD_photo_tableau.png
│   ├── ClassDiagram_consolide_MOGUO.png, ClassDiagram_brouillon_groupe.jpg
│   └── MOGUO_Contexte_et_UCD.pdf, MOGUO_ClassDiagram_et_dictionnaire.pdf
├── 10_Obligatoire/
│   └── F1_… à F6_…/             ← README.md de la fonctionnalité (texte du sujet + UC concernés)
│       └── UCxx_…/              ← README.md (bandeau Périmètre + fiche), REFERENCE_*, alt_*, diagrams/, hmi/
├── 20_Optionnel/
│   ├── README.md                ← les 9 options, effort estimé, combinaison conseillée pour le bonus
│   └── O1_…/, O2_…/             ← UC optionnels
└── _admin/                      ← appréciations du prof, originaux, historique des déplacements
```

Dans chaque dossier de UC :
- `REFERENCE_<NOM>` est la version la plus complète et la mieux jugée par le prof ;
- les fichiers `alt_<NOM>` complètent la référence.

---

## 3. Acteurs

| Acteur | Rôle (`Role`) | Portée des données |
|---|---|---|
| Administrator | `ADMIN` | Tout le réseau, tous les tableaux de bord et toutes les alertes |
| Regional Planner | `REGIONAL_PLANNER` | Sa **région** |
| Pharmacist / Site Manager | `PHARMACIST` | Son **site** |
| Regulatory / Quality Officer | `QUALITY_OFFICER` | Tout le réseau ; **seul** à pouvoir déclencher un rappel |
| Supplier / Carrier Partner | `SUPPLIER`, `PARTNER` | Uniquement les commandes et expéditions qui le concernent |

---

## 4. Catalogue des cas d'utilisation (numérotation officielle)

| UC | Nom | Acteur | Périmètre | Dossier | Référence | Autres versions |
|---|---|---|---|---|---|---|
| — | Authentification | Tous | 🟢 | F1 | aucun livrable | — |
| 01 | Manage Replenishment | Regional Planner | ⚪ O1 | [lien](20_Optionnel/O1_Reappro_Intelligent/UC01_Manage_Replenishment/) | **aucun livrable** (spec proposée) | — |
| 02 | Manage Users | Admin | 🟢 | [lien](10_Obligatoire/F1_Utilisateurs_Acces/UC02_Manage_Users/) | MOGUO | RAJAONERA |
| 03 | Manage Stock | Pharmacist | 🟢 (sans extension UC01) | [lien](10_Obligatoire/F2_Visibilite_Stock/UC03_Manage_Stock/) | ISABEY | — |
| 04 | Manage Data | Admin | 🟢 | [lien](10_Obligatoire/F1_Utilisateurs_Acces/UC04_Manage_Data/) | TEMGOUA | — |
| 05 | Manage Alerts | Admin | 🟢 réduit | [lien](10_Obligatoire/F5_Alertes/UC05_Manage_Alerts/) | TETE NDOM | — |
| 06 | View Orders | Supplier (+ site) | 🟢 | [lien](10_Obligatoire/F3_Expeditions/UC06_View_Orders/) | KAWA (+ prototype) | — |
| 07 | Manage Shipment | Regional Planner | 🟢 (sans UC13 ni UC10) | [lien](10_Obligatoire/F3_Expeditions/UC07_Manage_Shipment/) | CAVAIGNAC | TUSSEAU |
| 08 | View Dashboard | Admin, Planner | 🟢 réduit | [lien](10_Obligatoire/F2_Visibilite_Stock/UC08_View_Dashboard/) | YERIMA | — |
| 09 | View Incoming Deliveries | Pharmacist | 🟢 | [lien](10_Obligatoire/F3_Expeditions/UC09_View_Incoming_Deliveries/) | DIOMANDE | — |
| 10 | Adjust System Recommendation | Regional Planner | ⚪ O2 | [lien](20_Optionnel/O2_Revue_Ajustement_Reco/UC10_Adjust_System_Recommendation/) | ARNOULT | ABOUELFATH |
| 11 | Trigger Network-Wide Recall | Quality Officer | 🟢 | [lien](10_Obligatoire/F4_Tracabilite_Rappel/UC11_Trigger_Network_Wide_Recall/) | TIH | H'SAIN, ZOUHDI |
| 12 | Handle Quality Issue | Quality Officer | 🟢 | [lien](10_Obligatoire/F4_Tracabilite_Rappel/UC12_Handle_Quality_Issue/) | DJOTEBONG | BENHAMMADI |
| 13 | Review System Recommendation | Regional Planner | ⚪ O2 | [lien](20_Optionnel/O2_Revue_Ajustement_Reco/UC13_Review_System_Recommendation/) | IBOHN MANDJOMBE | — |
| 14 | View Site Stock | Pharmacist | 🟢 (sans réservations en ligne) | [lien](10_Obligatoire/F2_Visibilite_Stock/UC14_View_Site_Stock/) | CHEAV & ISABEY | DUVAL |
| 15 | Request Exceptional Replenishment | Pharmacist | ⚪ O1 | [lien](20_Optionnel/O1_Reappro_Intelligent/UC15_Request_Exceptional_Replenishment/) | BERTHAULT | JALAGUIER, auteur inconnu |
| — | Retrait de l'ancien outil | — | 🟢 | F6 | **aucun livrable** (démarche proposée) | — |

### ⚠️ Deux numérotations circulent

La numérotation officielle est celle du tableau ([UCD_numerotation_officielle.jpeg](01_Global/UCD_numerotation_officielle.jpeg)) et de la liste du prof. Les documents de MOGUO utilisent une autre numérotation (UC1 à UC16). Correspondance :

| MOGUO | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Officiel** | Network | 2 | 5 | 4 | 8 | 10 | 1 | 7 | 13 | 9 | 3 | 14 | 15 | 12 | 11 | 6 |

---

## 5. Ordre d'implémentation (périmètre obligatoire)

| Lot | Contenu | Pourquoi |
|---|---|---|
| **0. Socle** | Projet Spring Boot en couches, entités et migrations à partir de [MODELE_DOMAINE.md](01_Global/MODELE_DOMAINE.md), script d'initialisation des données (livrable 8.3), Spring Security avec 5 rôles, gestion centralisée des erreurs, services FEFO, alertes et audit, squelette du front | Tous les UC en dépendent |
| **1. Accès et référentiel** | UC04, UC02 | Crée les sites, produits, lots et comptes |
| **2. Stock** | UC14, UC03, alertes stock bas et péremption proche | Cœur du système ; FEFO |
| **3. Expéditions** | Commandes minimales, UC07 (avec la règle de recommandation), UC09, UC06 | Traçabilité des lots (`ShipmentLine`) |
| **4. Qualité** | UC12, UC11, UC05 | S'appuie sur la traçabilité |
| **5. Conformité et pilotage** | F6 (retrait de l'ancien outil), UC08 minimal | Agrège le reste ; preuve de non-régression |
| **6. Rendu** | Report.md, vidéo de 10 min, Docker | Livrables du 20 janvier |
| *Ensuite* | *3 options pour le bonus* | *Voir [20_Optionnel](20_Optionnel/README.md)* |

### Règles transverses à coder une seule fois

1. **Architecture en couches** (exigence du sujet) : controller → service → repository. Les règles métier vont dans les **services**, jamais dans les controllers.
   - Les diagrammes ISM sont en MVC : leur « View » correspond au front-end, leur « Controller » à un `@RestController` fin, et leur « Model » aux services, repositories et entités.
2. **Accès** :
   - le rôle est vérifié par Spring Security ;
   - le périmètre (site, région, fournisseur) est vérifié dans les services.
3. **FEFO** : un service unique qui exclut les lots expirés, en quarantaine ou rappelés.
4. **Chaîne du froid** : `product.temperatureSensitive ⇒ transportMode.coldChain`. Refus bloquant dans UC07.
5. **Lot bloqué** : un lot `RECALLED`, `QUARANTINED` ou `EXPIRED` ne peut être ni délivré, ni expédié.
6. **Audit** : chaque écriture sensible crée un `AuditLog`.
7. **Erreurs** :
   - les erreurs passent par des exceptions métier et un `@RestControllerAdvice` ;
   - les entrées sont validées dès l'arrivée de la requête ;
   - aucune stack trace n'est renvoyée au client.

### Règle du cours sur l'IA

- **Interdit :** faire générer par une IA le code du projet (controllers, services, repositories, entités, logique métier).
- **Autorisé :**
  - jeux de données fictifs ;
  - analyse de logs et débogage ;
  - HTML, CSS et JavaScript/TypeScript ;
  - scénarios et cas de test (le code des tests reste écrit par l'équipe).

---

## 6. Points de vigilance

- **F6 (retrait de l'ancien outil) et l'authentification n'ont aucun livrable ISM.** Ce sont des ajouts à consigner dans le **journal des modifications** du Report.md, que le sujet exige.
- **Le réapprovisionnement étant optionnel, il faut décider d'où viennent les commandes.** Proposition : le script d'initialisation et un formulaire simple (voir [F3](10_Obligatoire/F3_Expeditions/README.md)).
- **Les noms de classes divergent selon les auteurs.** Ils sont réconciliés dans [MODELE_DOMAINE.md](01_Global/MODELE_DOMAINE.md), avec les classes à ajouter : `Region`, `ShipmentLine`, `StockMovement`, `QualityIssue`, `RecallAffectedSite`, `OrderLine`.
- **UC07 et UC13 :** TUSSEAU écrit `<<include>>`, mais le diagramme global et CAVAIGNAC écrivent `<<extend>>`. C'est `extend` qui est retenu, et UC13 est de toute façon optionnel.
- **Le diagramme de séquence de UC06 manque dans le PDF.** Il existe en image : [diagrams/SD_viewOrders.png](10_Obligatoire/F3_Expeditions/UC06_View_Orders/diagrams/SD_viewOrders.png).
