# Perceptron de Rosenblatt (1958) : implémentation et expériences

Implémentation du perceptron avec NumPy, étude expérimentale de sa convergence et de ses limites, puis comparaison avec scikit-learn.

**Auteure :** _Asmae EL OMARI ALAOUI_ · **Cadre :** TP 1, _MITIAIP, ENS / Université Sultan Moulay Slimane_


## Contexte

Ce dépôt contient un travail pratique universitaire sur le perceptron, l'un des premiers modèles de neurone artificiel capables d'apprendre à partir d'exemples. L'énoncé et la structure du notebook sont ceux fournis par l'enseignant ; les cellules ont été complétées, commentées et analysées.

## Objectifs pédagogiques

- Implémenter la classification binaire par perceptron, avec boucles puis de façon vectorisée.
- Étudier la règle d'apprentissage, la convergence (théorème de Novikoff), le taux d'apprentissage et la standardisation.
- Montrer la limite du perceptron monocouche sur XOR et la dépasser.

## Le perceptron en bref

```math
\hat{y} = \mathrm{signe}(\mathbf{w}\cdot\mathbf{x}), \qquad
\mathbf{w} \leftarrow \mathbf{w} + \eta\,(y-\hat{y})\,\mathbf{x}
```

Le biais est intégré aux poids ($x_0 = 1$, $w_0 = b$). Les poids ne sont modifiés qu'en cas d'erreur. L'algorithme converge si les données sont linéairement séparables.

## Technologies

| Outil | Usage | Version testée |
|:---|:---|:---:|
| Python | langage | 3.12 |
| NumPy | calcul vectorisé | 2.5.5 |
| Matplotlib | visualisations | 3.11.2 |
| scikit-learn | comparaison (`Perceptron`, `StandardScaler`) | 1.9.1 |
| SciPy | calcul de la marge (`nnls`) | 1.18.1 |
| JupyterLab | notebook | 4.6.7 |

## Organisation

```text
.
├── README.md
├── TP_Perceptron_Rosenblatt.ipynb   # notebook complété et exécuté
```

## Exercices

| N° | Sujet |
|:---:|:---|
| 1 | Représentation du modèle, ajout du biais, prédiction |
| 2 | Erreurs, accuracy, critère de Rosenblatt |
| 3 | Algorithme d'apprentissage et frontière de décision |
| 4 | Taux d'apprentissage et initialisation |
| 5 | Standardisation et borne de Novikoff |
| 6 | Portes ET, OU, XOR ; caractéristique polynomiale ; réseau multicouche |
| 7 | Comparaison avec scikit-learn (optionnel) |

## Résultats principaux

| Expérience | Résultat |
|:---|:---|
| Données du TD1 ($\eta = 0{,}2$) | convergence à l'époque 15 |
| Initialisation nulle, $\eta \in \lbrace 1;\ 0{,}1;\ 0{,}001 \rbrace$ | 2 époques dans les trois cas |
| Initialisation $(3,-5,5)$, mêmes $\eta$ | 3, 13 et 1166 époques |
| Jeu immobilier brut / standardisé | 147 321 / 4 époques |
| XOR, perceptron monocouche | pas de convergence (non séparable) |
| XOR avec $x_1x_2$ | convergence en 8 époques |

Ces résultats portent sur de petits jeux de données, sans ensemble de test.

## Installation

```bash
git clone https://github.com/elalaouiasmae/TP-Perceptron-Rosenblatt.git
cd TP-Perceptron-Rosenblatt
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Exécution

```bash
jupyter lab TP_Perceptron_Rosenblatt.ipynb
```

Puis **Run > Restart Kernel and Run All Cells**. Une cellule complémentaire de l'exercice 5 prend plusieurs dizaines de secondes.


## Compétences mobilisées

Algèbre linéaire appliquée · vectorisation NumPy · implémentation d'un algorithme d'apprentissage · prétraitement des données · protocole expérimental · visualisation · analyse critique des résultats · documentation et Git.

## Références

 Principales : Rosenblatt (1958), Novikoff (1962), Minsky et Papert (1969).



---

`#MachineLearning` `#DeepLearning` `#Perceptron` `#Python` `#DataScience`
