---
title: Exponentielle et Puissances
order: 2
---

# Fonction exponentielle ($\exp$)

> [!definition] Définition
> La fonction **exponentielle**, notée $\exp : \mathbb{R} \to ]0, +\infty[$ ou $x \mapsto e^x$, est la fonction [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|réciproque]] du [[logarithme-naturel|logarithme naturel]] $\ln : ]0, +\infty[ \to \mathbb{R}$ :
> $$\forall x \in \mathbb{R},\ \forall y > 0, \qquad y = e^x \iff x = \ln(y)$$

Conséquences immédiates :
- $\forall x \in \mathbb{R},\ e^x > 0$ et $\ln(e^x) = x$.
- $\forall y > 0,\ e^{\ln(y)} = y$.
- $e^0 = 1$ et $e^1 = e$.
- $\exp$ est **strictement croissante** et **strictement convexe** sur $\mathbb{R}$.

## Propriétés algébriques et dérivation

Pour tous $x, y \in \mathbb{R}$ et $r \in \mathbb{Q}$ :
- $e^{x + y} = e^x \cdot e^y$
- $e^{-x} = \dfrac{1}{e^x}$ et $e^{x - y} = \dfrac{e^x}{e^y}$
- $(e^x)^r = e^{rx}$

Par le [[cours/analyse-1/continuite-et-derivabilite/calcul-differentiel#fonction-dérivée-et-règles-de-dérivation|théorème de dérivation de la réciproque]], pour tout $x \in \mathbb{R}$ :
$$(e^x)' = \frac{1}{\ln'(e^x)} = \frac{1}{1 / e^x} = e^x$$
Et par dérivation composée, pour toute fonction $u$ dérivable :
$$\big(e^{u(x)}\big)' = u'(x)\,e^{u(x)}$$

## Limites remarquables

- $\lim_{x \to -\infty} e^x = 0^+$ et $\lim_{x \to +\infty} e^x = +\infty$.
- **Croissances comparées :** l'exponentielle l'emporte sur toute puissance de $x$ :
  $$\forall n \in \mathbb{N}, \qquad \lim_{x \to +\infty} \frac{e^x}{x^n} = +\infty, \qquad \lim_{x \to -\infty} |x|^n e^x = 0$$
- **Taux de variation en $0$ :**
  $$\lim_{x \to 0} \frac{e^x - 1}{x} = \exp'(0) = 1$$

# Exponentielle et logarithme en base $a$

Soit $a > 0$ (avec $a \neq 1$ pour le logarithme).

> [!definition] Puissance réelle $a^x$ et logarithme en base $a$
> - **Exponentielle de base $a$ :** pour tout $x \in \mathbb{R}$,
>   $$a^x = e^{x \ln(a)}$$
> - **Logarithme en base $a$ :** pour tout $x > 0$,
>   $$\log_a(x) = \frac{\ln(x)}{\ln(a)}$$
>   *(De sorte que $y = \log_a(x) \iff a^y = x$.)*

## Dérivées et propriétés
- $\big(a^x\big)' = \ln(a)\,a^x$
- $\big(\log_a(x)\big)' = \dfrac{1}{x \ln(a)}$
- **Dérivation d'une fonction de la forme $u(x)^{v(x)}$** (avec $u(x) > 0$) : on repasse systématiquement à l'écriture exponentielle $u(x)^{v(x)} = e^{v(x)\ln(u(x))}$ avant de dériver !
