---
title: Pression et Loi de l'Hydrostatique
order: 1
---

# Pression

> [!definition] Définition de la pression
> Lorsqu'une force de norme $F$ s'exerce perpendiculairement et uniformément sur une surface d'aire $S$, la **pression** $p$ est définie par :
> $$p = \frac{F}{S}$$
> L'unité SI de pression est le **pascal** ($\text{Pa}$) : $1\,\text{Pa} = 1\,\text{N}\,\text{m}^{-2}$.

À une même force appliquée, plus la surface de contact $S$ est grande, plus la pression est faible (ex. des raquettes dans la neige : $S_{\text{raquettes}} > S_{\text{pieds}} \implies p_{\text{raquettes}} < p_{\text{pieds}}$) ; inversement, une pointe très fine exerce une pression énorme (ex. pointe d'un compas).

La pression exercée par un fluide sur une paroi est toujours **perpendiculaire** à la paroi et dirigée **vers la paroi** : $\vec{F}_{\text{pression}} = p\,S\,\vec{n}_{\text{ext}}$.

La pression atmosphérique standard au niveau de la mer vaut environ $p_a$ (ou $p_0$) $\approx 10^5\,\text{Pa} = 1\,\text{bar}$.

# Loi fondamentale de l'hydrostatique

Dans un fluide **incompressible** et **homogène** de [[cours/physique/grandeurs-et-unites/masse-volumique-et-geometrie|masse volumique]] $\rho$ au repos dans le champ de pesanteur $g$, la pression augmente linéairement avec la profondeur.

> [!definition] Loi de l'hydrostatique
> Entre deux points $A$ et $B$ d'un même fluide au repos, situés à une différence de hauteur (verticale) $h = z_A - z_B \ge 0$ ($B$ étant plus profond que $A$) :
> $$p_B - p_A = \rho g h$$
> En particulier, à une profondeur $h$ sous la surface libre soumise à la pression atmosphérique $p_a$ :
> $$p(h) = p_a + \rho g h$$

## Conséquences importantes

- **Surface isobare (principe des vases communicants) :** dans un **même fluide continu** au repos, la pression est la **même en tout point d'un même plan horizontal** ($h = 0 \implies \Delta p = 0$).
- La pression ne dépend que de la profondeur $h$ et de $\rho$, **pas de la forme du récipient**.
- Pour un gaz (comme l'air, $\rho_{\text{air}} \approx 1.3\,\text{kg}\,\text{m}^{-3}$), $\rho$ est très faible devant celle d'un liquide ($\rho_{\text{eau}} = 10^3\,\text{kg}\,\text{m}^{-3}$) : sur de petites hauteurs, on néglige souvent la variation de pression due au poids de l'air (pression considérée uniforme dans le gaz).

> [!example] Aspiration avec deux pailles
> On aspire simultanément de l'eau (hauteur $H$) et un autre liquide (hauteur $h$) avec une même pression $p$ dans la bouche, la surface libre étant à $p_a$. Par la loi de l'hydrostatique :
> $$p_a - p = \rho_{\text{eau}} g H = \rho_{\text{liquide}} g h \implies d = \frac{\rho_{\text{liquide}}}{\rho_{\text{eau}}} = \frac{H}{h}$$
