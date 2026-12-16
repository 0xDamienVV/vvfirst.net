---
title: Applications de la Réduction
order: 4
---

La réduction d'une matrice $A \in \mathcal{M}_2(\mathbb{R})$ sous la forme $A = P R P^{-1}$ (où $R$ est une [[formes-reduites|forme réduite]] et $P$ la [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base#matrice-de-changement-de-base|matrice de passage]]) permet de calculer facilement $A^n$ et d'en déduire de nombreuses applications.

# Puissances de matrices ($A^n$)

Par [[cours/analyse-1/suites-et-series/suites-et-recurrence#raisonnement-par-récurrence|récurrence]] sur $n \in \mathbb{N}$, puisque $A = P R P^{-1}$ :
$$A^n = P R^n P^{-1}$$
Il suffit donc de savoir calculer $R^n$ pour chacune des trois formes réduites :

1. **Matrice diagonale :**
   $$R = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix} \implies R^n = \begin{pmatrix} \mu^n & 0 \\ 0 & \xi^n \end{pmatrix}$$
2. **Bloc de Jordan :** (par récurrence ou formule du [[cours/algebre-lineaire/denombrement/binome-de-newton|binôme de Newton]] sur $\mu I_2 + N$ avec $N^2 = 0$)
   $$R = \begin{pmatrix} \mu & 1 \\ 0 & \mu \end{pmatrix} \implies R^n = \begin{pmatrix} \mu^n & n\mu^{n-1} \\ 0 & \mu^n \end{pmatrix} \quad (n \ge 1,\ \text{et } R^0 = I_2)$$
3. **Similitude directe (rotation-homothétie) :** en écrivant $R = r \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ avec $r = \sqrt{a^2 + b^2}$ :
   $$R = \begin{pmatrix} a & -b \\ b & a \end{pmatrix} \implies R^n = r^n \begin{pmatrix} \cos(n\theta) & -\sin(n\theta) \\ \sin(n\theta) & \cos(n\theta) \end{pmatrix}$$

# Suites récurrentes linéaires

## Suites couplées
Un système de deux [[cours/analyse-1/suites-et-series/suites-et-recurrence|suites]] couplées :
$$\begin{cases} u_{n+1} = a u_n + b v_n \\ v_{n+1} = c u_n + d v_n \end{cases} \quad \Longleftrightarrow \quad \begin{pmatrix} u_{n+1} \\ v_{n+1} \end{pmatrix} = A \begin{pmatrix} u_n \\ v_n \end{pmatrix}, \quad A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$
donne directement par récurrence :
$$\begin{pmatrix} u_n \\ v_n \end{pmatrix} = A^n \begin{pmatrix} u_0 \\ v_0 \end{pmatrix} = P R^n P^{-1} \begin{pmatrix} u_0 \\ v_0 \end{pmatrix}$$

## Suites récurrentes linéaires d'ordre $2$
Pour une suite définie par $u_{n+2} = \alpha u_{n+1} + \beta u_n$ (avec $u_0, u_1$ donnés), on se ramène à un système matriciel en posant le vecteur $\begin{pmatrix} u_{n+1} \\ u_n \end{pmatrix}$ :
$$\begin{pmatrix} u_{n+2} \\ u_{n+1} \end{pmatrix} = \begin{pmatrix} \alpha & \beta \\ 1 & 0 \end{pmatrix} \begin{pmatrix} u_{n+1} \\ u_n \end{pmatrix} \implies \begin{pmatrix} u_{n+1} \\ u_n \end{pmatrix} = A^n \begin{pmatrix} u_1 \\ u_0 \end{pmatrix}$$
On réduit alors $A = \begin{pmatrix} \alpha & \beta \\ 1 & 0 \end{pmatrix}$ (dont le polynôme caractéristique est $x^2 - \alpha x - \beta$, l'équation caractéristique de la suite) pour obtenir la formule explicite de $u_n$.

# Racines carrées de matrices

Pour trouver une matrice $B \in \mathcal{M}_2(\mathbb{R})$ telle que $B^2 = A$ :
- On réduit $A = P R P^{-1}$.
- Si $R$ admet une racine carrée évidente $S$ (par exemple $S = \begin{pmatrix} \sqrt{\mu} & 0 \\ 0 & \sqrt{\xi} \end{pmatrix}$ si $\mu, \xi \ge 0$, ou $S = \sqrt{r}\,R_{\theta/2}$ pour une similitude directe), alors $B = P S P^{-1}$ vérifie :
  $$B^2 = (P S P^{-1})(P S P^{-1}) = P S^2 P^{-1} = P R P^{-1} = A$$

# Nombre de chemins dans un graphe orienté

Soit un [[cours/ics/graphes/definitions-et-representations|graphe]] orienté à $2$ sommets $P$ et $Q$ représenté par sa matrice d'adjacence $A = (a_{ij})$ (où $a_{ij}$ est le nombre d'arcs de $j$ vers $i$, ou de $i$ vers $j$ selon la convention).  
Par récurrence sur $n \ge 1$, le coefficient $(i, j)$ de $A^n$ compte le **nombre de chemins à $n$ étapes** reliant le sommet $j$ au sommet $i$ (ou $i$ à $j$). Le calcul de $A^n$ par réduction donne directement ce nombre en fonction de $n$.
