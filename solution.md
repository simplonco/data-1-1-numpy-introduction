---
title: "1.1 Numpy : Introduction - Solution"
description: "Découvre NumPy, la bibliothèque de référence pour manipuler des tableaux numériques en Python, et apprends à créer et sélectionner des données dans un ndarray."
show_toc: true
parent: "1.1 Numpy : Introduction"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-1-numpy-introduction/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

Toutes les solutions supposent que NumPy est importé :

```python
import numpy as np
```

## Mission 1

> Display the version of NumPy you are running (as each library, you can use `np.__version__`).

```python
print(np.__version__)
```

Le numéro affiché dépend de ton installation (par exemple `2.0.2`).

## Mission 2

> Create a NumPy array with a length of 3, that contains these 3 floats: 0.8, 0.6, 0.4.

```python
my_array = np.array([0.8, 0.6, 0.4])
print(my_array)
# [0.8 0.6 0.4]
```

`np.array()` convertit une liste Python en tableau NumPy. Dans un notebook, écrire `my_array` seul sur la dernière ligne de la cellule affiche `array([0.8, 0.6, 0.4])`, comme dans l'énoncé.

## Mission 3

> Create a function that uses the `np.random.random()` function to return an array with 10 random elements, all of which must be greater than 0.25 and less than 1.0.

```python
def generate_random_array():
    # np.random.random(10) renvoie 10 nombres entre 0 et 1 (1 exclu).
    # En les multipliant par 0.75, on obtient des nombres entre 0 et 0.75,
    # puis en ajoutant 0.25, des nombres entre 0.25 et 1.0 (1.0 exclu).
    return np.random.random(10) * 0.75 + 0.25

print(generate_random_array())
```

L'opération `* 0.75 + 0.25` s'applique à chaque élément du tableau en une seule fois, sans boucle : c'est la force de NumPy.

En théorie, `np.random.random()` peut renvoyer exactement `0.0`, ce qui donnerait `0.25` ; en pratique, la probabilité est si faible qu'on la néglige. Si tu veux garantir « strictement supérieur à 0.25 », tu peux tirer des nombres un par un et ne garder que ceux qui respectent la condition :

```python
def generate_random_array_strict():
    numbers = []
    while len(numbers) < 10:
        number = np.random.random() * 0.75 + 0.25
        if number > 0.25:
            numbers.append(number)
    return np.array(numbers)

print(generate_random_array_strict())
```

## Mission 4

> What does the `np.empty()` method do? Don't just copy the documentation, explain in your own words.

```python
empty_array = np.empty((2, 3))
print(empty_array)
```

`np.empty()` crée un tableau de la forme demandée (ici 2 lignes et 3 colonnes) **sans initialiser ses valeurs** : NumPy réserve la mémoire mais n'y écrit rien. Le tableau contient donc ce qui se trouvait déjà à cet endroit de la mémoire : des valeurs imprévisibles, qui ne sont pas vraiment aléatoires (parfois des zéros, parfois des nombres étranges).

C'est un peu plus rapide que `np.zeros()`, et utile quand on sait qu'on va remplir toutes les cases juste après. Il ne faut jamais lire les valeurs d'un tableau créé avec `np.empty()` avant de les avoir remplies.

## Mission 5

> Create an array filled with only zeros. You can choose the length of this array.

```python
zero_array = np.zeros(5)
print(zero_array)
# [0. 0. 0. 0. 0.]
```

`np.zeros()` crée des nombres décimaux (`float`) par défaut, d'où les points. On peut aussi passer une forme pour créer une matrice, par exemple `np.zeros((3, 4))`.

## Mission 6

> Create an array filled with 10 random integers.

```python
random_integers = np.random.randint(0, 100, 10)
print(random_integers)
```

`np.random.randint(low, high, size)` tire `size` entiers entre `low` (inclus) et `high` (exclu) : ici 10 entiers entre 0 et 99. Le troisième argument est le nombre d'éléments : attention à bien écrire `10` pour obtenir 10 entiers.

## Mission 7

> Create an array that contains 50 values randomly selected only from these numbers: 0, 1, 2, 3, 4, 5, 6, 7.

```python
values = np.random.randint(0, 8, 50)
print(values)
```

La borne haute de `randint()` est exclue : pour obtenir des entiers de 0 à 7, il faut écrire `8`.

Autre possibilité, plus générale (elle marche avec n'importe quelle liste de valeurs autorisées) : `np.random.choice()` tire des éléments au hasard dans un tableau.

```python
values = np.random.choice(np.arange(8), 50)
print(values)
```
