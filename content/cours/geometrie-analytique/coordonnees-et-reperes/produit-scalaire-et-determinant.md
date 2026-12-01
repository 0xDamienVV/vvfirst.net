---
title: Produit Scalaire et Déterminant
order: 2
---

# Produit scalaire en coordonnées

Soient $\vec{u}\begin{pmatrix} x \\ y \end{pmatrix}$ et $\vec{v}\begin{pmatrix} x' \\ y' \end{pmatrix}$ deux vecteurs dans un repère $\mathcal{R} = (O, \vec{i}, \vec{j})$.

- **Cas général (repère quelconque) :**  
  En développant $(x\vec{i} + y\vec{j}) \cdot (x'\vec{i} + y'\vec{j})$ par bilinéarité :
  $$\vec{u} \cdot \vec{v} = xx'\|\vec{i}\|^2 + yy'\|\vec{j}\|^2 + (xy' + x'y)(\vec{i} \cdot \vec{j})$$

- **Cas particulier d'un repère orthonormé** ($\|\vec{i}\| = \|\vec{j}\| = 1$ et $\vec{i} \cdot \vec{j} = 0$) :
  $$\vec{u} \cdot \vec{v} = xx' + yy' \qquad \text{et} \qquad \|\vec{u}\| = \sqrt{x^2 + y^2}$$
  L'angle géométrique $\theta \in [0, \pi]$ entre $\vec{u}$ et $\vec{v}$ (non nuls) vérifie alors :
  $$\cos\theta = \frac{xx' + yy'}{\sqrt{x^2 + y^2}\sqrt{x'^2 + y'^2}}$$

> [!tip] Vecteurs orthogonaux en repère orthonormé
> Les deux vecteurs orthogonaux à $\vec{u}\begin{pmatrix} x \\ y \end{pmatrix}$ et de même norme $\|\vec{u}\|$ sont :
> $$\vec{u}'\begin{pmatrix} -y \\ x \end{pmatrix} \quad \text{(tourné de } +\frac{\pi}{2}\text{ en repère direct)} \qquad \text{et} \qquad \vec{u}''\begin{pmatrix} y \\ -x \end{pmatrix} \quad \text{(tourné de } -\frac{\pi}{2}\text{ en repère direct)}$$

### Exemple en repère non orthonormé
Si $\|\vec{i}\| = \|\vec{j}\| = 1$ et que l'angle entre $\vec{i}$ et $\vec{j}$ vaut $\frac{\pi}{3}$, alors $\vec{i} \cdot \vec{j} = \frac{1}{2}$, donc :
$$\vec{u} \cdot \vec{v} = xx' + yy' + \frac{1}{2}(xy' + x'y) \qquad \text{et} \qquad \|\vec{u}\| = \sqrt{x^2 + y^2 + xy}$$

# Aire orientée et déterminant

Soit $\theta \in ]-\pi, \pi]$ l'angle orienté de $\vec{u}$ vers $\vec{v}$.

> [!definition] Aire orientée
> On appelle **aire orientée** de $\vec{u}$ et $\vec{v}$ le nombre réel :
> $$\sigma(\vec{u}, \vec{v}) = \|\vec{u}\| \, \|\vec{v}\| \, \sin\theta$$
> Elle vaut $+$ l'aire du parallélogramme construit sur $\vec{u}$ et $\vec{v}$ si $(\vec{u}, \vec{v})$ est direct, et $-$ cette aire s'il est indirect.

> [!definition] Déterminant dans un repère $\mathcal{R}$
> Le **[[cours/algebre-lineaire/matrices/trace-determinant-inversibilite#trace-et-déterminant|déterminant]]** de $\vec{u}\begin{pmatrix} x \\ y \end{pmatrix}$ et $\vec{v}\begin{pmatrix} x' \\ y' \end{pmatrix}$ dans $\mathcal{R}$ est le réel :
> $$\det_{\mathcal{R}}(\vec{u}, \vec{v}) = \begin{vmatrix} x & x' \\ y & y' \end{vmatrix} = xy' - x'y$$

## Lien entre déterminant, aire et colinéarité

1. **En repère quelconque :**
   $$\det_{\mathcal{R}}(\vec{u}, \vec{v}) = 0 \Longleftrightarrow xy' - x'y = 0 \Longleftrightarrow \vec{u} \text{ et } \vec{v} \text{ sont colinéaires}$$
2. **En repère orthonormé direct :**
   $$\sigma(\vec{u}, \vec{v}) = \det_{\mathcal{R}}(\vec{u}, \vec{v}) = xy' - x'y$$
   On en déduit que :
   - $\sin\theta = \frac{xy' - x'y}{\sqrt{x^2+y^2}\sqrt{x'^2+y'^2}}$ ;
   - le **signe** de $xy' - x'y$ donne l'orientation du couple $(\vec{u}, \vec{v})$ ;
   - la **valeur absolue** $|xy' - x'y|$ est l'aire du parallélogramme construit sur $\vec{u}$ et $\vec{v}$ (et $\frac{1}{2}|xy' - x'y|$ est l'aire du triangle).
