# F1 · Utilisateurs, rôles et accès — OBLIGATOIRE

> *« Authenticated access for the five profiles, each user seeing and doing only what their role and their site or region allow. The Administrator manages user accounts and the reference data (sites, products, batches, suppliers, transport options). »* — [The_Project.pdf](../../00_Sujet/The_Project.pdf)

| Élément | Source ISM | Remarque |
|---|---|---|
| **Authentification et contrôle d'accès** | aucun UC (visible en bord de tableau : « Lo… ») | À concevoir : Spring Security, 5 rôles, périmètre site / région / fournisseur. À consigner dans le journal des modifications. |
| [UC02 Manage Users](UC02_Manage_Users/) | MOGUO (référence), RAJAONERA | Les 5 profils, y compris Supplier / Partner |
| [UC04 Manage Data](UC04_Manage_Data/) | TEMGOUA | Référentiel : sites, produits, lots, fournisseurs, modes de transport |

## Profils et périmètres (d'après le sujet)

| Profil | Rôle | Voit |
|---|---|---|
| Administrator | `ADMIN` | Tout le réseau, tous les tableaux de bord et toutes les alertes |
| Regional Planner | `REGIONAL_PLANNER` | Les expéditions de sa région |
| Pharmacist / Site Manager | `PHARMACIST` | Le stock et les livraisons entrantes de son site |
| Regulatory / Quality Officer | `QUALITY_OFFICER` | Tout le réseau ; seul à pouvoir déclencher un rappel |
| Supplier / Carrier Partner | `SUPPLIER`, `PARTNER` | Uniquement les commandes et expéditions qui le concernent |

## Où placer les contrôles en Spring Boot

- **Le rôle** : dans Spring Security (configuration ou `@PreAuthorize`).
- **Le périmètre** (ce site, cette région, ce fournisseur) : dans les **services**, jamais seulement dans le front.
