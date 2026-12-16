---
title: Calcul Différentiel
order: 2
---

# Nombre dérivé et droite tangente

Soit $f : \mathbb{R} \to \mathbb{R}$ une fonction définie au voisinage de $x_0 \in D_f$.  
Pour $x \neq x_0$, la pente de la droite sécante $S$ passant par $(x_0, f(x_0))$ et $(x, f(x))$ est donnée par le **taux de variation** (ou *quotient différentiel*, ou *rapport de Newton*) :
$$\frac{f(x) - f(x_0)}{x - x_0}$$

> [!definition] Définition
> Si $\lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$ existe et est **finie** ($\in \mathbb{R}$), on dit que $f$ est **dérivable en $x_0$**, et on note cette limite $f'(x_0)$ :
> $$f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0} = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h} = \lim_{\Delta x \to 0} \frac{\Delta f}{\Delta x}$$
> Le réel $f'(x_0)$ est appelé le **nombre dérivé** de $f$ en $x_0$.

Si $f'(x_0)$ existe, il représente la **pente** de la [[cours/geometrie-analytique/droites-en-coordonnees/equations-cartesiennes-et-parametriques|droite]] tangente $T$ au graphe de $f$ au point $(x_0, f(x_0))$, dont l'équation est :
$$T : y = f(x_0) + f'(x_0)(x - x_0)$$
Si $f'(x_0) \neq 0$, la **droite normale** $N$ au graphe en $(x_0, f(x_0))$ est la droite perpendiculaire à $T$ passant par ce point, de pente $-\frac{1}{f'(x_0)}$ :
$$N : y = f(x_0) - \frac{1}{f'(x_0)}(x - x_0)$$
*(Si $f'(x_0) = 0$, la normale est la droite verticale $x = x_0$.)*

> [!tip] Angle entre deux courbes
> Si les graphes de $f$ et $g$ se coupent en $(x_0, y_0)$ où $f$ et $g$ sont dérivables, l'angle $\varphi \in \left[0, \frac{\pi}{2}\right]$ entre les deux courbes est l'angle entre leurs tangentes de pentes $m_1 = f'(x_0)$ et $m_2 = g'(x_0)$ (voir [[cours/analyse-2/trigonometrie-et-formules/formules-trigonometriques|formules d'addition de $\tan$]]) :
> $$\tan(\varphi) = \left|\frac{m_1 - m_2}{1 + m_1 m_2}\right| \qquad (\text{ou } \varphi = \frac{\pi}{2} \text{ si } m_1 m_2 = -1)$$

### Exemples
1. **Tangente classique :** pour $f(x) = x^2$ en $x_0 = \frac{1}{2}$ :
   $$f'\left(\frac{1}{2}\right) = \lim_{x \to \frac{1}{2}} \frac{x^2 - \frac{1}{4}}{x - \frac{1}{2}} = \lim_{x \to \frac{1}{2}} \left(x + \frac{1}{2}\right) = 1$$
   La tangente a pour équation $y = \frac{1}{4} + 1\left(x - \frac{1}{2}\right) = x - \frac{1}{4}$.
2. **Tangente verticale (non dérivable) :** pour $f(x) = \sqrt[3]{x}$ en $x_0 = 0$, $\lim_{x \to 0} \frac{\sqrt[3]{x}}{x} = \lim_{x \to 0} \frac{1}{(\sqrt[3]{x})^2} = +\infty$. $f$ n'est pas dérivable en $0$, mais admet une tangente verticale $T : x = 0$.
3. **Point anguleux (non dérivable) :** pour $f(x) = |x|$ en $x_0 = 0$, $\lim_{x \to 0^-} \frac{|x|}{x} = -1$ et $\lim_{x \to 0^+} \frac{|x|}{x} = 1$. Les limites à gauche et à droite diffèrent : $|x|$ n'est pas dérivable en $0$.
4. **Oscillations (non dérivable) :** pour $f(x) = x\sin\left(\frac{1}{x}\right)$ ($x \neq 0$) et $f(0) = 0$, $\lim_{x \to 0} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0} \sin\left(\frac{1}{x}\right)$ n'existe pas.

# Lien entre dérivabilité et continuité

> [!warning] Dérivable $\implies$ Continue, mais la réciproque est fausse !
> Si $f$ est **dérivable** en $x_0$, alors $f$ est **[[continuite|continue]]** en $x_0$.  
> En revanche, une fonction peut être continue en $x_0$ sans être dérivable en $x_0$ (ex. $f(x) = |x|$ en $0$).

> [!example] Démonstration
> Si $f$ est dérivable en $x_0$, alors pour $x \neq x_0$ :
> $$\lim_{x \to x_0} \big(f(x) - f(x_0)\big) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0} \cdot (x - x_0) = f'(x_0) \cdot 0 = 0$$
> Donc $\lim_{x \to x_0} f(x) = f(x_0)$, ce qui prouve que $f$ est continue en $x_0$.

## Dérivabilité à gauche et à droite

On définit de manière analogue la **dérivée à gauche** et la **dérivée à droite** en $x_0$ :
$$f'_g(x_0) = \lim_{x \to x_0^-} \frac{f(x) - f(x_0)}{x - x_0}, \qquad f'_d(x_0) = \lim_{x \to x_0^+} \frac{f(x) - f(x_0)}{x - x_0}$$
$f$ est dérivable en $x_0$ si et seulement si $f'_g(x_0)$ et $f'_d(x_0)$ existent (finies) et sont **égales** : $f'_g(x_0) = f'_d(x_0)$. Si elles existent mais sont différentes, le graphe admet un **point anguleux** en $x_0$ (comme $f(x) = |x|$ en $0$).

# Fonction dérivée et règles de dérivation

Si $f$ est dérivable en tout point d'un [[cours/algebre-lineaire/ensembles/intervalles|intervalle]] $I$, on dit que $f$ est **dérivable sur $I$**, et on note $f' : I \to \mathbb{R}$ sa **fonction dérivée**.  
Si $f'$ est elle-même dérivable sur $I$, on note $f'' = (f')'$ la **dérivée seconde**, et par [[cours/analyse-1/suites-et-series/suites-et-recurrence#raisonnement-par-récurrence|récurrence]] $f^{(n)} = (f^{(n-1)})'$ la dérivée $n$-ième. On dit que $f$ est de classe $C^k(I)$ si $f^{(k)}$ existe et est continue sur $I$.

> [!tip] Continûment dérivable ($C^1$) et limite de la dérivée
> Une fonction dérivable sur $I$ n'a pas nécessairement une dérivée continue. Toutefois, si $f$ est **continue en $x_0$**, dérivable sur un voisinage épointé de $x_0$, et si $\lim_{x \to x_0} f'(x) = L \in \mathbb{R}$, alors $f$ est dérivable en $x_0$ et $f'(x_0) = L$ (d'où $f$ est $C^1$ en $x_0$).

> [!definition] Règles de dérivation
> Soient $u, v$ deux fonctions dérivables en $x$ et $\lambda, \mu \in \mathbb{R}$ :
> - **Linéarité :** $(\lambda u + \mu v)'(x) = \lambda u'(x) + \mu v'(x)$
> - **Produit :** $(u \cdot v)'(x) = u'(x)v(x) + u(x)v'(x)$
> - **Inverse** (si $v(x) \neq 0$) **:** $\left(\dfrac{1}{v}\right)'(x) = -\dfrac{v'(x)}{v(x)^2}$
> - **Quotient** (si $v(x) \neq 0$) **:** $\left(\dfrac{u}{v}\right)'(x) = \dfrac{u'(x)v(x) - u(x)v'(x)}{v(x)^2}$
> - **[[cours/algebre-lineaire/applications/composition|Composition]] (règle de la chaîne) :** si $u$ est dérivable en $x$ et $v$ est dérivable en $u(x)$, alors :
>   $$(v \circ u)'(x) = v'(u(x)) \cdot u'(x)$$
> - **[[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|Réciproque]] :** si $f : I \to J$ est bijective, dérivable en $x_0 \in I$ avec $f'(x_0) \neq 0$, et si $f^{-1}$ est continue en $y_0 = f(x_0)$, alors $f^{-1}$ est dérivable en $y_0$ et :
>   $$(f^{-1})'(y_0) = \frac{1}{f'(x_0)} = \frac{1}{f'\big(f^{-1}(y_0)\big)}$$

## Dérivées des fonctions usuelles

| Fonction $f(x)$ | Dérivée $f'(x)$ | Domaine de dérivabilité |
| :--- | :--- | :--- |
| $c$ (constante) | $0$ | $\mathbb{R}$ |
| $x^n$ ($n \in \mathbb{Z}^*$) | $n x^{n-1}$ | $\mathbb{R}$ ($n > 0$) ou $\mathbb{R}^*$ ($n < 0$) |
| $x^\alpha$ ($\alpha \in \mathbb{R}$) | $\alpha x^{\alpha - 1}$ | $]0, +\infty[$ |
| $\sqrt{x}$ | $\dfrac{1}{2\sqrt{x}}$ | $]0, +\infty[$ |
| $\sin(x)$ | $\cos(x)$ | $\mathbb{R}$ |
| $\cos(x)$ | $-\sin(x)$ | $\mathbb{R}$ |
| $\tan(x)$ | $\dfrac{1}{\cos^2(x)} = 1 + \tan^2(x)$ | $\mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi,\ k \in \mathbb{Z}\right\}$ |
| $\cot(x)$ | $-\dfrac{1}{\sin^2(x)} = -(1 + \cot^2(x))$ | $\mathbb{R} \setminus \{k\pi,\ k \in \mathbb{Z}\}$ |

