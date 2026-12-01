---
title: Masse Volumique et Modélisation Géométrique
order: 2
---

# Masse volumique et densité

> [!definition] Masse volumique
> Pour un matériau homogène de masse $m$ et de volume $V$, la **masse volumique** $\rho$ (en $\text{kg}\,\text{m}^{-3}$) est définie par :
> $$\rho = \frac{m}{V} \quad \Longleftrightarrow \quad m = \rho V \quad \Longleftrightarrow \quad V = \frac{m}{\rho}$$

> [!definition] Densité
> La **densité** $d$ d'un corps (grandeur sans unité) est le rapport de sa masse volumique à celle d'un corps de référence (l'eau pour les liquides et solides, avec $\rho_{\text{eau}} = 10^3\,\text{kg}\,\text{m}^{-3}$) :
> $$d = \frac{\rho}{\rho_{\text{eau}}}$$

## Cas d'un alliage ou mélange homogène

Pour un alliage composé de plusieurs matériaux $1, 2, \dots$ de masses $m_i$ et de volumes $V_i$, si l'on fait l'hypothèse que **les volumes s'additionnent** (distances interatomiques inchangées) et que l'alliage est homogène :
$$\rho_{\text{alliage}} = \frac{M_{\text{totale}}}{V_{\text{total}}} = \frac{m_1 + m_2}{V_1 + V_2}$$

- Si l'on connaît les masses $m_1, m_2$, on calcule d'abord les volumes $V_i = m_i / \rho_i$.
- Si l'on connaît les volumes $V_1, V_2$, on calcule d'abord les masses $m_i = \rho_i V_i$.

# Rappels géométriques utiles

| Objet | Volume / Surface |
| :--- | :--- |
| Boule de rayon $R$ | $V = \dfrac{4}{3}\pi R^3$ |
| Cylindre de rayon $r$ et longueur $L$ | $V = \pi r^2 L$ |
| Parallélépipède de côtés $a, b, c$ | $V = a \cdot b \cdot c$ |
| Disque de rayon $r$ | $S = \pi r^2$ |
| Circonférence d'un cercle de rayon $R$ | $C = 2\pi R$ |

> [!example] Modélisation et hypothèses simplificatrices (enroulement d'un câble)
> Pour un câble cylindrique de rayon $r$ et de longueur $L$ enroulé sur une bobine de rayon $R$ :
> - Si l'on néglige l'épaisseur du câble ($r \ll R$), un tour a une longueur $2\pi R$, donc $N_{\text{tours}} = \frac{L}{2\pi R}$.
> - Si l'on tient compte de l'épaisseur du câble (l'axe du câble reste à longueur constante, à distance $R + r$ du centre), un tour a pour longueur $2\pi(R + r)$, d'où $N_{\text{tours}} = \frac{L}{2\pi(R+r)}$.
> - Si l'on tient en plus compte de l'enroulement en spirale (décalage d'un diamètre $2r$ par tour), le [[cours/analyse-2/geometrie-du-triangle/resolution-de-triangles|théorème de Pythagore]] donne $\ell = \sqrt{[2\pi(R+r)]^2 + (2r)^2}$.

# Diamètre apparent

Le **diamètre apparent** $D_{\text{app}}$ d'un astre sphérique de rayon $R$ observé à une distance $d$ (de centre à centre) est l'angle d'ouverture entre les deux rayons extrêmes de visée tangents à la sphère.

Par le théorème de Thalès (le rayon tangent est perpendiculaire au rayon de la sphère au point de tangence), on forme un triangle rectangle d'hypoténuse $d$ et de côté opposé $R$ à l'angle $\alpha = D_{\text{app}}/2$. À l'aide des [[cours/analyse-2/fonctions-reciproques/fonctions-trigonometriques-reciproques|fonctions trigonométriques réciproques]] :
$$\sin\alpha = \frac{R}{d} \implies D_{\text{app}} = 2\alpha = 2\arcsin\left(\frac{R}{d}\right)$$
(Pour de petits angles en radians, $\arcsin(x) \approx x$, donc $D_{\text{app}} \approx \frac{2R}{d}\text{ rad}$.)
