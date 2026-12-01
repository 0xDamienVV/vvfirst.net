---
title: Énergie Cinétique, Potentielle et Conservation
order: 2
---

# Énergie cinétique et théorème de l'énergie cinétique

> [!definition] Énergie cinétique
> L'**énergie cinétique** d'un objet de masse $m$ se déplaçant à la vitesse de norme $v = \|\vec{v}\|$ est :
> $$E_{\text{cin}} = \frac{1}{2} m v^2 \qquad (\text{en }\text{J})$$

En intégrant la [[cours/physique/dynamique/lois-de-newton#deuxième-loi--principe-fondamental-de-la-dynamique|deuxième loi de Newton]] $\sum \vec{F}_{\text{ext}} = m\frac{d\vec{v}}{dt}$ le long de la trajectoire entre deux instants $t_1$ et $t_2$, on obtient le théorème fondamental suivant :

> [!definition] Théorème de l'énergie cinétique (TEC)
> La variation d'énergie cinétique d'un objet entre deux instants $t_1$ et $t_2$ est égale à la somme des travaux de **toutes les forces extérieures** s'exerçant sur lui entre ces deux instants :
> $$\Delta E_{\text{cin}} = E_{\text{cin}}(t_2) - E_{\text{cin}}(t_1) = \sum W_{1 \to 2}(\vec{F}_{\text{ext}}) = W_{t_1 \to t_2}^{\text{ext}}$$

# Forces conservatives et énergie potentielle

Une force est dite **conservative** si son travail entre deux points $A$ et $B$ **ne dépend pas du chemin suivi**, mais uniquement des positions initiale et finale. On peut alors lui associer une **énergie potentielle** $E_{\text{pot}}$ telle que :
$$W_{1 \to 2}(\vec{F}_{\text{cons}}) = E_{\text{pot}}(1) - E_{\text{pot}}(2) = -\Delta E_{\text{pot}}$$

| Force conservative | Énergie potentielle $E_{\text{pot}}$ | Remarque |
| :--- | :--- | :--- |
| Poids $m\vec{g}$ (champ uniforme) | $E_{\text{pot, pes}} = m g h$ | $h$ mesurée depuis une altitude de référence arbitraire ($E_{\text{pot}} = 0$) |
| Force de rappel d'un ressort | $E_{\text{pot, él}} = \dfrac{1}{2} k d^2$ | $d = \ell - \ell_0$ (allongement ou compression) |
| Gravitation universelle | $E_{\text{pot, grav}} = -G \dfrac{m M}{r}$ | Nulle à l'infini ($r \to +\infty$) ; $r$ distance entre les centres |

Les **forces non conservatives** typiques sont les forces de frottement $\vec{f}$, la tension d'un fil $\vec{T}$ (lorsqu'elle travaille) ou une force motrice.

# Énergie mécanique et conservation

> [!definition] Énergie mécanique
> L'**énergie mécanique** d'un objet est la somme de son énergie cinétique et de ses énergies potentielles :
> $$E_{\text{méc}} = E_{\text{cin}} + E_{\text{pot}}$$

En regroupant dans le TEC les travaux des forces conservatives (écrits $-\Delta E_{\text{pot}}$) et des forces non conservatives, on obtient le bilan d'énergie mécanique :
$$\Delta E_{\text{méc}} = E_{\text{méc}}(2) - E_{\text{méc}}(1) = W_{1 \to 2}^{\text{non cons.}}$$

## Cas 1 : Conservation de l'énergie mécanique

> [!definition] Conservation de l'énergie mécanique
> Si toutes les forces qui travaillent sont conservatives (c'est-à-dire s'il n'y a **pas de frottement** et que les autres forces non conservatives comme le soutien $\vec{S}$ ne travaillent pas), alors $W^{\text{non cons.}} = 0$ et l'énergie mécanique est **conservée** :
> $$E_{\text{méc}}(1) = E_{\text{méc}}(2) \quad \Longleftrightarrow \quad E_{\text{cin}}(1) + E_{\text{pot}}(1) = E_{\text{cin}}(2) + E_{\text{pot}}(2)$$

> [!example] Deux applications classiques
> 1. **Anneau vertical (looping) de rayon $R$ sans frottement :** pour que la bille lâchée d'une hauteur $h_0$ fasse le tour complet sans décoller, il faut au sommet (hauteur $2R$) que $S > 0$, soit $v_{\text{sommet}}^2 > Rg$ (voir [[cours/physique/dynamique/forces-usuelles-et-applications#dynamique-du-mouvement-circulaire|dynamique circulaire]]). La conservation de l'énergie mécanique entre le départ et le sommet donne :
>    $$mgh_0 = \frac{1}{2}m v_{\text{sommet}}^2 + mg(2R) > \frac{1}{2}m(Rg) + 2mgR = \frac{5}{2}mgR \implies h_0 > \frac{5}{2}R$$
> 2. **Vitesse de libération :** vitesse minimale $v_{\text{lib}}$ à communiquer depuis la surface d'une planète (masse $M$, rayon $R$) pour que l'objet atteigne l'infini ($r \to +\infty$) avec une vitesse nulle ($E_{\text{méc}}(\infty) = 0$) :
>    $$\frac{1}{2}m v_{\text{lib}}^2 - G\frac{mM}{R} = 0 \implies v_{\text{lib}} = \sqrt{\frac{2GM}{R}}$$
>    (Pour la Terre, $v_{\text{lib}} \approx 11.2\,\text{km}\,\text{s}^{-1}$.)

## Cas 2 : En présence de frottements

Lorsque des forces de frottement $\vec{f}$ agissent, leur travail $W_{1 \to 2}(\vec{f}) < 0$ dissipe de l'énergie mécanique (en chaleur) :
$$E_{\text{méc}}(2) - E_{\text{méc}}(1) = W_{1 \to 2}(\vec{f}) = -E_{\text{dissipée}} < 0$$

> [!warning] Chute sur un ressort : lâcher brutal vs descente lente
> Si on pose une masse $M$ sur un ressort vertical non déformé et qu'on la **lâche**, la compression maximale $d_{\text{max}}$ est donnée par la conservation de l'énergie mécanique ($v = 0$ en haut et au point le plus bas) :
> $$Mg d_{\text{max}} = \frac{1}{2}k d_{\text{max}}^2 \implies d_{\text{max}} = \frac{2Mg}{k}$$
> Si au contraire on la **soutient** jusqu'à l'équilibre immobile ($d_{\text{éq}} = \frac{Mg}{k}$), la main exerce une force non conservative qui dissipe la moitié de l'énergie potentielle : $d_{\text{éq}} = \frac{1}{2}d_{\text{max}}$.
