---
title: Dérivées Trigonométriques et Réciproques
order: 3
---

# Dérivées des fonctions trigonométriques

En utilisant les limites remarquables (infiniment petits équivalents autour de $0$ : $\sin x \sim x$, $1 - \cos x \sim \frac{x^2}{2}$, $\tan x \sim x$) et les [[cours/analyse-2/trigonometrie-et-formules/formules-trigonometriques|formules d'addition]], on obtient les dérivées des [[cours/analyse-2/trigonometrie-et-formules/cercle-trigonometrique-et-fonctions|fonctions trigonométriques]] :

| Fonction $f(x)$ | Dérivée $f'(x)$ | Domaine de dérivabilité |
| :--- | :--- | :--- |
| $\sin(x)$ | $\cos(x)$ | $\mathbb{R}$ |
| $\cos(x)$ | $-\sin(x)$ | $\mathbb{R}$ |
| $\tan(x)$ | $\dfrac{1}{\cos^2(x)} = 1 + \tan^2(x)$ | $\mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi,\ k \in \mathbb{Z}\right\}$ |
| $\cot(x)$ | $-\dfrac{1}{\sin^2(x)} = -(1 + \cot^2(x))$ | $\mathbb{R} \setminus \{k\pi,\ k \in \mathbb{Z}\}$ |

> [!tip] Équivalents autour de $0$ pour les réciproques
> Au voisinage de $x_0 = 0$, on a également :
> $$\arcsin(x) \sim x, \qquad \arccos(x) - \frac{\pi}{2} \sim -x, \qquad \arctan(x) \sim x$$

# Dérivées des fonctions trigonométriques réciproques

D'après le [[cours/analyse-1/continuite-et-derivabilite/calcul-differentiel#fonction-dérivée-et-règles-de-dérivation|théorème de dérivation d'une fonction réciproque]], si $y_0 = f(x_0)$ avec $f'(x_0) \neq 0$, alors $(f^{-1})'(y_0) = \frac{1}{f'(f^{-1}(y_0))}$.

> [!definition] Tableau des dérivées des réciproques
> | Fonction $f(x)$ | Dérivée $f'(x)$ | Domaine de dérivabilité |
> | :--- | :--- | :--- |
> | $\arcsin(x)$ | $\dfrac{1}{\sqrt{1 - x^2}}$ | $]-1, 1[$ *(tangentes verticales en $\pm 1$)* |
> | $\arccos(x)$ | $-\dfrac{1}{\sqrt{1 - x^2}}$ | $]-1, 1[$ *(tangentes verticales en $\pm 1$)* |
> | $\arctan(x)$ | $\dfrac{1}{1 + x^2}$ | $\mathbb{R}$ |
> | $\operatorname{arccot}(x)$ | $-\dfrac{1}{1 + x^2}$ | $\mathbb{R}$ |

> [!example] Démonstration par dérivation implicite
> Pour $x \in ]-1, 1[$, on dérive des deux côtés l'identité $\sin(\arcsin(x)) = x$ à l'aide de la règle de la chaîne :
> $$\cos(\arcsin(x)) \cdot \arcsin'(x) = 1$$
> Or, comme $\arcsin(x) \in \left]-\frac{\pi}{2}, \frac{\pi}{2}\right[$, on a $\cos(\arcsin(x)) = \sqrt{1 - x^2} > 0$, d'où :
> $$\arcsin'(x) = \frac{1}{\sqrt{1 - x^2}}$$
> De même, $\tan(\arctan(x)) = x \implies \big(1 + \tan^2(\arctan(x))\big)\arctan'(x) = 1 \implies \arctan'(x) = \frac{1}{1 + x^2}$.

# Application aux identités constantes par morceaux

D'après le [[cours/analyse-1/continuite-et-derivabilite/calcul-differentiel#sens-de-variation|théorème des accroissements finis]], si $f$ est dérivable sur un **[[cours/algebre-lineaire/ensembles/intervalles|intervalle]]** ouvert $I$ et si $f'(x) = 0$ pour tout $x \in I$, alors $f$ est **constante sur $I$**.

> [!warning] Attention aux domaines non connexes !
> Si $D_{f'}$ est une **réunion d'intervalles disjoints**, la constante peut être **différente sur chaque intervalle**. Il faut évaluer $f$ en un point de chaque intervalle.

### Exemple
Soit $f(x) = \arctan(x) + \arctan\left(\frac{1 - x}{1 + x}\right)$ définie sur $\mathbb{R} \setminus \{-1\}$. Pour tout $x \neq -1$ :
$$f'(x) = \frac{1}{1 + x^2} + \frac{1}{1 + \left(\frac{1-x}{1+x}\right)^2} \cdot \frac{-(1+x) - (1-x)}{(1+x)^2} = \frac{1}{1 + x^2} - \frac{2}{(1+x)^2 + (1-x)^2} = \frac{1}{1 + x^2} - \frac{1}{1 + x^2} = 0$$
- Sur $]-1, +\infty[$ : $f(0) = \arctan(0) + \arctan(1) = \frac{\pi}{4} \implies \arctan\left(\frac{1-x}{1+x}\right) = \frac{\pi}{4} - \arctan(x)$.
- Sur $]-\infty, -1[$ : $\lim_{x \to -\infty} f(x) = -\frac{\pi}{2} + \arctan(-1) = -\frac{3\pi}{4} \implies \arctan\left(\frac{1-x}{1+x}\right) = -\frac{3\pi}{4} - \arctan(x)$.
