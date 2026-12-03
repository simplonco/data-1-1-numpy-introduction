---
title: "1.1 Numpy : Introduction"
description: "Découvre NumPy, la bibliothèque de référence pour manipuler des tableaux numériques en Python, et apprends à créer et sélectionner des données dans un ndarray."
show_toc: true
---

## Introduction

Coder des fonctions Python a pu te paraître quelque peu fastidieux ces dernières semaines. Un calcul un tant soit peu compliqué demande un tas de code à chaque fois. Bonne nouvelle : le reste du monde est d'accord.

L'analyse de données ne se fait pas avec du Python natif, mais avec des bibliothèques créées exprès pour cela, avec des structures et des fonctions faites pour nous faciliter la vie. Parmi les plus connues : **NumPy, Pandas et Matplotlib**.

![](images/logo-numpy.svg)

Dans cette ressource, on va s'intéresser à **NumPy**, la pierre angulaire de l'écosystème data science en Python.

## Objectifs

- ✅ Comprendre l'intérêt d'utiliser NumPy
- ✅ Manipuler des matrices avec NumPy

## Connaissances théoriques

### Manipuler des matrices

Derrière chaque bibliothèque Python, il y a une catégorie d'opérations fréquentes que personne ne voulait s'amuser à réimplémenter à longueur de journée. Derrière NumPy, cela correspond à **manipuler efficacement des tableaux numériques**.

#### Qu'est-ce qu'une matrice ?

En mathématiques, une **matrice** est un tableau rectangulaire de nombres, de symboles ou d'expressions, disposés en lignes et en colonnes. Les matrices sont des objets fondamentaux en algèbre linéaire et sont utilisées dans de nombreux domaines comme la physique, l'ingénierie, l'informatique, les statistiques, et bien sûr, la science des données.

Formellement, une matrice de dimensions *m × n* (prononcé "m par n") possède *m* lignes et *n* colonnes. On la note généralement ainsi :

```text
    ⎛ a11  a12  ⋯  a1n ⎞
A = ⎜ a21  a22  ⋯  a2n ⎟
    ⎜  ⋮    ⋮   ⋱   ⋮  ⎟
    ⎝ am1  am2  ⋯  amn ⎠
```

Où *a<sub>ij</sub>* est l'élément situé à la ligne *i* et à la colonne *j*.

Par exemple, voici une matrice 2×3 (2 lignes, 3 colonnes) :

```text
⎛ 4  7  2 ⎞
⎝ 3  9  5 ⎠
```

Les matrices peuvent représenter :

- Des systèmes d'équations linéaires
- Des transformations géométriques (rotations, translations, etc.)
- Des graphes et des réseaux
- Des données tabulaires (comme un tableau Excel)
- Des images numériques (où chaque pixel est un élément)
- Et bien d'autres structures !

NumPy est une bibliothèque destinée à manipuler des [matrices](https://fr.wikipedia.org/wiki/Matrice_(math%C3%A9matiques)) ou tableaux multidimensionnels, ainsi que des fonctions mathématiques opérant sur ces tableaux. Plus précisément, cette bibliothèque logicielle [libre](https://fr.wikipedia.org/wiki/Logiciel_libre) et [open source](https://fr.wikipedia.org/wiki/Open_source) fournit de multiples fonctions permettant de manipuler les nombres et les structures multidimensionnelles efficacement.

NumPy est écrit en partie en Python, mais surtout en C, ce qui le rend extrêmement efficace pour les calculs numériques. Il sert de fondation à d'autres bibliothèques comme Pandas (pour l'analyse de données) et Matplotlib (pour la visualisation).

### Les ndarray : la structure de données de NumPy

L'objet fondamental de NumPy est le tableau multidimensionnel appelé **ndarray** (n-dimensional array). Le terme "n-dimensional" signifie que ces tableaux peuvent avoir un nombre arbitraire de dimensions : 1D pour un vecteur, 2D pour une matrice, 3D pour un "cube" de données, et ainsi de suite jusqu'à des dimensions plus élevées.

#### Différences majeures avec les listes Python

Contrairement aux listes Python standards, les tableaux NumPy présentent plusieurs caractéristiques distinctives :

1. **Homogénéité** : Tous les éléments d'un ndarray sont du même type (tous des entiers, tous des flottants, etc.), ce qui permet une utilisation plus efficace de la mémoire et des calculs optimisés. Python, en revanche, permet de mélanger différents types dans une même liste.

