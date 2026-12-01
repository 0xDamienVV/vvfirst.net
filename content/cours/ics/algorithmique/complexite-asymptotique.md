---
title: Complexité Asymptotique
order: 1
---

# Modèle de coût et opérations élémentaires

Pour mesurer l'efficacité d'un algorithme indépendamment du matériel, on compte le nombre d'**opérations élémentaires** exécutées en fonction de la taille $n$ de l'entrée.  
En Python, prennent un **temps constant $\mathcal{O}(1)$** (indépendant de $n$) :
- les opérations arithmétiques, comparaisons et affectations ;
- l'accès à la longueur d'une liste `len(L)` ;
- l'accès ou la modification d'un indice précis `L[i]`.

# Notations asymptotiques : $\mathcal{O}$, $\Omega$, $\Theta$

Soient $f, g : \mathbb{N} \to \mathbb{R}_{>0}$ deux fonctions positives de $n$.

> [!definition] Définitions formelles
> - **$f = \mathcal{O}(g)$** (borne supérieure : $f$ croît *au plus* aussi vite que $g$) :
>   $$\exists C > 0,\ \exists N > 0 \text{ tels que } \forall n > N,\quad f(n) \le C \cdot g(n)$$
> - **$f = \Omega(g)$** (borne inférieure : $f$ croît *au moins* aussi vite que $g$) :
>   $$\exists C > 0,\ \exists N > 0 \text{ tels que } \forall n > N,\quad f(n) \ge C \cdot g(n)$$
> - **$f = \Theta(g)$** (ordre de croissance exact) :
>   $$\exists C_1, C_2 > 0,\ \exists N > 0 \text{ tels que } \forall n > N,\quad C_1 \cdot g(n) \le f(n) \le C_2 \cdot g(n)$$

## Propriétés fondamentales

1. $f = \Omega(g) \iff g = \mathcal{O}(f)$ (en prenant $C' = \frac{1}{C}$).
2. $f = \Theta(g) \iff f = \mathcal{O}(g)$ **et** $f = \Omega(g)$.
3. **Termes dominants et constantes :** on ignore les constantes multiplicatives et les termes d'ordre inférieur (ex. $3n^2 + 50n + 100 = \Theta(n^2)$).
4. **Puissances :** si $0 \le p < q$, alors $n^p = \mathcal{O}(n^q)$ et $n^q \neq \mathcal{O}(n^p)$.

# Hiérarchie des ordres de croissance

De la croissance la plus lente à la plus rapide :
$$\Theta(1) \prec \Theta(\log n) \prec \Theta(\sqrt{n}) \prec \Theta(n) \prec \Theta(n \log n) \prec \Theta(n^2) \prec \Theta(n^3) \prec \Theta(2^n)$$

- **Boucle simple** sur $n$ éléments : $\Theta(n)$.
- **Deux boucles imbriquées** (ex. couples $(i, j)$ avec $0 \le i < j < n$) : $\sum_{i=0}^{n-1} (n - 1 - i) = \frac{n(n-1)}{2} = \Theta(n^2)$.
- **[[cours/algebre-lineaire/matrices/definition-et-operations#opérations-sur-les-matrices|Multiplication de deux matrices]] $n \times n$ :** trois boucles imbriquées de taille $n$ $\implies \Theta(n^3)$.
- **Diviser par $2$ à chaque étape** (ex. recherche binaire) : $\Theta(\log n)$.
