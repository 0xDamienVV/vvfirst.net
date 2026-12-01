---
title: Matrices Représentatives et Invariants
order: 3
---

Soit $f : \mathbb{R}^2 \to \mathbb{R}^2$ une [[definition-et-caracterisation|application linéaire]] de matrice $A$ en base canonique $\mathcal{B}_{\text{can}}$.  
Soit $\mathcal{B} = (v_1, v_2)$ une [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base|base]] de $\mathbb{R}^2$, et soit $P = \big([v_1]_{\mathcal{B}_{\text{can}}} \mid [v_2]_{\mathcal{B}_{\text{can}}}\big)$ la matrice de passage de $\mathcal{B}_{\text{can}}$ à $\mathcal{B}$.

# Matrice représentative en base $\mathcal{B}$

> [!definition] Définition
> La **matrice représentative** de $f$ dans la base $\mathcal{B}$, notée $[f]_{\mathcal{B}}$, est définie par :
> $$[f]_{\mathcal{B}} = P^{-1} A P$$

Pour tout vecteur $v \in \mathbb{R}^2$, elle vérifie la même règle qu'en base canonique :
$$[f(v)]_{\mathcal{B}} = [f]_{\mathcal{B}} \, [v]_{\mathcal{B}}$$

> [!example] Démonstration
> En utilisant les formules de changement de base $[v]_{\mathcal{B}_{\text{can}}} = P[v]_{\mathcal{B}}$ et $[w]_{\mathcal{B}} = P^{-1}[w]_{\mathcal{B}_{\text{can}}}$ :
> $$[f(v)]_{\mathcal{B}} = P^{-1} [f(v)]_{\mathcal{B}_{\text{can}}} = P^{-1} A [v]_{\mathcal{B}_{\text{can}}} = P^{-1} A P [v]_{\mathcal{B}} = [f]_{\mathcal{B}} [v]_{\mathcal{B}}$$

## Interprétation par colonnes

On peut également calculer $[f]_{\mathcal{B}}$ directement sans passer par $P^{-1}AP$, en exprimant les images des vecteurs de la base $\mathcal{B}$ dans cette même base :
$$[f]_{\mathcal{B}} = \Big( [f(v_1)]_{\mathcal{B}} \ \Big|\ [f(v_2)]_{\mathcal{B}} \Big)$$

> [!example] Vérification
> Si $[f]_{\mathcal{B}} = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$, alors :
> - $[f(v_1)]_{\mathcal{B}} = [f]_{\mathcal{B}} [v_1]_{\mathcal{B}} = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} \alpha \\ \gamma \end{pmatrix}$
> - $[f(v_2)]_{\mathcal{B}} = [f]_{\mathcal{B}} [v_2]_{\mathcal{B}} = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} \beta \\ \delta \end{pmatrix}$

### Exemple
Soit $f : \mathbb{R}^2 \to \mathbb{R}^2, \ (x, y) \mapsto \frac{1}{7}(6x + 2y,\ 3x + y)$, dont la matrice en $\mathcal{B}_{\text{can}}$ est $A = \frac{1}{7} \begin{pmatrix} 6 & 2 \\ 3 & 1 \end{pmatrix}$.  
Choisissons la base $\mathcal{B} = \big((2, 1),\ (-1, 3)\big)$.  
La matrice de passage est $P = \begin{pmatrix} 2 & -1 \\ 1 & 3 \end{pmatrix}$, de déterminant $\det(P) = 7$, donc $P^{-1} = \frac{1}{7} \begin{pmatrix} 3 & 1 \\ -1 & 2 \end{pmatrix}$.

Calculons $[f]_{\mathcal{B}}$ :
$$[f]_{\mathcal{B}} = P^{-1} A P = \frac{1}{7} \begin{pmatrix} 3 & 1 \\ -1 & 2 \end{pmatrix} \cdot \frac{1}{7} \begin{pmatrix} 6 & 2 \\ 3 & 1 \end{pmatrix} \begin{pmatrix} 2 & -1 \\ 1 & 3 \end{pmatrix} = \frac{1}{49} \begin{pmatrix} 3 & 1 \\ -1 & 2 \end{pmatrix} \begin{pmatrix} 14 & 0 \\ 7 & 0 \end{pmatrix} = \frac{1}{7} \begin{pmatrix} 3 & 1 \\ -1 & 2 \end{pmatrix} \begin{pmatrix} 2 & 0 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$$
On lit directement sur les colonnes de $[f]_{\mathcal{B}}$ que $f(v_1) = v_1$ et $f(v_2) = (0, 0)$.  
$f$ est donc la **projection** sur $\operatorname{Vect}((2, 1)) = \operatorname{Im}(f)$ parallèlement à $\operatorname{Vect}((-1, 3)) = \ker(f)$.

# Invariants numériques

Peu importe la base $\mathcal{B}$ choisie (et donc la matrice de passage $P$), le déterminant, la trace et le rang de la matrice représentative de $f$ restent inchangés :

$$\det(A) = \det(P^{-1} A P) \qquad \operatorname{tr}(A) = \operatorname{tr}(P^{-1} A P) \qquad \operatorname{rg}(A) = \operatorname{rg}(P^{-1} A P)$$

On peut donc parler sans ambiguïté du **déterminant**, de la **trace** et du **rang** de l'application linéaire $f$.
