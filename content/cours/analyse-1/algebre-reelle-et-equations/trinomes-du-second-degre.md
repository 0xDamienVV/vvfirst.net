---
title: Trinômes du Second Degré
order: 2
---

Soient $a, b, c \in \mathbb{R}$ avec $a \neq 0$. On appelle **trinôme du second degré** le polynôme :
$$P(x) = ax^2 + bx + c$$

# Forme canonique et factorisation

En complétant le carré et en posant le **discriminant** $\Delta = b^2 - 4ac$, on obtient :
$$P(x) = a\left[\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a^2}\right]$$

Trois cas se présentent selon le signe de $\Delta$ :

| Discriminant | Racines | Factorisation | Signe de $P(x)$ |
|:---:|:---|:---|:---|
| $\Delta < 0$ | Aucune racine réelle | Pas factorisable dans $\mathbb{R}$ | Toujours du signe de $a$ |
| $\Delta = 0$ | Une racine double $x_0 = -\frac{b}{2a}$ | $P(x) = a(x - x_0)^2$ | Signe de $a$ (nul en $x_0$) |
| $\Delta > 0$ | Deux racines $x_{1,2} = \frac{-b \pm \sqrt{\Delta}}{2a}$ | $P(x) = a(x - x_1)(x - x_2)$ | Signe de $a$ à l'extérieur de $[x_1, x_2]$, signe de $-a$ entre $x_1$ et $x_2$ |

> [!tip] Règle des signes et sommet
> - Le signe de $P(x)$ est toujours égal au signe de $a$, **sauf entre les racines** quand elles existent.
> - Dans tous les cas, le **sommet** de la parabole représentative de $P$ a pour coordonnées :
>   $$S = \left(-\frac{b}{2a},\ -\frac{\Delta}{4a}\right)$$

# Formules de Viète

Si $\Delta \geq 0$ et que $x_1, x_2$ sont les racines de $ax^2 + bx + c = 0$, alors :
$$\begin{cases} x_1 + x_2 = -\dfrac{b}{a} \\[6pt] x_1 x_2 = \dfrac{c}{a} \end{cases}$$

### Exemple
Pour $x^2 - 5x + 6 = 0$, on cherche deux nombres dont la somme vaut $5$ et le produit vaut $6$ : on trouve immédiatement $x_1 = 2$ et $x_2 = 3$, d'où $x^2 - 5x + 6 = (x - 2)(x - 3)$.

# Étude de trinômes paramétriques

Pour qu'un trinôme $P(x) = ax^2 + bx + c$ soit **strictement positif pour tout $x \in \mathbb{R}$**, la parabole doit être tournée vers le haut et ne jamais couper l'axe des abscisses, ce qui équivaut à :
$$a > 0 \qquad \text{et} \qquad \Delta < 0$$
*(De même, $P(x) < 0$ pour tout $x \in \mathbb{R} \Longleftrightarrow a < 0$ et $\Delta < 0$).*

### Exemple : $P(x) = (2m + 1)x^2 + 2(m - 1)x + m - 3 > 0,\ \forall x \in \mathbb{R}$
1. $a > 0 \Longleftrightarrow 2m + 1 > 0 \Longleftrightarrow m \in \left]-\frac{1}{2}, +\infty\right[$.
2. $\Delta < 0 \Longleftrightarrow 4(m - 1)^2 - 4(2m + 1)(m - 3) < 0 \Longleftrightarrow m^2 - 3m - 4 > 0 \Longleftrightarrow (m - 4)(m + 1) > 0 \Longleftrightarrow m \in ]-\infty, -1[ \cup ]4, +\infty[$.
3. En intersectant les deux conditions, on obtient $m \in ]4, +\infty[$.
