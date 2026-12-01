---
title: Continuité
order: 1
---

# Continuité en un point

> [!definition] Définition
> Soit $f : \mathbb{R} \to \mathbb{R}$ définie au voisinage de $x_0 \in D_f$ (c'est-à-dire $\exists \delta > 0,\ ]x_0 - \delta, x_0 + \delta[ \subset D_f$).  
> On dit que $f$ est **continue en $x_0$** si :
> $$\lim_{x \to x_0} f(x) = f(x_0)$$
> Ce qui équivaut à :
> $$\forall \varepsilon > 0,\ \exists \delta(\varepsilon) > 0 \text{ tel que } |x - x_0| < \delta(\varepsilon) \implies |f(x) - f(x_0)| < \varepsilon$$

Cela demande trois conditions simultanées : $x_0 \in D_f$, $\lim_{x \to x_0} f(x) = L \in \mathbb{R}$ existe (voir [[cours/analyse-1/fonctions-et-limites/limites-en-un-point-et-equivalents|limites en un point]]), et $L = f(x_0)$.

- **Continuité à gauche / à droite :** $f$ est continue à gauche (resp. à droite) en $x_0 \in D_f$ si $\lim_{x \to x_0^-} f(x) = f(x_0)$ (resp. $\lim_{x \to x_0^+} f(x) = f(x_0)$).  
  $f$ est continue en $x_0$ si et seulement si elle est continue à gauche **et** à droite en $x_0$.
- **Prolongement par continuité :** si $x_0 \notin D_f$ mais $\lim_{x \to x_0} f(x) = L \in \mathbb{R}$ existe, la fonction $\hat{f} : D_f \cup \{x_0\} \to \mathbb{R}$ définie par $\hat{f}(x) = f(x)$ pour $x \neq x_0$ et $\hat{f}(x_0) = L$ est continue en $x_0$ : c'est le **prolongement par continuité** de $f$ en $x_0$.

# Continuité sur un intervalle

- Sur un [[cours/algebre-lineaire/ensembles/intervalles|intervalle]] ouvert $I$ ($]a, b[$, $]a, +\infty[$, $\mathbb{R}$, etc.), $f$ est continue sur $I$ ($f \in C^0(I)$) si elle est continue en tout $x_0 \in I$.
- Sur un intervalle fermé $[a, b]$, $f \in C^0([a, b])$ si $f$ est continue sur $]a, b[$, continue à droite en $a$ et continue à gauche en $b$.

Les fonctions constantes, polynômes, racines, trigonométriques et leurs réciproques sont continues sur leur domaine. De plus, si $f$ et $g$ sont continues en $x_0$, alors $f \pm g$, $f \cdot g$, $\frac{f}{g}$ (si $g(x_0) \neq 0$), $|f|$ et $g \circ f$ (si $g$ est continue en $f(x_0)$) sont continues en $x_0$ :
$$\lim_{x \to x_0} g(f(x)) = g\left(\lim_{x \to x_0} f(x)\right) = g(f(x_0))$$

# Grands théorèmes sur $[a, b]$

> [!definition] Théorème de la valeur intermédiaire (TVI)
> Soit $f : [a, b] \to \mathbb{R}$ continue sur $[a, b]$.  
> Pour toute valeur $c \in \mathbb{R}$ comprise entre $f(a)$ et $f(b)$, il existe au moins un point $x_0 \in [a, b]$ tel que $f(x_0) = c$.

**Corollaires du TVI :**
1. Si $f \in C^0([a, b])$ vérifie $f(a) \cdot f(b) < 0$, alors il existe $x_0 \in ]a, b[$ tel que $f(x_0) = 0$.
2. Si $f : [a, b] \to \mathbb{R}$ est continue et **strictement croissante** (resp. **strictement décroissante**), alors $f : [a, b] \to [f(a), f(b)]$ (resp. $[f(b), f(a)]$) est **[[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|bijective]]**.

> [!definition] Théorème des bornes atteintes (Min-Max)
> Soit $f : [a, b] \to \mathbb{R}$ continue sur $[a, b]$.  
> Alors $f$ est bornée et atteint ses bornes sur $[a, b]$ : il existe $x_m, x_M \in [a, b]$ tels que $m = f(x_m) \leq f(x) \leq f(x_M) = M$ pour tout $x \in [a, b]$, et :
> $$\operatorname{Im}(f) = [m, M]$$
