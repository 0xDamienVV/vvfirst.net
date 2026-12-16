---
title: Diagonalisabilité et Base Propre
order: 2
---

Soit $f : \mathbb{R}^2 \to \mathbb{R}^2$ une application linéaire de matrice $A$ en $\mathcal{B}_{\text{can}}$.

> [!definition] Définition
> On dit que $f$ est **diagonalisable** s'il existe une [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base|base]] $\mathcal{B} = (v_1, v_2)$ de $\mathbb{R}^2$ dans laquelle la [[cours/algebre-lineaire/applications-lineaires/matrices-representatives-et-invariants|matrice représentative]] de $f$ est diagonale :
> $$[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix} \Longleftrightarrow \begin{cases} f(v_1) = \mu v_1 \\ f(v_2) = \xi v_2 \end{cases} \Longleftrightarrow P^{-1} A P = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix}$$
> où $P = \big([v_1]_{\mathcal{B}_{\text{can}}} \mid [v_2]_{\mathcal{B}_{\text{can}}}\big)$.  
> Une telle base $\mathcal{B}$ est appelée une **base propre** de $f$.

Si $f$ est diagonalisable avec $[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix}$, alors :
- $v_1 \in \ker(f - \mu I_2)$ et $v_2 \in \ker(f - \xi I_2)$
- $\det(A) = \det([f]_{\mathcal{B}}) = \mu\xi$ et $\operatorname{tr}(A) = \operatorname{tr}([f]_{\mathcal{B}}) = \mu + \xi$
- $\chi_f(x) = (x - \mu)(x - \xi)$

# Critère de diagonalisabilité

