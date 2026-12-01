---
title: Binôme de Newton
order: 4
---

> [!definition] Théorème (Formule du binôme de Newton)
> Soient $x, y \in \mathbb{R}$ et $n \in \mathbb{N}$. On a :
> $$(x + y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k$$

# Lien avec le Triangle de Pascal

La $n$-ième ligne du [[triangle-de-pascal|triangle de Pascal]] donne directement les coefficients des monômes du développement de $(x+y)^n$ :
- $n=0$ : $(x+y)^0 = 1$
- $n=1$ : $(x+y)^1 = 1x + 1y$
- $n=2$ : $(x+y)^2 = 1x^2 + 2xy + 1y^2$
- $n=3$ : $(x+y)^3 = 1x^3 + 3x^2y + 3xy^2 + 1y^3$
- $n=4$ : $(x+y)^4 = 1x^4 + 4x^3y + 6x^2y^2 + 4xy^3 + 1y^4$

> [!warning] Attention aux signes
> Pour développer $(x - y)^n$, on écrit $(x + (-y))^n$, ce qui fait alterner les signes selon la parité de $k$ :
> $$(x - y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} (-y)^k = \sum_{k=0}^{n} (-1)^k \binom{n}{k} x^{n-k} y^k$$

### Exemples
- **Calculer un coefficient précis :** dans $(2 - x)^{12}$, le terme en $x^9$ correspond à $k=9$ dans $\sum_{k=0}^{12} \binom{12}{k} 2^{12-k} (-x)^k$.  
  Son coefficient est donc :
  $$\binom{12}{9} 2^3 (-1)^9 = -\binom{12}{3} \cdot 8 = -220 \cdot 8 = -1760$$
- **Retrouver la somme d'une ligne :** en posant $x = 1$ et $y = 1$, on obtient :
  $$2^n = (1 + 1)^n = \sum_{k=0}^{n} \binom{n}{k}$$
- **Somme alternée :** en posant $x = 1$ et $y = -1$ (pour $n \geq 1$), on obtient :
  $$0 = (1 - 1)^n = \sum_{k=0}^{n} (-1)^k \binom{n}{k}$$
  Ce qui montre que la somme des coefficients d'indice pair est égale à la somme des coefficients d'indice impair.
