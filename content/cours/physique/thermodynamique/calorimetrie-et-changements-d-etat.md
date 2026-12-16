---
title: Calorimétrie et Changements d'État
order: 2
---

# Chaleur sensible et capacité thermique

La **chaleur** $Q$ (en joules, $\text{J}$) est un transfert d'énergie thermique dû à une différence de température.

> [!definition] Chaleur sensible
> Pour faire varier la température d'un corps de masse $m$ de $T_i$ à $T_f$ **sans changement d'état**, la chaleur échangée vaut :
> $$Q = m\,c\,\Delta T = C\,\Delta T \qquad \text{avec } \Delta T = T_f - T_i$$
> - $c$ est la **capacité thermique massique** (ou *chaleur massique*, en $\text{J}\,\text{kg}^{-1}\,\text{K}^{-1}$). Par exemple, $c_{\text{eau}} \approx 4180\,\text{J}\,\text{kg}^{-1}\,\text{K}^{-1}$.
> - $C = m c$ est la **capacité thermique** du corps (en $\text{J}\,\text{K}^{-1}$).
> - Convention de signe : $Q > 0$ si le corps **reçoit** de la chaleur (il chauffe), $Q < 0$ s'il en **cède** (il refroidit).

# Changements d'état et chaleur latente

Lors d'un changement d'état (fusion/solidification, vaporisation/liquéfaction) à pression constante, la **température reste constante** tant que les deux phases coexistent.

> [!definition] Chaleur latente
> La chaleur nécessaire pour faire changer d'état une masse $m$ à température constante est :
> $$Q = \pm m\,\lambda$$
> - $\lambda$ est la **chaleur latente** (ou *enthalpie massique*) de changement d'état, en $\text{J}\,\text{kg}^{-1}$ (ex. $\lambda_{\text{fusion, glace}} \approx 3.3 \cdot 10^5\,\text{J}\,\text{kg}^{-1}$, $\lambda_{\text{vap, eau}} \approx 2.3 \cdot 10^6\,\text{J}\,\text{kg}^{-1}$).
> - Signe $+$ pour une transformation **endothermique** (fusion, vaporisation) ; signe $-$ pour une transformation **exothermique** (solidification, liquéfaction).

> [!tip] Méthode pour un problème avec changements d'état
> Lorsqu'on chauffe ou refroidit un corps sur une large plage de températures (ex. glace à $-10\,^\circ\text{C}$ jusqu'à vapeur à $100\,^\circ\text{C}$), on **décompose en étapes** :
> 1. Chauffage du solide jusqu'à $T_{\text{fus}}$ ($Q_1 = m c_{\text{sol}} \Delta T_1$).
> 2. Fusion complète à $T_{\text{fus}}$ ($Q_2 = m \lambda_{\text{fus}}$).
> 3. Chauffage du liquide de $T_{\text{fus}}$ à $T_{\text{vap}}$ ($Q_3 = m c_{\text{liq}} \Delta T_3$).
> 4. Vaporisation complète à $T_{\text{vap}}$ ($Q_4 = m \lambda_{\text{vap}}$), etc.
>
> Si la chaleur disponible ne suffit pas à tout faire fondre/vaporiser, la température finale reste bloquée à la température de changement d'état avec coexistence des deux phases !

# Calorimétrie et conservation de l'énergie

## Bilan thermique (système isolé)
Dans un calorimètre (enceinte adiabatique, sans perte vers l'extérieur), la somme algébrique des chaleurs échangées par tous les constituants (y compris le récipient s'il a une capacité thermique $C_{\text{réc}}$) est nulle :
$$\sum_{i} Q_i = 0$$

## Équivalent mécanique de la chaleur
La chaleur est une forme d'énergie : une perte d'[[cours/physique/energie-et-travail/energie-cinetique-potentielle-et-conservation|énergie mécanique]] (par frottement ou choc inélastique) peut être convertie en énergie thermique :
$$Q_{\text{reçue}} = |\Delta E_{\text{méc}}| \quad \text{(par ex. } mgh = m c \Delta T \implies \Delta T = \frac{gh}{c}\text{)}$$
De même, une source de [[cours/physique/energie-et-travail/travail-et-puissance#puissance|puissance]] $P$ (en $\text{W} = \text{J}\,\text{s}^{-1}$) fournit une énergie $Q = P\,\Delta t$ pendant une durée $\Delta t$.

# Énergie interne d'un gaz parfait monoatomique

Pour un [[gaz-parfaits-et-temperature|gaz parfait]] **monoatomique**, l'énergie interne $U$ ne dépend que de la température :
$$U = \frac{3}{2} n R T = \frac{3}{2} p V$$
Lors du mélange adiabatique (système isolé, volume total constant $V = V_1 + V_2$) de deux gaz parfaits monoatomiques initialement à $(p_1, V_1, T_1)$ et $(p_2, V_2, T_2)$, la conservation de l'énergie interne totale $U_{\text{final}} = U_1 + U_2$ donne directement :
$$\frac{3}{2} p_{\text{éq}} (V_1 + V_2) = \frac{3}{2} p_1 V_1 + \frac{3}{2} p_2 V_2 \implies p_{\text{éq}} = \frac{p_1 V_1 + p_2 V_2}{V_1 + V_2}$$
et la température d'équilibre $T_{\text{éq}}$ s'obtient via $n_{\text{tot}} T_{\text{éq}} = n_1 T_1 + n_2 T_2$.
