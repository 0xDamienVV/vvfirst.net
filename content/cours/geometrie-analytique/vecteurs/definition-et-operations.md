---
title: Définition et Opérations
order: 1
---

> [!definition] Définition
> Un **vecteur** $\vec{u}$ est un objet géométrique caractérisé par trois éléments :
> - une **direction** (une droite support ou toute droite parallèle) ;
> - un **sens** (l'orientation le long de cette direction) ;
> - une **norme** (sa longueur, notée $\|\vec{u}\| \geq 0$).
>
> Étant donnés deux points $A$ et $B$, le vecteur $\overrightarrow{AB}$ représente le déplacement de $A$ vers $B$.  
> Deux vecteurs $\overrightarrow{AB}$ et $\overrightarrow{CD}$ sont égaux ($\overrightarrow{AB} = \overrightarrow{CD}$) s'ils ont la même direction, le même sens et la même norme (ce qui équivaut à dire que $ABDC$ est un parallélogramme).

## Vecteurs particuliers
- **Vecteur nul :** noté $\vec{0} = \overrightarrow{AA}$, il a une norme nulle ($\|\vec{0}\| = 0$) et n'a ni direction ni sens.
- **Vecteur opposé :** l'opposé de $\vec{u} = \overrightarrow{AB}$ est $-\vec{u} = \overrightarrow{BA}$ (même direction, même norme, sens contraire).
- **Vecteur unitaire :** un vecteur $\vec{u}$ tel que $\|\vec{u}\| = 1$.

# Opérations sur les vecteurs

## Addition vectorielle et relation de Chasles
Pour additionner deux vecteurs $\vec{u}$ et $\vec{v}$, on les met bout à bout (ou on construit le parallélogramme engendré par $\vec{u}$ et $\vec{v}$).

> [!definition] Relation de Chasles
> Pour tous points $A, B, C$ :
> $$\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$$

La soustraction revient à additionner l'opposé : $\vec{u} - \vec{v} = \vec{u} + (-\vec{v})$.

## Multiplication par un scalaire
Soit $\vec{u}$ un vecteur et $\alpha \in \mathbb{R}$ un réel (appelé **scalaire**). Le vecteur $\alpha \vec{u}$ est défini par :
- si $\alpha = 0$ ou $\vec{u} = \vec{0}$, alors $\alpha \vec{u} = \vec{0}$ ;
- sinon, $\alpha \vec{u}$ a la **même direction** que $\vec{u}$, une norme égale à $|\alpha|\,\|\vec{u}\|$, le **même sens** que $\vec{u}$ si $\alpha > 0$, et le **sens opposé** si $\alpha < 0$.

## Colinéarité et combinaisons linéaires

> [!definition] Définition
> Deux vecteurs $\vec{u}$ et $\vec{v}$ sont dits **colinéaires** s'ils ont la même direction, c'est-à-dire s'il existe un réel $\alpha \in \mathbb{R}$ tel que $\vec{v} = \alpha \vec{u}$ (ou $\vec{u} = \alpha \vec{v}$).  
> Par convention, le vecteur nul $\vec{0}$ est colinéaire à tout vecteur.

Une expression de la forme $\alpha \vec{u} + \beta \vec{v}$ (avec $\alpha, \beta \in \mathbb{R}$) est appelée une **combinaison linéaire** des vecteurs $\vec{u}$ et $\vec{v}$.

### Exemple
Soit $ABCD$ un parallélogramme. Alors $\overrightarrow{AB} = \overrightarrow{DC}$ et $\overrightarrow{AD} = \overrightarrow{BC}$, donc par la relation de Chasles :
$$\overrightarrow{AC} = \overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AB} + \overrightarrow{AD} \implies \overrightarrow{AB} = \overrightarrow{AC} - \overrightarrow{AD}$$
