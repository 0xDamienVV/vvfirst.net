---
title: Limites en l'Infini
order: 2
---

On dit qu'une [[fonctions-reelles|fonction]] $f$ est définie au **voisinage de $+\infty$** s'il existe $M \in \mathbb{R}$ tel que $]M, +\infty[ \subset D_f$ (et au voisinage de $-\infty$ s'il existe $N \in \mathbb{R}$ tel que $]-\infty, N[ \subset D_f$).

# Définitions

- **Limite finie :**
  $$\lim_{x \to +\infty} f(x) = L \in \mathbb{R} \Longleftrightarrow \forall \varepsilon > 0,\ \exists M(\varepsilon) \in \mathbb{R} \text{ tel que } x > M(\varepsilon) \implies |f(x) - L| < \varepsilon$$
  $$\lim_{x \to -\infty} f(x) = L \in \mathbb{R} \Longleftrightarrow \forall \varepsilon > 0,\ \exists N(\varepsilon) \in \mathbb{R} \text{ tel que } x < N(\varepsilon) \implies |f(x) - L| < \varepsilon$$
- **Limites infinies :**
  $$\lim_{x \to +\infty} f(x) = +\infty \Longleftrightarrow \forall A > 0,\ \exists M(A) \in \mathbb{R} \text{ tel que } x > M(A) \implies f(x) > A$$
  *(De façon analogue pour $\lim_{x \to +\infty} f(x) = -\infty$ et $x \to -\infty$).*

# Caractérisation par les suites

> [!definition] Théorème de caractérisation par les suites
> $$\lim_{x \to +\infty} f(x) = L \Longleftrightarrow \forall (x_n) \subset \mathbb{R} \text{ telle que } \lim_{n \to +\infty} x_n = +\infty,\text{ on a } \lim_{n \to +\infty} f(x_n) = L$$
> *(Valable aussi pour $x \to -\infty$ et pour $L = \pm\infty$).*

Ce théorème est très utile pour montrer qu'une limite **n'existe pas** : il suffit de trouver deux suites $(x_n)$ et $(y_n)$ tendant vers $+\infty$ telles que $\lim f(x_n) \neq \lim f(y_n)$.  
*Exemple :* $\sin(x)$ n'a pas de limite quand $x \to +\infty$ car pour $x_n = 2n\pi$, $\sin(x_n) = 0$, alors que pour $y_n = \frac{\pi}{2} + 2n\pi$, $\sin(y_n) = 1$.

# Règles de calcul et théorèmes en $\pm\infty$

Toutes les règles de calcul et les quatre formes indéterminées ($\frac{0}{0}$, $\frac{\pm\infty}{\pm\infty}$, $\infty - \infty$, $0 \cdot \infty$) vues pour les [[cours/analyse-1/suites-et-series/limites-de-suites|suites]] restent valables pour les fonctions.

- **Quotient de polynômes :** $\lim_{x \to \pm\infty} \frac{a_n x^n + \cdots + a_0}{b_m x^m + \cdots + b_0} = \lim_{x \to \pm\infty} \frac{a_n}{b_m} x^{n-m}$ *(on garde les termes de plus haut degré)*.

On dispose en plus de 5 règles essentielles au voisinage de $+\infty$ (et symétriquement en $-\infty$) :
1. **Deux gendarmes :** si $g(x) \leq f(x) \leq d(x)$ pour $x > M_0$ et $\lim g = \lim d = L \in \mathbb{R}$, alors $\lim f = L$.
2. **Le gendarme :** si $f(x) \leq g(x)$ pour $x > M_0$ et $\lim f = +\infty$, alors $\lim g = +\infty$ *(et si $\lim g = -\infty$, alors $\lim f = -\infty$)*.
3. **« $0 \cdot \text{borné}$ » :** si $\lim f(x) = 0$ et $g$ est bornée au voisinage de $+\infty$, alors $\lim f(x)g(x) = 0$ *(ex. $\lim_{x\to+\infty} \frac{\sin x}{x} = 0$)*.
4. **« $\infty \cdot \text{borné loin de } 0$ » :** si $\lim f(x) = +\infty$ et $\exists m > 0$ tel que $g(x) \geq m$ au voisinage de $+\infty$, alors $\lim f(x)g(x) = +\infty$ *(attention : si $g$ peut s'annuler, ex. $1 + \sin x \in [0, 2]$, la règle ne s'applique pas !)*.
5. **« $\infty + \text{borné}$ » :** si $\lim f(x) = +\infty$ et $g$ est minorée au voisinage de $+\infty$, alors $\lim (f(x) + g(x)) = +\infty$.
