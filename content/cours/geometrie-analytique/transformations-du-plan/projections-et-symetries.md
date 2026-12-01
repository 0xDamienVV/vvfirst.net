---
title: Projections et Symétries
order: 3
---

On munit le plan d'un repère $\mathcal{R} = (O, \vec{i}, \vec{j})$. Soient $d$ et $g$ deux droites distinctes passant par $O$ :
- $d$ dirigée par un vecteur $\vec{v} = \begin{pmatrix} \lambda \\ \mu \end{pmatrix}$ ;
- $g$ d'équation cartésienne $\rho x + \sigma y = 0$ *(donc dirigée par $\begin{pmatrix} -\sigma \\ \rho \end{pmatrix}$)*.

# Projections

> [!definition] Définition et matrice de projection
> La **projection** $p$ sur $d$ parallèlement à $g$ associe à tout point $M(x, y)$ le point $M'(x', y') \in d$ tel que $\overrightarrow{MM'}$ est directeur de $g$.  
> Son expression matricielle est $\begin{pmatrix} x' \\ y' \end{pmatrix} = P \begin{pmatrix} x \\ y \end{pmatrix}$, avec :
> $$P = \frac{1}{\lambda\rho + \mu\sigma} \begin{pmatrix} \lambda \\ \mu \end{pmatrix} \begin{pmatrix} \rho & \sigma \end{pmatrix}$$

> [!tip] Propriétés caractéristiques d'une matrice de projection $P \in \mathcal{M}_2(\mathbb{R})$
> - $\det(P) = 0$ *(matrice de [[cours/algebre-lineaire/matrices/rang-et-systemes-lineaires|rang]] $1$)* ;
> - $\operatorname{tr}(P) = 1$ *(le facteur $\frac{1}{\lambda\rho + \mu\sigma}$ normalise la [[cours/algebre-lineaire/matrices/trace-determinant-inversibilite#trace-et-déterminant|trace]] à $1$)*.
>
> De plus, dans la décomposition $P = \frac{1}{\lambda\rho + \mu\sigma}\begin{pmatrix}\lambda \\ \mu\end{pmatrix}\begin{pmatrix}\rho & \sigma\end{pmatrix}$, la colonne $\begin{pmatrix}\lambda \\ \mu\end{pmatrix}$ engendre l'axe de projection $d = \operatorname{Im}(p)$ et la ligne $\begin{pmatrix}\rho & \sigma\end{pmatrix}$ donne l'équation de la direction $g = \ker(p)$ (voir [[cours/algebre-lineaire/applications-lineaires/image-et-noyau|image et noyau]]). Les valeurs propres d'une projection sont $0$ et $1$ (voir [[cours/algebre-lineaire/diagonalisation/valeurs-et-vecteurs-propres#cas-particuliers-importants|valeurs propres]]).

### Exemples
1. **Trouver la matrice :** projection $p$ sur $d : 3x + y = 0$ (vecteur directeur $\begin{pmatrix} 1 \\ -3 \end{pmatrix}$) parallèlement à $g : y = x \Leftrightarrow x - y = 0$ :
   $$P = \frac{1}{1\cdot 1 + (-3)(-1)} \begin{pmatrix} 1 \\ -3 \end{pmatrix} \begin{pmatrix} 1 & -1 \end{pmatrix} = \frac{1}{4} \begin{pmatrix} 1 & -1 \\ -3 & 3 \end{pmatrix} = \begin{pmatrix} \frac{1}{4} & -\frac{1}{4} \\ -\frac{3}{4} & \frac{3}{4} \end{pmatrix}$$
2. **Reconnaître une projection :** soit $\begin{cases} x' = \frac{1}{7}x + \frac{2}{7}y \\ y' = \frac{3}{7}x + \frac{6}{7}y \end{cases}$.  
   La matrice $P = \frac{1}{7}\begin{pmatrix} 1 & 2 \\ 3 & 6 \end{pmatrix} = \frac{1}{7}\begin{pmatrix} 1 \\ 3 \end{pmatrix}\begin{pmatrix} 1 & 2 \end{pmatrix}$ vérifie $\operatorname{tr}(P) = 1$ et $\det(P) = 0$.  
   C'est la projection sur $d = \operatorname{Vect}\big((1, 3)\big)$ (soit $y - 3x = 0$) parallèlement à $g : x + 2y = 0$.

# Symétries

> [!definition] Définition et matrice de symétrie
> La **symétrie** $s$ par rapport à $d$ parallèlement à $g$ associe à $M(x, y)$ le point $M'(x', y')$ tel que $p(M)$ soit le milieu de $[MM']$ :
> $$\frac{1}{2}\left(\begin{pmatrix} x \\ y \end{pmatrix} + \begin{pmatrix} x' \\ y' \end{pmatrix}\right) = P\begin{pmatrix} x \\ y \end{pmatrix} \implies \begin{pmatrix} x' \\ y' \end{pmatrix} = S\begin{pmatrix} x \\ y \end{pmatrix}$$
> avec :
> $$S = 2P - I_2 \qquad \Longleftrightarrow \qquad P = \frac{1}{2}(I_2 + S)$$
> où $P$ est appelée la **matrice de projection associée** à $S$.

> [!tip] Propriétés caractéristiques d'une matrice de symétrie $S \in \mathcal{M}_2(\mathbb{R})$
> - $\operatorname{tr}(S) = 0$ ;
> - $\det(S) = -1$.

### Exemples
1. **Trouver la matrice :** symétrie $s$ par rapport à $d : 3x + y = 0$ parallèlement à $g : y = x$. En réutilisant $P = \frac{1}{4}\begin{pmatrix} 1 & -1 \\ -3 & 3 \end{pmatrix}$ :
   $$S = 2P - I_2 = \frac{1}{2}\begin{pmatrix} 1 & -1 \\ -3 & 3 \end{pmatrix} - \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} -\frac{1}{2} & -\frac{1}{2} \\ -\frac{3}{2} & \frac{1}{2} \end{pmatrix}$$
2. **Reconnaître une symétrie :** soit $S = \begin{pmatrix} 2 & 3 \\ -1 & -2 \end{pmatrix}$. On vérifie $\operatorname{tr}(S) = 0$ et $\det(S) = -4 + 3 = -1$ : c'est une symétrie.  
   Calculons la projection associée $P$ :
   $$P = \frac{1}{2}(I_2 + S) = \frac{1}{2}\begin{pmatrix} 3 & 3 \\ -1 & -1 \end{pmatrix} = \begin{pmatrix} \frac{3}{2} \\ -\frac{1}{2} \end{pmatrix} \begin{pmatrix} 1 & 1 \end{pmatrix}$$
   On lit directement que $s$ est la symétrie par rapport à $d = \operatorname{Vect}\big((3, -1)\big)$ (soit $x + 3y = 0$) parallèlement à $g : x + y = 0$.
