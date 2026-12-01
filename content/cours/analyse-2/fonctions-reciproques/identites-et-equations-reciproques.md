---
title: Identités et Équations avec Réciproques
order: 2
---

# Démonstration d'identités

Pour démontrer une égalité ou calculer une somme d'angles définis par des fonctions réciproques, on procède en **deux étapes** :
1. **Appliquer une fonction trigonométrique** ($\sin$, $\cos$ ou $\tan$) à l'expression.
2. **Localiser strictement** l'angle pour conclure par [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#injectivité|injectivité]].

> [!example] Exemple 1 : $\forall x \in [-1, 1],\ \arcsin(x) + \arccos(x) = \dfrac{\pi}{2}$
> 1. On applique le sinus :
>    $$\sin\big(\arcsin(x) + \arccos(x)\big) = \sin(\arcsin x)\cos(\arccos x) + \cos(\arcsin x)\sin(\arccos x) = x^2 + (1 - x^2) = 1$$
> 2. **Localisation :** $\arcsin(x) \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ et $\arccos(x) \in [0, \pi]$, donc $\arcsin(x) + \arccos(x) \in \left[-\frac{\pi}{2}, \frac{3\pi}{2}\right]$.  
>    Le **seul** point de $\left[-\frac{\pi}{2}, \frac{3\pi}{2}\right]$ dont le sinus vaut $1$ est $\frac{\pi}{2}$. Donc $\arcsin(x) + \arccos(x) = \frac{\pi}{2}$.

> [!example] Exemple 2 : Calculer $\alpha = \arctan(2) + \arctan(3)$
> 1. $\tan(\alpha) = \frac{2 + 3}{1 - 2\cdot 3} = -1 \implies \alpha = -\frac{\pi}{4} + k\pi$ ($k \in \mathbb{Z}$).
> 2. **Localisation fine :** comme $2 > 0$ et $3 > 0$, $\arctan(2) \in \left]0, \frac{\pi}{2}\right[$ et $\arctan(3) \in \left]0, \frac{\pi}{2}\right[$, donc $\alpha \in ]0, \pi[$.  
>    L'unique valeur de $-\frac{\pi}{4} + k\pi$ dans $]0, \pi[$ est $\alpha = \frac{3\pi}{4}$.

# Restriction de domaine et calcul de réciproque

Pour rendre une fonction trigonométrique composée $f : A \to B$ [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|bijective]] et trouver $f^{-1}$ :
1. **Réduire l'expression** de $f(x)$ à l'aide des [[cours/analyse-2/trigonometrie-et-formules/formules-trigonometriques|formules trigonométriques]] pour déterminer $B = \operatorname{Im}(f)$.
2. **Choisir un intervalle $A$** tel que l'argument intérieur appartienne à la **détermination principale** de la fonction trigonométrique obtenue.
3. **Résoudre $f(x) = y$** pour $x \in A$ et $y \in B$ afin d'isoler $x = f^{-1}(y)$.

# Résolution d'équations avec fonctions réciproques

> [!definition] Méthode générale en 5 étapes
> 1. **Domaine de définition $D_{\text{def}}$ :** imposer que tous les arguments de $\arcsin$ et $\arccos$ appartiennent à $[-1, 1]$.
> 2. **Test de résolvabilité :** encadrer les deux membres à l'aide des images de $\arcsin, \arccos, \arctan, \operatorname{arccot}$ pour vérifier si l'égalité est possible.
> 3. **Isolement judicieux avant d'appliquer $\sin, \cos$ ou $\tan$ :** si l'équation est de la forme $\alpha + \beta = c$, il est souvent bien plus simple d'isoler un terme ($\alpha = c - \beta$) avant d'appliquer $\sin$ ou $\tan$, afin d'éviter l'apparition de doubles racines carrées.
> 4. **Résolution algébrique :** résoudre l'[[cours/analyse-1/algebre-reelle-et-equations/racines-et-irrationnelles|équation irrationnelle]] ou polynomiale obtenue (penser aux [[cours/analyse-1/algebre-reelle-et-equations/trinomes-du-second-degre#formules-de-viète|formules de Viète]] pour le signe des racines, et vérifier les valeurs interdites de $\tan$).
> 5. **Vérification / localisation des candidats :** appliquer $\sin, \cos$ ou $\tan$ est une **implication** ($\implies$) et non une équivalence ! Il faut **impérativement tester** chaque candidat dans l'équation de départ (par localisation).

> [!example] Exemple : Résoudre $\arcsin\left(x - \frac{1}{2}\right) + \arcsin(\sqrt{2}x) = -\frac{\pi}{4}$
> 1. **$D_{\text{def}}$ :** $x - \frac{1}{2} \in [-1, 1]$ et $\sqrt{2}x \in [-1, 1] \implies D_{\text{def}} = \left[-\frac{1}{2}, \frac{\sqrt{2}}{2}\right]$.
> 2. **Résolvabilité :** $\alpha + \beta \in [-\pi, \pi]$ et $-\frac{\pi}{4} \in [-\pi, \pi]$, donc c'est possible.
> 3. **Isolement :** on écrit $\alpha = -\frac{\pi}{4} - \beta$ puis on prend le sinus ($\implies$) :
>    $$x - \frac{1}{2} = -\sin\left(\frac{\pi}{4} + \beta\right) = -\frac{\sqrt{2}}{2}\sqrt{1 - 2x^2} - x \iff \frac{1}{2} - 2x = \frac{\sqrt{2}}{2}\sqrt{1 - 2x^2}$$
> 4. **Résolution :** la condition $\frac{1}{2} - 2x \ge 0$ restreint à $x \in \left[-\frac{1}{2}, \frac{1}{4}\right]$. En élevant au carré :
>    $$5x^2 - 2x - \frac{1}{4} = 0 \iff 5\left(x - \frac{1}{2}\right)\left(x + \frac{1}{10}\right) = 0$$
>    Seul $x = -\frac{1}{10} \in \left[-\frac{1}{2}, \frac{1}{4}\right]$ reste candidat.
> 5. **Vérification :** pour $x = -\frac{1}{10}$, $\gamma = \arcsin\left(-\frac{3}{5}\right) \in \left[-\frac{\pi}{2}, 0\right]$ et $\delta = \arcsin\left(-\frac{\sqrt{2}}{10}\right) \in \left[-\frac{\pi}{4}, 0\right]$. Comme $-\frac{\pi}{4} - \delta \in \left[-\frac{\pi}{4}, 0\right] \subset \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, l'injectivité de $\sin$ sur $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ donne bien $\gamma = -\frac{\pi}{4} - \delta$.  
>    Donc $S = \left\{-\frac{1}{10}\right\}$.
