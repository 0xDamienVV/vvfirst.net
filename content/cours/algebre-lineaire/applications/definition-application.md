---
title: Définition et Antécédents
order: 1
---

> [!definition] Définition
> Soient $E$ et $F$ deux [[cours/algebre-lineaire/ensembles/definition-ensemble|ensembles]]. Une **application** $f : E \to F$ est un procédé qui associe à **chaque** élément $x$ de $E$ un **unique** élément de $F$, noté $f(x)$.
> $$f : E \to F, \quad x \mapsto f(x)$$
> - $E$ est l'**ensemble de départ** et $F$ l'**ensemble d'arrivée**.
> - $f(x)$ est l'**image** de $x$ par $f$.

### Exemples
1. $f : \{\alpha, \beta, \gamma\} \to \{\alpha, \beta, \gamma\}$ définie par $f(\alpha) = \beta$ et $f(\beta) = f(\gamma) = \alpha$.
2. $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2 - 5x + 6$.
3. $f : \mathbb{R} \to \mathbb{R}^2, \ x \mapsto (x^2, x^2)$.

# Antécédents (Préimage d'un élément)

> [!definition] Définition
> Soit $f : E \to F$ une application et soit $y \in F$.  
> L'ensemble des **antécédents** (ou la **préimage**) de $y$ par $f$ est le [[cours/algebre-lineaire/ensembles/sous-ensembles|sous-ensemble]] de $E$ défini par :
> $$f^{-1}(\{y\}) = \{x \in E \mid f(x) = y\} \subset E$$

> [!warning] $f^{-1}$ n'est pas une application en général
> La notation $f^{-1}$ s'applique ici à un **ensemble** (par exemple le singleton $\{y\}$), et renvoie un **ensemble** d'antécédents (qui peut être vide, contenir un élément ou plusieurs).  
> En particulier, en général :
> $$f^{-1}(\{f(x)\}) \neq \{x\}$$
> $f^{-1}$ ne définit une véritable application de $F$ dans $E$ que lorsque $f$ est [[injectivite-surjectivite-bijectivite#bijectivité|bijective]].

### Exemples

- **Exemple 1 :** Avec $f : \{\alpha, \beta, \gamma\} \to \{\alpha, \beta, \gamma\}$ telle que $f(\alpha) = \beta$ et $f(\beta) = f(\gamma) = \alpha$ :
  - $f^{-1}(\{\alpha\}) = \{\beta, \gamma\}$
  - $f^{-1}(\{\beta\}) = \{\alpha\}$
  - $f^{-1}(\{\gamma\}) = \varnothing$
  - On remarque que $f^{-1}(\{f(\beta)\}) = f^{-1}(\{\alpha\}) = \{\beta, \gamma\} \neq \{\beta\}$.

- **Exemple 2 :** Soit $f : \mathbb{R} \to \mathbb{R}, \ x \mapsto x^2 - 5x + 6$.  
  Pour un $y \in \mathbb{R}$ fixé, chercher $f^{-1}(\{y\})$ revient à résoudre l'équation paramétrique $x^2 - 5x + (6 - y) = 0$.  
  Le discriminant est $\Delta = 25 - 4(6 - y) = 1 + 4y$ :
  $$f^{-1}(\{y\}) = \begin{cases} \varnothing & \text{si } y < -\frac{1}{4} \\ \left\{\frac{5}{2}\right\} & \text{si } y = -\frac{1}{4} \\ \left\{\frac{5 - \sqrt{1+4y}}{2},\ \frac{5 + \sqrt{1+4y}}{2}\right\} & \text{si } y > -\frac{1}{4} \end{cases}$$

- **Exemple 3 :** Soit $f : \mathbb{R} \to \mathbb{R}^2, \ x \mapsto (x^2, x^2)$ et soit $(a, b) \in \mathbb{R}^2$ :
  $$f^{-1}(\{(a, b)\}) = \{x \in \mathbb{R} \mid (x^2, x^2) = (a, b)\} = \begin{cases} \varnothing & \text{si } a \neq b \text{ ou } a < 0 \\ \{0\} & \text{si } (a, b) = (0, 0) \\ \{-\sqrt{a}, \sqrt{a}\} & \text{si } a > 0 \text{ et } a = b \end{cases}$$