# Grands théorèmes du calcul différentiel

## Extremums locaux et théorème de Fermat

On dit que $f$ admet un **maximum local** (resp. **minimum local**) en $x_0 \in D_f$ s'il existe $\delta > 0$ tel que $\forall x \in D_f \cap ]x_0 - \delta, x_0 + \delta[$, $f(x) \le f(x_0)$ (resp. $f(x) \ge f(x_0)$).

> [!definition] Théorème de Fermat
> Soit $f : ]a, b[ \to \mathbb{R}$ dérivable en $x_0 \in ]a, b[$.  
> Si $f$ admet un **extremum local** en $x_0$, alors :
> $$f'(x_0) = 0$$
> (La tangente au graphe en $x_0$ est horizontale.)

> [!warning] Réciproque fausse !
> $f'(x_0) = 0$ (appelé **point critique** ou **stationnaire**) n'implique pas que $x_0$ soit un extremum.  
> Exemple : $f(x) = x^3$ vérifie $f'(0) = 0$, mais $0$ est un point d'inflexion, pas un extremum.  
> De plus, un extremum peut se trouver aux **bords** d'un intervalle fermé $[a, b]$ ou en un point où $f$ n'est **pas dérivable** (ex. $f(x) = |x|$ en $0$).

## Théorème de Rolle et Théorème des Accroissements Finis (TAF)

> [!definition] Théorème de Rolle
> Soit $f : [a, b] \to \mathbb{R}$ ($a < b$) telle que :
> 1. $f$ est [[continuite|continue]] sur $[a, b]$,
> 2. $f$ est dérivable sur $]a, b[$,
> 3. $f(a) = f(b)$.
>
> Alors il existe au moins un point $c \in ]a, b[$ tel que :
> $$f'(c) = 0$$

> [!definition] Théorème des Accroissements Finis (TAF / Lagrange)
> Soit $f : [a, b] \to \mathbb{R}$ ($a < b$) continue sur $[a, b]$ et dérivable sur $]a, b[$.  
> Alors il existe au moins un point $c \in ]a, b[$ tel que :
> $$f'(c) = \frac{f(b) - f(a)}{b - a} \quad \Longleftrightarrow \quad f(b) - f(a) = f'(c)(b - a)$$

Géométriquement, il existe au moins un point $c \in ]a, b[$ où la tangente est parallèle à la sécante reliant $(a, f(a))$ à $(b, f(b))$.

> [!example] Généralisation : Théorème de Cauchy
> Si $f, g : [a, b] \to \mathbb{R}$ sont continues sur $[a, b]$, dérivables sur $]a, b[$, et si $g'(x) \neq 0$ sur $]a, b[$, alors il existe $c \in ]a, b[$ tel que :
> $$\frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(c)}{g'(c)}$$

## Règle de Bernoulli-L'Hôpital

La règle de Bernoulli-L'Hôpital permet de lever certaines [[cours/analyse-1/fonctions-et-limites/limites-en-un-point-et-equivalents|formes indéterminées]] du type $\frac{0}{0}$ ou $\frac{\infty}{\infty}$.

> [!definition] Règle de Bernoulli-L'Hôpital
> Soient $f$ et $g$ deux fonctions dérivables sur un voisinage épointé de $x_0$ (ou au voisinage de $\pm\infty$), avec $g'(x) \neq 0$ sur ce voisinage.  
> Si $\lim_{x \to x_0} f(x) = \lim_{x \to x_0} g(x) = 0$ (cas $\frac{0}{0}$) **ou** $\lim_{x \to x_0} |f(x)| = \lim_{x \to x_0} |g(x)| = +\infty$ (cas $\frac{\infty}{\infty}$), et si :
> $$\lim_{x \to x_0} \frac{f'(x)}{g'(x)} = L \in \mathbb{R} \cup \{-\infty, +\infty\}$$
> alors :
> $$\lim_{x \to x_0} \frac{f(x)}{g(x)} = L$$

> [!warning] Précautions d'usage
> 1. Vérifier **impérativement** qu'on a bien une forme indéterminée $\frac{0}{0}$ ou $\frac{\infty}{\infty}$ avant d'appliquer la règle !
> 2. Si $\lim \frac{f'}{g'}$ n'existe pas, on **ne peut rien conclure** sur $\lim \frac{f}{g}$ (la réciproque est fausse).

# Applications à l'étude de fonctions

## Sens de variation

Conséquence directe du TAF : soit $f$ continue sur un intervalle $I$ et dérivable sur l'intérieur de $I$ :
- $f'(x) \ge 0$ sur $I \iff f$ est **croissante** sur $I$ (et $f'(x) > 0 \implies f$ est strictement croissante).
- $f'(x) \le 0$ sur $I \iff f$ est **décroissante** sur $I$ (et $f'(x) < 0 \implies f$ est strictement décroissante).
- $f'(x) = 0$ sur $I \iff f$ est **constante** sur $I$.

