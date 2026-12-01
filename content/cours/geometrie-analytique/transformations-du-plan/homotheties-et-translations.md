---
title: Homothéties et Translations
order: 1
---

# Translations

> [!definition] Définition
> Soit $\vec{u}\begin{pmatrix} a \\ b \end{pmatrix}$ un vecteur. La **translation** de vecteur $\vec{u}$, notée $t_{\vec{u}}$, associe à tout point $M(x, y)$ le point $M'(x', y')$ tel que $\overrightarrow{MM'} = \vec{u}$ :
> $$\begin{cases} x' = x + a \\ y' = y + b \end{cases}$$

# Homothéties

> [!definition] Définition
> Soient $\Omega(x_\Omega, y_\Omega)$ un point du plan et $\alpha \in \mathbb{R} \setminus \{0, 1\}$.  
> L'**homothétie** de centre $\Omega$ et de rapport $\alpha$, notée $h_{\Omega, \alpha}$, associe à tout point $M(x, y)$ le point $M'(x', y')$ tel que :
> $$\overrightarrow{\Omega M'} = \alpha \, \overrightarrow{\Omega M}$$

En coordonnées :
$$\begin{pmatrix} x' - x_\Omega \\ y' - y_\Omega \end{pmatrix} = \alpha \begin{pmatrix} x - x_\Omega \\ y - y_\Omega \end{pmatrix} \Longleftrightarrow \begin{cases} x' = \alpha x + \lambda \\ y' = \alpha y + \mu \end{cases}$$
avec $(\lambda, \mu) = \big((1 - \alpha)x_\Omega,\ (1 - \alpha)y_\Omega\big) = h_{\Omega, \alpha}(O)$ *(image de l'origine)*.

Réciproquement, toute transformation de la forme $\begin{cases} x' = \alpha x + \lambda \\ y' = \alpha y + \mu \end{cases}$ avec $\alpha \neq 0, 1$ est une homothétie de rapport $\alpha$ et dont l'unique **point fixe** (le centre $\Omega$) est :
$$(x_\Omega, y_\Omega) = \left(\frac{\lambda}{1 - \alpha},\ \frac{\mu}{1 - \alpha}\right)$$

## Exemples
1. **Identifier une homothétie :** soit $\begin{cases} x' = 3x - 6 \\ y' = 3y + 2 \end{cases}$. Il s'agit de $h_{\Omega, 3}$, où $\Omega$ est le point fixe :
   $$\begin{cases} 3x - 6 = x \\ 3y + 2 = y \end{cases} \Longleftrightarrow \begin{cases} 2x = 6 \\ 2y = -2 \end{cases} \Longleftrightarrow \Omega(3, -1)$$
2. **Trouver l'expression analytique :** pour $h_{\Omega, -2}$ avec $\Omega(4, 5)$ :
   $$\overrightarrow{\Omega M'} = -2\overrightarrow{\Omega M} \Longleftrightarrow \begin{cases} x' - 4 = -2(x - 4) \\ y' - 5 = -2(y - 5) \end{cases} \Longleftrightarrow \begin{cases} x' = -2x + 12 \\ y' = -2y + 15 \end{cases}$$
3. **Image d'une droite :** l'image $d' = h_{\Omega, \alpha}(d)$ d'une droite $d$ par une homothétie est toujours une droite **parallèle** à $d$ (car $\overrightarrow{A'B'} = \alpha\overrightarrow{AB}$).
4. **Trouver le centre à partir d'un couple point-image :** si $h_{\Omega, 4}(A) = B$, alors :
   $$\overrightarrow{\Omega B} = 4\overrightarrow{\Omega A} \Longleftrightarrow \overrightarrow{\Omega A} + \overrightarrow{AB} = 4\overrightarrow{\Omega A} \Longleftrightarrow \overrightarrow{A\Omega} = \frac{1}{3}\overrightarrow{BA}$$

# [[cours/algebre-lineaire/applications/composition|Composition]] d'homothéties et de translations

Les homothéties et les translations se composent selon le tableau suivant :

| Composée | Nature du résultat |
|:---|:---|
| $t_{\vec{v}} \circ t_{\vec{u}}$ | Translation $t_{\vec{u} + \vec{v}}$ |
| $t_{\vec{u}} \circ h_{\Omega, \alpha}$ | Homothétie de rapport $\alpha$ (et de nouveau centre) |
| $h_{\Omega, \alpha} \circ t_{\vec{u}}$ | Homothétie de rapport $\alpha$ (et de nouveau centre) |
| $h_{\Omega, \alpha} \circ h_{\Theta, \beta}$ | **Translation** $t_{\vec{u}}$ si $\alpha\beta = 1$ ; **Homothétie** de rapport $\alpha\beta$ si $\alpha\beta \neq 1$ |

### Exemple
Soit la composée $h_{B, 1/3} \circ h_{A, 3}$. Comme $\frac{1}{3} \cdot 3 = 1$, c'est une **translation** $t_{\vec{u}}$.  
Pour trouver $\vec{u}$, on calcule l'image d'un point simple, par exemple $A$ :  
$h_{A, 3}(A) = A$, puis $M' = h_{B, 1/3}(A)$ vérifie $\overrightarrow{BM'} = \frac{1}{3}\overrightarrow{BA}$, donc $\overrightarrow{AM'} = \frac{2}{3}\overrightarrow{AB}$.  
Ainsi, $h_{B, 1/3} \circ h_{A, 3} = t_{\frac{2}{3}\overrightarrow{AB}}$.
