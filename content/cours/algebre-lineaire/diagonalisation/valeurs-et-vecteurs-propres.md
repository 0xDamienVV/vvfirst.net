---
title: Valeurs et Vecteurs Propres
order: 1
---

Soit $f : \mathbb{R}^2 \to \mathbb{R}^2$ une [[cours/algebre-lineaire/applications-lineaires/definition-et-caracterisation|application linéaire]] et soit $A = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$ sa matrice représentative en base canonique $\mathcal{B}_{\text{can}}$.

# Polynôme caractéristique

> [!definition] Définition
> Le **polynôme caractéristique** de $f$ (ou de $A$) est le trinôme du second degré :
> $$\chi_f(x) = \det(A - x I_2) = \begin{vmatrix} \alpha - x & \beta \\ \gamma & \delta - x \end{vmatrix} = x^2 - (\alpha + \delta)x + (\alpha\delta - \beta\gamma)$$
> Soit, en utilisant les [[cours/algebre-lineaire/applications-lineaires/matrices-representatives-et-invariants#invariants-numériques|invariants numériques]] :
> $$\chi_f(x) = x^2 - \operatorname{tr}(A)\,x + \det(A)$$

# Valeurs propres, vecteurs propres et sous-espaces propres

> [!definition] Définitions
> Soit $\mu \in \mathbb{R}$.
> - On dit que $\mu$ est une **valeur propre** de $f$ si $\mu$ est une racine de $\chi_f(x)$ (c'est-à-dire $\chi_f(\mu) = 0$), ce qui équivaut à :
>   $$\ker(f - \mu I_2) \neq \{(0, 0)\}$$
> - $\ker(f - \mu I_2)$ est appelé le **sous-espace propre** associé à $\mu$.
> - Tout vecteur $v \neq (0, 0)$ tel que $v \in \ker(f - \mu I_2)$ est appelé un **vecteur propre** associé à $\mu$. Il vérifie :
>   $$f(v) - \mu v = (0, 0) \Longleftrightarrow f(v) = \mu v$$

## Cas particuliers importants

Lorsque $\mu$ est valeur propre de $f$ :
- **$\mu = 0$ :** $\ker(f - 0 I_2) = \ker(f) = \{v \in \mathbb{R}^2 \mid f(v) = (0, 0)\}$ *(vecteurs envoyés sur l'origine)*.
- **$\mu = 1$ :** $\ker(f - I_2) = \{v \in \mathbb{R}^2 \mid f(v) = v\}$ *(points fixes par $f$)*.
- **$\mu = -1$ :** $\ker(f + I_2) = \{v \in \mathbb{R}^2 \mid f(v) = -v\}$ *(symétrie centrale sur le sous-espace propre)*.

De plus, pour certaines transformations géométriques classiques :
- Si $f$ est une **[[cours/geometrie-analytique/transformations-du-plan/projections-et-symetries#projections|projection]]** (sur une droite parallèlement à une autre), alors $\chi_f(x) = x(x - 1)$ *(valeurs propres $0$ et $1$)*.
- Si $f$ est une **[[cours/geometrie-analytique/transformations-du-plan/projections-et-symetries#symétries|symétrie]]** (par rapport à une droite parallèlement à une autre), alors $\chi_f(x) = (x - 1)(x + 1)$ *(valeurs propres $1$ et $-1$)*.

# Exemples

### Exemple 1 : Deux valeurs propres distinctes
Soit $f : \mathbb{R}^2 \to \mathbb{R}^2, \ (x, y) \mapsto \frac{1}{4}(5x + 9y,\ 3x - y)$, de matrice $A = \frac{1}{4}\begin{pmatrix} 5 & 9 \\ 3 & -1 \end{pmatrix}$.
1. **Polynôme caractéristique :**
   $$\operatorname{tr}(A) = \frac{5 - 1}{4} = 1, \qquad \det(A) = \frac{1}{16}(-5 - 27) = -2$$
   $$\chi_f(x) = x^2 - x - 2 = (x - 2)(x + 1)$$
   Il y a $2$ racines réelles distinctes, donc $2$ valeurs propres : $\mu = -1$ et $\xi = 2$.
2. **Sous-espaces propres :**
   - Pour $\mu = -1$ : $A - (-1)I_2 = A + I_2 = \frac{1}{4}\begin{pmatrix} 9 & 9 \\ 3 & 3 \end{pmatrix} = \frac{3}{4}\begin{pmatrix} 3 \\ 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \end{pmatrix}$ *(rang $1$)*.  
     D'où $\ker(f + I_2) : x + y = 0$, soit $\ker(f + I_2) = \operatorname{Vect}\big((-1, 1)\big)$.  
     Chaque point de cette droite est inversé par $f$ : $f(v) = -v$.
   - Pour $\xi = 2$ : $A - 2I_2 = \frac{1}{4}\begin{pmatrix} -3 & 9 \\ 3 & -9 \end{pmatrix} = \frac{3}{4}\begin{pmatrix} -1 \\ 1 \end{pmatrix}\begin{pmatrix} 1 & -3 \end{pmatrix}$ *(rang $1$)*.  
     D'où $\ker(f - 2I_2) : x - 3y = 0$, soit $\ker(f - 2I_2) = \operatorname{Vect}\big((3, 1)\big)$.  
     Chaque point de cette droite est multiplié par $2$ par $f$ : $f(v) = 2v$.

### Exemple 2 : Une seule valeur propre et tout le plan comme espace propre
Soit $f(x, y) = (3x, 3y)$, de matrice $A = \begin{pmatrix} 3 & 0 \\ 0 & 3 \end{pmatrix} = 3I_2$.
$$\chi_f(x) = \begin{vmatrix} 3 - x & 0 \\ 0 & 3 - x \end{vmatrix} = (3 - x)^2$$
Il n'y a qu'une seule valeur propre $\mu = 3$, et $\ker(f - 3I_2) = \mathbb{R}^2$ : tous les vecteurs non nuls du plan sont vecteurs propres.

### Exemple 3 : Aucune valeur propre réelle (Rotation)
Soit $f$ la [[cours/geometrie-analytique/transformations-du-plan/rotations|rotation]] d'angle $\theta$ (avec $\theta \neq k\pi,\ k \in \mathbb{Z}$), de matrice $R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$.
$$\chi_f(x) = \begin{vmatrix} \cos\theta - x & -\sin\theta \\ \sin\theta & \cos\theta - x \end{vmatrix} = (\cos\theta - x)^2 + \sin^2\theta$$
Comme $\theta \neq k\pi$, $\sin^2\theta > 0$, donc $\chi_f(x) > 0$ pour tout $x \in \mathbb{R}$.  
$\chi_f$ n'a aucune racine réelle : $f$ n'a **aucune valeur propre** et **aucun vecteur propre** (aucun vecteur non nul n'est envoyé sur un multiple de lui-même).
