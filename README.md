## Algorithme K-Means – Implémentation en Python

## Description

Ce projet inclut également une **implémentation personnalisée de l’algorithme K-Means**, développée en Python avec **NumPy**.

K-Means est un algorithme de **clustering non supervisé** qui permet de partitionner un ensemble de données en **K groupes (clusters)** en se basant sur la proximité des points.

L’objectif de cette implémentation est de reproduire et d’étendre le fonctionnement classique de K-Means, tout en offrant une **flexibilité sur les métriques de distance** et les méthodes d’initialisation des centroïdes.

---

## Fonctionnalités

L’implémentation de K-Means inclut :

- Clustering non supervisé avec **K clusters**

- Support de plusieurs **métriques de distance**

- Initialisation des centroïdes :
  
  - aléatoire
  
  - K-Means++

- Critère de **convergence automatique** (ou via `max_iter`)

- Support de la **distance de Mahalanobis**

- Vérification de la **stabilité de la matrice de covariance**

- **Régularisation** en cas de matrice non inversible

- Implémentation d’un **score de silhouette**

---

## Métriques de distance supportées

Les métriques disponibles sont :

- **Euclidean**

- **Manhattan**

- **Cosine**

- **Minkowski**

- **Hamming**

- **Jaccard**

- **Mahalanobis**

La distance de Minkowski est paramétrable via `p` (par défaut `p = 2`, équivalent à Euclidean).

---

## Structure de la classe

La classe principale est `KMeans` :

---

### `__init__(k, calc_metric="euclidean", max_iter=None, init_centr=None, p=2)`

Paramètres :

- `k` : nombre de clusters

- `calc_metric` : métrique de distance

- `max_iter` : nombre maximal d’itérations (None = convergence automatique)

- `init_centr` : méthode d’initialisation (`random`, `k-means++`)

- `p` : paramètre Minkowski

---

### `fit(x_train)`

Cette méthode :

- initialise les centroïdes

- assigne chaque point au cluster le plus proche

- recalcule les centroïdes

- répète jusqu’à convergence ou `max_iter`

Cas particulier :

- pour la **distance de Mahalanobis**, la matrice de covariance est calculée

- une **régularisation est appliquée** si la matrice est mal conditionnée

---

### `distance(x1, x2)`

Calcule la distance entre deux points selon la métrique choisie.

---

### `silhouette_score(index=None)`

Évalue la qualité du clustering :

- mesure la cohésion intra-cluster

- et la séparation inter-clusters

Retourne :

- le score moyen de silhouette

- ou le score pour un point donné si `index` est précisé

---

## Exemple d’utilisation

```python
import numpy as np

kmeans = KMeans(k=3, calc_metric="euclidean", init_centr="k-means++")

clusters = kmeans.fit(X_train)

score = kmeans.silhouette_score()
```

---

## Points techniques importants

- Implémentation **100% NumPy**

- Support de la **distance de Mahalanobis avec régularisation**

- Gestion des clusters vides

- Initialisation avancée avec **K-Means++**

- Calcul vectorisé partiel pour le **silhouette score**

---

## Améliorations possibles

- vectorisation complète du calcul des distances

- optimisation du `silhouette_score` (actuellement coûteux en O(n²))

- parallélisation des affectations de clusters

- intégration d’un critère d’arrêt basé sur l’inertie

- support de mini-batch K-Means

---

## Remarque

Cette implémentation a été conçue dans une logique **pédagogique et expérimentale**, afin de comprendre en profondeur le fonctionnement interne de K-Means, notamment :

- l’initialisation des centroïdes

- la convergence

- l’impact des métriques de distance

- la stabilité numérique (cas de Mahalanobis)


