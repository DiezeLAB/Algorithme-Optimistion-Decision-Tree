<<<<<<< HEAD
# Recherche du nombre optimal de feuilles avec DecisionTreeRegressor

## 1. Introduction

Lors de la construction d'un modèle de Machine Learning, le choix des hyperparamètres joue un rôle essentiel dans ses performances.

Dans le cas d'un arbre de décision destiné à la régression (`DecisionTreeRegressor`), le paramètre `max_leaf_nodes` permet de contrôler le nombre maximal de feuilles que peut posséder l'arbre.

Une feuille représente un nœud terminal de l'arbre, c'est-à-dire un nœud qui fournit une prédiction sans effectuer de nouvelle séparation.

Le choix de ce paramètre influence directement la complexité du modèle et sa capacité à généraliser sur de nouvelles données.

## 2. Pourquoi rechercher le nombre optimal de feuilles ?

Un arbre trop simple risque de ne pas apprendre suffisamment les relations présentes dans les données. À l'inverse, un arbre trop complexe risque d'apprendre des particularités propres aux données d'entraînement, y compris du bruit.

Deux phénomènes peuvent alors apparaître :

- **Underfitting (sous-apprentissage)** : le modèle est trop simple pour capturer correctement les relations présentes dans les données.
- **Overfitting (surapprentissage)** : le modèle apprend excessivement les particularités des données d'entraînement et généralise moins bien sur de nouvelles observations.

L'objectif est donc de trouver un nombre de feuilles permettant d'obtenir un bon équilibre entre ces deux phénomènes.

## 3. Principe de l'algorithme

Pour rechercher automatiquement une configuration adaptée, nous pouvons tester plusieurs valeurs de `max_leaf_nodes`.

Le principe consiste à :

1. Définir une liste de valeurs candidates pour `max_leaf_nodes`.
2. Créer un modèle `DecisionTreeRegressor` pour chaque valeur.
3. Entraîner chaque modèle sur les données d'entraînement.
4. Effectuer des prédictions sur les données de validation.
5. Calculer la Mean Absolute Error (MAE) de chaque modèle.
6. Comparer les erreurs obtenues.
7. Sélectionner la valeur de `max_leaf_nodes` associée à la plus petite MAE.

La MAE est utilisée comme critère de sélection, car elle mesure l'écart absolu moyen entre les valeurs réelles et les valeurs prédites.

Plus la MAE est faible, plus les prédictions sont précises en moyenne.

## 4. Importance de tester différentes valeurs

Le choix des valeurs candidates est particulièrement important.

### Valeurs trop faibles

Lorsque `max_leaf_nodes` est trop petit, l'arbre possède une structure limitée.

Il risque alors de ne pas capturer suffisamment les relations présentes dans les données.

C'est une situation de sous-apprentissage (*underfitting*).

### Valeurs trop élevées

Lorsque `max_leaf_nodes` devient très grand, l'arbre peut devenir très complexe.

Il risque alors de mémoriser certaines particularités des données d'entraînement, notamment le bruit.

Cette situation peut provoquer du surapprentissage (*overfitting*).

Il est donc important de ne pas supposer qu'une augmentation du nombre de feuilles entraîne systématiquement une amélioration des performances.

**Une valeur très élevée n'est pas nécessairement une meilleure configuration.**

## 5. Implémentation

```python
import numpy as np

from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import mean_absolute_error

def best_DTR_model(max_leaf_nodes,
                   X_t=X_train,
                   X_val=X_val,
                   y_t=y_train,
                   y_val=y_val):

    liste_mae = []

    for nodes in max_leaf_nodes:

        model = DecisionTreeRegressor(
            max_leaf_nodes=nodes,
            random_state=1
        )

        model.fit(X_t, y_t)

        valid_pred = model.predict(X_val)

        mae = mean_absolute_error(y_val, valid_pred)

        liste_mae.append(mae)

    best_nodes = max_leaf_nodes[np.argmin(liste_mae)]

    return best_nodes
```

## 6. Expérimentation et résultats

Au cours de cette expérimentation, plusieurs valeurs de `max_leaf_nodes` ont été testées.

Une première recherche a permis d'identifier une configuration intéressante autour de 550 feuilles.

Une recherche plus précise a ensuite été effectuée autour de cette valeur.

| Configuration | MAE     | Score R² |
| 550 feuilles  | 0.39568 | 0.71681  |
| 560 feuilles  | 0.39529 | 0.71714  |

La configuration à 560 feuilles a obtenu de meilleurs résultats sur les deux métriques.

Ces résultats montrent l'intérêt d'affiner progressivement la recherche des hyperparamètres plutôt que de se limiter à quelques valeurs arbitraires.

## 7. Attention au surapprentissage lors de la recherche

Tester des valeurs extrêmes permet d'observer le comportement du modèle face aux différentes complexités.

Cependant, il faut distinguer deux situations :

- Un nombre de feuilles très faible peut provoquer du sous-apprentissage.
- Un nombre de feuilles très élevé peut permettre à l'arbre de devenir très complexe et favoriser le surapprentissage.

Il faut également éviter de confondre une bonne performance sur les données de validation avec une bonne capacité de généralisation.

En effet, lorsque nous utilisons plusieurs fois le même jeu de validation pour sélectionner les hyperparamètres, nous risquons progressivement d'adapter notre modèle à ce jeu de données.

Pour cette raison, un jeu de test indépendant doit être conservé jusqu'à l'évaluation finale.

## 8. Conclusion

La recherche du nombre optimal de feuilles est une étape importante dans l'optimisation d'un arbre de décision.

Elle permet de contrôler la complexité du modèle, de limiter les risques de sous-apprentissage et de surapprentissage et de rechercher une meilleure capacité de généralisation.

Cette expérimentation illustre un principe fondamental du Machine Learning :

**Un modèle plus complexe n'est pas nécessairement un meilleur modèle. L'objectif est de trouver la complexité qui permet de mieux généraliser sur des données jamais observées.**

![Évolution de la MAE](evolution_de_la_MAE_en_fonction_de_max_leaf_node.png)
=======
# Algorithme-Optimistion-Decision-Tree
Implementation and exploration of decision tree algorithms, focusing on optimization techniques and model performance.
>>>>>>> 3265423bddae6bbc778bd6117745e15cd548decc
