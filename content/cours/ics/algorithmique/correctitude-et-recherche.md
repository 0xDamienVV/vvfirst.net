---
title: Correctitude et Recherche Binaire
order: 2
---

# Correctitude d'algorithmes : invariants de boucle

Prouver qu'un algorithme itératif est **correct** demande de montrer deux choses :
1. **Terminaison :** l'algorithme s'arrête en un nombre fini d'étapes (grâce à un *variant* entier positif qui décroît strictement à chaque itération).
2. **Correction partielle (par invariant de boucle) :** une propriété $P$ (l'**invariant**) est vraie à chaque passage et permet de conclure à la sortie.

> [!definition] Méthode de l'invariant de boucle (analogue à la [[cours/analyse-1/suites-et-series/suites-et-recurrence#raisonnement-par-récurrence|récurrence]])
> 1. **Initialisation :** montrer que l'invariant est vrai juste **avant** la première itération.
> 2. **Conservation (hérédité) :** montrer que s'il est vrai au début d'une itération, il reste vrai à la **fin** de cette itération.
> 3. **Terminaison (conclusion) :** montrer qu'à la **sortie** de la boucle (invariant + négation de la condition de boucle), on obtient exactement le résultat attendu.

> [!example] Exemple : division par soustractions successives
> ```python
> def reste(a, b): # a >= b > 0
>     r = a
>     while r >= b:
>         r -= b
>     return r
> ```
> - **Invariant :** $r \ge 0$ et $r \bmod b = a \bmod b$.
> - **Initialisation :** $r = a \ge b > 0$ et $a \bmod b = a \bmod b$.
> - **Conservation :** si $r \ge b$, alors $r' = r - b \ge 0$ et $(r - b) \bmod b = r \bmod b = a \bmod b$.
> - **Terminaison :** $r$ décroît strictement de $b > 0$ à chaque tour, donc la boucle s'arrête avec $0 \le r < b$. L'invariant donne alors $r = a \bmod b$.

# Recherche linéaire vs recherche binaire

- **Recherche linéaire :** parcourt `L` élément par élément $\implies \Theta(n)$ dans le pire des cas (fonctionne sur toute liste).
- **Recherche binaire (dichotomique) :** suppose que `L` est **triée** par ordre croissant. On compare la cible `x` à l'élément central `L[milieu]` : on élimine la moitié de l'intervalle à chaque étape $\implies \mathcal{O}(\log n)$.

## Version récursive

```python
def recherche_binaire_rec(L, bas, haut, x):
    if bas > haut:
        return -1                       # Non trouvé
    milieu = (bas + haut) // 2
    if L[milieu] == x:
        return milieu
    elif L[milieu] > x:
        return recherche_binaire_rec(L, bas, milieu - 1, x)
    else:
        return recherche_binaire_rec(L, milieu + 1, haut, x)
```
