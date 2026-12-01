---
title: Travail et Puissance
order: 1
---

# Travail d'une force

Le **travail** mesure l'effet d'une force agissant le long d'un déplacement. Il s'exprime en **joules** ($\text{J} = \text{N}\cdot\text{m}$).

## Cas d'une force constante sur un déplacement rectiligne

> [!definition] Travail d'une force constante
> Le travail d'une force constante $\vec{F}$ lors d'un déplacement rectiligne $\overrightarrow{AB} = \Delta\vec{r}$ est le [[cours/geometrie-analytique/produit-scalaire/definition-et-proprietes|produit scalaire]] :
> $$W_{A \to B}(\vec{F}) = \vec{F} \cdot \overrightarrow{AB} = \|\vec{F}\|\,\|\overrightarrow{AB}\|\,\cos\theta$$
> où $\theta$ est l'angle entre $\vec{F}$ et $\overrightarrow{AB}$.

- Si $\vec{F} \cdot \overrightarrow{AB} > 0$ ($\theta < 90^\circ$), le travail est **moteur** (la force favorise le mouvement).
- Si $\vec{F} \cdot \overrightarrow{AB} < 0$ ($\theta > 90^\circ$), le travail est **résistant** (la force s'oppose au mouvement, ex. frottement).
- Si $\vec{F} \perp \overrightarrow{AB}$ ($\theta = 90^\circ$), le travail est **nul** : **une force toujours perpendiculaire au déplacement (comme le soutien $\vec{S}$ sans frottement) ne travaille pas**.

## Cas général

Si la force $\vec{F}$ varie ou si la trajectoire est courbe, on découpe le trajet en déplacements infinitésimaux $d\vec{r}$ (tangents à la trajectoire) et on intègre le travail élémentaire $\delta W = \vec{F} \cdot d\vec{r}$ :
$$W_{A \to B}(\vec{F}) = \int_A^B \vec{F} \cdot d\vec{r}$$

> [!definition] Travaux usuels à connaître
> - **Travail du poids** $m\vec{g}$ entre une hauteur initiale $h_1$ et une hauteur finale $h_2$ (indépendant du chemin suivi !) :
>   $$W_{1 \to 2}(m\vec{g}) = mg(h_1 - h_2)$$
>   Il est positif lors d'une descente ($h_1 > h_2$) et négatif lors d'une montée ($h_1 < h_2$).
> - **Travail d'une force tangentielle constante** $f_0$ sur un arc de longueur $L$ : $W = \pm f_0 L$.
> - **Travail d'un ressort** de raideur $k$ passant d'une déformation $d_1$ à $d_2$ :
>   $$W_{1 \to 2}(\vec{F}_{\text{ressort}}) = \frac{1}{2}k d_1^2 - \frac{1}{2}k d_2^2$$

# Puissance et rendement

> [!definition] Puissance
> La **puissance** $P$ est le travail fourni par unité de temps. Elle s'exprime en **watts** ($\text{W} = \text{J}\,\text{s}^{-1}$).
> - **Puissance moyenne** sur une durée $\Delta t$ :
>   $$P_{\text{moy}} = \frac{W}{\Delta t}$$
> - **Puissance instantanée** d'une force $\vec{F}$ agissant sur un objet de vitesse $\vec{v}$ :
>   $$P(t) = \frac{\delta W}{dt} = \vec{F} \cdot \vec{v}$$

> [!example] Unités d'énergie électrique : le kilowatt-heure ($\text{kWh}$)
> $1\,\text{kWh} = 1000\,\text{W} \cdot 3600\,\text{s} = 3.6 \cdot 10^6\,\text{J} = 3.6\,\text{MJ}$.  
> Par exemple, une ampoule de $100\,\text{W}$ allumée pendant $1\,\text{h}$ consomme $0.1\,\text{kWh} = 360\,\text{kJ}$.

> [!definition] Rendement
> Le **rendement** $\eta \in [0, 1]$ (souvent exprimé en $\%$) d'un système (centrale hydroélectrique, moteur, etc.) est le rapport entre l'énergie ou la puissance **utile** et l'énergie ou la puissance **totale (théorique)** fournie :
> $$\eta = \frac{P_{\text{utile}}}{P_{\text{totale}}} = \frac{E_{\text{utile}}}{E_{\text{totale}}}$$
