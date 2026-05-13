# Préparation des données pour un organisme de santé publique

Projet 3 — Formation Data Scientist, OpenClassrooms

---

## Contexte métier

Santé publique France souhaite améliorer la base de données collaborative Open Food Facts, utilisée pour évaluer la qualité nutritionnelle des produits alimentaires. L'objectif est de créer un système de suggestion automatique pour aider les contributeurs à remplir les champs nutritionnels manquants, en s'appuyant sur un jeu de données nettoyé et fiable.

---

## Données

Source : [Open Food Facts](https://world.openfoodfacts.org/data)  
Téléchargement direct : [CSV complet](https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv)

Le fichier de données n'est pas inclus dans ce dépôt en raison de sa taille. Téléchargez-le depuis le lien ci-dessus et placez-le à la racine du projet avant d'exécuter le notebook.

Le jeu de données contient les informations nutritionnelles de plusieurs centaines de milliers de produits alimentaires : valeurs pour 100g (énergie, graisses, sucres, sel, protéines, fibres), catégorie produit, Nutri-Score (A à E).

---

## Méthodologie

1. **Exploration initiale** : audit de la qualité des données, identification des incohérences et des valeurs aberrantes nutritionnelles
2. **Nettoyage** : suppression des doublons, correction des anomalies (valeurs > 100g/100g), filtrage des colonnes exploitables
3. **Imputation** : traitement des valeurs manquantes par KNNImputer et IterativeImputer, évaluation comparative (RMSE)
4. **Analyse statistique** : ANOVA pour mesurer l'impact de chaque nutriment sur le Nutri-Score (F-statistic, p-value, eta²)
5. **ACP** : réduction dimensionnelle pour visualiser la séparation des classes Nutri-Score

---

## Résultats

- Les relations nutritionnelles théoriques ressortent clairement après nettoyage : les graisses saturées et l'énergie sont les principaux discriminants du Nutri-Score (eta² > 0,40)
- L'ANOVA confirme la significativité de tous les nutriments retenus (p < 0,001)
- L'ACP révèle un chevauchement partiel des classes Nutri-Score, reflet de la complexité des profils nutritionnels industriels et non d'une limite méthodologique
- La démarche valide la faisabilité d'un système de suggestion, sous réserve d'un investissement important en préparation des données

---

## Stack technique

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn (KNNImputer, IterativeImputer, PCA)
- statsmodels (ANOVA)
- scipy

---

## Structure du projet

```
p3-preparation-donnees-sante/
├── notebooks/
│   └── 01_preparation_openfoodfacts.ipynb   # EDA, nettoyage, imputation, ANOVA, ACP
├── reports/
│   └── presentation.pdf                      # Présentation de soutenance
├── requirements.txt
└── README.md
```

---

## Installation

```bash
git clone https://github.com/<votre-username>/p3-preparation-donnees-sante.git
cd p3-preparation-donnees-sante
pip install -r requirements.txt
```

Téléchargez ensuite le fichier CSV Open Food Facts et placez-le à la racine du projet, puis ouvrez le notebook :

```bash
jupyter notebook notebooks/01_preparation_openfoodfacts.ipynb
```
