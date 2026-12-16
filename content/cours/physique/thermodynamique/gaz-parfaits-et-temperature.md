---
title: Gaz Parfaits et Température
order: 1
---

# Température et quantité de matière

> [!definition] Échelle de température absolue (Kelvin)
> En thermodynamique, la température $T$ doit **toujours** être exprimée en **kelvins ($\text{K}$)** dans les formules (notamment la loi des gaz parfaits) :
> $$T(\text{K}) = t(^\circ\text{C}) + 273.15$$
> - Le zéro absolu vaut $0\,\text{K} = -273.15\,^\circ\text{C}$.
> - Une **variation** de température a la même valeur numérique en kelvins et en degrés Celsius : $\Delta T(\text{K}) = \Delta t(^\circ\text{C})$.

La **quantité de matière** $n$ (en moles, $\text{mol}$) est liée au nombre de particules $N$ et à la masse $m$ par :
$$n = \frac{N}{N_A} = \frac{m}{M}$$
où $N_A \approx 6.022 \cdot 10^{23}\,\text{mol}^{-1}$ est la constante d'Avogadro et $M$ la masse molaire (en $\text{kg}\,\text{mol}^{-1}$ ou $\text{g}\,\text{mol}^{-1}$).

# Loi des gaz parfaits

Un **gaz parfait** est un modèle idéal où les molécules sont ponctuelles et sans interaction à distance. Son état d'équilibre est décrit par la [[cours/physique/hydrostatique/pression-et-loi-hydrostatique#pression|pression]] $p$ (en $\text{Pa}$), le volume $V$ (en $\text{m}^3$), le nombre de moles $n$ et la température absolue $T$ (en $\text{K}$).

> [!definition] Équation d'état des gaz parfaits
> $$p V = n R T$$
> avec la constante des gaz parfaits :
> $$R \approx 8.314\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$$

*(Rappel d'[[cours/physique/grandeurs-et-unites/unites-et-conversions|unités]] : $1\,\text{atm} = 1.013 \cdot 10^5\,\text{Pa}$, $1\,\text{L} = 10^{-3}\,\text{m}^3$, et dans les conditions normales $T = 273.15\,\text{K}, p = 1\,\text{atm}$, $1\,\text{mol}$ de gaz parfait occupe $V_m \approx 22.4\,\text{L}$.)*

## Cas particuliers (à quantité $n$ fixée)
Pour un gaz fermé ($n = \text{cte}$), le rapport $\frac{pV}{T} = nR$ reste constant entre un état initial $(p_1, V_1, T_1)$ et un état final $(p_2, V_2, T_2)$ :
$$\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$$
- **Transformation isotherme** ($T = \text{cte}$, *loi de Boyle-Mariotte*) : $p_1 V_1 = p_2 V_2$.
- **Transformation isobare** ($p = \text{cte}$, *loi de Charles*) : $\frac{V_1}{T_1} = \frac{V_2}{T_2}$.
- **Transformation isochore** ($V = \text{cte}$, *loi de Gay-Lussac*) : $\frac{p_1}{T_1} = \frac{p_2}{T_2}$.

## Mélange de gaz à température constante
Lorsque deux récipients contenant $n_1$ et $n_2$ moles de gaz à la **même température** $T$ (états initiaux $p_1, V_1$ et $p_2, V_2$) sont mis en communication de manière isotherme, la conservation de la matière $n_{\text{tot}} = n_1 + n_2$ donne :
$$p_{\text{éq}} (V_1 + V_2) = p_1 V_1 + p_2 V_2 \implies p_{\text{éq}} = \frac{p_1 V_1 + p_2 V_2}{V_1 + V_2}$$

# Dilatation thermique

Lorsque la température d'un solide ou d'un liquide augmente de $\Delta T$, ses dimensions augmentent légèrement :
- **Dilatation linéaire** (tige de longueur $\ell_0$) : $\Delta \ell = \alpha\,\ell_0\,\Delta T$
- **Dilatation volumique** (volume $V_0$) : $\Delta V = \beta\,V_0\,\Delta T$ *(pour un solide isotrope, $\beta \approx 3\alpha$)*

*(Application classique : chauffer le couvercle métallique d'un bocal le dilate davantage que le verre, car $\alpha_{\text{métal}} > \alpha_{\text{verre}}$, ce qui facilite l'ouverture.)*
