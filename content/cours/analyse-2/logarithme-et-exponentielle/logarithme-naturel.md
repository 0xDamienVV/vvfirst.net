---
title: Logarithme Naturel
order: 1
---

# Définition et propriétés fondamentales

> [!definition] Définition géométrique de $\ln$
> Pour tout réel $x > 0$, le **logarithme naturel** (ou *népérien*) $\ln(x)$ est l'aire algébrique délimitée par la courbe d'équation $y = \frac{1}{t}$, l'axe des abscisses, et les droites verticales $t = 1$ et $t = x$ :
> - Si $x > 1$, $\ln(x) > 0$ (aire positive entre $1$ et $x$).
> - $\ln(1) = 0$.
> - Si $0 < x < 1$, $\ln(x) < 0$ (opposé de l'aire entre $x$ et $1$).

De cette définition découlent immédiatement :
- **Domaine :** $D_{\ln} = ]0, +\infty[ = \mathbb{R}_+^*$ et $\operatorname{Im}(\ln) = \mathbb{R}$.
- **Dérivée :** $\ln$ est dérivable sur $]0, +\infty[$ et :
  $$\forall x > 0, \qquad (\ln x)' = \frac{1}{x} > 0$$
  Si $u : I \to ]0, +\infty[$ est dérivable, alors $\big(\ln(u(x))\big)' = \dfrac{u'(x)}{u(x)}$.
- **Monotonie et [[cours/analyse-1/continuite-et-derivabilite/calcul-differentiel#convexité-et-points-dinflexion|concavité]] :** $\ln$ est **strictement croissante** sur $]0, +\infty[$ et **strictement concave** ($\ln''(x) = -\frac{1}{x^2} < 0$), d'où :
  $$\forall a, b > 0, \qquad \frac{\ln(a) + \ln(b)}{2} \le \ln\left(\frac{a + b}{2}\right)$$

> [!definition] Le nombre d'Euler $e$
> Comme $\ln : ]0, +\infty[ \to \mathbb{R}$ est [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|bijective]], il existe un unique réel, noté **$e \approx 2.71828$**, tel que :
> $$\ln(e) = 1$$

# Propriétés algébriques

Pour tous réels $a, b > 0$ et tout $r \in \mathbb{R}$ (en particulier $r \in \mathbb{Q}$) :
- $\ln(a \cdot b) = \ln(a) + \ln(b)$
- $\ln\left(\dfrac{1}{a}\right) = -\ln(a)$ et $\ln\left(\dfrac{a}{b}\right) = \ln(a) - \ln(b)$
- $\ln(a^r) = r \ln(a)$ *(en particulier $\ln(\sqrt{a}) = \frac{1}{2}\ln(a)$ et $\ln(e^r) = r$)*

# Équations et inéquations logarithmiques

Grâce à la stricte croissance (et donc l'injectivité) de $\ln$ sur $]0, +\infty[$ :
- $\ln(A) = \ln(B) \iff A = B$ *(sous réserve que $A > 0$ et $B > 0$)*
- $\ln(A) \le \ln(B) \iff A \le B$ *(sous réserve que $A > 0$ et $B > 0$)*

> [!warning] Toujours commencer par le domaine de définition !
> Avant de combiner ou de simplifier des logarithmes (par ex. $\ln(A) + \ln(B) = \ln(AB)$), il faut **impérativement** déterminer le domaine de définition initial ($A > 0$ et $B > 0$), car $\ln(AB)$ est aussi défini lorsque $A < 0$ et $B < 0$.

### Exemple
Pour résoudre $\ln(3 - x) + \ln(x + 1) \le \ln(10 - 6x)$ (d'où $\frac{1}{2}\ln(\dots)$ si racines) :
1. Domaine : $3 - x > 0$, $x + 1 > 0$ et $10 - 6x > 0 \implies D = \left]-1, \frac{5}{3}\right[$.
2. Sur $D$ : $\ln\big((3 - x)(x + 1)\big) \le \ln(10 - 6x) \iff (3 - x)(x + 1) \le 10 - 6x \iff x^2 - 8x + 7 \ge 0 \iff x \le 1$ ou $x \ge 7$.
3. Intersection avec $D$ : $S = ]-1, 1]$.

# Limites remarquables

- $\lim_{x \to 0^+} \ln(x) = -\infty$ et $\lim_{x \to +\infty} \ln(x) = +\infty$.
- **Croissances comparées :** $\ln(x)$ croît beaucoup plus lentement que toute puissance positive de $x$ :
  $$\forall n \in \mathbb{N}^*, \qquad \lim_{x \to +\infty} \frac{\ln(x)}{x^n} = 0, \qquad \lim_{x \to +\infty} \big(x^n - \ln(x)\big) = +\infty, \qquad \lim_{x \to 0^+} x^n \ln(x) = 0$$
- **Taux de variation en $1$ :**
  $$\lim_{h \to 0} \frac{\ln(1 + h)}{h} = \ln'(1) = 1$$
