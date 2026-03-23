# ShopFlow — Data Engineering Pipeline on Databricks

Projet complet de Data Engineering construit sur Databricks avec Unity Catalog.

## Architecture

Bronze (raw data) → Silver (cleaned) → Gold (analytics) → ML (churn prediction)

## Stack technique

- Databricks / Unity Catalog
- PySpark / Delta Lake
- MLflow
- scikit-learn

## Notebooks

| Notebook | Description |
|---|---|
| 01_bronze_ingestion | Ingestion des CSV depuis un Volume Unity Catalog |
| 02_silver_transformation | Nettoyage, typage, déduplication |
| 03_gold_analytics | Agrégations CA mensuel et par catégorie |
| 04_ml_churn | Prédiction churn avec Logistic Regression et Random Forest |
| 05_visualisation | Visualisations avec display() |

## Dataset

Source : Kaggle — Amazon Sales Dataset
Volume : ~128 000 commandes

## Résultats ML

| Modèle | Accuracy | F1 |
|---|---|---|
| Logistic Regression | 0.98 | 0.95 |
| Random Forest | 1.00 | 1.00 |