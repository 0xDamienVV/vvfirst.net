---
title: Suites et Séries Géométriques
order: 3
---

# Suites géométriques

> [!definition] Définition
> Soit $r \in \mathbb{R} \setminus \{\pm 1\}$. On appelle **suite géométrique** de raison $r$ la suite définie par :
> $$a_n = r^n \quad (n \geq 1) \qquad \text{ou par récurrence : } a_1 = r,\ a_{n+1} = r a_n$$

> [!definition] Convergence des suites géométriques
> $$\lim_{n \to +\infty} r^n = \begin{cases} 0 & \text{si } |r| < 1 \\ \text{n'existe pas} & \text{si } |r| > 1 \end{cases}$$

### Exemple
$$\lim_{n \to +\infty} \frac{2^{n+1} - 1}{2^n - 1} = \lim_{n \to +\infty} \frac{2^n\left(2 - \frac{1}{2^n}\right)}{2^n\left(1 - \frac{1}{2^n}\right)} = \lim_{n \to +\infty} \frac{2 - \left(\frac{1}{2}\right)^n}{1 - \left(\frac{1}{2}\right)^n} = \frac{2 - 0}{1 - 0} = 2$$

# Séries géométriques

> [!definition] Définition
> Soit $r \in \mathbb{R} \setminus \{1\}$. On appelle **série géométrique** de raison $r$ la suite $(A_n)$ des sommes partielles :
> $$A_n = 1 + r + r^2 + \cdots + r^{n-1} = \sum_{k=0}^{n-1} r^k = \frac{1 - r^n}{1 - r}$$

> [!definition] Critère de convergence
> $$\lim_{n \to +\infty} A_n = \lim_{n \to +\infty} \frac{1 - r^n}{1 - r} = \begin{cases} \dfrac{1}{1 - r} & \text{si } |r| < 1 \\[8pt] \text{n'existe pas} & \text{si } |r| > 1 \end{cases}$$

### Exemples d'application
1. $S = 1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots = \lim_{n \to +\infty} \sum_{k=0}^{n-1} \left(\frac{1}{2}\right)^k = \frac{1}{1 - \frac{1}{2}} = 2$.
2. Pour $a \in \mathbb{R}^*$ et $|r| < 1$ : $a + ar + ar^2 + \cdots = a \cdot \frac{1}{1 - r}$.
3. $1 + r^2 + r^4 + r^6 + \cdots = \frac{1}{1 - r^2}$ (raison $r^2$, pour $|r| < 1$).
4. $1 - r + r^2 - r^3 + \cdots = \frac{1}{1 - (-r)} = \frac{1}{1 + r}$ (raison $-r$, pour $|r| < 1$).
5. $1 + r + r^4 + r^5 + \cdots = \frac{1}{1 - r} - r^2 - r^3$ (on complète les termes manquants puis on les soustrait).
6. **Nombre d'Euler $e$ :** la suite $A_n = \sum_{k=0}^n \frac{1}{k!}$ (voir [[cours/algebre-lineaire/denombrement/factorielle|factorielle]]) est croissante et majorée par $3$ (en majorant $\frac{1}{k!} \leq \frac{1}{2^{k-1}}$ via une série géométrique), donc elle converge par le [[limites-de-suites#résultats-théoriques-et-règles-de-calcul|théorème de convergence monotone]] : sa limite est $e \approx 2{,}718\dots$
