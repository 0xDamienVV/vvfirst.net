---
title: Centre de Masse et Quantité de Mouvement
order: 3
---

# Centre de masse d'un système

Pour un système composé de plusieurs masses ponctuelles $m_1, m_2, \dots, m_n$ situées aux positions $\vec{r}_1, \vec{r}_2, \dots, \vec{r}_n$ :

> [!definition] Position du centre de masse
> Le **centre de masse** (CM) est le barycentre des masses, défini par :
> $$\vec{r}_{\text{CM}} = \frac{m_1 \vec{r}_1 + m_2 \vec{r}_2 + \dots + m_n \vec{r}_n}{m_1 + m_2 + \dots + m_n} = \frac{\sum_i m_i \vec{r}_i}{M_{\text{tot}}}$$
> Par dérivation, sa vitesse vaut $\vec{v}_{\text{CM}} = \frac{\sum_i m_i \vec{v}_i}{M_{\text{tot}}}$.

Pour trouver le CM d'un objet composé de plusieurs solides homogènes simples (ex. deux barres en « L »), on commence par placer le CM de chaque barre en son milieu, puis on applique la formule ci-dessus à ces masses ponctuelles équivalentes.

# Théorème du centre de masse

En appliquant la deuxième loi de Newton à chaque partie du système et en sommant, toutes les **forces internes** (interactions entre les parties du système) s'annulent deux à deux par la [[lois-de-newton#troisième-loi--principe-daction-réaction|troisième loi de Newton]]. Il ne reste que les **forces extérieures** :

> [!definition] Théorème du centre de masse
> Le centre de masse d'un système de masse totale $M_{\text{tot}}$ se déplace comme un point matériel de masse $M_{\text{tot}}$ soumis à la résultante des seules **forces extérieures** :
> $$\sum \vec{F}_{\text{ext}} = M_{\text{tot}}\,\vec{a}_{\text{CM}} = \dot{\vec{P}}_{\text{tot}}$$

Ainsi, un objet complexe lancé en l'air (même s'il tourne sur lui-même) voit son CM décrire une **parabole** (chute libre : $\vec{a}_{\text{CM}} = \vec{g}$). De même, lors d'un saut en hauteur, l'athlète peut franchir une barre située au-dessus de la hauteur maximale de son CM en enroulant successivement les parties de son corps autour de la barre.

# Conservation de la quantité de mouvement

La quantité de mouvement totale d'un système vaut $\vec{P}_{\text{tot}} = \sum_i m_i \vec{v}_i = M_{\text{tot}}\,\vec{v}_{\text{CM}}$.

> [!definition] Principe de conservation de la quantité de mouvement
> Si la somme des forces extérieures agissant sur un système est **nulle** ($\sum \vec{F}_{\text{ext}} = \vec{0}$), alors la quantité de mouvement totale du système est **conservée** :
> $$\vec{P}_{\text{tot}} = \text{constante} \quad \Longleftrightarrow \quad \vec{P}_{\text{initial}} = \vec{P}_{\text{final}}$$
> Cette conservation peut aussi n'avoir lieu que **selon un axe** (par exemple $\sum F_{\text{ext}, x} = 0 \implies P_x = \text{cte}$).

> [!example] Applications : recul et collision
> 1. **Recul d'une arme à feu :** avant le tir, l'arme (masse $M$) et le projectile (masse $m$) sont immobiles ($\vec{P}_{\text{init}} = \vec{0}$). Juste après le tir, $M\vec{V} + m\vec{v} = \vec{0}$, d'où $\vec{V} = -\frac{m}{M}\vec{v}$.
> 2. **Balle traversant un wagonnet :** pendant le choc, les forces entre la balle et le wagonnet sont des forces internes très complexes, mais selon l'axe horizontal $\vec{e}_x$, aucune force extérieure n'agit. On écrit donc directement :
>    $$M V_x + m v_x = M V'_x + m v'_x$$
>    (Attention aux signes algébriques des vitesses selon l'orientation de $\vec{e}_x$ !)
