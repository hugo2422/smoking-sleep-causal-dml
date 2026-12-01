# Tabagisme et qualité du sommeil — inférence causale par Double Machine Learning

Ce projet estime l'effet causal du tabagisme sur la qualité du sommeil, en comparant une régression classique ajustée et une estimation par Double Machine Learning (DML).

Travail final du cours SDD1004 — Apprentissage automatique et applications, Université du Québec à Trois-Rivières (UQTR), hiver 2026. Projet individuel.

*English: causal effect of smoking on sleep quality, estimated with an adjusted OLS regression and Double Machine Learning (Random Forest nuisance models, 5-fold cross-fitting).*

## Démarche

1. Définition de la question causale (traitement : tabagisme ; résultat : qualité du sommeil).
2. Graphe causal (DAG) et choix des variables de confusion selon le critère *backdoor*.
3. Préparation des données : 297 584 observations retenues sur les 413 768 lignes initiales.
4. Différence brute, puis régression classique ajustée (OLS, Statsmodels).
5. Double Machine Learning avec des modèles Random Forest et un cross-fitting en cinq plis.
6. Comparaison des estimations et analyse de sensibilité (retrait de la consommation d'alcool des covariables).
7. Interprétation des résultats sous leurs hypothèses.

## Contenu

- `tabagisme_sommeil_dml.ipynb` : le code complet, avec ses sorties.
- `rapport/rapport_tabagisme_sommeil_dml.pdf` : le rapport (14 pages).

## Données

*Depression Dataset* (Kaggle) : https://www.kaggle.com/datasets/anthonytherrien/depression-dataset. Le fichier n'est pas inclus : téléchargez `depression.csv` et placez-le à côté du notebook. Le notebook a été exécuté dans Google Colab (`files.upload()`) ; en local, supprimez cette cellule d'import.

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook tabagisme_sommeil_dml.ipynb
```

## Technologies

Python · Pandas · NumPy · Scikit-learn (Random Forest, validation croisée) · Statsmodels · Jupyter / Google Colab
