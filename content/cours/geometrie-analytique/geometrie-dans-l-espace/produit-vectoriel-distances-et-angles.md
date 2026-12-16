---
title: Produit Vectoriel, Distances et Angles
order: 3
---

On munit l'espace d'un repère **orthonormé direct** $\mathcal{R} = (O, \vec{i}, \vec{j}, \vec{k})$.

# Produit vectoriel

> [!definition] Définition et formule en coordonnées
> Le **produit vectoriel** de deux vecteurs $\vec{u} = \begin{pmatrix} u_x \\ u_y \\ u_z \end{pmatrix}$ et $\vec{v} = \begin{pmatrix} v_x \\ v_y \\ v_z \end{pmatrix}$ est le vecteur noté $\vec{u} \wedge \vec{v}$ (ou $\vec{u} \times \vec{v}$) défini par :
> $$\vec{u} \wedge \vec{v} = \begin{pmatrix} u_y v_z - u_z v_y \\ u_z v_x - u_x v_z \\ u_x v_y - u_y v_x \end{pmatrix}$$

## Propriétés fondamentales
- **Antisymétrie :** $\vec{u} \wedge \vec{v} = -(\vec{v} \wedge \vec{u})$ *(en particulier $\vec{u} \wedge \vec{u} = \vec{0}$)*.
- **Bilinéarité :** $(\lambda \vec{u}_1 + \mu \vec{u}_2) \wedge \vec{v} = \lambda(\vec{u}_1 \wedge \vec{v}) + \mu(\vec{u}_2 \wedge \vec{v})$.
- **Orthogonalité :** $\vec{u} \wedge \vec{v}$ est orthogonal à $\vec{u}$ et à $\vec{v}$ :
  $$(\vec{u} \wedge \vec{v}) \cdot \vec{u} = 0 \qquad \text{et} \qquad (\vec{u} \wedge \vec{v}) \cdot \vec{v} = 0$$
  *(Très pratique pour trouver un [[plans-et-positions-relatives#vecteur-normal-et-distance-dun-point-à-un-plan|vecteur normal]] à un plan dirigé par $\vec{u}$ et $\vec{v}$ : $\vec{n} = \vec{u} \wedge \vec{v}$, ou un vecteur directeur de l'intersection de deux plans : $\vec{u} = \vec{n}_1 \wedge \vec{n}_2$.)*
- **Colinéarité :** $\vec{u} \wedge \vec{v} = \vec{0} \iff \vec{u}$ et $\vec{v}$ sont colinéaires.
- **Norme et aire :** si $\theta = \widehat{(\vec{u}, \vec{v})} \in [0, \pi]$, alors :
  $$\|\vec{u} \wedge \vec{v}\| = \|\vec{u}\|\,\|\vec{v}\|\sin\theta$$
  Géométriquement, $\|\vec{u} \wedge \vec{v}\|$ est l'**aire du parallélogramme** construit sur $\vec{u}$ et $\vec{v}$ (et $\frac{1}{2}\|\overrightarrow{AB} \wedge \overrightarrow{AC}\|$ est l'aire du triangle $ABC$).

# Produit mixte et volume

> [!definition] Produit mixte
> Le **produit mixte** de trois vecteurs $\vec{u}, \vec{v}, \vec{w}$ est le réel :
> $$[\vec{u}, \vec{v}, \vec{w}] = (\vec{u} \wedge \vec{v}) \cdot \vec{w} = \det(\vec{u}, \vec{v}, \vec{w})$$

- $|[\vec{u}, \vec{v}, \vec{w}]|$ est le **volume du parallélépipède** construit sur $\vec{u}, \vec{v}, \vec{w}$ (et $\frac{1}{6}|[\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}]|$ est le volume du tétraèdre $ABCD$).
- $[\vec{u}, \vec{v}, \vec{w}] = 0 \iff \vec{u}, \vec{v}, \vec{w}$ sont **coplanaires**.

# Distances et angles dans l'espace

## Distances
- **Distance d'un point $M$ à un plan $\pi : ax + by + cz = d$ :**
  $$\delta(M, \pi) = \frac{|a x_M + b y_M + c z_M - d|}{\sqrt{a^2 + b^2 + c^2}}$$
- **Distance d'un point $M$ à une droite $d$ (passant par $A$, dirigée par $\vec{u}$) :**
  $$\delta(M, d) = \frac{\|\overrightarrow{AM} \wedge \vec{u}\|}{\|\vec{u}\|}$$
- **Distance entre deux droites gauches** $d_1(A_1, \vec{u}_1)$ et $d_2(A_2, \vec{u}_2)$ ($\vec{u}_1 \wedge \vec{u}_2 \neq \vec{0}$) :
  $$\delta(d_1, d_2) = \frac{\big|(\overrightarrow{A_1 A_2}) \cdot (\vec{u}_1 \wedge \vec{u}_2)\big|}{\|\vec{u}_1 \wedge \vec{u}_2\|}$$

## Angles (via le [[cours/geometrie-analytique/produit-scalaire/definition-et-proprietes|produit scalaire]])
- **Angle $\varphi \in \left[0, \frac{\pi}{2}\right]$ entre deux droites** de vecteurs directeurs $\vec{u}_1, \vec{u}_2$ :
  $$\cos\varphi = \frac{|\vec{u}_1 \cdot \vec{u}_2|}{\|\vec{u}_1\|\,\|\vec{u}_2\|}$$
- **Angle $\varphi \in \left[0, \frac{\pi}{2}\right]$ entre deux plans** de vecteurs normaux $\vec{n}_1, \vec{n}_2$ :
  $$\cos\varphi = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\|\vec{n}_1\|\,\|\vec{n}_2\|}$$
- **Angle $\varphi \in \left[0, \frac{\pi}{2}\right]$ entre une droite** (directeur $\vec{u}$) **et un plan** (normal $\vec{n}$) :
  $$\sin\varphi = \frac{|\vec{u} \cdot \vec{n}|}{\|\vec{u}\|\,\|\vec{n}\|}$$
