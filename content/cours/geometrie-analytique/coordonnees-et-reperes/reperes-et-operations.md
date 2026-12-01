---
title: Repères et Opérations
order: 1
---

> [!definition] Définition
> Un **repère** du plan est un triplet $\mathcal{R} = (O, \vec{i}, \vec{j})$ où :
> - $O$ est un point appelé **origine** ;
> - $\vec{i}$ et $\vec{j}$ sont deux [[cours/geometrie-analytique/vecteurs/definition-et-operations|vecteurs]] **[[cours/geometrie-analytique/vecteurs/definition-et-operations#colinéarité-et-combinaisons-linéaires|non colinéaires]]** appelés **vecteurs de base** (ils forment une [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base|base]] du plan).
>
> On dit que le repère $\mathcal{R}$ est :
> - **orthonormé** si $\|\vec{i}\| = \|\vec{j}\| = 1$ et $\vec{i} \cdot \vec{j} = 0$ ;
> - **direct** si l'angle orienté de $\vec{i}$ vers $\vec{j}$ est positif (sens anti-horaire), et **indirect** s'il est négatif.

# Coordonnées des vecteurs et des points

Le plan étant muni d'un repère $\mathcal{R} = (O, \vec{i}, \vec{j})$ :
- Les **coordonnées d'un vecteur** $\vec{u}$ sont l'unique couple $(x, y)$ tel que $\vec{u} = x\vec{i} + y\vec{j}$, noté en colonne $\vec{u} \begin{pmatrix} x \\ y \end{pmatrix}$.
- Les **coordonnées d'un point** $M$ sont celles du vecteur $\overrightarrow{OM}$, notées en ligne $M(x_M, y_M)$.

> [!warning] Notation : vecteur vs point
> On distingue un objet géométrique de ses coordonnées : $\vec{u}$ n'est pas égal à $\begin{pmatrix} x \\ y \end{pmatrix}$ (c'est sa représentation dans $\mathcal{R}$), et l'on écrit les vecteurs en colonne $\begin{pmatrix} x \\ y \end{pmatrix}$ et les points en ligne $(x_M, y_M)$.

# Opérations en coordonnées

Soient $\vec{u}\begin{pmatrix} x \\ y \end{pmatrix}$, $\vec{v}\begin{pmatrix} x' \\ y' \end{pmatrix}$, $M(x_M, y_M)$, $N(x_N, y_N)$ et $t \in \mathbb{R}$ :

| Objet | Coordonnées dans $\mathcal{R}$ |
|:---|:---|
| Somme $\vec{u} + \vec{v}$ | $\begin{pmatrix} x + x' \\ y + y' \end{pmatrix}$ |
| Multiplication scalaire $t\vec{u}$ | $\begin{pmatrix} tx \\ ty \end{pmatrix}$ |
| Vecteur $\overrightarrow{MN}$ | $\begin{pmatrix} x_N - x_M \\ y_N - y_M \end{pmatrix}$ |
| Milieu $P$ du segment $[MN]$ | $\left(\frac{x_M + x_N}{2},\ \frac{y_M + y_N}{2}\right)$ |
