---
title: Image Directe et Réciproque
order: 2
---

Soit $f : E \to F$ une [[definition-application|application]].

# Image directe

> [!definition] Définition
> Soit $A \subset E$ un sous-ensemble de $E$. L'**image directe** de $A$ par $f$ est le sous-ensemble de $F$ défini par :
> $$f(A) = \{f(x) \mid x \in A\} = \{y \in F \mid \exists x \in A,\ f(x) = y\}$$

En prenant $A = E$, on obtient l'**image** de $f$, notée $f(E)$ ou $\operatorname{Im}(f)$ :
$$\operatorname{Im}(f) = f(E) = \{y \in F \mid \exists x \in E,\ f(x) = y\} = \{y \in F \mid f^{-1}(\{y\}) \neq \varnothing\}$$

Le [[cours/algebre-lineaire/ensembles/operations-ensemblistes#complémentaire|complémentaire]] dans $F$ de l'image de $f$ est l'ensemble des éléments de $F$ qui n'ont aucun antécédent :
$$\complement_F(\operatorname{Im}(f)) = \{y \in F \mid f^{-1}(\{y\}) = \varnothing\}$$

### Exemples
- Soit $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2 - 5x + 6$ (parabole de sommet $\left(\frac{5}{2}, -\frac{1}{4}\right)$) :
  - $f(\mathbb{R}) = \left[-\frac{1}{4}, +\infty\right[$
  - $f([2, 4]) = \left[-\frac{1}{4}, 2\right]$
  > [!warning] Ne pas confondre avec les bornes
  > Pour un [[cours/algebre-lineaire/ensembles/intervalles|intervalle]] $[a, b]$, $f([a, b])$ n'est pas en général égal à $[f(a), f(b)]$ (ici $f(2) = 0$ et $f(4) = 2$, alors que le minimum sur $[2, 4]$ est atteint en $\frac{5}{2}$ et vaut $-\frac{1}{4}$).
- Soit $f : \mathbb{R} \to \mathbb{R}^2, \ x \mapsto (x^2, x^2)$ :
  $$f(\mathbb{R}) = \{(a, a) \mid a \in \mathbb{R}_+\} \subset \mathbb{R}_+ \times \mathbb{R}_+$$
  *(sous-ensemble du [[cours/algebre-lineaire/ensembles/produit-cartesien|produit cartésien]] $\mathbb{R}_+ \times \mathbb{R}_+$)*.

# Image réciproque

> [!definition] Définition
> Soit $B \subset F$ un sous-ensemble de $F$. L'**image réciproque** de $B$ par $f$ est le sous-ensemble de $E$ défini par :
> $$f^{-1}(B) = \bigcup_{y \in B} f^{-1}(\{y\}) = \{x \in E \mid f(x) \in B\} \subset E$$

### Remarques
- Si $B = F$, alors $f^{-1}(F) = \{x \in E \mid f(x) \in F\} = E$.
- Si $B \subset \complement_F(\operatorname{Im}(f))$, alors $f^{-1}(B) = \varnothing$.

### Exemples
- Avec $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2 - 5x + 6$ :  
  $f^{-1}([0, 6]) = [0, 2] \cup [3, 5]$, car $x^2 - 5x + 6 \geq 0$ sur $]-\infty, 2] \cup [3, +\infty[$ et $x^2 - 5x + 6 \leq 6$ sur $[0, 5]$.
- Avec $f : [0, 2\pi] \to \mathbb{R}, \ x \mapsto \cos(x)$ :
  - $f^{-1}(]2, 3[) = \varnothing$
  - $f^{-1}([0, 1[) = \left]0, \frac{\pi}{2}\right] \cup \left[\frac{3\pi}{2}, 2\pi\right[$

> [!warning] Pas de simplification automatique
> En général, pour $A \subset E$ et $B \subset F$ :
> - $f^{-1}(f(A)) \neq A$ (on a seulement $A \subset f^{-1}(f(A))$)
> - $f(f^{-1}(B)) \neq B$ (on a seulement $f(f^{-1}(B)) \subset B$)
