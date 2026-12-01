---
title: Injectivité, Surjectivité et Bijectivité
order: 4
---

Soit $f : E \to F$ une [[definition-application|application]].

# Injectivité

> [!definition] Définition
> Une application $f : E \to F$ est dite **injective** (ou est une **injection**) lorsque deux éléments distincts de $E$ ont toujours des images distinctes dans $F$.  
> Les quatre formulations suivantes sont équivalentes :
> 1. $\forall x, x' \in E,\quad x \neq x' \Rightarrow f(x) \neq f(x')$
> 2. $\forall x, x' \in E,\quad f(x) = f(x') \Rightarrow x = x'$ *([[cours/algebre-lineaire/verite/implications-remarquables#contraposée|contraposée]], très utilisée en pratique)*
> 3. $\forall y \in F,\quad \operatorname{Card}\big(f^{-1}(\{y\})\big) \leq 1$ *(tout $y \in F$ a au plus un antécédent ; voir [[cours/algebre-lineaire/ensembles/cardinal|cardinal]])*
> 4. $\forall x \in E,\quad f^{-1}(\{f(x)\}) = \{x\}$

> [!tip] Trouver un contre-exemple
> Pour montrer que $f$ n'est **pas** injective, on prend la négation de la définition :
> $$\exists x, x' \in E,\quad x \neq x' \text{ et } f(x) = f(x')$$
> Il suffit donc de trouver deux éléments distincts qui ont la même image.

### Exemples
- $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto 2x + 1$ est injective : si $2x + 1 = 2x' + 1$, alors $x = x'$.
- $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2$ n'est pas injective : $1 \neq -1$ mais $f(1) = f(-1) = 1$.

# Surjectivité

> [!definition] Définition
> Une application $f : E \to F$ est dite **surjective** (ou est une **surjection**) lorsque tout élément de $F$ possède au moins un antécédent dans $E$.  
> Les trois formulations suivantes sont équivalentes :
> 1. $\forall y \in F,\quad \exists x \in E,\ f(x) = y$
> 2. $\forall y \in F,\quad \operatorname{Card}\big(f^{-1}(\{y\})\big) \geq 1$
> 3. $\operatorname{Im}(f) = f(E) = F$

> [!warning] Ordre des quantificateurs
> Attention à ne pas inverser les [[cours/algebre-lineaire/verite/quantificateurs|quantificateurs]] : dans $\forall y \in F,\ \exists x \in E,\ f(x) = y$, l'élément $x$ peut dépendre de $y$.

### Exemples
- $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto -x$ est surjective : pour tout $y \in \mathbb{R}$, $x = -y \in \mathbb{R}$ vérifie $f(x) = y$.
- $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto \cos(x) + 1$ n'est pas surjective : $\operatorname{Im}(f) = [0, 2] \neq \mathbb{R}$ (par exemple $-1$ n'a pas d'antécédent).

# Bijectivité

> [!definition] Définition
> Une application $f : E \to F$ est dite **bijective** (ou est une **bijection**) lorsqu'elle est à la fois **injective** et **surjective**.  
> Autrement dit, tout élément de $F$ possède un **unique** antécédent dans $E$ :
> $$\forall y \in F,\quad \exists! \, x \in E,\ f(x) = y \quad \Longleftrightarrow \quad \forall y \in F,\quad \operatorname{Card}\big(f^{-1}(\{y\})\big) = 1$$

## Bijection réciproque

Lorsque $f : E \to F$ est bijective, on peut définir une véritable application appelée **bijection réciproque** (ou application réciproque) :
$$f^{-1} : F \to E, \quad y \mapsto \text{l'unique } x \in E \text{ tel que } f(x) = y$$

Elle vérifie (voir [[composition|composition]]) :
- $f^{-1} \circ f = \operatorname{id}_E$ (pour tout $x \in E$, $f^{-1}(f(x)) = x$)
- $f \circ f^{-1} = \operatorname{id}_F$ (pour tout $y \in F$, $f(f^{-1}(y)) = y$)

### Exemple
L'application $f : [0, +\infty[ \to [0, +\infty[, \ x \mapsto x^2$ est bijective, et sa bijection réciproque est :
$$f^{-1} : [0, +\infty[ \to [0, +\infty[, \quad y \mapsto \sqrt{y}$$
