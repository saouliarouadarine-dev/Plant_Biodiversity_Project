# Plant_Biodiversity_Project

Projet d'analyse reproductible de données biologiques (TP1 : Recherche reproductible avec Git, GitHub et Jupyter).

## Description
Analyse de la croissance de 5 espèces végétales (*Olea europaea*, *Quercus ilex*, *Cedrus atlantica*, *Juniperus oxycedrus*, *Pinus halepensis*) sur 4 sites d'échantillonnage, en fonction de la température et des précipitations.

## Données
Fichier `data/plant_data.csv` : 240 observations et 7 variables.

| Variable | Description | Type |
|---|---|---|
| Species | Espèce végétale | Catégorielle |
| Site | Site d'échantillonnage | Catégorielle |
| Temperature | Température (°C) | Numérique |
| Rainfall | Précipitations | Numérique |
| Height | Hauteur de la plante | Numérique |
| Leaf_area | Surface foliaire | Numérique |
| Biomass | Biomasse | Numérique |

## Structure du projet
```
Plant_Biodiversity_Project/
├── data/        # données brutes (CSV)
├── notebooks/   # notebook Jupyter de l'analyse
├── results/     # tableaux et résultats chiffrés
├── figures/     # graphiques exportés
└── README.md
```

## Méthode
1. Import des données (pandas)
2. Nettoyage : suppression des doublons et des valeurs manquantes (224 lignes conservées)
3. Analyse : moyennes par espèce et par site, corrélations
4. Visualisation : 4 figures dans `figures/`

## Principaux résultats
- Forte corrélation positive entre surface foliaire et biomasse (r = 0,85).
- *Quercus ilex* a la biomasse moyenne la plus élevée, *Juniperus oxycedrus* la plus faible.
- Pas de relation linéaire claire entre précipitations et biomasse (r = -0,06).
- Relation température-hauteur non linéaire : la hauteur augmente jusqu'à environ 14-16 °C puis diminue.

## Reproduire l'analyse
```bash
git clone https://github.com/saouliarouadarine-dev/Plant_Biodiversity_Project.git
cd Plant_Biodiversity_Project
pip install pandas numpy matplotlib jupyter
jupyter notebook notebooks/analyse.ipynb
```

## Auteur
saouli lyna ET makhloufi manar - TP1 Recherche reproductible