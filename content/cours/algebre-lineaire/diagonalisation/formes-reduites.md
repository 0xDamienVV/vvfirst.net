---
title: Formes Réduites
order: 3
---

Lorsqu'une application linéaire $f : \mathbb{R}^2 \to \mathbb{R}^2$ (de [[cours/algebre-lineaire/applications-lineaires/matrices-representatives-et-invariants|matrice]] $A$ en $\mathcal{B}_{\text{can}}$) n'est **pas [[diagonalisabilite|diagonalisable]]**, on peut tout de même trouver une [[cours/algebre-lineaire/espaces-vectoriels/bases-et-changement-de-base|base]] $\mathcal{B} = (v_1, v_2)$ dans laquelle sa matrice représentative $[f]_{\mathcal{B}}$ prend une **forme réduite** simple, entièrement déterminée par son [[valeurs-et-vecteurs-propres#polynôme-caractéristique|polynôme caractéristique]] $\chi_f(x) = x^2 - \operatorname{tr}(A)\,x + \det(A)$.

# Classification des formes réduites en dimension $2$

Selon le signe du discriminant $\Delta = (\operatorname{tr}(A))^2 - 4\det(A)$ et le [[cours/algebre-lineaire/matrices/rang-et-systemes-lineaires|rang]] de $f - \mu I_2$, on distingue quatre cas :

| Cas | Polynôme caractéristique $\chi_f(x)$ | Condition | Forme réduite $[f]_{\mathcal{B}}$ |
| :--- | :--- | :--- | :--- |
| **1. Deux valeurs propres distinctes** ($\Delta > 0$) | $(x - \mu)(x - \xi)$, $\mu \neq \xi$ | Toujours diagonalisable | $\begin{pmatrix} \mu & 0 \\ 0 & \xi \end{pmatrix}$ |
| **2a. Valeur propre double, homothétie** ($\Delta = 0$) | $(x - \mu)^2$ | $\operatorname{rg}(f - \mu I_2) = 0$ ($f = \mu I_2$) | $\begin{pmatrix} \mu & 0 \\ 0 & \mu \end{pmatrix}$ |
| **2b. Valeur propre double, non diagonalisable** ($\Delta = 0$) | $(x - \mu)^2$ | $\operatorname{rg}(f - \mu I_2) = 1$ ($f \neq \mu I_2$) | $\begin{pmatrix} \mu & 1 \\ 0 & \mu \end{pmatrix}$ *(bloc de Jordan)* |
| **3. Aucune valeur propre réelle** ($\Delta < 0$) | $(x - a)^2 + b^2$ avec $b > 0$ | Jamais diagonalisable | $\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ *(similitude directe)* |

# Cas 2b : Bloc de Jordan ($\Delta = 0$, $f \neq \mu I_2$)

Lorsque $\chi_f(x) = (x - \mu)^2$ et $f \neq \mu I_2$, l'application $f$ n'a qu'un seul sous-espace propre $\ker(f - \mu I_2)$ (une droite vectorielle). On cherche une base $\mathcal{B} = (v_1, v_2)$ telle que :
$$[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 1 \\ 0 & \mu \end{pmatrix} \quad \Longleftrightarrow \quad \begin{cases} f(v_1) = \mu v_1 \\ f(v_2) = v_1 + \mu v_2 \end{cases}$$

> [!tip] Méthode pour construire la base réduite $\mathcal{B} = (v_1, v_2)$
> 1. Choisir **n'importe quel vecteur $v_2 \in \mathbb{R}^2$ qui n'est pas vecteur propre** de $f$ (i.e. $v_2 \notin \ker(f - \mu I_2)$).
> 2. Poser **$v_1 = f(v_2) - \mu v_2$**.
>
> Alors $v_1 \neq 0$ est automatiquement vecteur propre de valeur propre $\mu$, $(v_1, v_2)$ est libre (donc une base de $\mathbb{R}^2$), et $[f]_{\mathcal{B}} = \begin{pmatrix} \mu & 1 \\ 0 & \mu \end{pmatrix}$.

### Exemple
Soit $f(x, y) = (7x + 5y,\ -5x - 3y)$, de matrice $A = \begin{pmatrix} 7 & 5 \\ -5 & -3 \end{pmatrix}$.
- $\operatorname{tr}(A) = 4$ et $\det(A) = -21 + 25 = 4$, donc $\chi_f(x) = x^2 - 4x + 4 = (x - 2)^2$.
- Comme $f \neq 2 I_2$, sa forme réduite est $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$.
- Prenons $v_2 = (1, 0)$. On vérifie $f(1, 0) = (7, -5) \neq 2(1, 0)$, donc $v_2$ n'est pas propre.
- On calcule $v_1 = f(v_2) - 2v_2 = (7, -5) - (2, 0) = (5, -5)$.
- Dans $\mathcal{B} = \big((5, -5),\ (1, 0)\big)$, on a bien $[f]_{\mathcal{B}} = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$.

# Cas 3 : Similitude directe ($\Delta < 0$)

Lorsque $\Delta < 0$, $\chi_f(x) = x^2 - \operatorname{tr}(A)\,x + \det(A)$ n'a pas de racine réelle. En complétant le carré :
$$\chi_f(x) = (x - a)^2 + b^2 \qquad \text{avec } a = \frac{\operatorname{tr}(A)}{2} \text{ et } b = \frac{\sqrt{-\Delta}}{2} > 0$$

On cherche une base $\mathcal{B} = (v_1, v_2)$ telle que :
$$[f]_{\mathcal{B}} = \begin{pmatrix} a & -b \\ b & a \end{pmatrix} \quad \Longleftrightarrow \quad \begin{cases} f(v_1) = a v_1 + b v_2 \\ f(v_2) = -b v_1 + a v_2 \end{cases}$$

> [!tip] Méthode pour construire la base réduite $\mathcal{B} = (v_1, v_2)$
> 1. Choisir **n'importe quel vecteur non nul $v_1 \in \mathbb{R}^2 \setminus \{(0, 0)\}$**.
> 2. Poser **$v_2 = \dfrac{1}{b}\big(f(v_1) - a v_1\big)$**.
>
> Alors $\mathcal{B} = (v_1, v_2)$ est une base de $\mathbb{R}^2$ dans laquelle $[f]_{\mathcal{B}} = \begin{pmatrix} a & -b \\ b & a \end{pmatrix}$.

> [!definition] Interprétation géométrique
> En posant $r = \sqrt{a^2 + b^2} = \sqrt{\det(A)} > 0$ et $\theta \in ]0, \pi[$ tel que $\cos\theta = \frac{a}{r}$ et $\sin\theta = \frac{b}{r}$, on écrit :
> $$\begin{pmatrix} a & -b \\ b & a \end{pmatrix} = r \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$$
> Dans la base $\mathcal{B}$, $f$ agit comme la composée d'une **[[cours/geometrie-analytique/transformations-du-plan/homotheties-et-translations|homothétie]]** de rapport $r$ et d'une **[[cours/geometrie-analytique/transformations-du-plan/rotations|rotation]]** d'angle $\theta$.

### Exemple
Soit $f(x, y) = (2x + 17y,\ -x + 4y)$, de matrice $A = \begin{pmatrix} 2 & 17 \\ -1 & 4 \end{pmatrix}$.
- $\operatorname{tr}(A) = 6$, $\det(A) = 25$, donc $\chi_f(x) = x^2 - 6x + 25 = (x - 3)^2 + 4^2$ ($a = 3, b = 4$).
- Forme réduite : $\begin{pmatrix} 3 & -4 \\ 4 & 3 \end{pmatrix}$.
- On choisit $v_1 = (1, 0)$, puis $v_2 = \frac{1}{4}\big(f(1, 0) - 3(1, 0)\big) = \frac{1}{4}\big((2, -1) - (3, 0)\big) = \left(-\frac{1}{4}, -\frac{1}{4}\right)$.
- Dans $\mathcal{B} = \left((1, 0),\ \left(-\frac{1}{4}, -\frac{1}{4}\right)\right)$, on a $[f]_{\mathcal{B}} = \begin{pmatrix} 3 & -4 \\ 4 & 3 \end{pmatrix}$.
