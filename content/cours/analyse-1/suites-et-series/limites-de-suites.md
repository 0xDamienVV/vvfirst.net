---
title: Limites de Suites
order: 2
---

# Suites convergentes

> [!definition] Définition
> Soient $(a_n)$ une [[suites-et-recurrence|suite réelle]] et $L \in \mathbb{R}$.  
> On dit que $L$ est la **limite** de $(a_n)$ (ou que $a_n$ **converge** vers $L$), noté $\lim_{n \to +\infty} a_n = L$, si et seulement si :
> $$\forall \varepsilon > 0,\quad \exists N(\varepsilon) \in \mathbb{N}^* \text{ tel que } n \geq N(\varepsilon) \implies |a_n - L| < \varepsilon$$
> Autrement dit, tout $\varepsilon$-voisinage $]L - \varepsilon, L + \varepsilon[$ contient tous les termes de la suite $(a_n)$, sauf au plus un nombre fini.

Si une suite possède une limite finie $L \in \mathbb{R}$, cette limite est **unique**.

### Exemples de vérification avec $\varepsilon$
- $\lim_{n \to +\infty} \frac{1}{n} = 0$ : pour tout $\varepsilon > 0$, $\left|\frac{1}{n} - 0\right| < \varepsilon \Longleftrightarrow n > \frac{1}{\varepsilon}$. Il suffit de choisir $N(\varepsilon)$ comme le premier entier strictement supérieur à $\frac{1}{\varepsilon}$.
- $\lim_{n \to +\infty} \left(\frac{2n+1}{n}\right)^2 = 4$ : $\left|\frac{(2n+1)^2}{n^2} - 4\right| = \frac{4n+1}{n^2} < \varepsilon \Longleftrightarrow \varepsilon n^2 - 4n - 1 > 0$. En choisissant $N(\varepsilon)$ strictement supérieur à la plus grande racine $\frac{4 + \sqrt{16 + 4\varepsilon}}{2\varepsilon}$ (voir [[cours/analyse-1/algebre-reelle-et-equations/trinomes-du-second-degre|trinômes]]), on a bien le résultat pour tout $n \geq N(\varepsilon)$.

# Résultats théoriques et règles de calcul

> [!tip] Suites bornées et convergence monotone
> 1. Toute suite qui **converge** est **bornée**.  
>    *Attention :* la réciproque est **fausse** ! Par exemple, $a_n = (-1)^n$ est bornée (entre $-1$ et $1$) mais ne converge pas.
> 2. **Théorème de la convergence monotone :**
>    - Si $(a_n)$ est **croissante et majorée**, alors $(a_n)$ converge.
>    - Si $(a_n)$ est **décroissante et minorée**, alors $(a_n)$ converge.

## Règles de calcul (limites finies)
Si $\lim_{n \to +\infty} a_n = a \in \mathbb{R}$ et $\lim_{n \to +\infty} b_n = b \in \mathbb{R}$, alors :
1. $\lim_{n \to +\infty} (a_n \pm b_n) = a \pm b$
2. $\lim_{n \to +\infty} (a_n \cdot b_n) = a \cdot b$
3. Si $b_n \neq 0$ pour tout $n$ et $b \neq 0$, alors $\lim_{n \to +\infty} \frac{a_n}{b_n} = \frac{a}{b}$
4. $\lim_{n \to +\infty} |a_n| = |a|$
5. Si $a_n \geq 0$ pour tout $n$ et $a \geq 0$, alors $\lim_{n \to +\infty} \sqrt{a_n} = \sqrt{a}$

## Comparaison et théorème des deux gendarmes

> [!definition] Théorème de comparaison
> Soient $(a_n)$ et $(b_n)$ deux suites convergentes telles que $\exists N_0 \in \mathbb{N}^*,\ \forall n \geq N_0,\ a_n \leq b_n$.  
> Alors $\lim_{n \to +\infty} a_n \leq \lim_{n \to +\infty} b_n$.

> [!definition] Théorème des deux gendarmes
> Soient trois suites $(a_n)$, $(g_n)$, $(d_n)$ telles que :
> 1. $\exists N_0 \in \mathbb{N}^*,\ \forall n \geq N_0,\quad g_n \leq a_n \leq d_n$ ;
> 2. $\lim_{n \to +\infty} g_n = \lim_{n \to +\infty} d_n = L \in \mathbb{R}$.
>
> Alors $(a_n)$ converge et $\lim_{n \to +\infty} a_n = L$.

- **Corollaire :** si $\lim_{n \to +\infty} |a_n| = 0$, alors $\lim_{n \to +\infty} a_n = 0$ (car $-|a_n| \leq a_n \leq |a_n|$).  
  *Attention :* si $\lim_{n \to +\infty} |a_n| = L \neq 0$, cela n'implique **pas** que $(a_n)$ converge (ex. $a_n = (-1)^n$).

# Suites divergentes vers $\pm\infty$

- $\lim_{n \to +\infty} a_n = +\infty \Longleftrightarrow \forall A > 0,\ \exists N(A) \in \mathbb{N}^* \text{ tel que } n \geq N(A) \implies a_n > A$.
- $\lim_{n \to +\infty} a_n = -\infty \Longleftrightarrow \forall B < 0,\ \exists N(B) \in \mathbb{N}^* \text{ tel que } n \geq N(B) \implies a_n < B$.

> [!warning] Existence d'une limite vs divergence
> On dit qu'une suite $(a_n)$ « a une limite » ou « converge » si et seulement si $\lim_{n \to +\infty} a_n = L \in \mathbb{R}$.  
> $+\infty$ et $-\infty$ sont des cas particuliers de suites **divergentes**.

## Formes indéterminées
Quatre situations ne peuvent pas être tranchées directement par les règles de calcul :
$$\infty - \infty, \qquad \pm\infty \cdot 0, \qquad \frac{\pm\infty}{\pm\infty}, \qquad \frac{0}{0}$$
Il faut alors transformer l'expression (factorisation par le terme dominant, quantité conjuguée, etc.) avant de passer à la limite.
