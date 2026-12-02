# F5 · Alertes proactives — OBLIGATOIRE

> *« Timely notifications to the right people about low stock and batches nearing expiry (thresholds defined and documented by your team). »* — [The_Project.pdf](../../00_Sujet/The_Project.pdf)

| UC | Rôle dans la fonctionnalité | Périmètre |
|---|---|---|
| [UC05 Manage Alerts](UC05_Manage_Alerts/) | Consultation et traitement des alertes | **Réduit** : stock bas et péremption proche, boîte d'alertes par rôle, vue Admin |

Les alertes sont **créées** par le stock (UC03) et par une détection planifiée (ex. : `@Scheduled` quotidien pour la péremption). UC05 sert à les consulter et à les traiter.

**À faire en équipe :**
- fixer les seuils (ex. : stock bas = sous `Product.reorderThreshold` ; péremption proche = moins de 30 jours) ;
- décider qui est prévenu pour chaque type d'alerte ;
- documenter ces choix dans le Report.md.
