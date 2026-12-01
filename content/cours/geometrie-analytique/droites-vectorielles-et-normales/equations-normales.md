---
title: Équations Normales
order: 2
---

En dimension $2$ (dans le plan), une droite peut aussi être caractérisée par un **vecteur normal** (perpendiculaire à la droite).

> [!definition] Définition
> Soit $O$ un point d'observation, $\vec{n} \neq \vec{0}$ un vecteur et $\alpha \in \mathbb{R}$.  
> L'**équation normale** de la droite $d$ vue depuis $O$ est (voir [[cours/geometrie-analytique/produit-scalaire/definition-et-proprietes|produit scalaire]] et [[cours/geometrie-analytique/produit-scalaire/projection-orthogonale|projeté orthogonal]]) :
> $$d : \overrightarrow{OM} \cdot \vec{n} = \alpha \quad \Longleftrightarrow \quad P_{\vec{n}}(\overrightarrow{OM}) = \frac{\alpha}{\|\vec{n}\|^2}\,\vec{n}$$
> - $\vec{n}$ est un **vecteur normal** à $d$ (toujours perpendiculaire à $d$).
> - $\alpha$ détermine le décalage de $d$ par rapport à l'observateur $O$.

## Distance de l'observateur $O$ à la droite $d$
Comme la norme du projeté orthogonal de $\overrightarrow{OM}$ sur $\vec{n}$ vaut $\left\|\frac{\alpha}{\|\vec{n}\|^2}\vec{n}\right\|$, la distance entre $O$ et la droite $d$ est :
$$\operatorname{dist}(O, d) = \frac{|\alpha|}{\|\vec{n}\|}$$
En particulier, lorsque $\vec{n}$ est **unitaire** ($\|\vec{n}\| = 1$), $|\alpha|$ donne directement la distance entre $O$ et $d$.

## Changement d'observateur
Si l'on connaît une équation normale de $d$ depuis un point $C$ (par exemple $\overrightarrow{CM} \cdot \vec{n} = 0$) et que l'on veut l'observer depuis $A$, on utilise la relation de Chasles :
$$\overrightarrow{AM} \cdot \vec{n} = (\overrightarrow{AC} + \overrightarrow{CM}) \cdot \vec{n} = \overrightarrow{AC} \cdot \vec{n} + \overrightarrow{CM} \cdot \vec{n}$$

### Exemple
Soit $ABCD$ un rectangle avec $AB = 2$ et $AD = 1$. La droite $d$ passant par $C$ et perpendiculaire à $(DB)$ a pour équation normale depuis $C$ :
$$d : \overrightarrow{CM} \cdot \overrightarrow{DB} = 0$$
Vue depuis $A$, son équation devient :
$$d : \overrightarrow{AM} \cdot \overrightarrow{DB} = \overrightarrow{AC} \cdot \overrightarrow{DB} = (\overrightarrow{AB} + \overrightarrow{AD}) \cdot (-\overrightarrow{AB} + \overrightarrow{AD}) = -\|\overrightarrow{AB}\|^2 + \|\overrightarrow{AD}\|^2 = -4 + 1 = -3$$
*(En effet, $\overrightarrow{AB} \cdot \overrightarrow{AD} = 0$ car $ABCD$ est un rectangle).*

# Droites remarquables du triangle (médiatrices et hauteurs)

- **Médiatrices et centre du cercle circonscrit :**  
  La médiatrice $d$ de $[AB]$ passe par le milieu $I$ de $[AB]$ et est orthogonale à $\overrightarrow{AB}$. Vue depuis $A$ :
  $$d : \overrightarrow{AM} \cdot \overrightarrow{AB} = \overrightarrow{AI} \cdot \overrightarrow{AB} = \frac{1}{2}\|\overrightarrow{AB}\|^2$$
  Les trois médiatrices d'un triangle $ABC$ s'intersectent au **centre $O$ du cercle circonscrit**, qui vérifie $\|\overrightarrow{OA}\| = \|\overrightarrow{OB}\| = \|\overrightarrow{OC}\|$.

- **Hauteurs et orthocentre :**  
  La hauteur $h$ issue de $A$ passe par $A$ et est orthogonale à $\overrightarrow{BC}$ :
  $$h : \overrightarrow{AM} \cdot \overrightarrow{BC} = 0$$
  Vue depuis $B$, son équation est $\overrightarrow{BM} \cdot \overrightarrow{BC} = \overrightarrow{BA} \cdot \overrightarrow{BC}$.  
  Les trois hauteurs d'un triangle $ABC$ s'intersectent en un point $H$ appelé **orthocentre** du triangle.
