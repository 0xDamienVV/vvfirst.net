---
title: Cercle Trigonométrique et Fonctions
order: 1
---

# Angles et cercle trigonométrique

Dans un [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère orthonormé]] $(O; \vec{i}, \vec{j})$ orienté positivement (sens anti-horaire), le **cercle trigonométrique** $\mathcal{C}$ est le cercle de centre $O$ et de rayon $1$.

Un angle $\alpha \in \mathbb{R}$ (mesuré en **radians**) repère un unique point $P(\alpha)$ sur $\mathcal{C}$ obtenu par [[cours/geometrie-analytique/transformations-du-plan/rotations|rotation]] d'angle $\alpha$ du point $I(1, 0)$ autour de $O$.

**Conversion degrés $\leftrightarrow$ radians :**
$$\alpha_{\text{rad}} = \frac{\pi}{180} \cdot \alpha_{\text{deg}} \qquad \Longleftrightarrow \qquad \alpha_{\text{deg}} = \frac{180}{\pi} \cdot \alpha_{\text{rad}}$$

# Définitions des fonctions trigonométriques

> [!definition] Sinus et cosinus
> Pour tout angle $\alpha \in \mathbb{R}$, soit $P(\alpha) = (x, y)$ le point associé sur le cercle trigonométrique :
> - $\cos(\alpha) = x$ est l'**abscisse** de $P(\alpha)$,
> - $\sin(\alpha) = y$ est l'**ordonnée** de $P(\alpha)$.
>
> On définit ainsi deux [[cours/analyse-1/fonctions-et-limites/fonctions-reelles|fonctions]] $\cos : \mathbb{R} \to [-1, 1]$ et $\sin : \mathbb{R} \to [-1, 1]$.

> [!definition] Tangente et cotangente
> On considère la tangente verticale au cercle passant par $I(1, 0)$ et la tangente horizontale passant par $J(0, 1)$. L'intersection de la droite $(OP(\alpha))$ avec ces tangentes définit respectivement $T(\alpha) = (1, \tan\alpha)$ et $T'(\alpha) = (\cot\alpha, 1)$.  
> Par le théorème de Thalès :
> $$\tan(\alpha) = \frac{\sin(\alpha)}{\cos(\alpha)} \quad \text{sur } D_{\tan} = \mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi,\ k \in \mathbb{Z}\right\}$$
> $$\cot(\alpha) = \frac{\cos(\alpha)}{\sin(\alpha)} \quad \text{sur } D_{\cot} = \mathbb{R} \setminus \{k\pi,\ k \in \mathbb{Z}\}$$

## Relation fondamentale et triangle rectangle