2. **Taille fixe** : La taille d'un ndarray est définie à la création et ne change pas dynamiquement comme celle d'une liste Python. Cela permet à NumPy d'allouer la mémoire exacte nécessaire.

3. **Contiguïté en mémoire** : Les données sont stockées de manière contiguë en mémoire, ce qui permet un accès rapide et des opérations vectorisées efficaces. Les listes Python sont en réalité des tableaux de pointeurs vers des objets qui peuvent être dispersés en mémoire.

4. **Opérations optimisées** : NumPy utilise du code en C et en Fortran pour effectuer des opérations rapides sur les tableaux entiers, plutôt que d'itérer élément par élément comme en Python pur.

5. **Gestion de mémoire optimisée** : Un array NumPy de 1000 entiers occupera moins d'espace que la liste Python équivalente, car il n'a pas besoin de stocker le type et d'autres informations pour chaque élément.

Le tableau suivant résume ces différences :

| Caractéristique | Liste Python | Tableau NumPy |
|-----------------|--------------|---------------|
| Éléments | Hétérogènes | Homogènes |
| Taille | Dynamique | Fixe |
| Stockage mémoire | Dispersé (pointeurs) | Contigu |
| Opérations | Itératives | Vectorisées |
| Consommation mémoire | Élevée | Optimisée |
| Vitesse pour calculs numériques | Lente | Rapide |

Créons notre premier ndarray à partir d'une liste Python :

```python
# Il nous faudra maintenant importer NumPy ! Ici, avec un alias.
import numpy as np

# Liste Python standard
ma_liste = [1, 2, 3, 4, 5]
print(type(ma_liste))  # <class 'list'>

# Conversion en tableau NumPy
mon_array = np.array(ma_liste)
print(type(mon_array))  # <class 'numpy.ndarray'>
```

Un tableau NumPy possède plusieurs attributs utiles :

```python
print(mon_array.ndim)      # Nombre de dimensions (1 dans ce cas)
print(mon_array.shape)     # Forme du tableau (5,) - un tableau à 1 dimension de longueur 5
print(mon_array.size)      # Nombre total d'éléments (5)
print(mon_array.dtype)     # Type de données (int64 par défaut pour les entiers)
```

Les tableaux NumPy peuvent avoir plusieurs dimensions :

```python
# Tableau 1D (vecteur)
array_1d = np.array([1, 2, 3, 4])

# Tableau 2D (matrice)
array_2d = np.array([[1, 2, 3], [4, 5, 6]])
print(array_2d.shape)  # (2, 3) - 2 lignes, 3 colonnes

# Tableau 3D (cube de données)
array_3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(array_3d.shape)  # (2, 2, 2) - 2 "pages", 2 lignes, 2 colonnes
```

### Création de tableaux NumPy

NumPy offre une multitude de fonctions pour créer des tableaux efficacement, sans avoir à les initialiser manuellement. Maîtriser ces fonctions est essentiel pour travailler efficacement avec NumPy.

#### Création à partir de structures Python existantes

```python
# À partir d'une liste
liste_simple = [1, 2, 3, 4, 5]
array_1d = np.array(liste_simple)
print(f"1D array:\n{array_1d}")

# À partir d'une liste de listes
liste_nested = [[1, 2, 3], [4, 5, 6]]
array_2d = np.array(liste_nested)
print(f"2D array:\n{array_2d}")

# À partir d'un tuple
mon_tuple = (7, 8, 9)
array_from_tuple = np.array(mon_tuple)
print(f"Array from tuple:\n{array_from_tuple}")

# Spécifier le type de données
array_float = np.array([1, 2, 3], dtype=np.float64)
print(f"Float array:\n{array_float}")
print(f"Type: {array_float.dtype}")
```

#### Tableaux pré-initialisés avec valeurs spécifiques

