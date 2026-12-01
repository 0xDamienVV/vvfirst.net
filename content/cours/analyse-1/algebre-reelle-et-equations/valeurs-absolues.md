---
title: Valeurs Absolues
order: 1
---

> [!definition] Définition
> Pour tout $x \in \mathbb{R}$, la **valeur absolue** de $x$, notée $|x|$, est définie par :
> $$|x| = \begin{cases} x & \text{si } x \geq 0 \\ -x & \text{si } x < 0 \end{cases}$$
> Elle vérifie l'identité fondamentale :
> $$\forall x \in \mathbb{R}, \quad |x| = \sqrt{x^2}$$

### Exemples
- $|\sqrt{3} - 2| = 2 - \sqrt{3}$ *(car $\sqrt{3} < 2$)*
- $|x^2 + 1| = x^2 + 1$ *(toujours positif)*
- $|x^2 - 1| = \begin{cases} x^2 - 1 & \text{si } |x| \geq 1 \\ 1 - x^2 & \text{si } |x| < 1 \end{cases}$

# Résolution d'équations avec valeur absolue

Pour un réel $a \in \mathbb{R}$ :
$$|x| = a \Longleftrightarrow a \geq 0 \text{ et } x = \pm a$$

De manière générale, pour résoudre une équation de la forme $|f(x)| = g(x)$ :
$$|f(x)| = g(x) \Longleftrightarrow g(x) \geq 0 \text{ et } \big(f(x) = g(x) \text{ ou } f(x) = -g(x)\big)$$

On procède systématiquement en 4 étapes :
1. Déterminer le **domaine de définition** $D_{\text{def}}$.
2. Déterminer le **domaine de positivité** $D_{\text{pos}} = \{x \in D_{\text{def}} \mid g(x) \geq 0\}$.
3. Résoudre $f(x) = g(x)$ ou $f(x) = -g(x)$ pour obtenir les **solutions provisoires** $S_{\text{prov}}$.
4. Filtrer : $S = S_{\text{prov}} \cap D_{\text{def}} \cap D_{\text{pos}}$.

### Exemple : $|x^2 + 2x - 5| = x + 1$
1. $D_{\text{def}} = \mathbb{R}$.
2. $D_{\text{pos}} = \{x \in \mathbb{R} \mid x + 1 \geq 0\} = [-1, +\infty[$.
3. On résout :
   - $x^2 + 2x - 5 = x + 1 \Longleftrightarrow x^2 + x - 6 = 0 \Longleftrightarrow (x + 3)(x - 2) = 0 \implies x \in \{-3, 2\}$.
   - $x^2 + 2x - 5 = -(x + 1) \Longleftrightarrow x^2 + 3x - 4 = 0 \Longleftrightarrow (x + 4)(x - 1) = 0 \implies x \in \{-4, 1\}$.
   D'où $S_{\text{prov}} = \{-4, -3, 1, 2\}$.
4. En intersectant avec $D_{\text{pos}} = [-1, +\infty[$, on obtient $S = \{1, 2\}$.

# Inéquations avec valeur absolue

> [!definition] Encadrement
> Pour tout $a \in \mathbb{R}$ (même si $a < 0$, auquel cas l'[[cours/algebre-lineaire/ensembles/intervalles|intervalle]] est vide) :
> $$|x| \leq a \Longleftrightarrow x \in [-a, a]$$
> En général, sur $D_{\text{def}}$ :
> $$|g(x)| \leq f(x) \Longleftrightarrow g(x) \in [-f(x), f(x)] \Longleftrightarrow \begin{cases} g(x) \leq f(x) \\ g(x) \geq -f(x) \end{cases}$$

> [!tip] Pas besoin de $D_{\text{pos}}$ pour $\leq$
> Si $f(x) < 0$, l'intervalle $[-f(x), f(x)]$ est vide automatiquement : la condition $g(x) \leq f(x)$ et $g(x) \geq -f(x)$ est impossible, donc $D_{\text{pos}}$ est déjà garanti.
