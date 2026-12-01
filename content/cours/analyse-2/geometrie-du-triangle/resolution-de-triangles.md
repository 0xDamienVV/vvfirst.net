---
title: Résolution de Triangles
order: 1
---

# Conventions dans un triangle

Dans un triangle $ABC$ orienté positivement :
- les longueurs des côtés opposés aux sommets $A, B, C$ sont notées respectivement **$a = BC$**, **$b = AC$** et **$c = AB$** ;
- les angles intérieurs aux sommets $A, B, C$ sont notés respectivement **$\alpha, \beta, \gamma \in ]0, \pi[$**, avec $\alpha + \beta + \gamma = \pi$ ($180^\circ$).

# Théorème du cosinus et théorème du sinus

> [!definition] Théorème du cosinus (Al-Kashi)
> Dans tout triangle $ABC$ :
> $$a^2 = b^2 + c^2 - 2bc\cos(\alpha)$$
> $$b^2 = a^2 + c^2 - 2ac\cos(\beta)$$
> $$c^2 = a^2 + b^2 - 2ab\cos(\gamma)$$

Ce théorème généralise le théorème de Pythagore (cas $\alpha = \frac{\pi}{2}$) et découle directement du [[cours/geometrie-analytique/produit-scalaire/definition-et-proprietes|produit scalaire]] : $\|\vec{BC}\|^2 = \|\vec{AC} - \vec{AB}\|^2 = b^2 + c^2 - 2\vec{AC}\cdot\vec{AB}$.

> [!definition] Théorème du sinus
> Dans tout triangle $ABC$ :
> $$\frac{\sin(\alpha)}{a} = \frac{\sin(\beta)}{b} = \frac{\sin(\gamma)}{c}$$

## Stratégie de résolution et cas d'ambiguïté

- **3 côtés connus ($a, b, c$) :** utiliser le **théorème du cosinus** pour trouver un premier angle (de préférence le plus grand, opposé au plus grand côté, car $\cos$ distingue un angle aigu d'un angle obtus sur $]0, \pi[$), puis le théorème du sinus et $\alpha + \beta + \gamma = \pi$.
- **2 côtés et l'angle compris (ex. $b, c, \alpha$) :** calculer $a$ par le **théorème du cosinus**, puis les autres angles.
- **1 côté et 2 angles :** déduire le 3e angle par $\alpha + \beta + \gamma = \pi$, puis les deux autres côtés par le **théorème du sinus**.
- **2 côtés et un angle opposé (ex. $a, c, \alpha$) :** le théorème du sinus donne $\sin(\gamma) = \frac{c\sin\alpha}{a}$.

> [!warning] Ambiguïté du théorème du sinus
> Comme $\sin(\pi - \theta) = \sin(\theta)$, connaître $\sin(\gamma) \in ]0, 1[$ donne **deux angles possibles** dans $]0, \pi[$ : un angle aigu $\gamma_1$ et son supplémentaire obtus $\gamma_2 = \pi - \gamma_1$.  
> Il faut toujours vérifier si les deux valeurs sont compatibles avec $\alpha + \gamma < \pi$ (il peut y avoir $0$, $1$ ou $2$ triangles solutions !).

# Aire et cercles remarquables

## Aire d'un triangle et formule de Héron

En abaissant la hauteur $h = b\sin(\alpha)$ sur la base $c$, l'aire $S$ du triangle $ABC$ vaut :
$$S = \frac{1}{2}bc\sin(\alpha) = \frac{1}{2}ac\sin(\beta) = \frac{1}{2}ab\sin(\gamma)$$

En notant **$p = \frac{a + b + c}{2}$** le **demi-périmètre** du triangle :

> [!definition] Formule de Héron
> $$S = \sqrt{p(p - a)(p - b)(p - c)}$$

## Rayon du cercle circonscrit ($R$)

Le centre $O$ du cercle circonscrit est l'intersection des trois **médiatrices**. En utilisant l'angle au centre (double de l'angle inscrit $\alpha$) dans le triangle isocèle $OBC$, on a $\sin(\alpha) = \frac{a/2}{R}$, d'où :
$$R = \frac{a}{2\sin(\alpha)} = \frac{b}{2\sin(\beta)} = \frac{c}{2\sin(\gamma)}$$
En combinant avec $S = \frac{1}{2}bc\sin(\alpha)$ :
$$R = \frac{abc}{4S} = \frac{abc}{4\sqrt{p(p - a)(p - b)(p - c)}}$$

## Rayon du cercle inscrit ($r$)

Le cercle inscrit est tangent intérieurement aux trois côtés ; son centre est l'intersection des trois **bissectrices**. En découpant $ABC$ en trois triangles de hauteur $r$ et de bases $a, b, c$, on obtient $S = \frac{1}{2}ra + \frac{1}{2}rb + \frac{1}{2}rc = rp$, d'où :
$$r = \frac{S}{p} = \sqrt{\frac{(p - a)(p - b)(p - c)}{p}}$$
