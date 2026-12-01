---
title: Projection Orthogonale
order: 2
---

Soit $\vec{u}$ un vecteur fixé non nul. Pour tout vecteur $\vec{v}$, on note $P_{\vec{u}}(\vec{v})$ le **projeté orthogonal** de $\vec{v}$ sur la direction de $\vec{u}$.

> [!definition] Définition et formule
> $P_{\vec{u}}(\vec{v})$ est l'unique vecteur tel que :
> - $P_{\vec{u}}(\vec{v})$ est **[[cours/geometrie-analytique/vecteurs/definition-et-operations#colinéarité-et-combinaisons-linéaires|colinéaire]]** à $\vec{u}$ ;
> - $\vec{v} - P_{\vec{u}}(\vec{v})$ est **orthogonal** à $\vec{u}$.
>
> Il est donné par la formule (utilisant le [[definition-et-proprietes|produit scalaire]]) :
> $$P_{\vec{u}}(\vec{v}) = \frac{\vec{u} \cdot \vec{v}}{\|\vec{u}\|^2} \, \vec{u}$$

### Observations
- $P_{\vec{u}}(\vec{v}) = \vec{0}$ si et seulement si $\vec{u}$ et $\vec{v}$ sont orthogonaux.
- $P_{\vec{u}}(\vec{v}) = \vec{v}$ si et seulement si $\vec{u}$ et $\vec{v}$ sont colinéaires.
- $P_{\vec{u}}(\vec{v})$ ne dépend que de la direction de $\vec{u}$ (pas de sa norme ni de son sens).
- **Cas particulier d'un vecteur unitaire :** si $\|\vec{u}\| = 1$, la formule se simplifie en :
  $$P_{\vec{u}}(\vec{v}) = (\vec{u} \cdot \vec{v}) \, \vec{u}$$
- **Norme du projeté :**
  $$\big\|P_{\vec{u}}(\vec{v})\big\| = \frac{|\vec{u} \cdot \vec{v}|}{\|\vec{u}\|^2} \|\vec{u}\| = \frac{\|\vec{u}\|\,\|\vec{v}\|\,|\cos\alpha|}{\|\vec{u}\|} = \|\vec{v}\|\,|\cos\alpha|$$

### Exemples géométriques
Soit $\vec{u}$ un vecteur de norme $\sqrt{2}$ (par exemple la diagonale d'un carré de côté $1$). On cherche à représenter l'ensemble des vecteurs $\vec{v}$ vérifiant :
- **$\vec{u} \cdot \vec{v} = 0$ :** $\vec{v}$ doit être orthogonal à $\vec{u}$ (tous les vecteurs directeurs d'une droite $d$ perpendiculaire à $\vec{u}$).
- **$\vec{u} \cdot \vec{v} = 1$ :** le projeté orthogonal vaut $P_{\vec{u}}(\vec{v}) = \frac{1}{(\sqrt{2})^2}\vec{u} = \frac{1}{2}\vec{u}$. Ce sont tous les vecteurs $\vec{v}$ dont la projection sur $\vec{u}$ est exactement $\frac{1}{2}\vec{u}$ (ils partent d'une droite $d'$ perpendiculaire à $\vec{u}$ et arrivent sur la droite parallèle $d$ décalée de $\frac{1}{2}\vec{u}$).