```python
# Tableau de zéros
zeros = np.zeros((3, 4))  # Matrice 3x4 remplie de zéros
print(f"Zeros array:\n{zeros}")

# Tableau de uns
ones = np.ones((2, 3))    # Matrice 2x3 remplie de uns
print(f"Ones array:\n{ones}")

# Tableau avec valeur constante
full = np.full((2, 2), 7)  # Matrice 2x2 remplie de 7
print(f"Constant value array:\n{full}")

# Tableau de valeurs identiques à un autre tableau
like_array = np.ones_like(array_2d)  # Crée un tableau de uns de même forme que array_2d
print(f"Ones like array:\n{like_array}")

# Matrice identité (1 sur la diagonale, 0 ailleurs)
identity = np.eye(3)      # Matrice identité 3x3
print(f"Identity matrix:\n{identity}")

# Matrice diagonale à partir d'un vecteur
diag = np.diag([1, 2, 3])  # Matrice diagonale avec 1, 2, 3 sur la diagonale
print(f"Diagonal matrix:\n{diag}")
```

#### Séquences numériques

```python
# Séquence régulière (équivalent de range)
arange = np.arange(0, 10, 2)  # [0, 2, 4, 6, 8]
print(f"Arange:\n{arange}")

# Séquence avec nombre de points spécifié
linspace = np.linspace(0, 1, 5)  # 5 points espacés régulièrement entre 0 et 1
print(f"Linspace:\n{linspace}")

# Séquence logarithmique
logspace = np.logspace(0, 3, 4)  # 4 points entre 10^0 et 10^3, espacés logarithmiquement
print(f"Logspace:\n{logspace}")

# Grille de coordonnées 2D
x = np.array([1, 2, 3])
y = np.array([4, 5])
xx, yy = np.meshgrid(x, y)
print(f"Meshgrid xx:\n{xx}")
print(f"Meshgrid yy:\n{yy}")
```

#### Génération de valeurs aléatoires

```python
# Distribution uniforme [0, 1)
random_uniform = np.random.random((2, 3))
print(f"Uniform random [0,1):\n{random_uniform}")

# Entiers aléatoires dans un intervalle [min, max)
random_int = np.random.randint(0, 10, (2, 4))  # Entiers entre 0 et 9
print(f"Random integers:\n{random_int}")

# Distribution normale (gaussienne)
random_normal = np.random.normal(0, 1, (2, 3))  # Moyenne=0, écart-type=1
print(f"Normal distribution:\n{random_normal}")

# Permutation aléatoire
arr = np.arange(10)
np.random.shuffle(arr)  # Mélange le tableau en place
print(f"Shuffled array:\n{arr}")

# Échantillonnage aléatoire
sample = np.random.choice(arr, size=5, replace=False)  # 5 éléments sans remise
print(f"Random sample:\n{sample}")

# Reproductibilité avec seed
np.random.seed(42)  # Fixe la graine pour reproduire les mêmes nombres "aléatoires"
print(f"With seed 42:\n{np.random.random(3)}")
np.random.seed(42)  # Réutilise la même graine
print(f"Same seed again:\n{np.random.random(3)}")  # Mêmes valeurs
```

Exemple concret : création d'une matrice de données pour suivre les températures quotidiennes sur une semaine pour 3 villes :

```python
# Températures (°C) pour Paris, Lyon et Marseille sur 7 jours
temperatures = np.array([
    [19, 18, 20, 21, 23, 24, 22],  # Paris
    [20, 19, 21, 23, 25, 26, 24],  # Lyon
    [24, 23, 25, 26, 28, 29, 27]   # Marseille
])

print(f"Forme du tableau : {temperatures.shape}")  # (3, 7) - 3 villes, 7 jours
print(f"Type de données : {temperatures.dtype}")   # int64
print(f"Nombre d'éléments : {temperatures.size}")  # 21
```

### Sélection de données avec NumPy

La sélection et l'extraction de données est une opération fondamentale en analyse de données. C'est également l'un des domaines où NumPy brille par sa syntaxe concise et puissante.

#### Comparaison Python natif vs NumPy

Comparons donc Python natif et NumPy, pour une tâche basique : sélectionner des données.

Voici 2 objets :

* Une liste de listes (Python)
* Un `ndarray` (NumPy)

```python
# Création d'une liste de listes
data_list = [
             [0, 1, 2],
             [10, 11, 12],
             [20, 21, 22],
             [30, 31, 32]
            ]

# On utilise la fonction array() pour convertir la liste de listes en ndarray.
data_np = np.array(data_list)

# On manipule l'objet list en Python natif, et l'objet ndarray avec NumPy.
print(type(data_list)) # <class 'list'>
print(type(data_np))   # <class 'numpy.ndarray'>
```

