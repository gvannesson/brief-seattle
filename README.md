# Brief Seattle — Prédiction de la consommation d'énergie et des émissions de CO2

Projet de formation Data Engineer — **Groupe 1** : BALESTRA Antonio, SRIRANJAN Vinuisaa, VANNESSON Gauthier.

## Contexte

La ville de Seattle vise la neutralité carbone en 2050. À partir des relevés de 2016 sur les bâtiments **non destinés à l'habitation**, l'objectif est de :

1. prédire les **émissions de CO2** (`TotalGHGEmissions`) et la **consommation totale d'énergie** (`SiteEnergyUse(kBtu)`) des bâtiments pas encore mesurés ;
2. évaluer l'intérêt de l'**ENERGY STAR Score** pour la prédiction des émissions.

## Structure du dépôt

```
.
├── data/
│   ├── raw/                       # Données brutes (2016 Building Energy Benchmarking)
│   └── processed/                 # Données nettoyées, générées par le notebook 01 (non versionné)
├── notebooks/
│   ├── 00_description_variables.ipynb   # Résumé des variables (fourni)
│   ├── 01_eda_gauthier.ipynb            # Nettoyage + analyse exploratoire → seattle_clean.csv
│   └── 02_modelisation.ipynb            # Modélisation, optimisation, ENERGY STAR Score
├── slides/                        # Support de la présentation orale
├── pyproject.toml                 # Dépendances (gérées avec uv)
├── uv.lock                        # Versions exactes verrouillées
└── README.md
```

## Démarche

- Analyse exploratoire et nettoyage (erreurs, valeurs manquantes, outliers, filtrage des bâtiments non résidentiels)
- Encodage des variables catégorielles
- Réduction de dimensionnalité
- Comparaison d'au moins 3 modèles de régression
- Vérification du sur/sous-apprentissage
- Optimisation des hyperparamètres du modèle retenu (gain mesuré vs modèle par défaut)
- Évaluation de l'apport de l'ENERGY STAR Score

## Résultats principaux

- **Données** : 3376 bâtiments → 1622 bâtiments non résidentiels après nettoyage ; 46 colonnes → 16 variables explicatives (sélection guidée par l'EDA : constantes, identifiants, redondances et fuites de données retirées).
- **Réduction de dimension** : une ACP (29 composantes pour 95 % de variance) a été testée mais dégrade tous les modèles → non retenue.
- **Modèles comparés** (validation croisée 5 plis) : Dummy, Régression linéaire, Ridge, SVR, Random Forest, XGBoost. Les modèles d'arbres sur-apprennent avec leurs paramètres par défaut.
- **Optimisation** (`RandomizedSearchCV` sur XGBoost) : +0,05 de R² en validation, écart train/validation divisé par 3.
- **Jeu de test** (XGBoost optimisé, cibles en log) : R² = 0,71 (énergie) et 0,65 (émissions). Ridge obtient des performances équivalentes.
- **ENERGY STAR Score** : améliore nettement les prédictions (R² test émissions 0,67 → 0,76), mais il est calculé à partir de la consommation mesurée → indisponible pour un bâtiment jamais mesuré, donc non recommandé pour l'objectif du projet.

## Installation et exécution

Le projet utilise [uv](https://docs.astral.sh/uv/) pour gérer Python et les dépendances.

```bash
# Installer uv si besoin
curl -LsSf https://astral.sh/uv/install.sh | sh     # Windows : powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

git clone https://github.com/gvannesson/brief-seattle.git
cd brief-seattle
uv sync                      # crée .venv et installe les versions exactes de uv.lock
uv run jupyter notebook
```

**Ordre d'exécution** (obligatoire) :

1. `notebooks/01_eda_gauthier.ipynb` : nettoie les données et crée `data/processed/seattle_clean.csv` (ce fichier n'est pas versionné) ;
2. `notebooks/02_modelisation.ipynb` : lit ce fichier et entraîne les modèles (≈ 2 minutes).

En ligne de commande :

```bash
cd notebooks
uv run jupyter nbconvert --to notebook --execute --inplace 01_eda_gauthier.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace 02_modelisation.ipynb
```

Avec VS Code, sélectionner le kernel `.venv` du projet après `uv sync`.

Ajouter une dépendance : `uv add <paquet>` (puis committer `pyproject.toml` et `uv.lock`).

Les notebooks utilisent un `random_state` fixé pour garantir la reproductibilité.

## Source des données

[Seattle Open Data — 2016 Building Energy Benchmarking](https://data.seattle.gov/)
