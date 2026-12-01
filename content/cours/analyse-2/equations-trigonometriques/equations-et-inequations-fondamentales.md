---
title: Équations et Inéquations Fondamentales
order: 1
---

# Équations trigonométriques de base

L'objectif est de ramener l'équation à la forme $\operatorname{trig}(u) = a$ avec $a \in \mathbb{R}$, puis de trouver un angle de référence $\alpha$ tel que $\operatorname{trig}(\alpha) = a$ (via les [[cours/analyse-2/trigonometrie-et-formules/cercle-trigonometrique-et-fonctions#valeurs-remarquables-et-méthode-de-calcul|valeurs remarquables]] ou les [[cours/analyse-2/fonctions-reciproques/fonctions-trigonometriques-reciproques|fonctions réciproques]]).

> [!definition] Familles de solutions dans $\mathbb{R}$ ($k \in \mathbb{Z}$)
> - **Cosinus :** $\cos(x) = a$ n'a de solutions que si $a \in [-1, 1]$. Si $\cos(\alpha) = a$ :
>   $$\cos(x) = \cos(\alpha) \quad \Longleftrightarrow \quad \begin{cases} x = \alpha + 2k\pi \\ \text{ou} \\ x = -\alpha + 2k\pi \end{cases} \quad (k \in \mathbb{Z})$$
> - **Sinus :** $\sin(x) = a$ n'a de solutions que si $a \in [-1, 1]$. Si $\sin(\alpha) = a$ :
>   $$\sin(x) = \sin(\alpha) \quad \Longleftrightarrow \quad \begin{cases} x = \alpha + 2k\pi \\ \text{ou} \\ x = \pi - \alpha + 2k\pi \end{cases} \quad (k \in \mathbb{Z})$$
> - **Tangente :** pour tout $a \in \mathbb{R}$ et $x \in D_{\tan}$ (si $\tan(\alpha) = a$) :
>   $$\tan(x) = \tan(\alpha) \quad \Longleftrightarrow \quad x = \alpha + k\pi \quad (k \in \mathbb{Z})$$
> - **Cotangente :** pour tout $a \in \mathbb{R}$ et $x \in D_{\cot}$ (si $\cot(\alpha) = a$) :
>   $$\cot(x) = \cot(\alpha) \quad \Longleftrightarrow \quad x = \alpha + k\pi \quad (k \in \mathbb{Z})$$

## Changement d'argument

Pour résoudre $\operatorname{trig}(ax + b) = c$, on pose $y = ax + b$, on résout pour $y$, puis on isole $x$ (en pensant à diviser aussi la période par $a$).

**Exemple :** $\cos(2x) = \frac{1}{2} = \cos\left(\frac{\pi}{3}\right) \iff 2x = \pm \frac{\pi}{3} + 2k\pi \iff x = \pm \frac{\pi}{6} + k\pi$ ($k \in \mathbb{Z}$).

> [!warning] Plus de solutions sur un même tour
> Multiplier l'argument par $n \in \mathbb{N}^*$ divise la période par $n$ et augmente donc le nombre de points solutions sur $[0, 2\pi[$.

# Localisation sur un intervalle et inéquations

## Problèmes avec localisation

Pour résoudre une équation sur un [[cours/algebre-lineaire/ensembles/intervalles|intervalle]] donné (ex. $x \in [\pi, 2\pi]$) :
1. **Résoudre sans localisation** dans $\mathbb{R}$ (en fonction de $k \in \mathbb{Z}$).
2. **Localiser graphiquement** sur le cercle trigonométrique (ou par encadrement sur $k \in \mathbb{Z}$).
3. **Ne garder que les points** appartenant à l'intervalle demandé.

## Inéquations trigonométriques

> [!example] Méthode : résoudre une inéquation trigonométrique (toujours avec un dessin !)
> Résoudre $\sin(2x) \ge \frac{1}{2}$ pour $x \in [2\pi, 3\pi]$ :
> 1. **Sans localisation :** on pose $y = 2x$. Sur le cercle, $\sin(y) \ge \frac{1}{2}$ correspond à l'arc supérieur entre $\frac{\pi}{6}$ et $\frac{5\pi}{6}$ :
>    $$\frac{\pi}{6} + 2k\pi \le 2x \le \frac{5\pi}{6} + 2k\pi \quad \Longleftrightarrow \quad \frac{\pi}{12} + k\pi \le x \le \frac{5\pi}{12} + k\pi \quad (k \in \mathbb{Z})$$
> 2. **Localisation sur $[2\pi, 3\pi]$ :** en testant $k = 2$, on obtient $\left[\frac{25\pi}{12}, \frac{29\pi}{12}\right] \subset [2\pi, 3\pi]$.  
>    Donc $S = \left[\frac{25\pi}{12}, \frac{29\pi}{12}\right]$.

> [!warning] Inéquations avec $\tan$ ou $\cot$
> Penser aux **valeurs interdites** (asymptotes verticales en $\frac{\pi}{2} + k\pi$ pour $\tan$, et $k\pi$ pour $\cot$) : les bornes correspondantes des intervalles sont toujours **ouvertes** !  
> Par exemple, $\tan(x) \ge -\frac{\sqrt{3}}{3}$ donne $-\frac{\pi}{6} + k\pi \le x < \frac{\pi}{2} + k\pi$.
