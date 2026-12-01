---
title: Équations Vectorielles
order: 1
---

> [!definition] Définition
> Soit $O$ un point d'observation, $\vec{u} = \overrightarrow{OA}$ un vecteur position et $\vec{v} \neq \vec{0}$ un vecteur.  
> L'**équation vectorielle** de la droite $d$ passant par $A$ et de **vecteur directeur** $\vec{v}$, vue depuis $O$, est :
> $$d : \overrightarrow{OM} = \vec{u} + t\vec{v}, \quad t \in \mathbb{R}$$
> Un point $M$ appartient à $d$ si et seulement s'il existe un réel $t \in \mathbb{R}$ vérifiant cette égalité.

# Repère d'une droite et abscisse

> [!definition] Repère de la droite
> Le couple $\mathcal{R} = (A, \vec{v})$ (un point $A \in d$ et un vecteur directeur $\vec{v} \neq \vec{0}$) est appelé un **repère de la droite $d$**.  
> Le paramètre $t$ dans $\overrightarrow{AM} = t\vec{v}$ est l'**abscisse** de $M$ dans $\mathcal{R}$ :
> $$t = \pm \frac{\|\overrightarrow{AM}\|}{\|\vec{v}\|}$$
> avec le signe $+$ si $\overrightarrow{AM}$ et $\vec{v}$ sont de même sens, et $-$ sinon.

### Exemple : Abscisses sur la droite $(BC)$
Soit $ABC$ un triangle et $I$ le milieu de $[BC]$. L'abscisse de $C$ dans différents repères de $(BC)$ est :
- Dans $(I, \overrightarrow{IB})$ : $-1$ car $\overrightarrow{IC} = -\overrightarrow{IB}$.
- Dans $(B, \overrightarrow{CI})$ : $-2$ car $\overrightarrow{BC} = -2\overrightarrow{CI}$.
- Dans $(C, \overrightarrow{CB})$ : $0$ car $\overrightarrow{CC} = 0\,\overrightarrow{CB}$.

# Intersection de deux droites

Pour trouver l'intersection $I$ de deux droites $g$ et $h$ :
1. On exprime les deux équations vectorielles depuis le **même point d'observation** (par exemple $B$).
2. On utilise impérativement **deux paramètres différents** ($t$ et $s$).
3. Si les vecteurs directeurs ne sont pas colinéaires, on identifie leurs coefficients.

### Exemple
Dans un triangle $ABC$, soient $g : \overrightarrow{BM} = \overrightarrow{CB} + t\overrightarrow{AB}$ ($t \in \mathbb{R}$) et $h : \overrightarrow{AM} = \frac{1}{2}\overrightarrow{AB} + s\overrightarrow{BC}$ ($s \in \mathbb{R}$).  
Observons $h$ depuis $B$ :
$$\overrightarrow{BM} = \overrightarrow{BA} + \frac{1}{2}\overrightarrow{AB} + s\overrightarrow{BC} = \frac{1}{2}\overrightarrow{BA} + s\overrightarrow{BC}$$
Pour $M = I$ (intersection de $g$ et $h$) :
$$\overrightarrow{CB} + t\overrightarrow{AB} = \frac{1}{2}\overrightarrow{BA} + s\overrightarrow{BC} \Longleftrightarrow \left(t + \frac{1}{2}\right)\overrightarrow{AB} = (s + 1)\overrightarrow{BC}$$
Comme $\overrightarrow{AB}$ et $\overrightarrow{BC}$ ne sont pas colinéaires, les deux coefficients doivent être nuls :
$$t = -\frac{1}{2} \quad \text{et} \quad s = -1 \implies \overrightarrow{BI} = \frac{1}{2}\overrightarrow{BA} - \overrightarrow{BC}$$

# Droites remarquables du triangle (médianes et bissectrices)

- **Médianes et centre de gravité :**  
  La médiane issue de $A$ passe par $A$ et par le milieu $I$ de $[BC]$. On peut l'écrire par exemple $m : \overrightarrow{AM} = t\overrightarrow{IA}$ ($t \in \mathbb{R}$).  
  Les trois médianes s'intersectent au **centre de gravité** $G$, qui vérifie :
  $$\overrightarrow{AG} = \frac{2}{3}\overrightarrow{AI} \qquad \text{et} \qquad \overrightarrow{AG} + \overrightarrow{BG} + \overrightarrow{CG} = \vec{0}$$

- **Bissectrices et centre du cercle inscrit :**  
  Dans un triangle $ABC$ avec $c = \|\overrightarrow{AB}\|$ et $b = \|\overrightarrow{AC}\|$, pour obtenir un vecteur directeur de la bissectrice en $A$, on additionne deux vecteurs de **même norme** portés par les côtés $[AB]$ et $[AC]$ (par exemple en les rendant unitaires) :
  $$d : \overrightarrow{AM} = t\left(\frac{1}{c}\overrightarrow{AB} + \frac{1}{b}\overrightarrow{AC}\right), \quad t \in \mathbb{R}$$
  *(ou de façon équivalente $\overrightarrow{AM} = t\big(\overrightarrow{AB} + \frac{c}{b}\overrightarrow{AC}\big)$, deux vecteurs de norme $c$)*.  
  Les trois bissectrices s'intersectent au **centre du cercle inscrit**.
