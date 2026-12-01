---
title: Formules Trigonométriques
order: 2
---

# Formules d'addition et de soustraction

En faisant tourner le [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère]] d'un angle $\beta$ (voir [[cours/geometrie-analytique/transformations-du-plan/rotations|rotations]]), on obtient les formules d'addition et de soustraction :

> [!definition] Addition et soustraction
> $$\cos(\alpha + \beta) = \cos(\alpha)\cos(\beta) - \sin(\alpha)\sin(\beta)$$
> $$\cos(\alpha - \beta) = \cos(\alpha)\cos(\beta) + \sin(\alpha)\sin(\beta)$$
> $$\sin(\alpha + \beta) = \sin(\alpha)\cos(\beta) + \cos(\alpha)\sin(\beta)$$
> $$\sin(\alpha - \beta) = \sin(\alpha)\cos(\beta) - \cos(\alpha)\sin(\beta)$$
> $$\tan(\alpha \pm \beta) = \frac{\tan(\alpha) \pm \tan(\beta)}{1 \mp \tan(\alpha)\tan(\beta)}, \qquad \cot(\alpha \pm \beta) = \frac{\cot(\alpha)\cot(\beta) \mp 1}{\cot(\beta) \pm \cot(\alpha)}$$
> *(sous réserve que les dénominateurs et tangentes/cotangentes soient définis)*

**Exemple :** $\cos\left(\frac{7\pi}{12}\right) = \cos\left(\frac{\pi}{4} + \frac{\pi}{3}\right) = \frac{\sqrt{2}}{2}\cdot\frac{1}{2} - \frac{\sqrt{2}}{2}\cdot\frac{\sqrt{3}}{2} = \frac{\sqrt{2}(1 - \sqrt{3})}{4}$.

# Formules de duplication et de bissection

En posant $\alpha = \beta$ dans les formules d'addition, on obtient les **formules de duplication** :

$$\cos(2\alpha) = \cos^2(\alpha) - \sin^2(\alpha) = 1 - 2\sin^2(\alpha) = 2\cos^2(\alpha) - 1$$
$$\sin(2\alpha) = 2\sin(\alpha)\cos(\alpha), \qquad \tan(2\alpha) = \frac{2\tan(\alpha)}{1 - \tan^2(\alpha)}$$

En isolant $\cos^2$ et $\sin^2$ et en remplaçant $\alpha$ par $\frac{\alpha}{2}$, on obtient les **formules de bissection** :

$$\cos^2\left(\frac{\alpha}{2}\right) = \frac{1 + \cos(\alpha)}{2}, \qquad \sin^2\left(\frac{\alpha}{2}\right) = \frac{1 - \cos(\alpha)}{2}$$
$$\tan^2\left(\frac{\alpha}{2}\right) = \frac{1 - \cos(\alpha)}{1 + \cos(\alpha)}, \qquad \cot^2\left(\frac{\alpha}{2}\right) = \frac{1 + \cos(\alpha)}{1 - \cos(\alpha)}$$

> [!warning] Choix du signe lors de l'extraction de la racine
> Lorsqu'on écrit $\cos\left(\frac{\alpha}{2}\right) = \pm\sqrt{\frac{1+\cos(\alpha)}{2}}$ ou $\sin\left(\frac{\alpha}{2}\right) = \pm\sqrt{\frac{1-\cos(\alpha)}{2}}$, le signe $\pm$ n'est **pas** les deux valeurs simultanément !  
> Il faut impérativement **localiser $\frac{\alpha}{2}$** sur le cercle trigonométrique pour choisir le bon signe.  
> *Astuce :* restreindre d'abord l'intervalle de $\alpha$ autant que possible grâce aux informations sur le signe de $\sin\alpha$ ou $\cos\alpha$.

# Transformations produit-somme et somme-produit

En additionnant ou soustrayant les formules d'addition :

## Produit $\to$ Somme (linéarisation)

$$\cos(x)\cos(y) = \frac{1}{2}\big[\cos(x + y) + \cos(x - y)\big]$$
$$\sin(x)\sin(y) = -\frac{1}{2}\big[\cos(x + y) - \cos(x - y)\big]$$
$$\sin(x)\cos(y) = \frac{1}{2}\big[\sin(x + y) + \sin(x - y)\big]$$

## Somme $\to$ Produit (factorisation)

En posant $x = \frac{p+q}{2}$ et $y = \frac{p-q}{2}$ :

$$\cos(p) + \cos(q) = 2\cos\left(\frac{p + q}{2}\right)\cos\left(\frac{p - q}{2}\right)$$
$$\cos(p) - \cos(q) = -2\sin\left(\frac{p + q}{2}\right)\sin\left(\frac{p - q}{2}\right)$$
$$\sin(p) + \sin(q) = 2\sin\left(\frac{p + q}{2}\right)\cos\left(\frac{p - q}{2}\right)$$
$$\sin(p) - \sin(q) = 2\cos\left(\frac{p + q}{2}\right)\sin\left(\frac{p - q}{2}\right)$$

> [!example] Application : factoriser pour résoudre une équation
> Résoudre $\cos(x) + \cos\left(\frac{\pi}{3} - x\right) = \sin\left(\frac{\pi}{3}\right)$ :  
> On transforme le membre de gauche en produit :
> $$2\cos\left(\frac{\pi}{6}\right)\cos\left(x - \frac{\pi}{6}\right) = \frac{\sqrt{3}}{2} \iff 2\cdot\frac{\sqrt{3}}{2}\cos\left(x - \frac{\pi}{6}\right) = \frac{\sqrt{3}}{2} \iff \cos\left(x - \frac{\pi}{6}\right) = \frac{1}{2}$$

# Paramétrage rationnel en $t = \tan\left(\frac{x}{2}\right)$

Pour tout $x \in \mathbb{R} \setminus \{\pi + 2k\pi,\ k \in \mathbb{Z}\}$, en posant $t = \tan\left(\frac{x}{2}\right)$ :

$$\sin(x) = \frac{2t}{1 + t^2}, \qquad \cos(x) = \frac{1 - t^2}{1 + t^2}, \qquad \tan(x) = \frac{2t}{1 - t^2}\ (t \neq \pm 1), \qquad \cot(x) = \frac{1 - t^2}{2t}\ (t \neq 0)$$

> [!warning] Valeurs exclues
> Ce changement de variable n'est pas défini pour $x = \pi + 2k\pi$ ($k \in \mathbb{Z}$). Lorsqu'on l'utilise pour résoudre une équation, il faut toujours **tester manuellement** si $x = \pi + 2k\pi$ est solution.
