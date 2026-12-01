---
title: Position, Vitesse et Accélération
order: 1
---

# Référentiel et vecteur position

Décrire le mouvement d'un objet revient à répondre à deux questions : **« où ? »** et **« quand ? »**. Pour cela, on choisit :
- un **référentiel** (objet ou ensemble d'objets par rapport auquel on observe le mouvement) ;
- un [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère]] $(O, \vec{e}_x, \vec{e}_y)$ (ou $(O, \vec{e}_x, \vec{e}_y, \vec{e}_z)$ en 3D) muni d'une origine spatiale $O$ et d'une origine temporelle $t_0$.

> [!definition] Vecteur position
> Le **vecteur position** $\vec{r}(t) = \overrightarrow{OM(t)}$ est un [[cours/geometrie-analytique/vecteurs/definition-et-operations|vecteur]] reliant l'origine $O$ à la position de l'objet à l'instant $t$.  
> Dans une base orthonormée $(\vec{e}_x, \vec{e}_y)$, il se décompose par [[cours/geometrie-analytique/produit-scalaire/projection-orthogonale|projection]] en ses composantes :
> $$\vec{r}(t) = x(t)\,\vec{e}_x + y(t)\,\vec{e}_y = \begin{pmatrix} x(t) \\ y(t) \end{pmatrix}$$
> Sa norme (distance à l'origine) est $r = \|\vec{r}\| = \sqrt{x^2 + y^2}$.

Si l'on connaît la norme $r$ et l'angle $\alpha$ que fait $\vec{r}$ avec l'axe $\vec{e}_x$, la [[cours/analyse-2/trigonometrie-et-formules/cercle-trigonometrique-et-fonctions|trigonométrie]] donne :
$$x = r\cos\alpha, \qquad y = r\sin\alpha$$

## Trajectoire et déplacement

- La **trajectoire** $\Gamma$ est l'ensemble des points de l'espace occupés successivement par l'objet au cours du temps (elle répond à la question « où ? » sans se préoccuper du « quand ? »).
- Entre deux instants $t_1$ et $t_2$, le **vecteur déplacement** est la variation du vecteur position :
  $$\Delta\vec{r} = \vec{r}(t_2) - \vec{r}(t_1)$$

> [!definition] Critère de rencontre
> Deux objets $1$ et $2$ décrits dans le **même repère** (mêmes origines spatiale et temporelle) se rencontrent si et seulement s'ils se trouvent au **même endroit au même instant** :
> $$\exists\, t_r \quad \text{tel que} \quad \vec{r}_1(t_r) = \vec{r}_2(t_r)$$
> En projetant cette équation vectorielle selon les axes du repère, $t_r$ doit vérifier simultanément toutes les équations scalaires ($x_1(t_r) = x_2(t_r)$ et $y_1(t_r) = y_2(t_r)$).

# Vecteur vitesse

> [!definition] Vitesse moyenne et vitesse instantanée
> - Sur un intervalle de temps $\Delta t = t_2 - t_1$, la **vitesse moyenne** est :
>   $$\vec{v}_{\text{moy}} = \frac{\Delta\vec{r}}{\Delta t} = \frac{\vec{r}(t_2) - \vec{r}(t_1)}{t_2 - t_1}$$
>   Elle est toujours colinéaire à $\Delta\vec{r}$ et de même sens.
> - Lorsque $\Delta t \to 0$, on obtient la **vitesse instantanée**, qui est la [[cours/analyse-1/continuite-et-derivabilite/calcul-differentiel|dérivée]] du vecteur position par rapport au temps :
>   $$\vec{v}(t) = \lim_{\Delta t \to 0} \frac{\vec{r}(t + \Delta t) - \vec{r}(t)}{\Delta t} = \frac{d\vec{r}}{dt} = \dot{\vec{r}}(t) = \begin{pmatrix} \dot{x}(t) \\ \dot{y}(t) \end{pmatrix}$$

Propriétés géométriques de $\vec{v}(t)$ :
- $\vec{v}(t)$ est **toujours tangente à la trajectoire** $\Gamma$ ;
- elle indique le **sens du mouvement** ;
- sa norme $v = \|\vec{v}\|$ (en $\text{m}\,\text{s}^{-1}$) représente la distance parcourue par unité de temps.

# Vecteur accélération

> [!definition] Accélération moyenne et accélération instantanée
> - L'**accélération moyenne** sur $\Delta t$ est $\vec{a}_{\text{moy}} = \frac{\Delta\vec{v}}{\Delta t}$.
> - L'**accélération instantanée** (en $\text{m}\,\text{s}^{-2}$) est la dérivée du vecteur vitesse par rapport au temps :
>   $$\vec{a}(t) = \lim_{\Delta t \to 0} \frac{\vec{v}(t + \Delta t) - \vec{v}(t)}{\Delta t} = \frac{d\vec{v}}{dt} = \dot{\vec{v}}(t) = \ddot{\vec{r}}(t) = \begin{pmatrix} \ddot{x}(t) \\ \ddot{y}(t) \end{pmatrix}$$

> [!warning] Direction de l'accélération sur une courbe
> L'accélération $\vec{a}(t)$ mesure la variation du vecteur vitesse $\vec{v}$ (en norme **et** en direction) :
> - Si l'objet accélère en ligne droite, $\vec{a}$ est dans le sens de $\vec{v}$ ; s'il freine, $\vec{a}$ est dans le sens opposé.
> - Si la trajectoire est courbe, $\vec{a}(t)$ est **toujours dirigée vers l'intérieur du virage** (du côté concave de la trajectoire). Elle n'est jamais tangente à une trajectoire courbe (sauf si la vitesse est nulle ou à un point d'inflexion).