Tout dépend du discriminant $\Delta = (\operatorname{tr}(A))^2 - 4\det(A)$ du [[valeurs-et-vecteurs-propres#polynôme-caractéristique|polynôme caractéristique]] $\chi_f(x) = x^2 - \operatorname{tr}(A)\,x + \det(A)$ :

### Cas 1 : $\Delta < 0$
$\chi_f(x)$ n'a aucune racine réelle (donc aucune valeur propre).  
**$f$ n'est pas diagonalisable.**

### Cas 2 : $\Delta = 0$
$\chi_f(x) = (x - \mu)^2$ possède une racine double $\mu \in \mathbb{R}$. Deux sous-cas se présentent selon le rang de $f - \mu I_2$ :
- **Sous-cas 2.1 : $\operatorname{rg}(f - \mu I_2) = 0$** $\Longleftrightarrow \ker(f - \mu I_2) = \mathbb{R}^2$.  
  Alors $f = \mu I_2$ : n'importe quelle base $\mathcal{B}$ satisfait $[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 0 \\ 0 & \mu \end{pmatrix}$.  
  **$f$ est diagonalisable** (sa matrice est déjà diagonale).
- **Sous-cas 2.2 : $\operatorname{rg}(f - \mu I_2) = 1$** $\Longleftrightarrow \ker(f - \mu I_2)$ est une droite vectorielle.  
  Tous les vecteurs propres de $f$ sont sur cette même droite et sont donc colinéaires : il est impossible de former une base de $\mathbb{R}^2$ avec deux vecteurs propres.  
  **$f$ n'est pas diagonalisable.**

### Cas 3 : $\Delta > 0$
$\chi_f(x) = (x - \mu)(x - \xi)$ possède deux racines réelles distinctes $\mu \neq \xi$.  
Alors $\ker(f - \mu I_2)$ et $\ker(f - \xi I_2)$ sont deux droites vectorielles **distinctes**.  
En choisissant $v_1 \in \ker(f - \mu I_2) \setminus \{(0, 0)\}$ et $v_2 \in \ker(f - \xi I_2) \setminus \{(0, 0)\}$, ils ne sont pas colinéaires et forment une base propre $\mathcal{B} = (v_1, v_2)$ de $\mathbb{R}^2$ telle que $[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix}$.  
**$f$ est toujours diagonalisable.**

# Lien entre image et sous-espace propre

> [!tip] Propriété utile pour trouver le second sous-espace propre
> Si $\mu$ et $\xi$ sont deux valeurs propres **distinctes** de $f$ ($\mu \neq \xi$), alors :
> $$\operatorname{Im}(f - \xi I_2) = \ker(f - \mu I_2) \qquad \text{et} \qquad \operatorname{Im}(f - \mu I_2) = \ker(f - \xi I_2)$$

> [!example] Démonstration
> Soit $\mathcal{B} = (v_1, v_2)$ une base propre avec $[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix}$.  
> Soit $v \in \operatorname{Im}(f - \xi I_2)$. Il existe $u \in \mathbb{R}^2$ (de coordonnées $[u]_{\mathcal{B}} = \begin{pmatrix} t_1 \\ t_2 \end{pmatrix}$) tel que $v = f(u) - \xi u$. Alors :
> $$[v]_{\mathcal{B}} = [f(u) - \xi u]_{\mathcal{B}} = [f]_{\mathcal{B}}[u]_{\mathcal{B}} - \xi [u]_{\mathcal{B}} = \begin{pmatrix} \mu - \xi & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} t_1 \\ t_2 \end{pmatrix} = \begin{pmatrix} (\mu - \xi)t_1 \\ 0 \end{pmatrix}$$
> Donc $v = (\mu - \xi)t_1 v_1 \in \ker(f - \mu I_2)$.  
> Ainsi $\operatorname{Im}(f - \xi I_2) \subset \ker(f - \mu I_2)$. Comme les deux sous-espaces sont de dimension $1$, ils sont égaux : $\operatorname{Im}(f - \xi I_2) = \ker(f - \mu I_2)$.

### Application pratique
En reprenant $f(x, y) = \frac{1}{4}(5x + 9y,\ 3x - y)$ de valeurs propres $-1$ et $2$ :
$$A + I_2 = \frac{3}{4} \begin{pmatrix} 3 \\ 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \end{pmatrix}$$
On lit en une seule étape :
- $\ker(f + I_2) : x + y = 0 \implies \ker(f + I_2) = \operatorname{Vect}\big((-1, 1)\big)$
- $\operatorname{Im}(f + I_2) = \operatorname{Vect}\big((3, 1)\big) = \ker(f - 2I_2)$ *(directement l'autre sous-espace propre sans avoir besoin de calculer $A - 2I_2$ !)*

La base $\mathcal{B} = \big((-1, 1),\ (3, 1)\big)$ est donc une base propre de $f$, dans laquelle $[f]_{\mathcal{B}} = \begin{pmatrix} -1 & 0 \\ 0 & 2 \end{pmatrix}$.

# Cas des matrices symétriques

> [!definition] Théorème spectral en dimension $2$
> Toute matrice symétrique réelle $A = \begin{pmatrix} \alpha & \beta \\ \beta & \gamma \end{pmatrix} \in \mathcal{M}_2(\mathbb{R})$ est **toujours diagonalisable**.
> 
> De plus, si $f \neq \alpha I_2$ (donc $\Delta > 0$), ses deux sous-espaces propres sont deux droites vectorielles **[[cours/geometrie-analytique/produit-scalaire/definition-et-proprietes|orthogonales]]** (dans $\mathbb{R}^2$ muni du produit scalaire usuel).

> [!example] Vérification
> Le discriminant du polynôme caractéristique vaut :
> $$\Delta = (\alpha + \gamma)^2 - 4(\alpha\gamma - \beta^2) = (\alpha - \gamma)^2 + 4\beta^2 \ge 0$$
> - Si $\Delta > 0$, $f$ possède deux valeurs propres distinctes et est diagonalisable.
> - Si $\Delta = 0$, alors $\alpha = \gamma$ et $\beta = 0$, donc $A = \alpha I_2$ est déjà diagonale.

# Théorème de Cayley-Hamilton

> [!definition] Théorème de Cayley-Hamilton (en dimension $2$)
> Toute matrice $A \in \mathcal{M}_2(\mathbb{R})$ annule son propre [[valeurs-et-vecteurs-propres#polynôme-caractéristique|polynôme caractéristique]] $\chi_A(x) = x^2 - \operatorname{tr}(A)\,x + \det(A)$ :
> $$A^2 - \operatorname{tr}(A)\,A + \det(A)\,I_2 = 0$$

Ce résultat est très utile pour exprimer $A^2$ (et par récurrence toute puissance $A^n$) comme combinaison linéaire de $A$ et $I_2$, ou pour calculer l'[[cours/algebre-lineaire/matrices/trace-determinant-inversibilite|inverse]] $A^{-1} = \frac{1}{\det(A)}(\operatorname{tr}(A)I_2 - A)$ lorsque $\det(A) \neq 0$.
