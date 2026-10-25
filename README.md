# Cockpit financier d'agence de maintenance

> Tableau de bord Excel que j'ai pu concevoir et utiliser chez SPIE pour participer au pilotage de l'agence. (2024–2025) · version publique, données fictives

![Cockpit](captures/cockpit.png)

En agence de maintenance, une question revient à chaque clôture : quels contrats nous font vraiment gagner de l'argent ?

Les réponses existaient, mais en deux endroits.
- **IFS**, l'ERP de gestion financière, connaissait le chiffre d'affaires, les achats et les heures pointées.
- **SmartFM360**, l'outil de planning et de comptes rendus des techniciens, savait où ils étaient passés : combien de temps sur site, combien sur la route.

Aucun des deux ne disait, seul, si un petit contrat de dépannage à l'autre bout du secteur couvrait ses trajets.

J'ai construit ce classeur pour relier les deux. Chaque mois, on colle les extractions, les contrôles signalent ce qui ne colle pas, et le cockpit répond :
- marge par contrat ;
- préventif (**P2**) face au correctif (**P5**) ;
- heures de route ;
- projection de fin d'année.

## Le fichier

**[Cockpit_Financier_Agence_Maintenance.xlsx](Cockpit_Financier_Agence_Maintenance.xlsx)** : à télécharger et ouvrir dans Excel (Microsoft 365).

## Aperçus

| Atterrissage | Contrôles IFS ↔ SmartFM360 |
|---|---|
| ![Atterrissage](captures/atterrissage.png) | ![Contrôles](captures/controles.png) |
| **Productivité terrain** | **Budget / réalisé** |
| ![Productivité](captures/a3_productivite.png) | ![Budget](captures/a5_budget.png) |

## Données

Cette version publique conserve la structure, les formules et les indicateurs de l'outil. Les données, elles, sont **inventées** : l'agence (2,3 M€, 175 contrats), les clients, les techniciens et les montants sont fictifs.

Document personnel, non officiel : aucune donnée ni extraction réelle n'y figure.

## Licence

[MIT](LICENSE).