Par le théorème de Pythagore appliqué au triangle rectangle de côtés $\cos\alpha$, $\sin\alpha$ et d'hypoténuse $1$ :
$$\cos^2(\alpha) + \sin^2(\alpha) = 1$$
En divisant par $\cos^2(\alpha)$ ou $\sin^2(\alpha)$ (lorsqu'ils sont non nuls) :
$$1 + \tan^2(\alpha) = \frac{1}{\cos^2(\alpha)}, \qquad 1 + \cot^2(\alpha) = \frac{1}{\sin^2(\alpha)}$$

Dans un **triangle rectangle** (via Thalès) :
$$\cos(\alpha) = \frac{\text{adjacent}}{\text{hypoténuse}}, \qquad \sin(\alpha) = \frac{\text{opposé}}{\text{hypoténuse}}, \qquad \tan(\alpha) = \frac{\text{opposé}}{\text{adjacent}}$$

# Signes, périodicité et symétries

## Signes par quadrant

| Quadrant | $\cos\alpha$ | $\sin\alpha$ | $\tan\alpha$ et $\cot\alpha$ |
| :--- | :---: | :---: | :---: |
| $\text{I} : \alpha \in [0, \frac{\pi}{2}]$ | $\ge 0$ | $\ge 0$ | $\ge 0$ |
| $\text{II} : \alpha \in [\frac{\pi}{2}, \pi]$ | $\le 0$ | $\ge 0$ | $\le 0$ |
| $\text{III} : \alpha \in [\pi, \frac{3\pi}{2}]$ | $\le 0$ | $\le 0$ | $\ge 0$ |
| $\text{IV} : \alpha \in [\frac{3\pi}{2}, 2\pi]$ | $\ge 0$ | $\le 0$ | $\le 0$ |

## Périodicité et parité

Voir [[cours/analyse-1/fonctions-et-limites/fonctions-reelles#propriétés-des-fonctions|parité et périodicité]] :
- $\cos$ et $\sin$ sont **$2\pi$-périodiques** : $\forall \alpha \in \mathbb{R},\ \forall k \in \mathbb{Z},\ \cos(\alpha + 2k\pi) = \cos(\alpha)$ et $\sin(\alpha + 2k\pi) = \sin(\alpha)$.
- $\tan$ et $\cot$ sont **$\pi$-périodiques** : $\tan(\alpha + k\pi) = \tan(\alpha)$ et $\cot(\alpha + k\pi) = \cot(\alpha)$.
- $\cos$ est **paire** ($\cos(-\alpha) = \cos\alpha$), tandis que $\sin$, $\tan$ et $\cot$ sont **impaires**.

## Symétries remarquables

| Transformation | $\cos$ | $\sin$ | $\tan$ |
| :--- | :--- | :--- | :--- |
| **Angles opposés** ($-\alpha$) | $\cos(-\alpha) = \cos(\alpha)$ | $\sin(-\alpha) = -\sin(\alpha)$ | $\tan(-\alpha) = -\tan(\alpha)$ |
| **Angles supplémentaires** ($\pi - \alpha$) | $\cos(\pi - \alpha) = -\cos(\alpha)$ | $\sin(\pi - \alpha) = \sin(\alpha)$ | $\tan(\pi - \alpha) = -\tan(\alpha)$ |
| **Diamétralement opposés** ($\alpha + \pi$) | $\cos(\alpha + \pi) = -\cos(\alpha)$ | $\sin(\alpha + \pi) = -\sin(\alpha)$ | $\tan(\alpha + \pi) = \tan(\alpha)$ |
| **Angles complémentaires** ($\frac{\pi}{2} - \alpha$) | $\cos\left(\frac{\pi}{2} - \alpha\right) = \sin(\alpha)$ | $\sin\left(\frac{\pi}{2} - \alpha\right) = \cos(\alpha)$ | $\tan\left(\frac{\pi}{2} - \alpha\right) = \cot(\alpha)$ |
| **Quart de tour** ($\frac{\pi}{2} + \alpha$) | $\cos\left(\frac{\pi}{2} + \alpha\right) = -\sin(\alpha)$ | $\sin\left(\frac{\pi}{2} + \alpha\right) = \cos(\alpha)$ | $\tan\left(\frac{\pi}{2} + \alpha\right) = -\cot(\alpha)$ |

# Valeurs remarquables et méthode de calcul

| $\alpha$ | $0$ | $\dfrac{\pi}{6}$ | $\dfrac{\pi}{4}$ | $\dfrac{\pi}{3}$ | $\dfrac{\pi}{2}$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $\cos(\alpha)$ | $1$ | $\dfrac{\sqrt{3}}{2}$ | $\dfrac{\sqrt{2}}{2}$ | $\dfrac{1}{2}$ | $0$ |
| $\sin(\alpha)$ | $0$ | $\dfrac{1}{2}$ | $\dfrac{\sqrt{2}}{2}$ | $\dfrac{\sqrt{3}}{2}$ | $1$ |
| $\tan(\alpha)$ | $0$ | $\dfrac{1}{\sqrt{3}}$ | $1$ | $\sqrt{3}$ | $/$ |
| $\cot(\alpha)$ | $/$ | $\sqrt{3}$ | $1$ | $\dfrac{1}{\sqrt{3}}$ | $0$ |

> [!example] Méthode : trouver les fonctions trigonométriques à partir d'une valeur et d'un intervalle
> **Exemple :** Calculer $\sin x$ sachant que $\cos x = \pm \frac{5}{13}$ et $\frac{15\pi}{2} \le x \le 8\pi$.
> 1. **Localisation sur le cercle :** $\frac{15\pi}{2} = 8\pi - \frac{\pi}{2}$, donc $x$ se trouve dans le **quadrant IV**. Ainsi $\cos x \ge 0$ et $\sin x \le 0$, d'où $\cos x = \frac{5}{13}$.
> 2. **Calcul algébrique (Pythagore ou Thalès) :**
>    $$\sin x = -\sqrt{1 - \cos^2 x} = -\sqrt{1 - \frac{25}{169}} = -\frac{12}{13}$$