##### Sélection d'éléments individuels

```python
# En Python natif
element_python = data_list[2][1]  # 3ème ligne, 2ème colonne
print(f"Python: {element_python}")  # 21

# En NumPy
element_numpy = data_np[2, 1]  # Plus concis !
print(f"NumPy: {element_numpy}")  # 21
```

##### Sélection d'une rangée entière

Pour sélectionner les éléments d'une rangée, la syntaxe est similaire entre Python et NumPy...

```python
# En Python natif
row_python = data_list[1][0:2]
print(f"Python row: {row_python}")
# Python row: [10, 11]

# En NumPy
row_numpy = data_np[1, 0:2]
print(f"NumPy row: {row_numpy}")
# NumPy row: [10 11]
```

La seule différence, c'est que sous NumPy, on utilise les virgules pour séparer les indices des lignes et colonnes.

##### Sélection d'une colonne entière

Pour sélectionner les éléments d'une colonne, c'est une autre histoire...

```python
# En Python natif
# Pour chaque sous-liste, ajoute le 3ème élément à la liste "col_python"
col_python = []
for row in data_list:
  col_python.append(row[2])

print(f"Python column: {col_python}")
# Python column: [2, 12, 22, 32]

# En NumPy
# Parmi toutes les rangées, je veux les éléments de la 3ème colonne.
col_numpy = data_np[:, 2]
print(f"NumPy column: {col_numpy}")
# NumPy column: [ 2 12 22 32]
```

La syntaxe NumPy est beaucoup plus concise et intuitive, surtout pour les opérations sur les colonnes.

#### Techniques de sélection avancées avec NumPy

NumPy offre une grande flexibilité pour sélectionner des données. Explorons quelques techniques courantes :

```python
# Création d'une matrice 4x5
mat = np.array([
    [1, 2, 3, 4, 5],
    [6, 7, 8, 9, 10],
    [11, 12, 13, 14, 15],
    [16, 17, 18, 19, 20]
])
```

##### Slicing (tranches)

La technique du slicing utilise la syntaxe `start:stop:step` pour sélectionner une tranche de données.

```python
# Sélectionner une sous-matrice (lignes 1 à 2, colonnes 2 à 4)
submat = mat[1:3, 2:5]
print("Sous-matrice 2x3:")
print(submat)
# [[ 8  9 10]
#  [13 14 15]]

# Sélectionner une ligne sur deux, et une colonne sur deux
strided = mat[::2, ::2]  # Pas de 2 pour les lignes et les colonnes
print("Sélection avec pas de 2:")
print(strided)
# [[ 1  3  5]
#  [11 13 15]]

# Inverser l'ordre des lignes
reversed_rows = mat[::-1, :]
print("Lignes inversées:")
print(reversed_rows)
# [[16 17 18 19 20]
#  [11 12 13 14 15]
#  [ 6  7  8  9 10]
#  [ 1  2  3  4  5]]
```

##### Indexation par tableaux

NumPy permet d'utiliser des tableaux d'indices pour sélectionner des éléments spécifiques.

```python
# Sélectionner des éléments spécifiques par leurs coordonnées
row_indices = np.array([0, 2, 3])
col_indices = np.array([1, 3, 0])
elements = mat[row_indices, col_indices]  # Éléments (0,1), (2,3), (3,0)
print(f"Éléments sélectionnés par tableaux d'indices: {elements}")
# Éléments sélectionnés par tableaux d'indices: [ 2 14 16]

# Sélectionner plusieurs lignes et colonnes non contiguës
fancy = mat[np.ix_([0, 2], [1, 3])]  # Sous-matrice avec lignes [0,2] et colonnes [1,3]
print("Sélection par ix_:")
print(fancy)
# [[ 2  4]
#  [12 14]]
```

##### Masques booléens

Une des fonctionnalités les plus puissantes de NumPy est l'indexation booléenne.

