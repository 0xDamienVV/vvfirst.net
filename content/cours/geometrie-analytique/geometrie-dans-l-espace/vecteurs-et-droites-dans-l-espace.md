---
title: Vecteurs et Droites dans l'Espace
order: 1
---

On munit l'espace d'un [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère]] $\mathcal{R} = (O, \vec{i}, \vec{j}, \vec{k})$. Tout point $M$ et tout [[cours/geometrie-analytique/vecteurs/definition-et-operations|vecteur]] $\vec{u}$ sont repérés par trois coordonnées $(x, y, z) \in \mathbb{R}^3$.

# Colinéarité et coplanarité (plans vectoriels)

## Colinéarité dans $\mathbb{R}^3$
Deux vecteurs $\vec{u} = \begin{pmatrix} \alpha \\ \beta \\ \gamma \end{pmatrix}$ ($\vec{u} \neq \vec{0}$) et $\vec{w} = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$ sont **colinéaires** si et seulement si $\exists t \in \mathbb{R},\ \vec{w} = t\vec{u}$, ce qui équivaut à l'annulation des trois [[cours/geometrie-analytique/coordonnees-et-reperes/produit-scalaire-et-determinant#déterminant-en-2d|déterminants $2\times 2$]] extraits :
$$\begin{vmatrix} x & \alpha \\ y & \beta \end{vmatrix} = 0, \qquad \begin{vmatrix} x & \alpha \\ z & \gamma \end{vmatrix} = 0, \qquad \begin{vmatrix} y & \beta \\ z & \gamma \end{vmatrix} = 0$$

## Plan vectoriel $\operatorname{Vect}(\vec{u}, \vec{v})$
Soient $\vec{u} = \begin{pmatrix} \alpha \\ \beta \\ \gamma \end{pmatrix}$ et $\vec{v} = \begin{pmatrix} \lambda \\ \mu \\ \sigma \end{pmatrix}$ deux vecteurs **non colinéaires**.  
Un vecteur $\vec{w} = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$ appartient au [[cours/algebre-lineaire/espaces-vectoriels/structure-et-sous-espaces|plan vectoriel]] $V = \operatorname{Vect}(\vec{u}, \vec{v})$ si et seulement si $\vec{u}, \vec{v}, \vec{w}$ sont coplanaires, c'est-à-dire :
$$\exists s, t \in \mathbb{R},\ \vec{w} = s\vec{u} + t\vec{v} \quad \Longleftrightarrow \quad \begin{vmatrix} \alpha & \lambda & x \\ \beta & \mu & y \\ \gamma & \sigma & z \end{vmatrix} = 0$$
En développant ce déterminant $3\times 3$ (ou en éliminant $s$ et $t$), on obtient une **équation cartésienne** du plan vectoriel de la forme $ax + by + cz = 0$.

# Droites dans l'espace

Une droite $d$ de l'espace est déterminée par un point $A(x_A, y_A, z_A)$ et un vecteur directeur non nul $\vec{u} = \begin{pmatrix} u_x \\ u_y \\ u_z \end{pmatrix}$.

> [!definition] Équations d'une droite dans l'espace
> - **Équations paramétriques :**
>   $$d : \begin{cases} x = x_A + t\,u_x \\ y = y_A + t\,u_y \\ z = z_A + t\,u_z \end{cases} \qquad (t \in \mathbb{R})$$
> - **Équations cartésiennes (forme fractionnaire) :** si $u_x, u_y, u_z$ sont tous non nuls, on élimine $t$ :
>   $$d : \frac{x - x_A}{u_x} = \frac{y - y_A}{u_y} = \frac{z - z_A}{u_z}$$
>   Si l'une des composantes de $\vec{u}$ est nulle (par ex. $u_z = 0$), on obtient un **système de deux équations** (par ex. $\frac{x - x_A}{u_x} = \frac{y - y_A}{u_y}$ et $z = z_A$).

> [!warning] Une droite dans $\mathbb{R}^3$ nécessite **deux** équations cartésiennes !
> Contrairement au [[cours/geometrie-analytique/droites-en-coordonnees/equations-cartesiennes-et-parametriques|plan $\mathbb{R}^2$]], une seule équation linéaire $ax + by + cz = d$ définit un **plan** dans $\mathbb{R}^3$, et non une droite. Une droite est l'intersection de deux plans non parallèles.

### Intersections avec les plans de coordonnées
Pour étudier la position d'une droite $d$ par rapport aux plans de coordonnées :
- $(Oxy) : z = 0$
- $(Oxz) : y = 0$
- $(Oyz) : x = 0$

On remplace la coordonnée nulle dans les équations de $d$ pour trouver le point d'intersection (ou constater que $d$ est parallèle au plan, voire contenue dedans).
