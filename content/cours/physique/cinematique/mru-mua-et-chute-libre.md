---
title: MRU, MUA, Chute Libre et Référentiels
order: 2
---

# Mouvement Rectiligne Uniforme (MRU)

Un objet est en **MRU** lorsque son accélération est nulle ($\vec{a}(t) = \vec{0}$), donc son vecteur vitesse est constant : $\vec{v}(t) = \vec{v}_0$.

> [!definition] Équations horaires du MRU
> Si l'objet se trouve en $\vec{r}_0$ à l'instant initial $t_0$ (souvent choisi à $t_0 = 0$) :
> $$\vec{a}(t) = \vec{0}$$
> $$\vec{v}(t) = \vec{v}_0$$
> $$\vec{r}(t) = \vec{r}_0 + \vec{v}_0 (t - t_0)$$

La trajectoire est une [[cours/geometrie-analytique/droites-en-coordonnees/equations-cartesiennes-et-parametriques|droite]] (d'équation paramétrique donnée par $\vec{r}(t)$).

# Mouvement Uniformément Accéléré (MUA)

Un objet est en **MUA** lorsque son vecteur accélération est constant : $\vec{a}(t) = \vec{a}_0 = \text{cte}$.

> [!definition] Équations horaires du MUA
> Pour un objet passant en $\vec{r}_0$ avec la vitesse $\vec{v}_0$ à l'instant $t_0 = 0$ :
> $$\vec{a}(t) = \vec{a}_0$$
> $$\vec{v}(t) = \vec{a}_0 t + \vec{v}_0$$
> $$\vec{r}(t) = \frac{1}{2}\vec{a}_0 t^2 + \vec{v}_0 t + \vec{r}_0$$

> [!example] Freinage en ligne droite
> Une luge lancée à $v_0 > 0$ subit une accélération constante $a_0 < 0$ (dirigée vers l'arrière).
> - **Temps d'arrêt** $t_f$ : $v(t_f) = a_0 t_f + v_0 = 0 \implies t_f = -\frac{v_0}{a_0}$.
> - **Distance de freinage** : $d_f = x(t_f) = \frac{1}{2}a_0 t_f^2 + v_0 t_f = -\frac{v_0^2}{2a_0}$.
> - Pour trouver l'instant $t_d$ où une distance $d$ est parcourue, on résout le [[cours/analyse-1/algebre-reelle-et-equations/trinomes-du-second-degre|trinôme du second degré]] $\frac{1}{2}a_0 t_d^2 + v_0 t_d - d = 0$ et on garde la plus petite racine positive physiquement pertinente.

# Chute libre

Un objet est en **chute libre** lorsqu'il n'est soumis qu'à l'action de la pesanteur (frottements de l'air négligés). Son accélération est constante, verticale vers le bas, égale à l'accélération de la pesanteur $\vec{g}$ (de norme $g \approx 9.81\,\text{m}\,\text{s}^{-2}$ à la surface de la Terre).

C'est un cas particulier de **MUA** avec $\vec{a}_0 = \vec{g}$ :
$$\vec{r}(t) = \frac{1}{2}\vec{g}t^2 + \vec{v}_0 t + \vec{r}_0$$

En choisissant un repère $(O, \vec{e}_x, \vec{e}_y)$ avec $\vec{e}_y$ vertical vers le **haut** (donc $\vec{g} = -g\,\vec{e}_y$) et $\vec{v}_0 = (v_{0x}, v_{0y})$ :
$$\begin{cases} x(t) = v_{0x} t + x_0 \\ y(t) = -\dfrac{1}{2}g t^2 + v_{0y} t + y_0 \end{cases}$$

- **Mouvement vertical** ($v_{0x} = 0$) : la trajectoire est rectiligne.
- **Mouvement avec composante horizontale** ($v_{0x} \neq 0$) : la trajectoire $y(x)$ est une **parabole**.
- **Indépendance des mouvements** : le mouvement horizontal (MRU) et le mouvement vertical (MUA) sont indépendants. Ainsi, deux objets lâchés au même instant (ou l'un lâché sans vitesse initiale et l'autre tiré vers lui en ligne droite au même moment) subissent exactement le même terme $-\frac{1}{2}gt^2$ et se rencontrent dans les airs (expérience de la sarbacane et de la cible).

# Changement de référentiel (Composition des vitesses)

Lorsqu'un objet se déplace par rapport à un référentiel mobile $R'$ (par exemple un tram ou un ascenseur) qui se déplace lui-même à vitesse $\vec{v}_{\text{ent}}$ par rapport à un référentiel fixe $R$ (le sol), les vitesses s'additionnent vectoriellement :
$$\vec{v}_{/R}(t) = \vec{v}_{/R'}(t) + \vec{v}_{R'/R}(t)$$

> [!example] Objet tombant dans un tram
> Un objet tombe du plafond d'un tram roulant à $\vec{v}_{\text{tram}} = v_0\,\vec{e}_x$ :
> - **Pour un observateur dans le tram** : l'objet n'a pas de vitesse horizontale initiale ; sa trajectoire est une **droite verticale** et $\vec{v}_{/\text{tram}}(t) = -gt\,\vec{e}_y$.
> - **Pour un observateur dans la rue** : l'objet conserve la vitesse horizontale $v_0$ du tram ; sa trajectoire est une **parabole** et $\vec{v}_{/\text{rue}}(t) = v_0\,\vec{e}_x - gt\,\vec{e}_y$, de norme $\sqrt{v_0^2 + (gt)^2}$.