**Test de la dérivée première en un point critique $x_0$ :**
- Si $f'$ passe de $+$ à $-$ en $x_0$, alors $f$ admet un **maximum local** en $x_0$.
- Si $f'$ passe de $-$ à $+$ en $x_0$, alors $f$ admet un **minimum local** en $x_0$.
- Si $f'$ ne change pas de signe en $x_0$, ce n'est pas un extremum.

## Convexité et points d'inflexion

Soit $f$ deux fois dérivable sur un intervalle $I$ :
- Si $f''(x) \ge 0$ sur $I$, $f$ est **convexe** sur $I$ (son graphe est au-dessus de ses tangentes).
- Si $f''(x) \le 0$ sur $I$, $f$ est **concave** sur $I$ (son graphe est en dessous de ses tangentes).
- Un point $x_0$ où $f''$ s'annule en **changeant de signe** est un **point d'inflexion** (la tangente traverse le graphe).
- **Test de la dérivée seconde :** si $f'(x_0) = 0$ et $f''(x_0) > 0$ (resp. $< 0$), alors $x_0$ est un **minimum local** (resp. **maximum local**) strict de $f$.

## Approximation linéaire

Si $f$ est dérivable en $x_0$, on peut approcher $f(x)$ au voisinage de $x_0$ par sa tangente. En posant $x = x_0 + \Delta x$ ($\Delta x$ petit) :

