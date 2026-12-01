---
title: Bases et Changement de Base
order: 2
---

# Bases et coordonnées dans $\mathbb{R}^2$

> [!definition] Définition
> Deux vecteurs $v_1, v_2 \in \mathbb{R}^2$ qui ne sont **pas colinéaires** forment une **base** $\mathcal{B} = (v_1, v_2)$ de $\mathbb{R}^2$.  
> Dans ce cas, tout vecteur $v \in \mathbb{R}^2$ se décompose de manière **unique** sous la forme :
> $$v = t_1 v_1 + t_2 v_2 \quad (t_1, t_2 \in \mathbb{R})$$
> Le couple $(t_1, t_2)$ forme les **coordonnées** de $v$ dans la base $\mathcal{B}$, et on note la matrice colonne correspondante :
> $$[v]_{\mathcal{B}} = \begin{pmatrix} t_1 \\ t_2 \end{pmatrix}$$

## Base canonique

Les vecteurs $e_1 = (1, 0)$ et $e_2 = (0, 1)$ forment une base de $\mathbb{R}^2$ appelée **base canonique**, notée $\mathcal{B}_{\text{can}}$.  
Pour tout vecteur $v = (x, y) \in \mathbb{R}^2$, on a $v = x(1, 0) + y(0, 1)$, donc :
$$[v]_{\mathcal{B}_{\text{can}}} = \begin{pmatrix} x \\ y \end{pmatrix}$$

# Matrice de passage et changement de base

Soit $\mathcal{B} = (v_1, v_2)$ une base de $\mathbb{R}^2$, avec $v_1 = (\alpha, \beta)$ et $v_2 = (\gamma, \delta)$.  
Pour un vecteur $v = (x, y) \in \mathbb{R}^2$, trouver ses coordonnées $[v]_{\mathcal{B}} = \begin{pmatrix} t_1 \\ t_2 \end{pmatrix}$ revient à résoudre :
$$(x, y) = t_1(\alpha, \beta) + t_2(\gamma, \delta) \Longleftrightarrow \begin{cases} x = t_1 \alpha + t_2 \gamma \\ y = t_1 \beta + t_2 \delta \end{cases} \Longleftrightarrow \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} \alpha & \gamma \\ \beta & \delta \end{pmatrix} \begin{pmatrix} t_1 \\ t_2 \end{pmatrix}$$

> [!definition] Matrice de passage
> La [[cours/algebre-lineaire/matrices/definition-et-operations|matrice]] $P = \big([v_1]_{\mathcal{B}_{\text{can}}} \mid [v_2]_{\mathcal{B}_{\text{can}}}\big) = \begin{pmatrix} \alpha & \gamma \\ \beta & \delta \end{pmatrix}$ est appelée la **matrice de passage** de $\mathcal{B}_{\text{can}}$ à $\mathcal{B}$.  
> Comme $v_1$ et $v_2$ forment une base de $\mathbb{R}^2$ (ils ne sont pas colinéaires), $\det(P) \neq 0$, donc $P$ est toujours **[[cours/algebre-lineaire/matrices/trace-determinant-inversibilite#inversibilité|inversible]]**.

On obtient ainsi les deux formules fondamentales de changement de base :
$$[v]_{\mathcal{B}_{\text{can}}} = P \, [v]_{\mathcal{B}} \qquad \text{et} \qquad [v]_{\mathcal{B}} = P^{-1} \, [v]_{\mathcal{B}_{\text{can}}}$$

### Exemple
Soient $v_1 = (3, 1)$ et $v_2 = (-1, 1)$. La famille $\mathcal{B} = (v_1, v_2)$ est une base de $\mathbb{R}^2$ car $\det(P) = 3 \cdot 1 - (-1) \cdot 1 = 4 \neq 0$.

1. **Matrice de passage et son inverse :**
   $$P = \begin{pmatrix} 3 & -1 \\ 1 & 1 \end{pmatrix}, \qquad P^{-1} = \frac{1}{4} \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix} = \begin{pmatrix} \frac{1}{4} & \frac{1}{4} \\ -\frac{1}{4} & \frac{3}{4} \end{pmatrix}$$
2. **Coordonnées d'un vecteur $v = (x, y)$ dans $\mathcal{B}$ :**
   $$[v]_{\mathcal{B}} = P^{-1} [v]_{\mathcal{B}_{\text{can}}} = \frac{1}{4} \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \frac{1}{4} \begin{pmatrix} x + y \\ -x + 3y \end{pmatrix}$$
   Ce qui signifie que :
   $$(x, y) = \frac{1}{4}(x+y)\,v_1 + \frac{1}{4}(-x+3y)\,v_2$$
3. **Application numérique :** pour $v = (7, 1)$, on trouve $[(7, 1)]_{\mathcal{B}} = \frac{1}{4} \begin{pmatrix} 8 \\ -4 \end{pmatrix} = \begin{pmatrix} 2 \\ -1 \end{pmatrix}$, soit $(7, 1) = 2(3, 1) - 1(-1, 1)$.