```python
# Créer un masque (tableau de booléens de même forme que mat)
mask = mat > 10
print("Masque booléen:")
print(mask)
# [[False False False False False]
#  [False False False False False]
#  [ True  True  True  True  True]
#  [ True  True  True  True  True]]

# Utiliser le masque pour sélectionner les éléments > 10
selected = mat[mask]
print(f"Éléments > 10: {selected}")
# Éléments > 10: [11 12 13 14 15 16 17 18 19 20]

# Sélection en une seule ligne
grands = mat[mat > 10]
print(f"Même résultat: {grands}")
# Même résultat: [11 12 13 14 15 16 17 18 19 20]

# Combinaison de conditions
complex_mask = (mat > 5) & (mat < 15)  # Opérateur logique AND (&)
print(f"Éléments entre 5 et 15: {mat[complex_mask]}")
# Éléments entre 5 et 15: [ 6  7  8  9 10 11 12 13 14]

# Où sont les valeurs qui correspondent à une condition?
positions = np.where(mat > 15)
print("Positions des éléments > 15:")
print(positions)  # Retourne un tuple d'indices (lignes, colonnes)
# (array([3, 3, 3, 3, 3]), array([0, 1, 2, 3, 4]))

# Récupérer les valeurs à ces positions
values_at_positions = mat[positions]
print(f"Valeurs à ces positions: {values_at_positions}")
# Valeurs à ces positions: [16 17 18 19 20]
```

##### Modification de sections sélectionnées

Une fois sélectionnées, les données peuvent être modifiées :

```python
# Copie pour ne pas modifier la matrice originale
mat_copy = mat.copy()

# Modifier tous les éléments supérieurs à 15
mat_copy[mat_copy > 15] = 100
print("Après modification des valeurs > 15:")
print(mat_copy)
# [[  1   2   3   4   5]
#  [  6   7   8   9  10]
#  [ 11  12  13  14  15]
#  [100 100 100 100 100]]

# Modifier une sous-matrice
mat_copy[0:2, 0:2] = 0  # Met à zéro le coin supérieur gauche 2x2
print("Après modification de la sous-matrice:")
print(mat_copy)
# [[  0   0   3   4   5]
#  [  0   0   8   9  10]
#  [ 11  12  13  14  15]
#  [100 100 100 100 100]]
```

Exemple concret : analyse des températures extrêmes

```python
# Reprendre notre exemple de températures
temperatures = np.array([
    [19, 18, 20, 21, 23, 24, 22],  # Paris
    [20, 19, 21, 23, 25, 26, 24],  # Lyon
    [24, 23, 25, 26, 28, 29, 27]   # Marseille
])

# Trouver les jours où toutes les villes ont dépassé 22°C
jours_chauds = np.all(temperatures > 22, axis=0)
print(f"Jours où toutes les villes ont dépassé 22°C : {jours_chauds}")
indices_jours_chauds = np.where(jours_chauds)[0]
print(f"Indices de ces jours : {indices_jours_chauds}")

# Trouver la température maximale pour chaque ville
max_par_ville = np.max(temperatures, axis=1)
print(f"Température maximale par ville : {max_par_ville}")

# Trouver quelle ville a eu la température la plus élevée
ville_plus_chaude = np.argmax(max_par_ville)
print(f"Indice de la ville la plus chaude : {ville_plus_chaude}")
```

## Applications pratiques

Voici quelques exemples concrets d'applications de NumPy dans différents domaines :

### Traitement d'images

Une image numérique est simplement un tableau 2D (niveaux de gris) ou 3D (RGB) de valeurs. NumPy est parfait pour manipuler ces données :

```python
# Simuler une petite image en niveaux de gris (5x5 pixels)
image = np.array([
    [50, 50, 50, 50, 50],
    [50, 100, 100, 100, 50],
    [50, 100, 200, 100, 50],
    [50, 100, 100, 100, 50],
    [50, 50, 50, 50, 50]
])

print("Image originale :")
print(image)

# Inversion des couleurs (pour une image 8-bit)
image_inverse = 255 - image
print("\nImage inversée :")
print(image_inverse)

# Augmenter le contraste
image_contraste = np.clip(image * 1.5, 0, 255).astype(int)
print("\nImage contrastée :")
print(image_contraste)
```

### Analyse de données financières

NumPy est largement utilisé en finance pour analyser les séries temporelles de prix :

