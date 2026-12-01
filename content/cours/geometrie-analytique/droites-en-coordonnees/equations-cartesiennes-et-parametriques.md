---
title: Équations Cartésiennes et Paramétriques
order: 1
---

# Équations cartésiennes

> [!definition] Définition
> Dans un [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère]] quelconque $\mathcal{R} = (O, \vec{i}, \vec{j})$, toute droite $d$ admet une **équation cartésienne** de la forme :
> $$ax + by = c \qquad \text{avec } (a, b) \neq (0, 0)$$
> Le couple $(a, b)$ détermine la **direction** de $d$, et $c$ détermine sa **position**.

## Forme réduite et pente (en repère orthonormé direct)
Si $b \neq 0$, on peut isoler $y$ pour obtenir la **forme réduite** :
$$y = mx + p$$
où $m = -\frac{a}{b}$ est la **pente** (ou coefficient directeur). Si $\theta \in \left]-\frac{\pi}{2}, \frac{\pi}{2}\right[$ est l'angle d'inclinaison de la droite par rapport à l'axe des abscisses, alors :
$$m = \tan\theta$$
Si $b = 0$, la droite est verticale ($x = \text{constante}$) et sa pente est dite « infinie ».

## Lien avec les vecteurs directeurs et normaux

Soit $A(x_A, y_A)$ un point de $d$ (donc $ax_A + by_A = c$). Alors :
$$ax + by = c \Longleftrightarrow a(x - x_A) + b(y - y_A) = 0$$

- **En repère quelconque :** le vecteur $\vec{u}\begin{pmatrix} -b \\ a \end{pmatrix}$ est un **vecteur directeur** de $d$.  
  En effet, $M(x, y) \in d \Longleftrightarrow \overrightarrow{AM}$ et $\vec{u}$ sont colinéaires $\Longleftrightarrow \begin{vmatrix} x - x_A & -b \\ y - y_A & a \end{vmatrix} = a(x - x_A) + b(y - y_A) = 0$ (voir [[cours/geometrie-analytique/coordonnees-et-reperes/produit-scalaire-et-determinant#aire-orientée-et-déterminant|déterminant]]).  
  Plus généralement, tout vecteur $\vec{v}\begin{pmatrix} \alpha \\ \beta \end{pmatrix}$ est directeur de $d$ si et seulement si $a\alpha + b\beta = 0$.

- **En repère orthonormé uniquement :** le vecteur $\vec{n}\begin{pmatrix} a \\ b \end{pmatrix}$ est un **vecteur normal** (orthogonal) à $d$, et l'équation s'écrit $\overrightarrow{OM} \cdot \vec{n} = c$ (soit $\overrightarrow{AM} \cdot \vec{n} = 0$, voir [[cours/geometrie-analytique/droites-vectorielles-et-normales/equations-normales|équations normales]]).

### Exemple
Trouver une équation cartésienne de $(AB)$ avec $A(2, 0)$ et $B(3, 4)$ :  
$\overrightarrow{AB}\begin{pmatrix} 1 \\ 4 \end{pmatrix}$ est un vecteur directeur, donc on peut prendre $-b = 1$ et $a = 4$, d'où $(AB) : 4x - y = c$.  
En remplaçant par $A(2, 0)$, on obtient $c = 4(2) - 0 = 8$, donc $(AB) : 4x - y = 8$.

# Résumé : équations paramétriques, distance et demi-plans

| En repère quelconque | Signification |
|:---|:---|
| $ax + by = c$ | Équation cartésienne de $d$ |
| $\begin{cases} x = x_A + t\alpha \\ y = y_A + t\beta \end{cases},\ t \in \mathbb{R}$ | Équations paramétriques de $d$ passant par $A(x_A, y_A)$ et de vecteur directeur $\vec{v}\begin{pmatrix} \alpha \\ \beta \end{pmatrix}$ |
| $\vec{u}\begin{pmatrix} -b \\ a \end{pmatrix}$ | Un vecteur directeur de $d$ |

Si le repère $\mathcal{R}$ est **orthonormé**, on a en plus :
- $\vec{n}\begin{pmatrix} a \\ b \end{pmatrix}$ est un **vecteur normal** à $d$ ;
- **Distance** $\delta$ d'un point $M(x, y)$ à la droite $d$ :
  $$\delta = \frac{|ax + by - c|}{\sqrt{a^2 + b^2}}$$
- **Demi-plans :**
  - $ax + by > c$ : demi-plan ouvert vers lequel pointe $\vec{n}$ ;
  - $ax + by < c$ : demi-plan ouvert vers lequel pointe $-\vec{n}$.
