---
title: Plans et Positions Relatives
order: 2
---

# Équations d'un plan dans l'espace

Un plan $\pi$ de l'espace est déterminé par un point $A(x_A, y_A, z_A)$ et deux vecteurs directeurs **non colinéaires** $\vec{u} = \begin{pmatrix} u_x \\ u_y \\ u_z \end{pmatrix}$ et $\vec{v} = \begin{pmatrix} v_x \\ v_y \\ v_z \end{pmatrix}$ (ou par trois points non alignés $A, B, C$ avec $\vec{u} = \overrightarrow{AB}, \vec{v} = \overrightarrow{AC}$).

> [!definition] Équations d'un plan
> - **Équations paramétriques :**
>   $$\pi : \begin{cases} x = x_A + s\,u_x + t\,v_x \\ y = y_A + s\,u_y + t\,v_y \\ z = z_A + s\,u_z + t\,v_z \end{cases} \qquad (s, t \in \mathbb{R})$$
> - **Équation cartésienne :** $M(x, y, z) \in \pi \iff \overrightarrow{AM} \in \operatorname{Vect}(\vec{u}, \vec{v})$, soit :
>   $$\begin{vmatrix} u_x & v_x & x - x_A \\ u_y & v_y & y - y_A \\ u_z & v_z & z - z_A \end{vmatrix} = 0 \quad \Longleftrightarrow \quad ax + by + cz = d$$
>   avec $(a, b, c) \neq (0, 0, 0)$.

### Passer de l'équation cartésienne aux vecteurs directeurs
Étant donné $\pi : ax + by + cz = d$ :
- Un point $A \in \pi$ est n'importe quelle solution particulière de $ax + by + cz = d$.
- Deux vecteurs directeurs non colinéaires $\vec{u}, \vec{v}$ sont deux solutions non proportionnelles de l'équation homogène associée $ax + by + cz = 0$.

# Vecteur normal et distance d'un point à un plan

On suppose désormais que le repère $\mathcal{R} = (O, \vec{i}, \vec{j}, \vec{k})$ est **orthonormé**.

> [!definition] Vecteur normal et distance point-plan
> Pour un plan d'équation cartésienne $\pi : ax + by + cz = d$ :
> - Le vecteur $\vec{n} = \begin{pmatrix} a \\ b \\ c \end{pmatrix}$ est un **vecteur normal** à $\pi$ (il est orthogonal à tout vecteur directeur de $\pi$).
> - La **distance** d'un point $M(x_M, y_M, z_M)$ au plan $\pi$ vaut :
>   $$\delta(M, \pi) = \frac{|a x_M + b y_M + c z_M - d|}{\sqrt{a^2 + b^2 + c^2}}$$

*(Analogie directe avec la [[cours/geometrie-analytique/droites-vectorielles-et-normales/equations-normales|droite normale et distance en 2D]].)*

# Positions relatives dans l'espace

## 1. Droite $d$ (dirigée par $\vec{u}$) et plan $\pi$ ($ax + by + cz = d$)
- **$d \parallel \pi$** $\iff$ $\vec{u}$ est vecteur directeur de $\pi$ $\iff a u_x + b u_y + c u_z = 0$ (en repère orthonormé : $\vec{u} \cdot \vec{n} = 0$).
  - Si un point $A \in d$ appartient aussi à $\pi$, alors $d \subset \pi$ ; sinon $d \cap \pi = \emptyset$.
- Sinon, $d$ et $\pi$ sont **sécants** en un unique point (trouvé en injectant les équations paramétriques de $d$ dans l'équation cartésienne de $\pi$).

## 2. Deux plans $\pi_1 : a_1 x + b_1 y + c_1 z = d_1$ et $\pi_2 : a_2 x + b_2 y + c_2 z = d_2$
- **Parallèles** $\iff$ $(a_1, b_1, c_1)$ et $(a_2, b_2, c_2)$ sont proportionnels (confondus si $d_1, d_2$ le sont dans le même rapport, strictement parallèles sinon).
- **Sécants** $\iff$ $(a_1, b_1, c_1)$ et $(a_2, b_2, c_2)$ ne sont pas proportionnels : leur intersection $\pi_1 \cap \pi_2$ est une **droite** (obtenue en résolvant le système des deux équations avec un paramètre libre $t$).

## 3. Trois plans (système linéaire $3 \times 3$)
L'intersection $\pi_1 \cap \pi_2 \cap \pi_3$ correspond aux solutions du [[cours/algebre-lineaire/matrices/rang-et-systemes-lineaires|système linéaire]] de $3$ équations à $3$ inconnues :
- **Rang $3$ :** un unique point.
- **Rang $2$ compatible :** une droite (les $3$ plans contiennent une droite commune).
- **Rang $1$ compatible :** un plan (les $3$ plans sont confondus).
- **Système incompatible :** intersection vide (plans parallèles, ou prisme triangulaire où chaque paire se coupe selon une droite parallèle aux autres).
