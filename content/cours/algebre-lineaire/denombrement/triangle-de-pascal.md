---
title: Triangle de Pascal
order: 3
---

On dispose souvent les [[coefficients-binomiaux|coefficients binomiaux]] $\binom{n}{k}$ (pour $n \geq 0$ en ligne et $0 \leq k \leq n$ en colonne) sous la forme d'un tableau triangulaire appelé **triangle de Pascal**.

$$
\begin{array}{c|ccccccc}
n \backslash k & 0 & 1 & 2 & 3 & 4 & 5 & \cdots \\
\hline
0 & 1 & & & & & & \\
1 & 1 & 1 & & & & & \\
2 & 1 & 2 & 1 & & & & \\
3 & 1 & 3 & 3 & 1 & & & \\
4 & 1 & 4 & 6 & 4 & 1 & & \\
5 & 1 & 5 & 10 & 10 & 5 & 1 & \\
\end{array}
$$

# Règles de construction et lecture

- **Bords du triangle :** le premier et le dernier élément de chaque ligne valent toujours $1$, car $\binom{n}{0} = \binom{n}{n} = 1$.
- **Relation de Pascal :** chaque coefficient intérieur est égal à la somme du coefficient situé juste au-dessus et de celui situé au-dessus à gauche :
  $$\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1}$$
  Par exemple, pour la ligne $n=5$ : $\binom{5}{2} = \binom{4}{2} + \binom{4}{1} = 6 + 4 = 10$.
- **Symétrie :** chaque ligne se lit de la même manière de gauche à droite et de droite à gauche, car $\binom{n}{k} = \binom{n}{n-k}$.
- **Somme de chaque ligne :** la somme des termes de la $n$-ième ligne vaut $2^n$ :
  - $n=0$ : $1 = 2^0$
  - $n=1$ : $1 + 1 = 2 = 2^1$
  - $n=2$ : $1 + 2 + 1 = 4 = 2^2$
  - $n=3$ : $1 + 3 + 3 + 1 = 8 = 2^3$
  - $n=4$ : $1 + 4 + 6 + 4 + 1 = 16 = 2^4$
  - $n=5$ : $1 + 5 + 10 + 10 + 5 + 1 = 32 = 2^5$
