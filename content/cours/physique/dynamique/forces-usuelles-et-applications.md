---
title: Forces Usuelles et Applications
order: 2
---

# Inventaire des forces usuelles

## 1. Poids et gravitation universelle

- **Gravitation universelle :** deux masses ponctuelles (ou sphériques homogènes) $m_1$ et $m_2$ séparées d'une distance $r$ entre leurs centres s'attirent avec une force de norme :
  $$F_{\text{grav}} = G \frac{m_1 m_2}{r^2} \qquad \text{avec } G \approx 6.67 \cdot 10^{-11}\,\text{N}\,\text{m}^2\,\text{kg}^{-2}$$
- **Poids :** au voisinage de la surface d'une planète, la force gravitationnelle s'identifie au poids :
  $$\vec{P}_{\text{poids}} = m\vec{g}$$
  dirigé verticalement vers le bas, avec $g = \frac{GM_T}{R_T^2} \approx 9.81\,\text{m}\,\text{s}^{-2}$ sur Terre.

## 2. Soutien (réaction normale du support) $\vec{S}$ ou $\vec{N}$

Lorsqu'un objet repose sur une surface, celle-ci exerce une force de soutien $\vec{S}$ **perpendiculaire à la surface** et dirigée vers l'objet (qui l'empêche de traverser la surface).

> [!warning] Condition de décrochement
> - Tant que l'objet reste en contact avec la surface, $\|\vec{S}\| > 0$ (non-décrochement).
> - Au moment précis où l'objet **décolle** de la surface (ex. wagonnet quittant une sphère, bille au sommet d'un looping), le soutien s'annule :
>   $$S = 0$$
> - L'indication d'une **balance** correspond à la norme de la force de soutien $\vec{S}$ qu'elle exerce sur l'objet posé dessus (attention : dans un ascenseur qui accélère vers le haut avec $a$, $S - mg = ma \implies S = m(g+a) > mg$).

## 3. Force de frottement $\vec{f}$

Parallèle à la surface de contact et **opposée au mouvement** (frottement cinétique) ou à la **tendance au mouvement** (frottement statique, ex. semelles empêchant de glisser sur un chariot).

## 4. Tension d'un fil $\vec{T}$

Pour un fil **parfaitement souple, inextensible et de masse négligeable** (et passant éventuellement sur des poulies sans masse et sans frottement) :
- La force exercée par le fil est toujours dirigée **le long du fil**, en **tirant** sur l'objet (jamais en poussant).
- La norme de la tension $T$ est la **même tout le long du fil**.
- Si deux objets sont reliés par un fil tendu inextensible, leurs déplacements, vitesses et accélérations le long du fil sont liés cinématiquement (par exemple $\| \vec{v}_1 \| = \| \vec{v}_2 \|$ et $a_1 = a_2$, attention toutefois aux systèmes de poulies mobiles où un facteur $2$ peut apparaître).

## 5. Force de rappel d'un ressort (Loi de Hooke)

Un ressort de constante de raideur $k$ (en $\text{N}\,\text{m}^{-1}$) et de longueur au repos (naturelle) $\ell_0$, déformé d'une longueur $d = \ell - \ell_0$ (allongement si $d > 0$, compression si $d < 0$), exerce une force de rappel proportionnelle à sa déformation et dirigée en sens opposé à celle-ci :
$$\vec{F}_{\text{ressort}} = -k\,\vec{d} \qquad \text{de norme } F = k\,|d|$$

> [!example] Ressorts en série
> Si une masse $m_1$ est suspendue à un premier ressort, et une masse $m_2$ est suspendue sous $m_1$ par un second ressort :
> - le ressort du bas ne soutient que $m_2$ : $d_2 = \frac{m_2 g}{k}$ ;
> - le ressort du haut soutient l'ensemble $(m_1 + m_2)$ : $d_1 = \frac{(m_1 + m_2)g}{k}$.

# Applications classiques

## Plan incliné d'un angle $\alpha$

On choisit un repère avec $\vec{e}_x$ parallèle à la pente et $\vec{e}_y$ perpendiculaire à la pente. En projetant le poids $m\vec{g}$ :
- composante parallèle à la pente (vers le bas) : $mg\sin\alpha$ ;
- composante perpendiculaire à la pente : $mg\cos\alpha$.

Sans frottement, un objet lâché sur le plan incliné subit selon $\vec{e}_x$ :
$$mg\sin\alpha = ma \implies a = g\sin\alpha$$
et selon $\vec{e}_y$ : $S - mg\cos\alpha = 0 \implies S = mg\cos\alpha$.

## Dynamique du mouvement circulaire

Dans le [[cours/physique/cinematique/mouvement-circulaire-et-frenet|repère de Frenet]] $(\vec{e}_t, \vec{e}_n)$, la deuxième loi de Newton projetée selon la normale $\vec{e}_n$ (dirigée vers le centre du cercle de rayon $R$) s'écrit :
$$\sum F_n = m a_n = m\frac{v^2}{R}$$

> [!example] Trois grands classiques du mouvement circulaire
> 1. **Virage surélevé (route verglacée d'angle $\alpha$) :** la seule force horizontale centripète est la composante du soutien $\vec{S}$ :
>    $$S\sin\alpha = m\frac{v^2}{R} \quad \text{et} \quad S\cos\alpha = mg \implies \tan\alpha = \frac{v^2}{Rg}$$
> 2. **Sommet d'un looping (rayon $R$) :** le poids et le soutien pointent tous deux vers le centre (le bas) :
>    $$S + mg = m\frac{v^2}{R}$$
>    Pour que la bille ne décroche pas ($S > 0$), il faut au sommet $v > \sqrt{Rg}$.
> 3. **Satellite géostationnaire :** en orbite circulaire à l'altitude $h$ autour de la Terre (rayon $R_T$, masse $m_T$), la force de gravitation fournit l'accélération centripète :
>    $$G\frac{m_T m}{(R_T + h)^2} = m\frac{v^2}{R_T + h} \quad \text{avec } v = \frac{2\pi(R_T + h)}{T}\ (T = 24\,\text{h})$$
>    D'où $h = \sqrt[3]{\frac{Gm_T T^2}{4\pi^2}} - R_T \approx 3.58 \cdot 10^7\,\text{m}$.
