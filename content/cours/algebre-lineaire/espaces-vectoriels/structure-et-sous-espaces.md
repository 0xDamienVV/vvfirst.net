---
title: Structure Vectorielle et Sous-Espaces
order: 1
---

# Structure vectorielle de $\mathbb{R}^2$

On considère l'ensemble $\mathbb{R}^2 = \{(x, y) \mid x, y \in \mathbb{R}\}$ (dont on écrit souvent les éléments en colonne $\begin{pmatrix} x \\ y \end{pmatrix}$).  
On le munit de deux opérations (voir [[cours/geometrie-analytique/vecteurs/definition-et-operations|vecteurs]]) :
- **Addition vectorielle :** $(x, y) + (x', y') = (x + x', y + y')$
- **Multiplication par un scalaire :** pour $t \in \mathbb{R}$, $t(x, y) = (tx, ty)$

Ces deux opérations permettent de former des **[[cours/geometrie-analytique/vecteurs/definition-et-operations#colinéarité-et-combinaisons-linéaires|combinaisons linéaires]]** de vecteurs : $t_1 v_1 + t_2 v_2$ avec $t_1, t_2 \in \mathbb{R}$.

# Sous-espaces engendrés

## Engendré par un vecteur

Soit $v_1 \in \mathbb{R}^2$. L'ensemble des multiples scalaires de $v_1$ est noté :
$$\operatorname{Vect}(v_1) = \{t_1 v_1 \mid t_1 \in \mathbb{R}\}$$

- Si $v_1 = (0, 0)$, alors $\operatorname{Vect}(v_1) = \{(0, 0)\}$.
- Si $v_1 \neq (0, 0)$, alors $\operatorname{Vect}(v_1)$ est une **droite vectorielle** (une droite passant par l'origine $(0, 0)$). On dit que $v_1$ est une **base** de $\operatorname{Vect}(v_1)$.  
  Pour tout $k \in \mathbb{R}^*$, on a $\operatorname{Vect}(k v_1) = \operatorname{Vect}(v_1)$.

> [!tip] Équation cartésienne d'une droite vectorielle
> Si $v_1 = (\alpha, \beta) \neq (0, 0)$, un vecteur $(x, y)$ appartient à $\operatorname{Vect}(v_1)$ si et seulement s'il est [[cours/geometrie-analytique/vecteurs/definition-et-operations#colinéarité-et-combinaisons-linéaires|colinéaire]] à $(\alpha, \beta)$, ce qui se traduit par un [[cours/algebre-lineaire/matrices/trace-determinant-inversibilite#trace-et-déterminant|déterminant]] nul :
> $$(x, y) \in \operatorname{Vect}((\alpha, \beta)) \Longleftrightarrow \begin{vmatrix} x & \alpha \\ y & \beta \end{vmatrix} = 0 \Longleftrightarrow \beta x - \alpha y = 0$$
> C'est bien l'équation d'une droite passant par l'origine.

### Exemple
Soit $v_1 = (3, 1)$. Alors :
$$\operatorname{Vect}((3, 1)) = \{(3t, t) \mid t \in \mathbb{R}\} = \{(x, y) \in \mathbb{R}^2 \mid x - 3y = 0\}$$

## Engendré par deux vecteurs

Soient $v_1, v_2 \in \mathbb{R}^2$. On définit :
$$\operatorname{Vect}(v_1, v_2) = \{t_1 v_1 + t_2 v_2 \mid t_1, t_2 \in \mathbb{R}\}$$

Trois cas se présentent :
1. Si $v_1 = v_2 = (0, 0)$, alors $\operatorname{Vect}(v_1, v_2) = \{(0, 0)\}$.
2. Si $v_1$ et $v_2$ sont **colinéaires** (sans être tous deux nuls, c'est-à-dire $v_2 = t_1 v_1$ avec $v_1 \neq (0, 0)$, ou $v_1 = t_1 v_2$ avec $v_2 \neq (0, 0)$), alors $\operatorname{Vect}(v_1, v_2)$ est une **droite vectorielle**.
3. Si $v_1$ et $v_2$ ne sont **pas colinéaires**, alors $\operatorname{Vect}(v_1, v_2) = \mathbb{R}^2$. On dit que $\mathcal{B} = (v_1, v_2)$ est une [[bases-et-changement-de-base|base]] de $\mathbb{R}^2$.

# Classification des sous-espaces vectoriels de $\mathbb{R}^2$

> [!definition] Définition
> Soit $V \subset \mathbb{R}^2$. On dit que $V$ est un **sous-espace vectoriel** de $\mathbb{R}^2$ si $V$ est l'un des trois types suivants :
> - $\{(0, 0)\}$ *(dimension $0$)*
> - Une **droite vectorielle** $\operatorname{Vect}(v_1)$ avec $v_1 \neq (0, 0)$ *(dimension $1$)*
> - $\mathbb{R}^2$ tout entier *(dimension $2$)*
