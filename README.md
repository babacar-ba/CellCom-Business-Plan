# CellCom – Business plan sur 10 ans (V1 → V2 corrigée)

> **Étude de cas fictive.** CellCom est un nouvel opérateur mobile au Dilaristan, un pays imaginaire. Les hypothèses de marché et de coûts sont des hypothèses de travail.

## Origine du projet

- **V1 – projet de groupe** : Master 2 Économie et Gestion des Risques Financiers, Université de Rouen Normandie. Groupe 5 : Berenyce Zongo, Joyce Itoua, Mansour Boye, Babacar Ba et Pape Ndoye. Business plan sur 10 ans : chiffre d'affaires, coûts, compte de résultat, WACC, VAN, TRI, RoE et délai de récupération.
- **V2 – reprise personnelle (Babacar Ba)** : les hypothèses de la V1 sont conservées ; seules les erreurs de calcul et de cohérence sont corrigées, dans un modèle Excel entièrement calculé par formules.

## Aperçu

![Cumul des flux de trésorerie disponibles, V1 et V2](cumul_flux_V1_V2.png)

## Résultats

| Indicateur | V1 (groupe) | V2 (corrigée) |
|---|---|---|
| VAN (WACC 14,58 %) | 478,78 M€ | **275,2 M€** |
| TRI | 57,91 % | **31,8 %** |
| RoE moyen | 20,2 % | **23,9 %** |
| Délai de récupération | 5 ans et 7 mois | **4 ans et 11 mois** |

Le projet reste rentable, mais la VAN de la V1 était surévaluée d'environ 200 M€.

## Ce que la V2 corrige

| Point | V1 | V2 |
|---|---|---|
| Flux de trésorerie | Investissements des années 1 à 10 non déduits | Flux disponible = EBITDA − IS − variation du BFR − investissements |
| Amortissements | Non cumulés ; licence 7G non amortie | Linéaire sur 10 ans, cumulé, licence comprise |
| Impôt | Nul les années 1 à 3, puis supérieur à 25 % | 25 % de l'EBIT chaque année |
| Coûts | Deux jeux de chiffres ; coûts de réseau (4 % du CA) oubliés | Un seul jeu de coûts, conforme aux hypothèses |
| Financement | 60/40 puis 35/65 selon les pages | 60 % de fonds propres, 40 % de dette |
| Coût des fonds propres | Risque pays compté deux fois dans la justification | Prime de marché mature + prime pays ; WACC inchangé |
| RoE | Formule de levier appliquée au Ke | Résultat net / fonds propres, après intérêts |
| Délai de récupération | Calculé sur 320 M€ au lieu du cumul des flux | Calculé sur le cumul des flux |

## Sensibilité

| Scénario | VAN (M€) | TRI |
|---|---|---|
| Base | 275,2 | 31,8 % |
| Parts de marché −20 % | 151,8 | 24,7 % |
| Prix −10 % | 209,1 | 28,1 % |
| Prime de risque pays de 10 % au lieu de 7 % | 206,3 | 31,8 % |
| Parts de marché −20 % et prix −10 % | 98,7 | 21,4 % |

La VAN reste positive dans tous les scénarios ; l'hypothèse la plus sensible est la part de marché.

## Fichiers

| Fichier | Contenu |
|---|---|
| `CellCom_Business_Plan_V1_V2.pdf` | Le dossier complet : partie 1, la V1 d'origine du groupe ; partie 2, ce que j'ai corrigé ; partie 3, la V2 corrigée |
| `CellCom_Business_Plan_V2.xlsx` | Modèle Excel de la V2 : hypothèses, plan financier, financement (WACC, RoE), sensibilité |
| `cumul_flux_V1_V2.png` | Graphique du cumul des flux de trésorerie, V1 et V2 |

Le modèle se met à jour automatiquement : modifier une cellule jaune (part de marché, prix, taux de coûts, primes de risque) recalcule le plan, la VAN, le TRI et le délai de récupération.

---

**Babacar Ba** – Étudiant en Master 2 Monnaie, Banque, Finance (Gestion des Risques Financiers), Université de Rouen Normandie · [Site personnel](https://babacar-ba.github.io)
