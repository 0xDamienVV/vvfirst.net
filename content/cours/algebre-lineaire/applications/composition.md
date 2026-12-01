---
title: Composition d'Applications
order: 3
---

> [!definition] Définition
> Soient $f : E \to F$ et $g : F \to G$ deux [[definition-application|applications]].  
> La **composée** de $f$ et $g$, notée $g \circ f$ (lire « $g$ rond $f$ »), est l'application :
> $$g \circ f : E \to G, \quad x \mapsto g(f(x))$$

> [!warning] Attention à l'ordre !
> Dans $g \circ f$, on applique **d'abord** $f$, **puis** $g$.  
> En général, même lorsque les deux compositions sont définies, $g \circ f \neq f \circ g$ : la composition n'est **pas commutative**.

### Exemple
Soient $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x + 1$ et $g : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2$.
- $(g \circ f)(x) = g(f(x)) = g(x + 1) = (x + 1)^2$
- $(f \circ g)(x) = f(g(x)) = f(x^2) = x^2 + 1$

On constate bien que $g \circ f \neq f \circ g$.

> [!tip] Associativité
> Si $f : E \to F$, $g : F \to G$ et $h : G \to H$ sont trois applications, alors :
> $$(h \circ g) \circ f = h \circ (g \circ f)$$
