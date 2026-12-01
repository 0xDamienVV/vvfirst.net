---
title: Mouvement Circulaire et Repère de Frenet
order: 3
---

# Repère de Frenet : accélération tangentielle et normale

Pour décrire un mouvement le long d'une trajectoire courbe quelconque (en particulier circulaire de rayon $R$), il est souvent plus pratique d'utiliser le **repère de Frenet** $(\vec{e}_t, \vec{e}_n)$ attaché à l'objet :
- $\vec{e}_t$ est le vecteur unitaire **tangent** à la trajectoire, orienté dans le sens du mouvement ;
- $\vec{e}_n$ est le vecteur unitaire **normal** à la trajectoire, perpendiculaire à $\vec{e}_t$ et dirigé vers le **centre de courbure** (l'intérieur du virage).

> [!definition] Décomposition de la vitesse et de l'accélération
> Dans le repère de Frenet, la vitesse est toujours portée par $\vec{e}_t$ :
> $$\vec{v} = v\,\vec{e}_t \qquad (v = \|\vec{v}\|)$$
> L'accélération se décompose en deux composantes orthogonales :
> $$\vec{a} = a_t\,\vec{e}_t + a_n\,\vec{e}_n$$
> avec :
> - **Accélération tangentielle** (variation de la norme de la vitesse) : $a_t = \dot{v} = \dfrac{dv}{dt}$
> - **Accélération normale** ou **centripète** (variation de la direction de la vitesse) : $a_n = \dfrac{v^2}{R}$

La norme totale de l'accélération vaut $\|\vec{a}\| = \sqrt{a_t^2 + a_n^2}$, et l'angle $\alpha$ qu'elle forme avec le vecteur vitesse $\vec{v}$ vérifie $\cos\alpha = \frac{|a_t|}{\|\vec{a}\|}$ (ou $\tan\alpha = \frac{a_n}{|a_t|}$).

Si $a_t$ est constante, l'abscisse curviligne $s(t)$ (distance parcourue le long de la courbe) et la norme $v(t)$ suivent les lois d'un MUA :
$$v(t) = a_t t + v_0, \qquad s(t) = \frac{1}{2}a_t t^2 + v_0 t + s_0$$

# Mouvement circulaire et variables angulaires

Sur un cercle de rayon $R$, la position de l'objet peut être repérée par l'**angle** $\theta(t)$ (en [[cours/analyse-2/trigonometrie-et-formules/cercle-trigonometrique-et-fonctions|radians]]) parcouru depuis une origine :
- **Abscisse curviligne (arc)** : $s(t) = R\,\theta(t)$
- **Vitesse angulaire** (en $\text{rad}\,\text{s}^{-1}$) : $\omega(t) = \dot{\theta}(t) = \dfrac{d\theta}{dt}$, liée à la vitesse linéaire par :
  $$v = R\,\omega$$
- **Accélération angulaire** (en $\text{rad}\,\text{s}^{-2}$) : $\gamma(t) = \dot{\omega}(t) = \ddot{\theta}(t)$, liée à l'accélération tangentielle par :
  $$a_t = R\,\gamma$$
- **Accélération normale** : $a_n = \dfrac{v^2}{R} = R\,\omega^2$.

## Mouvement Circulaire Uniforme (MCU)

Lorsque la norme de la vitesse $v$ est constante ($a_t = 0$ et $\gamma = 0$), le mouvement est un **MCU** :
- $\omega = \text{cte}$ et $\theta(t) = \omega t + \theta_0$.
- Le mouvement est périodique de **période** $T = \dfrac{2\pi}{\omega} = \dfrac{2\pi R}{v}$ (durée d'un tour complet) et de **fréquence** $f = \dfrac{1}{T}$.
- L'accélération est purement centripète : $\vec{a} = \dfrac{v^2}{R}\,\vec{e}_n$.

> [!example] Critère de rencontre sur un cercle
> Deux mobiles $A$ et $B$ décrivant des angles $\alpha(t)$ et $\beta(t)$ sur un même cercle de rayon $R$ se rencontrent à l'instant $t_r$ si et seulement si leurs angles diffèrent d'un multiple entier de $2\pi$ :
> $$\exists\, t_r \in \mathbb{R},\ \exists\, k \in \mathbb{Z} \quad \text{tel que} \quad \alpha(t_r) = \beta(t_r) + 2k\pi$$
> ($k = 0$ correspond au cas où ils ont parcouru le même angle, $k = \pm 1$ à un tour d'avance ou de retard, etc.)
