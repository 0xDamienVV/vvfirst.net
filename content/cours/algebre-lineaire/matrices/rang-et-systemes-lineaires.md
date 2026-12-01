---
title: Rang et Systèmes Linéaires
order: 3
---

# Rang d'une matrice de $\mathcal{M}_2(\mathbb{R})$

On classe les matrices de $\mathcal{M}_2(\mathbb{R})$ selon leur **rang**, noté $\operatorname{rg}(A)$, qui vaut $0$, $1$ ou $2$ :

| Rang | Condition sur $A$ | Caractérisation algébrique |
|:---:|:---|:---|
| $\operatorname{rg}(A) = 0$ | La matrice nulle $\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$ uniquement | $A = 0$ |
| $\operatorname{rg}(A) = 1$ | Matrice non nulle dont les deux colonnes (et les deux lignes) sont multiples l'une de l'autre | $A \neq 0$ et $\det(A) = 0$ |
| $\operatorname{rg}(A) = 2$ | Les deux colonnes (et les deux lignes) ne sont pas multiples l'une de l'autre | $\det(A) \neq 0$ ($A$ inversible) |

> [!tip] Rang d'un multiple scalaire
> Pour tout $d \in \mathbb{R}$ et $A \in \mathcal{M}_2(\mathbb{R})$ :
> $$\operatorname{rg}(dA) = \begin{cases} 0 & \text{si } d = 0 \\ \operatorname{rg}(A) & \text{si } d \neq 0 \end{cases}$$

## Décomposition colonne-ligne (rang $1$)

Toute matrice $A \in \mathcal{M}_2(\mathbb{R})$ de **rang $1$** peut s'écrire comme le produit d'une matrice colonne par une matrice ligne (cette décomposition n'est pas unique).

### Exemples
- $A = \begin{pmatrix} -2 & 2 \\ 1 & 6 \end{pmatrix}$ : $\det(A) = -12 - 2 = -14 \neq 0$ et $\operatorname{tr}(A) = 4$, donc $\operatorname{rg}(A) = 2$.
- $A = \begin{pmatrix} 2 & 4 \\ 3 & 6 \end{pmatrix}$ : $\det(A) = 12 - 12 = 0$ et $A \neq 0$, donc $\operatorname{rg}(A) = 1$.  
  Décomposition colonne-ligne :
  $$A = \begin{pmatrix} 2 \\ 3 \end{pmatrix} \begin{pmatrix} 1 & 2 \end{pmatrix} = \begin{pmatrix} 1 \\ \frac{3}{2} \end{pmatrix} \begin{pmatrix} 2 & 4 \end{pmatrix}$$
- $A = \begin{pmatrix} 1 & -2 \\ -3 & 6 \end{pmatrix}$ : $\det(A) = 0$ et $\operatorname{tr}(A) = 7$, donc $\operatorname{rg}(A) = 1$.  
  Décomposition : $A = \begin{pmatrix} 1 \\ -3 \end{pmatrix} \begin{pmatrix} 1 & -2 \end{pmatrix}$.

# Représentation des systèmes linéaires

Un système linéaire de deux équations à deux inconnues peut s'interpréter de deux manières :

1. **Vue géométrique (avec des [[cours/geometrie-analytique/droites-en-coordonnees/equations-cartesiennes-et-parametriques|droites]]) :**
   $$\begin{cases} 2x - 3y = 3 \\ 4x - y = -1 \end{cases} \Longleftrightarrow \begin{cases} y = \frac{2}{3}x - 1 \\ y = 4x + 1 \end{cases}$$
   La solution $(x, y)$ est le point d'intersection des deux droites dans le plan.

2. **Vue matricielle :**
   $$\begin{cases} 2x - 3y = 3 \\ 4x - y = -1 \end{cases} \Longleftrightarrow \begin{pmatrix} 2 & -3 \\ 4 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 3 \\ -1 \end{pmatrix}$$
   En posant $A = \begin{pmatrix} 2 & -3 \\ 4 & -1 \end{pmatrix}$, on a $\det(A) = -2 - (-12) = 10 \neq 0$.  
   Comme $A$ est [[trace-determinant-inversibilite#inversibilité|inversible]], on multiplie à gauche par $A^{-1}$ :
   $$\begin{pmatrix} x \\ y \end{pmatrix} = A^{-1} \begin{pmatrix} 3 \\ -1 \end{pmatrix} = \frac{1}{10} \begin{pmatrix} -1 & 3 \\ -4 & 2 \end{pmatrix} \begin{pmatrix} 3 \\ -1 \end{pmatrix} = \frac{1}{10} \begin{pmatrix} -6 \\ -14 \end{pmatrix} = \begin{pmatrix} -\frac{3}{5} \\ -\frac{7}{5} \end{pmatrix}$$
