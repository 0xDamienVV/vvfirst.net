---
title: Définition et Caractérisation
order: 1
---

> [!definition] Définition
> Une application $f : \mathbb{R}^2 \to \mathbb{R}^2$ est dite **linéaire** s'il existe des réels $\alpha, \beta, \gamma, \delta \in \mathbb{R}$ tels que pour tout $(x, y) \in \mathbb{R}^2$ :
> $$f(x, y) = (\alpha x + \beta y,\ \gamma x + \delta y)$$
> En écriture matricielle dans la [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base#base-canonique|base canonique]] $\mathcal{B}_{\text{can}}$ :
> $$[f(v)]_{\mathcal{B}_{\text{can}}} = \begin{pmatrix} \alpha x + \beta y \\ \gamma x + \delta y \end{pmatrix} = \underbrace{\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}}_{A} \begin{pmatrix} x \\ y \end{pmatrix} = A \, [v]_{\mathcal{B}_{\text{can}}}$$
> La matrice $A \in \mathcal{M}_2(\mathbb{R})$ est appelée la **matrice représentative** de $f$ en base canonique $\mathcal{B}_{\text{can}}$.

### Exemples
- $f(x, y) = (0, 0)$ : $A = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$ *(application nulle)*
- $f(x, y) = (x, y)$ : $A = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I_2$ *(identité)*
- $f(x, y) = (2x, 2y)$ : $A = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$ *([[cours/geometrie-analytique/transformations-du-plan/homotheties-et-translations#homothéties|homothétie]] de rapport $2$)*
- $f(x, y) = (x, 0)$ : $A = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ *([[cours/geometrie-analytique/transformations-du-plan/projections-et-symetries#projections|projection]] orthogonale sur l'axe des abscisses)*
- $f(x, y) = (3x + 5y, -x + 2y)$ : $A = \begin{pmatrix} 3 & 5 \\ -1 & 2 \end{pmatrix}$

# Caractérisation algébrique

> [!definition] Théorème (Caractérisation de la linéarité)
> Une application $f : \mathbb{R}^2 \to \mathbb{R}^2$ est **linéaire** si et seulement si elle respecte la multiplication par un scalaire et l'addition vectorielle :
> $$\begin{cases} \forall t \in \mathbb{R},\ \forall v \in \mathbb{R}^2, & f(t v) = t f(v) \\ \forall v, w \in \mathbb{R}^2, & f(v + w) = f(v) + f(w) \end{cases}$$

> [!tip] Test rapide de non-linéarité
> Si $f$ est linéaire, alors nécessairement $f(0, 0) = (0, 0)$ (en prenant $t = 0$).  
> De même, une expression contenant des termes constants non nuls (ex. $x + 1$), des carrés ($x^2$) ou des produits ($xy$) n'est **pas** linéaire.
