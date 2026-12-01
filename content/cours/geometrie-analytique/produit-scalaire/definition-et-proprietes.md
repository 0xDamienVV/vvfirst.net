---
title: Définition et Propriétés
order: 1
---

> [!definition] Définition
> Soient $\vec{u}$ et $\vec{v}$ deux [[cours/geometrie-analytique/vecteurs/definition-et-operations|vecteurs]] formant entre eux un angle géométrique $\alpha \in [0, \pi]$.  
> Le **produit scalaire** de $\vec{u}$ et $\vec{v}$, noté $\vec{u} \cdot \vec{v}$, est le nombre réel défini par :
> $$\vec{u} \cdot \vec{v} = \|\vec{u}\| \, \|\vec{v}\| \, \cos(\alpha)$$
> Si $\vec{u} = \vec{0}$ ou $\vec{v} = \vec{0}$, on pose $\vec{u} \cdot \vec{v} = 0$.

# Signe et orthogonalité

Pour deux vecteurs non nuls $\vec{u}$ et $\vec{v}$ d'angle $\alpha \in [0, \pi]$ :
- $\vec{u} \cdot \vec{v} > 0 \Longleftrightarrow 0 \leq \alpha < \frac{\pi}{2}$ *(angle aigu)*
- $\vec{u} \cdot \vec{v} < 0 \Longleftrightarrow \frac{\pi}{2} < \alpha \leq \pi$ *(angle obtus)*
- $\vec{u} \cdot \vec{v} = 0 \Longleftrightarrow \alpha = \frac{\pi}{2}$ *(vecteurs **orthogonaux**, c'est-à-dire perpendiculaires)*

> [!tip] Carré scalaire et inégalité de Cauchy-Schwarz
> - Pour tout vecteur $\vec{u}$, $\vec{u} \cdot \vec{u} = \|\vec{u}\|^2 \cos(0) = \|\vec{u}\|^2$ (souvent noté $\vec{u}^2$).
> - Pour tous vecteurs $\vec{u}$ et $\vec{v}$ :
>   $$|\vec{u} \cdot \vec{v}| \leq \|\vec{u}\| \, \|\vec{v}\|$$
>   avec **égalité** $|\vec{u} \cdot \vec{v}| = \|\vec{u}\|\,\|\vec{v}\|$ si et seulement si $\vec{u}$ et $\vec{v}$ sont **colinéaires** (ou l'un des deux est nul).

# Propriétés algébriques

Soient $\vec{u}, \vec{v}, \vec{w}$ trois vecteurs et $\alpha, \beta \in \mathbb{R}$ :
1. **Symétrie :** $\vec{u} \cdot \vec{v} = \vec{v} \cdot \vec{u}$
2. **Bilinéarité :**
   - $(\alpha\vec{u} + \beta\vec{v}) \cdot \vec{w} = \alpha(\vec{u} \cdot \vec{w}) + \beta(\vec{v} \cdot \vec{w})$
   - $\vec{u} \cdot (\alpha\vec{v} + \beta\vec{w}) = \alpha(\vec{u} \cdot \vec{v}) + \beta(\vec{u} \cdot \vec{w})$

En particulier, le produit scalaire est **additif** ($\vec{u} \cdot (\vec{v} + \vec{w}) = \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$) et permet d'**extraire un facteur** ($\vec{u} \cdot (\alpha\vec{v}) = \alpha(\vec{u} \cdot \vec{v})$).

### Exemple : Calcul d'un angle par décomposition
Soit $ABC$ un triangle équilatéral de côté $1$, et soient $E$ et $F$ tels que $BEFC$ soit un rectangle de largeur $BC = 1$ et de longueur $BE = CF = 3$ (avec $\overrightarrow{BE} \perp \overrightarrow{AC}$ et $\overrightarrow{CF} \perp \overrightarrow{AB}$).  
Calculons $\overrightarrow{AE} \cdot \overrightarrow{AF}$ en décomposant :
$$\overrightarrow{AE} \cdot \overrightarrow{AF} = (\overrightarrow{AB} + \overrightarrow{BE}) \cdot (\overrightarrow{AC} + \overrightarrow{CF}) = \overrightarrow{AB} \cdot \overrightarrow{AC} + \underbrace{\overrightarrow{AB} \cdot \overrightarrow{CF}}_{0} + \underbrace{\overrightarrow{BE} \cdot \overrightarrow{AC}}_{0} + \overrightarrow{BE} \cdot \overrightarrow{CF}$$
Comme $\widehat{BAC} = \frac{\pi}{3}$ et $\overrightarrow{BE} = \overrightarrow{CF}$ :
$$\overrightarrow{AE} \cdot \overrightarrow{AF} = 1 \cdot 1 \cdot \cos\left(\frac{\pi}{3}\right) + 3 \cdot 3 \cdot \cos(0) = \frac{1}{2} + 9 = \frac{19}{2}$$
Sachant que $\|\overrightarrow{AE}\| = \|\overrightarrow{AF}\| = \sqrt{10}$, on en déduit l'angle $\widehat{EAF}$ :
$$\cos\widehat{EAF} = \frac{\overrightarrow{AE} \cdot \overrightarrow{AF}}{\|\overrightarrow{AE}\|\,\|\overrightarrow{AF}\|} = \frac{19/2}{10} = \frac{19}{20} \implies \widehat{EAF} \approx 18{,}2^\circ$$
