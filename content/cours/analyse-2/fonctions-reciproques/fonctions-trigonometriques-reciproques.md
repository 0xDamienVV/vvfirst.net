---
title: Définitions et Propriétés des Réciproques
order: 1
---

# Principe de la détermination principale

Les fonctions trigonométriques étant périodiques sur $\mathbb{R}$, elles ne sont pas [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#injectivité|injectives]] sur leur domaine naturel. Pour définir une fonction [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|réciproque]], on restreint le domaine de départ à un intervalle sur lequel la fonction est strictement monotone et [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|bijective]] : on appelle cet intervalle la **détermination principale**.

# Arcsinus ($\arcsin$)

La fonction $\sin$ est bijective sur tout intervalle $\left[-\frac{\pi}{2} + k\pi, \frac{\pi}{2} + k\pi\right]$ ($k \in \mathbb{Z}$). On choisit la **détermination principale $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$**.

> [!definition] Définition de $\arcsin$
> $$\arcsin : [-1, 1] \longrightarrow \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$$
> Pour $x \in [-1, 1]$, $y = \arcsin(x)$ est l'**unique angle** dans $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ tel que $\sin(y) = x$.

## Propriétés de $\arcsin$

1. $\forall x \in [-1, 1],\ \sin(\arcsin(x)) = x$.
2. $\arcsin(\sin(x)) = x \iff x \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$.
   *(Attention : $\arcsin\left(\sin\frac{5\pi}{6}\right) = \arcsin\left(\frac{1}{2}\right) = \frac{\pi}{6} \neq \frac{5\pi}{6}$ !)*
3. **Résolution générale :** pour $a \in [-1, 1]$ :
   $$\sin(x) = a \quad \Longleftrightarrow \quad x = \arcsin(a) + 2k\pi \quad \text{ou} \quad x = \pi - \arcsin(a) + 2k\pi \quad (k \in \mathbb{Z})$$
4. **Compositions :** comme $\arcsin(x) \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, $\cos(\arcsin(x)) \ge 0$, donc :
   $$\forall x \in [-1, 1],\ \cos(\arcsin(x)) = \sqrt{1 - x^2}, \qquad \forall x \in ]-1, 1[,\ \tan(\arcsin(x)) = \frac{x}{\sqrt{1 - x^2}}$$
5. **Parité :** $\arcsin$ est **impaire** : $\forall x \in [-1, 1],\ \arcsin(-x) = -\arcsin(x)$.

# Arccosinus ($\arccos$)

Les déterminations du cosinus sont les intervalles $[k\pi, (k+1)\pi]$. La **détermination principale est $[0, \pi]$**.

> [!definition] Définition de $\arccos$
> $$\arccos : [-1, 1] \longrightarrow [0, \pi]$$
> Pour $x \in [-1, 1]$, $y = \arccos(x)$ est l'**unique angle** dans $[0, \pi]$ tel que $\cos(y) = x$.

## Propriétés de $\arccos$

1. $\forall x \in [-1, 1],\ \cos(\arccos(x)) = x$.
2. $\arccos(\cos(x)) = x \iff x \in [0, \pi]$.
3. **Résolution générale :** pour $a \in [-1, 1]$ :
   $$\cos(x) = a \quad \Longleftrightarrow \quad x = \arccos(a) + 2k\pi \quad \text{ou} \quad x = -\arccos(a) + 2k\pi \quad (k \in \mathbb{Z})$$
4. **Compositions :** comme $\arccos(x) \in [0, \pi]$, $\sin(\arccos(x)) \ge 0$, donc :
   $$\forall x \in [-1, 1],\ \sin(\arccos(x)) = \sqrt{1 - x^2}, \qquad \forall x \in [-1, 1] \setminus \{0\},\ \tan(\arccos(x)) = \frac{\sqrt{1 - x^2}}{x}$$
5. **Symétrie :** $\forall x \in [-1, 1],\ \arccos(-x) = \pi - \arccos(x)$ ($\arccos$ n'est ni paire ni impaire).

# Arctangente ($\arctan$) et Arccotangente ($\operatorname{arccot}$)

> [!definition] Définitions de $\arctan$ et $\operatorname{arccot}$
> - Sur la détermination principale $\left]-\frac{\pi}{2}, \frac{\pi}{2}\right[$ de $\tan$ :
>   $$\arctan : \mathbb{R} \longrightarrow \left]-\frac{\pi}{2}, \frac{\pi}{2}\right[, \qquad y = \arctan(x) \iff \tan(y) = x \text{ et } y \in \left]-\frac{\pi}{2}, \frac{\pi}{2}\right[$$
> - Sur la détermination principale $]0, \pi[$ de $\cot$ :
>   $$\operatorname{arccot} : \mathbb{R} \longrightarrow ]0, \pi[, \qquad y = \operatorname{arccot}(x) \iff \cot(y) = x \text{ et } y \in ]0, \pi[$$

## Propriétés de $\arctan$ et $\operatorname{arccot}$

1. $\forall x \in \mathbb{R},\ \tan(\arctan(x)) = x$ et $\cot(\operatorname{arccot}(x)) = x$.
2. $\arctan(\tan(x)) = x \iff x \in \left]-\frac{\pi}{2}, \frac{\pi}{2}\right[$, et $\operatorname{arccot}(\cot(x)) = x \iff x \in ]0, \pi[$.
3. **Résolution générale :** $\tan(x) = a \iff x = \arctan(a) + k\pi$, et $\cot(x) = a \iff x = \operatorname{arccot}(a) + k\pi$ ($k \in \mathbb{Z}$).
4. **Compositions** (via le triangle rectangle de côtés $1$ et $x$, d'hypoténuse $\sqrt{1 + x^2}$) **:**
   $$\forall x \in \mathbb{R},\ \sin(\arctan(x)) = \frac{x}{\sqrt{1 + x^2}}, \qquad \cos(\arctan(x)) = \frac{1}{\sqrt{1 + x^2}}$$
5. **Parité / symétrie :**
   $$\forall x \in \mathbb{R},\ \arctan(-x) = -\arctan(x) \text{ (impaire)}, \qquad \operatorname{arccot}(-x) = \pi - \operatorname{arccot}(x)$$
