---
title: Les Lois de Newton
order: 1
---

# Référentiel d'inertie et quantité de mouvement

> [!definition] Référentiel d'inertie (galiléen)
> Un **référentiel d'inertie** (ou galiléen) est un référentiel dans lequel un corps isolé (soumis à aucune force) persévère dans son état de repos ou de mouvement rectiligne uniforme.  
> En pratique, pour des expériences de courte durée à la surface de la Terre, le **référentiel terrestre** est assimilé à un référentiel d'inertie. Pour le mouvement de satellites ou de planètes, on utilise le référentiel **géocentrique** (lié au centre de la Terre) ou **héliocentrique**.

> [!definition] Quantité de mouvement
> La **quantité de mouvement** d'un objet de masse $m$ et de vitesse $\vec{v}$ est le vecteur :
> $$\vec{P} = m\vec{v} \qquad (\text{en }\text{kg}\cdot\text{m}\cdot\text{s}^{-1})$$

# Les trois lois de Newton

## Première loi : Principe d'inertie

> [!definition] Première loi de Newton
> Dans un référentiel d'inertie, si la somme vectorielle des forces extérieures agissant sur un objet est nulle ($\sum \vec{F}_{\text{ext}} = \vec{0}$), alors son vecteur vitesse $\vec{v}$ est **constant** (l'objet reste immobile ou en MRU).

> [!example] Effet d'inertie dans un train
> Si vous êtes debout dans un train et que vous êtes soudainement projeté contre une paroi latérale, c'est que le train **vient de prendre un virage** (ou d'accélérer latéralement) : par inertie, votre corps tend à conserver sa vitesse rectiligne initiale tandis que le train tourne sous vos pieds.

## Deuxième loi : Principe fondamental de la dynamique

> [!definition] Deuxième loi de Newton
> Dans un référentiel d'inertie, la somme des forces extérieures exercées sur un objet est égale à la dérivée temporelle de sa quantité de mouvement :
> $$\sum \vec{F}_{\text{ext}} = \dot{\vec{P}} = \frac{d\vec{P}}{dt}$$
> Si la masse $m$ est constante, cela devient :
> $$\sum \vec{F}_{\text{ext}} = m\vec{a}$$

**Cas particulier de l'équilibre (statique) :** si l'objet est immobile ou en mouvement rectiligne uniforme ($\vec{a} = \vec{0}$), alors :
$$\sum \vec{F}_{\text{ext}} = \vec{0}$$

## Troisième loi : Principe d'action-réaction

> [!definition] Troisième loi de Newton
> Si un objet $A$ exerce une force $\vec{F}_{A \to B}$ sur un objet $B$, alors l'objet $B$ exerce simultanément sur $A$ une force $\vec{F}_{B \to A}$ de même direction, de même norme et de sens opposé :
> $$\vec{F}_{B \to A} = -\vec{F}_{A \to B}$$

> [!warning] Deux forces appliquées à deux objets différents !
> Les forces d'action et de réaction ne s'annulent jamais dans le bilan d'un même objet isolé, car elles s'exercent sur **deux objets distincts**. En revanche, si l'on regroupe $A$ et $B$ en un seul système $\{A + B\}$, $\vec{F}_{A\to B}$ et $\vec{F}_{B\to A}$ deviennent des **forces internes** qui s'annulent mutuellement.

# Méthode systématique de résolution

Pour tout problème de dynamique, on applique rigoureusement les étapes suivantes :

1. **Schéma :** dessiner la situation et représenter toutes les forces.
2. **Objet :** définir clairement le système étudié (ex. la masse $m$, ou l'ensemble $\{M + m\}$).
3. **Forces (extérieures) :** dresser le bilan de toutes les forces exercées *sur* cet objet par l'extérieur.
4. **Deuxième loi de Newton (vectorielle) :** écrire $\sum \vec{F}_{\text{ext}} = m\vec{a}$ (ou $\vec{0}$ à l'équilibre).
5. **Repère et projection :** choisir un repère judicieux (souvent un axe parallèle au mouvement/à la pente et un axe perpendiculaire, ou le [[cours/physique/cinematique/mouvement-circulaire-et-frenet|repère de Frenet]] $(\vec{e}_t, \vec{e}_n)$ pour un virage), puis projeter l'équation vectorielle selon chaque axe.
6. **Résolution :** résoudre le [[cours/algebre-lineaire/matrices/rang-et-systemes-lineaires|système d'équations]] obtenu (et exploiter les liaisons cinématiques s'il y a plusieurs objets reliés par un fil).
