---
title: Rotations
order: 2
---

On munit le plan d'un [[cours/geometrie-analytique/coordonnees-et-reperes/reperes-et-operations|repère orthonormé direct]] $\mathcal{R} = (O, \vec{i}, \vec{j})$.

# Rotation centrée à l'origine

> [!definition] Définition
> La **rotation** de centre $O$ et d'angle $\theta \in \mathbb{R}$, notée $r_{O, \theta}$, associe à tout point $M(x, y)$ le point $M'(x', y')$ tel que :
> $$\begin{cases} x' = \cos(\theta)\,x - \sin(\theta)\,y \\ y' = \sin(\theta)\,x + \cos(\theta)\,y \end{cases} \Longleftrightarrow \begin{pmatrix} x' \\ y' \end{pmatrix} = R_\theta \begin{pmatrix} x \\ y \end{pmatrix}$$
> où $R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ est la **[[cours/algebre-lineaire/matrices/definition-et-operations|matrice]] de rotation** d'angle $\theta$ (voir aussi [[cours/algebre-lineaire/diagonalisation/valeurs-et-vecteurs-propres#exemple-3--aucune-valeur-propre-réelle-rotation|valeurs propres d'une rotation]]).

> [!tip] Reconnaître une matrice de rotation
> Une matrice $\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$ est une matrice de rotation si et seulement si :
> $$\alpha = \delta, \qquad \beta = -\gamma, \qquad \text{et} \qquad \alpha^2 + \beta^2 = 1$$

### Exemples
- $R_0 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ *(identité)* ; $R_{\pi/2} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ *(quart de tour direct : $x' = -y,\ y' = x$)*.
- Soit $\begin{cases} x' = \frac{3}{5}x + \frac{4}{5}y \\ y' = -\frac{4}{5}x + \frac{3}{5}y \end{cases}$. On vérifie $\alpha = \delta = \frac{3}{5}$, $\beta = -\gamma = \frac{4}{5}$ et $\left(\frac{3}{5}\right)^2 + \left(-\frac{4}{5}\right)^2 = \frac{9+16}{25} = 1$.  
  C'est la rotation de centre $O$ et d'angle $\theta = \arcsin\left(-\frac{4}{5}\right) = -\arccos\left(\frac{3}{5}\right)$.

# Rotation de centre quelconque $\Omega$

On suppose $\theta \neq 0 \pmod{2\pi}$. La rotation $r_{\Omega, \theta}$ de centre $\Omega(x_\Omega, y_\Omega)$ et d'angle $\theta$ vérifie :
$$\begin{pmatrix} x' - x_\Omega \\ y' - y_\Omega \end{pmatrix} = R_\theta \begin{pmatrix} x - x_\Omega \\ y - y_\Omega \end{pmatrix} \Longleftrightarrow \begin{pmatrix} x' \\ y' \end{pmatrix} = R_\theta \begin{pmatrix} x \\ y \end{pmatrix} + \begin{pmatrix} \lambda \\ \mu \end{pmatrix}$$
avec :
$$\begin{pmatrix} \lambda \\ \mu \end{pmatrix} = (I_2 - R_\theta) \begin{pmatrix} x_\Omega \\ y_\Omega \end{pmatrix}$$
- $\Omega(x_\Omega, y_\Omega)$ est l'**unique point fixe** de $r_{\Omega, \theta}$.
- $(\lambda, \mu)$ est l'**image de l'origine** $O$ par $r_{\Omega, \theta}$.

### Exemples
1. **Trouver le centre d'une rotation :** pour $\begin{cases} x' = \frac{3}{5}x + \frac{4}{5}y + 4 \\ y' = -\frac{4}{5}x + \frac{3}{5}y - 2 \end{cases}$, on résout $(x', y') = (x, y)$ :
   $$\begin{cases} \frac{3}{5}x + \frac{4}{5}y + 4 = x \\ -\frac{4}{5}x + \frac{3}{5}y - 2 = y \end{cases} \Longleftrightarrow \begin{cases} \frac{2}{5}x - \frac{4}{5}y = 4 \\ \frac{4}{5}x + \frac{2}{5}y = -2 \end{cases} \Longleftrightarrow \begin{cases} x = 0 \\ y = -5 \end{cases}$$
   Le centre de rotation est donc $\Omega(0, -5)$.
2. **Déterminer les formules :** pour $r_{\Omega, \pi/4}$ avec $\Omega(4, 2)$ :
   $$R_{\pi/4} = \frac{\sqrt{2}}{2}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} \lambda \\ \mu \end{pmatrix} = \begin{pmatrix} 4 \\ 2 \end{pmatrix} - \frac{\sqrt{2}}{2}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 4 \\ 2 \end{pmatrix} = \begin{pmatrix} 4 - \sqrt{2} \\ 2 - 3\sqrt{2} \end{pmatrix}$$
   D'où $\begin{cases} x' = \frac{\sqrt{2}}{2}(x - y) + 4 - \sqrt{2} \\ y' = \frac{\sqrt{2}}{2}(x + y) + 2 - 3\sqrt{2} \end{cases}$.