```python
# Prix quotidiens d'une action sur 10 jours
prix = np.array([100, 102, 104, 103, 105, 107, 108, 109, 110, 112])

# Calculer les rendements quotidiens
rendements = (prix[1:] / prix[:-1] - 1) * 100
print(f"Rendements quotidiens (%) : {rendements}")

# Statistiques sur les rendements
print(f"Rendement moyen : {np.mean(rendements):.2f}%")
print(f"Rendement minimal : {np.min(rendements):.2f}%")
print(f"Rendement maximal : {np.max(rendements):.2f}%")
print(f"Volatilité (écart-type) : {np.std(rendements):.2f}%")
```

### Sciences physiques

NumPy est idéal pour modéliser des phénomènes physiques :

```python
# Modéliser la trajectoire d'un projectile
# Paramètres
g = 9.81  # accélération gravitationnelle (m/s²)
v0 = 20   # vitesse initiale (m/s)
angle = 45  # angle en degrés
angle_rad = np.radians(angle)  # conversion en radians

# Composantes de la vitesse initiale
v0x = v0 * np.cos(angle_rad)
v0y = v0 * np.sin(angle_rad)

# Temps de vol jusqu'à l'impact
temps_vol = 2 * v0y / g
print(f"Temps de vol : {temps_vol:.2f} s")

# Portée horizontale
portee = v0x * temps_vol
print(f"Portée : {portee:.2f} m")

# Calculer la trajectoire
temps = np.linspace(0, temps_vol, 100)
x = v0x * temps
y = v0y * temps - 0.5 * g * temps**2

print(f"Position à t = {temps[50]:.2f} s : ({x[50]:.2f} m, {y[50]:.2f} m)")
```

Il est beaucoup plus simple de sélectionner la donnée avec NumPy qu'en Python natif, lorsqu'on manipule des tableaux de données. Les prochaines ressources mettront en lumière d'autres forces de NumPy, comme la vectorisation des opérations et la vitesse de calcul !

## Ressources

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=xECXZ3tyONo)

**Documentation officielle de Numpy**

[https://docs.scipy.org/doc/numpy/dev/](https://docs.scipy.org/doc/numpy/dev/)
{:.alert-info}

**Une bonne documentation non-officielle**

[https://www.tutorialspoint.com/numpy/numpy_introduction.htm](https://www.tutorialspoint.com/numpy/numpy_introduction.htm)
{:.alert-info}

**Un très bon "cheatsheet"**

[https://www.datacamp.com/cheat-sheet/numpy-cheat-sheet-data-analysis-in-python](https://www.datacamp.com/cheat-sheet/numpy-cheat-sheet-data-analysis-in-python)
{:.alert-info}

## Challenge

<!-- Image inaccessible lors de la conversion : https://ih1.redbubble.net/image.734225262.4737/papergc%2C190x210%2Cw%2Cf8f8f8-pad%2C210x230%2Cf8f8f8.lite-2u1.jpg -->

Crée-toi une copie du notebook ci-après : [01\. Numpy : Introduction](https://colab.research.google.com/github/simplonco/data-1-1-numpy-introduction/blob/main/challenge.ipynb)

Une fois créée, il ne te reste plus qu'à réaliser toutes les missions décrites dans ce notebook.

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

**NumPy allows you to manipulate data in the form of an array. Complete the missions below using NumPy.**

```python
import numpy as np # Here we rename numpy as np, it's shorter, and everybody does that
```

### Mission 1

Display the version of NumPy you are running (as each library, you can use `np.__version__`).

### Mission 2

Create a NumPy array with a length of 3, that contains these 3 floats: 0.8, 0.6, 0.4.

Expected result: `array([0.8, 0.6, 0.4])`

### Mission 3

Create a function that uses the `np.random.random()` function to return an array with 10 random elements, all of which must be greater than 0.25 and less than 1.0.

Example of expected result: `array([0.3897948 , 0.82850041, 0.5499838 , 0.81940137, 0.92175875, 0.89634373, 0.26821861, 0.72376496, 0.81098623, 0.28192741])`

### Mission 4

What does the `np.empty()` method do? Don't just copy the documentation, explain in your own words.

### Mission 5

Create an array filled with only zeros. You can choose the length of this array.

### Mission 6

Create an array filled with 10 random integers.

### Mission 7

Create an array that contains 50 values randomly selected only from these numbers: 0, 1, 2, 3, 4, 5, 6, 7.

### Critères de réussite

* Toutes les missions sont réalisées et testées
* Chaque mission contient des commentaires pour qu'on comprenne la démarche

---

[Voir la solution](solution){:.alert-info}
