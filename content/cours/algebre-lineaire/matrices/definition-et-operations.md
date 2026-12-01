---
title: Définition et Opérations
order: 1
---

> [!definition] Définition
> Une **matrice** $A$ est un tableau rectangulaire de nombres réels (appelés **coefficients**).  
> On note $\mathcal{M}_{n,p}(\mathbb{R})$ l'ensemble des matrices à $n$ lignes et $p$ colonnes :
> $$A = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1p} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \cdots & a_{np} \end{pmatrix} \in \mathcal{M}_{n,p}(\mathbb{R})$$
> Lorsque $n = p$, on dit que la matrice est **carrée** et on note $\mathcal{M}_n(\mathbb{R})$ au lieu de $\mathcal{M}_{n,n}(\mathbb{R})$.

### Exemples
- $\begin{pmatrix} 1 & 2 \end{pmatrix} \in \mathcal{M}_{1,2}(\mathbb{R})$ *(matrice ligne)*
- $\begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix} \in \mathcal{M}_{3,1}(\mathbb{R})$ *(matrice colonne)*
- $\begin{pmatrix} 1 & 3 \\ 2 & 4 \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$ *(matrice carrée d'ordre $2$)*

## Matrices particulières
- **Matrices nulles :** tous les coefficients sont nuls, par exemple $\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$.
- **Matrices identités :** matrices carrées avec des $1$ sur la diagonale principale et des $0$ ailleurs :
  $$I_2 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \qquad I_3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$$
  Les matrices identités sont les éléments neutres de la multiplication matricielle : $A I_2 = I_2 A = A$ pour toute $A \in \mathcal{M}_2(\mathbb{R})$.

# Opérations sur les matrices

## Addition
Définie uniquement pour deux matrices $A, B \in \mathcal{M}_{n,p}(\mathbb{R})$ de **même taille** : on additionne coefficient par coefficient.
$$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} + \begin{pmatrix} 2 & 3 \\ 4 & 5 \end{pmatrix} = \begin{pmatrix} 1+2 & 2+3 \\ 3+4 & 4+5 \end{pmatrix} = \begin{pmatrix} 3 & 5 \\ 7 & 9 \end{pmatrix}$$

## Multiplication par un scalaire
Définie pour $A \in \mathcal{M}_{n,p}(\mathbb{R})$ et $d \in \mathbb{R}$ : on multiplie chaque coefficient par $d$.
$$2 \begin{pmatrix} 1 & 2 \\ 4 & 8 \end{pmatrix} = \begin{pmatrix} 2 & 4 \\ 8 & 16 \end{pmatrix}$$

## Transposition
La **transposée** d'une matrice $A \in \mathcal{M}_{n,p}(\mathbb{R})$, notée ${}^t A \in \mathcal{M}_{p,n}(\mathbb{R})$, s'obtient en échangeant ses lignes et ses colonnes.
$$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} \implies {}^t A = \begin{pmatrix} 1 & 3 \\ 2 & 4 \end{pmatrix}$$
On a notamment ${}^t(AB) = {}^t B \, {}^t A$.

## Multiplication matricielle

> [!definition] Définition
> Le produit $AB$ est défini lorsque $A \in \mathcal{M}_{n,p}(\mathbb{R})$ et $B \in \mathcal{M}_{p,r}(\mathbb{R})$ (le nombre de **colonnes de $A$** doit être égal au nombre de **lignes de $B$**).  
> Le résultat est une matrice $C = AB \in \mathcal{M}_{n,r}(\mathbb{R})$ dont le coefficient en ligne $i$ et colonne $j$ est :
> $$c_{ij} = \sum_{k=1}^{p} a_{ik} b_{kj}$$

### Exemples
1. $A = \begin{pmatrix} 1 & 2 \end{pmatrix} \in \mathcal{M}_{1,2}(\mathbb{R})$ et $B = \begin{pmatrix} 3 \\ 1 \end{pmatrix} \in \mathcal{M}_{2,1}(\mathbb{R})$ :
   - $AB = (1 \cdot 3 + 2 \cdot 1) = (5) \in \mathcal{M}_1(\mathbb{R})$
   - $BA = \begin{pmatrix} 3 \\ 1 \end{pmatrix} \begin{pmatrix} 1 & 2 \end{pmatrix} = \begin{pmatrix} 3 \cdot 1 & 3 \cdot 2 \\ 1 \cdot 1 & 1 \cdot 2 \end{pmatrix} = \begin{pmatrix} 3 & 6 \\ 1 & 2 \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$
2. Si $A = \begin{pmatrix} 1 & 2 \end{pmatrix} \in \mathcal{M}_{1,2}(\mathbb{R})$ et $B = \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix} \in \mathcal{M}_{3,1}(\mathbb{R})$, alors $AB$ n'est **pas défini**, tandis que $BA \in \mathcal{M}_{3,2}(\mathbb{R})$ est défini.
3. Avec $A = \begin{pmatrix} -1 & 2 \\ 4 & 3 \end{pmatrix}$ et $B = \begin{pmatrix} 1 & -1 \\ 2 & -2 \end{pmatrix}$ :
   $$AB = \begin{pmatrix} -1 \cdot 1 + 2 \cdot 2 & -1 \cdot (-1) + 2 \cdot (-2) \\ 4 \cdot 1 + 3 \cdot 2 & 4 \cdot (-1) + 3 \cdot (-2) \end{pmatrix} = \begin{pmatrix} 3 & -3 \\ 10 & -10 \end{pmatrix}$$
   $$BA = \begin{pmatrix} 1 \cdot (-1) + (-1) \cdot 4 & 1 \cdot 2 + (-1) \cdot 3 \\ 2 \cdot (-1) + (-2) \cdot 4 & 2 \cdot 2 + (-2) \cdot 3 \end{pmatrix} = \begin{pmatrix} -5 & -1 \\ -10 & -2 \end{pmatrix}$$

# Règles de calcul et pièges

$\mathcal{M}_2(\mathbb{R})$ muni de l'addition et de la multiplication satisfait l'associativité ($A(BC) = (AB)C$), la commutativité de l'addition ($A + B = B + A$) et la distributivité ($A(B+C) = AB + AC$).

> [!warning] Différences majeures avec les nombres réels
> 1. **Pas de commutativité multiplicative :** en général, $AB \neq BA$.  
>    Conséquence sur les identités remarquables :
>    $$(A+B)^2 = (A+B)(A+B) = A^2 + AB + BA + B^2 \neq A^2 + 2AB + B^2$$
>    $$(A-B)(A+B) = A^2 + AB - BA - B^2 \neq A^2 - B^2$$
> 2. **Diviseurs de zéro :** un produit peut être nul sans qu'aucun des facteurs ne soit nul :
>    $$AB = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \;\not\!\!\!\implies A = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \text{ ou } B = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$$
>    Par exemple, $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$.
