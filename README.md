<div align="center">
  <a href="https://openclassrooms.com">
    <img src="https://upload.wikimedia.org/wikipedia/fr/0/0d/Logo_OpenClassrooms.png?utm_source=fr.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">OCR Projet 6 - Home Credit Default Risk</h3>
  <p align="center">
    MLFlow et Aggrégation sur gros dataset
    <br />
    <a href="./"><strong>Explore »</strong></a>
  </p>
</div>

## Présentation
L'entreprise "Prêt à dépenser" possède une très grande quantité de client, et souhaiterai automatiser l'accord/le refus d'une demande de prêt en fonction du profil des clients et de leurs antécédants.
Le projet porte sur une analyse approfondie des multiples jeux de données, une aggrégation des données, le tout en ajustant les choix en fonction du besoin métier.

**Objectifs :**
- Aggrégation et enrichissement des données
- Experimentation avec MLFlow
- Modélisation et expérimentation de plusieurs algorithmes
- Optimisation des hyperparamètres sur logique métier

## Technologies & dépendances

**Technologies :**
* [![Python][Python]][Python-url]
* [![uv][uv]][uv-url]
* [![MLflow][MLflow]][MLflow-url]

**Bibliothèques principales :**
* **Machine Learning :** Scikit-learn, LightGBM, XGBoost, CatBoost
* **Suivi d'expériences (MLOps) :** MLflow
* **Manipulation de données :** Pandas, NumPy
* **Visualisation :** Matplotlib, Seaborn
  
## Entraînement
**Modèles testés :** 
* LightGBM
* XGBoost
* CatBoost

**Modèle retenu :** LightGBM

**Choix des hyperparamètres :**
* colsample_bytree : 0.8
* learning_rate : 0.05
* max_depth : 6
* n_estimators : 500
* num_leaves : 15

## Installation

Installer les dépendances via uv :
```
uv sync --locked
```
Ouvrir le fichier `.ipynb` et sélectionner l'environnement virtuel `.venv` comme Kernel.

## Lancement de MLFlow

```bash
uv run mlflow ui
```

L'interface MLflow est accessible à l'adresse :

http://127.0.0.1:5000

## Ressources
| Fichiers | Lignes |
|----------|--------|
|`application_test.csv`| 48.745 lignes |
|`application_train.csv`| 307.512 lignes |
|`bureau.csv`| 1.716.429 lignes |
|`bureau_balance.csv`| 27.299.926 lignes |
|`credit_card_balance.csv`| 3.840.313 lignes | 
|`installments_payments.csv`| 13.605.402 lignes | 
|`POS_CASH_balance.csv`| 10.001.359 lignes | 
|`previous_application.csv`| 1.670.215 lignes | 
|`sample_submission.csv`| 48.745 lignes | 

<br />**Auteur :** Thomas TOUFFIC - [@TOSThomas](https://github.com/TOSThomas)

[uv]: https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white
[uv-url]: https://docs.astral.sh/uv/

[Python]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/

[MLflow]: https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white
[MLflow-url]: https://mlflow.org/