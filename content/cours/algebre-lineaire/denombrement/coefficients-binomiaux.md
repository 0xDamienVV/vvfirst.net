---
title: Coefficients Binomiaux
order: 2
---

Soit $E$ un ensemble fini avec $\operatorname{Card}(E) = n$, et soit $k \in \mathbb{N}$ tel que $0 \leq k \leq n$.

> [!definition] Définition
> On appelle **coefficient binomial** « $k$ parmi $n$ », noté $\binom{n}{k}$ (ou parfois $C_n^k$), le nombre de [[cours/algebre-lineaire/ensembles/sous-ensembles|sous-ensembles]] de $E$ possédant exactement $k$ éléments :
> $$\binom{n}{k} = \operatorname{Card}\big(\{A \subset E \mid \operatorname{Card}(A) = k\}\big)$$

# Formule avec les factorielles

> [!definition] Formule algébrique
> Pour tous entiers $n, k \in \mathbb{N}$ tels que $0 \leq k \leq n$ :
> $$\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$$
> où $n!$ désigne la [[factorielle|factorielle de $n$]].

### Exemples
- $\binom{3}{2} = \frac{3!}{2!\,1!} = \frac{6}{2 \cdot 1} = 3$
- $\binom{4}{2} = \frac{4!}{2!\,2!} = \frac{24}{2 \cdot 2} = 6$
- $\binom{5}{3} = \frac{5!}{3!\,2!} = \frac{120}{6 \cdot 2} = 10$
- $\binom{11}{7} = \frac{11!}{7!\,4!} = \frac{11 \cdot 10 \cdot 9 \cdot 8 \cdot 7!}{7! \cdot 4 \cdot 3 \cdot 2 \cdot 1} = \frac{11 \cdot 10 \cdot 9 \cdot 8}{24} = 330$

> [!tip] Simplifier les calculs
> Pour calculer $\binom{n}{k}$ efficacement, il est inutile de calculer les factorielles en entier : il faut **développer** la plus grande factorielle du numérateur jusqu'à pouvoir la **simplifier** avec la plus grande factorielle du dénominateur.

# Propriétés remarquables

Soient $n, k \in \mathbb{N}$ avec $0 \leq k \leq n$.

1. **Valeurs aux bords :**
   $$\binom{n}{0} = \binom{n}{n} = 1$$
   En effet, il n'existe qu'un seul sous-ensemble à $0$ élément (l'[[cours/algebre-lineaire/ensembles/definition-ensemble#ensemble-vide|ensemble vide]] $\varnothing$) et un seul sous-ensemble à $n$ éléments ($E$ lui-même).

2. **Symétrie :**
   $$\binom{n}{k} = \binom{n}{n-k}$$
   Choisir $k$ éléments à garder dans $E$ revient exactement à choisir les $n-k$ éléments à laisser de côté (le complémentaire).

3. **Relation de Pascal :** si $1 \leq k \leq n-1$, alors
   $$\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1}$$
   Cette relation se visualise directement dans le [[triangle-de-pascal|triangle de Pascal]].

4. **Somme d'une ligne :**
   $$\sum_{k=0}^{n} \binom{n}{k} = 2^n$$
   En sommant le nombre de sous-ensembles de taille $0, 1, \dots, n$, on compte tous les sous-ensembles de $E$, c'est-à-dire $\operatorname{Card}(\mathcal{P}(E)) = 2^n$ (voir [[cours/algebre-lineaire/ensembles/ensemble-des-parties|ensemble des parties]]).

> [!example] Démonstration de la relation de Pascal
> Pour $1 \leq k \leq n-1$ :
> $$\binom{n-1}{k} + \binom{n-1}{k-1} = \frac{(n-1)!}{k!\,(n-1-k)!} + \frac{(n-1)!}{(k-1)!\,(n-k)!}$$
> En mettant au même dénominateur $k!\,(n-k)!$ :
> $$= \frac{(n-1)!\,(n-k)}{k!\,(n-k)!} + \frac{(n-1)!\,k}{k!\,(n-k)!} = \frac{(n-1)!\,(n - k + k)}{k!\,(n-k)!} = \frac{n!}{k!\,(n-k)!} = \binom{n}{k}$$
