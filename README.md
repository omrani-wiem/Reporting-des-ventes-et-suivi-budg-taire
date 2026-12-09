# Reporting financier : ventes, marge et écart au budget (Power BI)

Tableau de bord de pilotage financier construit sur un **modèle de données en étoile** : chiffre d'affaires, marge, évolution annuelle, écart réalisé/budget et prévision à 6 mois.

> Les données sont **synthétiques** (générées par script, inspirées du jeu Superstore). Elles ne proviennent d'aucune entreprise réelle.

## Aperçu

![Page 1 : Synthèse](captures/page1_synthese.png)
![Page 2 : Analyse et prévision](captures/page2_analyse.png)

## Objectif

Répondre à trois questions de pilotage :
1. Combien a-t-on vendu et avec quelle marge ?
2. Comment évolue l'activité d'une année sur l'autre ?
3. Où se situe-t-on par rapport au budget, par région et par trimestre ?

## Données

| Élément | Valeur |
|---|---|
| Période | 2022 – 2025 |
| Lignes de ventes | 22 000 (≈ 12 700 commandes) |
| Dimensions | 8 régions, 45 produits (3 catégories), 800 clients (3 segments) |
| CA total | ≈ 21,9 M€ (marge ≈ 17,7 %) |

Le script `generer_donnees.py` produit les CSV du dossier `data/`. Le script `sql/01_modele_etoile.sql` reconstruit le même modèle à partir du vrai Superstore (Kaggle).

## Modèle en étoile

```
dim_date ──┐                 ┌── dim_produit
           ├── fact_ventes ──┤
dim_region ┤                 └── dim_client
           └── fact_budget
```

| Table | Grain (1 ligne =) | Contenu |
|---|---|---|
| `fact_ventes` | une ligne de commande | CA, coût, quantité, remise |
| `fact_budget` | un mois × une région | budget de CA |
| `dim_date` | un jour | année, trimestre, mois |
| `dim_produit` | un produit | sous-catégorie, catégorie |
| `dim_client` | un client | segment |
| `dim_region` | une région | nom |

**Choix de conception**
- Relations 1 → N, filtre dans un seul sens (dimension vers faits).
- `dim_date` est marquée comme table de dates, ce qui permet les calculs temporels (N-1, cumul annuel).
- Le budget est défini au grain **mois × région** : il ne peut pas être ventilé par produit ou par client. Les visuels qui croisent budget et produit n'ont donc pas de sens, et le dashboard ne les propose pas.

## Mesures DAX

Le détail est dans `dax/mesures.dax`.

| Mesure | Rôle |
|---|---|
| `CA`, `Coût`, `Marge`, `Marge %` | indicateurs de base |
| `CA N-1`, `Évolution annuelle %` | comparaison avec l'année précédente |
| `CA YTD` | cumul depuis le début de l'année |
| `Budget CA`, `Écart vs budget`, `Écart vs budget %` | suivi budgétaire |
| `Couleur écart` | mise en forme conditionnelle (vert / rouge) |

## Dashboard

- **Page 1, Synthèse** : cartes KPI (CA, marge %, évolution annuelle, écart au budget), courbe CA vs budget, CA par catégorie, filtres année / région / segment.
- **Page 2, Analyse** : matrice région × trimestre de l'écart au budget et prévision du CA à 6 mois (lissage exponentiel de Power BI, intervalle de confiance 95 %).

## Résultats observés

| Année | CA | Évolution |
|---|---|---|
| 2022 | 4,79 M€ | n/a |
| 2023 | 5,11 M€ | +6,8 % |
| 2024 | 5,79 M€ | +13,2 % |
| 2025 | 6,19 M€ | +7,0 % |

## Limites

- Données synthétiques : les tendances et les écarts sont simulés.
- La prévision est automatique (Power BI) et n'intègre aucune hypothèse métier.
- Le budget n'existe qu'en CA (pas en marge ni en coûts).

## Structure du dépôt

```
├── reporting_finance.pbix
├── generer_donnees.py
├── data/       CSV du modèle en étoile
├── sql/        construction du modèle depuis Superstore
├── dax/        mesures DAX
└── captures/   captures d'écran du dashboard
```

## Reproduire

1. Lancer `python generer_donnees.py` (ou utiliser directement les CSV de `data/`).
2. Ouvrir `reporting_finance.pbix` dans Power BI Desktop (Windows).
3. Si les sources ne se chargent pas : Accueil > Transformer les données > Paramètres de la source de données, puis pointer vers le dossier `data/`.

## Outils

Power BI Desktop · DAX · SQL · Python (génération des données)
