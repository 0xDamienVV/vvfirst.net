---
title: Trace, Déterminant et Inversibilité
order: 2
---

Dans toute cette section, on considère des matrices de $\mathcal{M}_2(\mathbb{R})$.

# Trace et Déterminant

> [!definition] Définition
> Soit $A = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$.
> - Sa **trace** est la somme de ses coefficients diagonaux :
>   $$\operatorname{tr}(A) = \alpha + \delta$$
> - Son **déterminant** est le nombre réel :
>   $$\det(A) = \alpha\delta - \beta\gamma$$

## Propriétés

Soient $A, B \in \mathcal{M}_2(\mathbb{R})$ et $d \in \mathbb{R}$ :
1. $\det(AB) = \det(BA) = \det(A)\det(B)$
2. $\operatorname{tr}(AB) = \operatorname{tr}(BA)$, mais en général $\operatorname{tr}(AB) \neq \operatorname{tr}(A)\operatorname{tr}(B)$
3. En général, $\det(A + B) \neq \det(A) + \det(B)$
4. $\operatorname{tr}(A + B) = \operatorname{tr}(A) + \operatorname{tr}(B)$
5. $\operatorname{tr}(dA) = d\,\operatorname{tr}(A)$
6. $\det(dA) = d^2\det(A)$ *(le facteur $d$ sort de chacune des $2$ lignes !)*

# Inversibilité

> [!definition] Définition
> On dit qu'une matrice $A \in \mathcal{M}_2(\mathbb{R})$ est **inversible** s'il existe une matrice $A^{-1} \in \mathcal{M}_2(\mathbb{R})$ telle que :
> $$A^{-1} A = A A^{-1} = I_2$$
> La matrice $A^{-1}$ est alors appelée l'**inverse** de $A$.

> [!definition] Critère et formule d'inversion en dimension $2$
> Une matrice $A = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$ est inversible **si et seulement si** $\det(A) \neq 0$.  
> Dans ce cas, son inverse est donnée par :
> $$A^{-1} = \frac{1}{\det(A)} \begin{pmatrix} \delta & -\beta \\ -\gamma & \alpha \end{pmatrix}$$

> [!tip] Moyen mnémotechnique
> Pour inverser une matrice $2 \times 2$ :
> 1. On **échange** les deux coefficients de la diagonale principale ($\alpha \leftrightarrow \delta$).
> 2. On **change le signe** des deux coefficients de l'autre diagonale ($\beta \to -\beta$, $\gamma \to -\gamma$).
> 3. On divise le tout par $\det(A)$.

### Exemple
Soit $A = \begin{pmatrix} -5 & 2 \\ -4 & 1 \end{pmatrix}$.  
On a $\det(A) = (-5)\cdot 1 - 2 \cdot (-4) = -5 + 8 = 3 \neq 0$, donc $A$ est inversible et :
$$A^{-1} = \frac{1}{3} \begin{pmatrix} 1 & -2 \\ 4 & -5 \end{pmatrix}$$