> [!definition] Approximation linéaire
> $$f(x_0 + \Delta x) \approx f(x_0) + f'(x_0)\,\Delta x$$
> L'erreur commise tend vers $0$ plus vite que $\Delta x$ lorsque $\Delta x \to 0$.

### Exemple
Pour estimer $\sqrt[4]{16.032}$, on pose $f(x) = \sqrt[4]{x}$, $x_0 = 16$ et $\Delta x = 0.032$. Comme $f'(x) = \frac{1}{4\sqrt[4]{x^3}}$, on a $f(16) = 2$ et $f'(16) = \frac{1}{32}$, d'où :
$$\sqrt[4]{16.032} \approx 2 + \frac{0.032}{32} = 2.001$$

## Dérivées d'ordre supérieur

Pour trouver une formule générale pour $f^{(n)}(x)$ ($n \in \mathbb{N}^*$), on calcule les premières dérivées $f', f'', f''', \dots$ afin de conjecturer la formule, puis on la démontre par [[cours/analyse-1/suites-et-series/suites-et-recurrence#raisonnement-par-récurrence|récurrence]] :
- $\big(x^{-k}\big)^{(n)} = (-1)^n \dfrac{(k+n-1)!}{(k-1)!}\,x^{-(k+n)}$ *(par exemple, $(x^{-3})^{(n)} = \frac{1}{2}(-1)^n(n+2)!\,x^{-(n+3)}$)*.
- $\big(\sin(ax)\big)^{(n)} = a^n \sin\left(ax + \dfrac{n\pi}{2}\right)$ et $\big(\cos(ax)\big)^{(n)} = a^n \cos\left(ax + \dfrac{n\pi}{2}\right)$.
