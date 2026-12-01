---
title: Limites en un Point et Équivalents
order: 3
---

# Limites à gauche et à droite

Soit $x_0 \in \mathbb{R}$ et $L \in \mathbb{R}$.
- **Limite à gauche :** $\lim_{x \to x_0^-} f(x) = L \Longleftrightarrow \forall \varepsilon > 0,\ \exists \delta(\varepsilon) > 0 \text{ tel que } x_0 - \delta < x < x_0 \implies |f(x) - L| < \varepsilon$.
- **Limite à droite :** $\lim_{x \to x_0^+} f(x) = L \Longleftrightarrow \forall \varepsilon > 0,\ \exists \delta(\varepsilon) > 0 \text{ tel que } x_0 < x < x_0 + \delta \implies |f(x) - L| < \varepsilon$.

> [!definition] Théorème d'existence de la limite en $x_0$
> $$\lim_{x \to x_0} f(x) = L \quad \Longleftrightarrow \quad \lim_{x \to x_0^-} f(x) = \lim_{x \to x_0^+} f(x) = L$$
> *(Valable aussi lorsque $L = +\infty$ ou $L = -\infty$).*

# Infiniment petits équivalents (IPE)

En comparant les aires sur le cercle trigonométrique ($\triangle OQP \subset \widehat{OIP} \subset \triangle OIT$), on montre par le théorème des deux gendarmes la limite fondamentale :
$$\lim_{x \to 0} \frac{\sin(x)}{x} = 1$$

> [!definition] Définition
> Soient $f$ et $g$ deux fonctions définies au voisinage de $x_0$. On dit que $f$ et $g$ sont des **infiniment petits équivalents** (IPE) au voisinage de $x_0$, noté $f \sim g$, si :
> 1. $\lim_{x \to x_0} f(x) = \lim_{x \to x_0} g(x) = 0$ *(infiniment petits)* ;
> 2. $\lim_{x \to x_0} \frac{f(x)}{g(x)} = 1$ *(équivalents)*.

## Équivalents usuels au voisinage de $0$
$$\sin(x) \sim x, \qquad \tan(x) \sim x, \qquad 1 - \cos(x) \sim \frac{x^2}{2}$$

> [!tip] Règle de calcul (produit) et piège (somme)
> - Si $f_1 \sim g_1$ et $f_2 \sim g_2$ au voisinage de $x_0$, alors $f_1 \cdot f_2 \sim g_1 \cdot g_2$ (on peut remplacer les facteurs par leurs IPE dans un **produit** ou un **quotient**).
> - **Attention :** en général, $f_1 \sim g_1$ et $f_2 \sim g_2 \;\not\!\!\!\implies f_1 + f_2 \sim g_1 + g_2$. Il faut **factoriser** avant d'utiliser les IPE !

### Exemple
$$\lim_{x \to 0} \frac{\sin(2x) - 2\sin(x)}{x^3} = \lim_{x \to 0} \frac{2\sin(x)\cos(x) - 2\sin(x)}{x^3} = \lim_{x \to 0} \frac{-2\sin(x)(1 - \cos(x))}{x^3} = \lim_{x \to 0} \frac{-2 \cdot x \cdot \frac{x^2}{2}}{x^3} = -1$$
