# 🚢 Titanic – Prédiction de survie avec Machine Learning

Ce projet a pour objectif de prédire la survie des passagers du Titanic à l’aide de différents modèles de Machine Learning.  
Il s’agit d’un **classique du Machine Learning**, proposé sur [Kaggle](https://www.kaggle.com/competitions/titanic).

---

## 🧠 Objectifs du projet

- Explorer et nettoyer les données du Titanic (`train.csv`)
- Préparer les variables pour l’apprentissage automatique
- Entraîner plusieurs modèles (régression logistique, arbre de décision, random forest)
- Comparer leurs performances et sélectionner le meilleur modèle
- Évaluer le modèle final sur le jeu de test Kaggle

---

## 📁 Structure du projet

```
titanic_project/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
│
├── titanic_machine_learning.ipynb   # Notebook principal
└── README.md
```

---

## ⚙️ Environnement

**Langage principal :** Python 3  
**Librairies utilisées :**

```bash
pandas
numpy
seaborn
matplotlib
scikit-learn
```

---

## 🚀 Étapes principales

### 1️⃣ Préparation des données
- Suppression des colonnes inutiles (`Cabin`, `Name`, `Ticket`)
- Imputation des valeurs manquantes :
  - `Age` -> moyenne  
  - `Embarked` -> mode  
- Encodage des variables catégorielles :
  - `Sex` : male -> 0, female -> 1  
  - `Embarked` : encodage One-Hot

### 2️⃣ Séparation des données
Découpage du dataset en :
- 80 % pour l’entraînement  
- 20 % pour le test  

### 3️⃣ Modélisation
Trois modèles ont été testés :

| Modèle | Accuracy | Commentaire |
|--------|-----------|-------------|
| Régression logistique | 0.78 | Bon modèle de base |
| Arbre de décision | 0.77 | Capture les interactions mais un peu instable |
| **Random Forest** | **0.83** | Meilleur compromis entre biais et variance |

### 4️⃣ Évaluation finale (Kaggle)
Le modèle **Random Forest** a obtenu une **accuracy globale de 0.835** sur le jeu de test Kaggle.

#### Matrice de confusion
- ✅ 231 passagers décédés correctement identifiés  
- ✅ 118 survivants correctement prédits  
- ⚠️ 69 erreurs (35 faux positifs, 34 faux négatifs)