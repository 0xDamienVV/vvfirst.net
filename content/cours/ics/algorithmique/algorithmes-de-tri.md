---
title: Algorithmes de Tri
order: 3
---

Les quatre algorithmes ci-dessous trient une liste `L` de taille $n$ **en place** par ordre croissant.

# Tri à bulles (*Bubble Sort*)

- **Principe :** parcourir la liste à plusieurs reprises en comparant chaque paire d'éléments adjacents `L[j]` et `L[j + 1]`, et les **échanger** s'ils sont dans le mauvais ordre (`L[j] > L[j + 1]`). À chaque passage, le plus grand élément restant « remonte » (comme une bulle) à sa position finale en fin de tranche.
- **Invariant :** après le $i$-ème passage ($1 \le i \le n$), les $i$ derniers éléments `L[n-i:]` sont les $i$ plus grands éléments de `L`, déjà triés à leur position définitive.
- **Optimisation :** si lors d'un passage aucun échange n'a eu lieu, la liste est déjà triée et on peut s'arrêter immédiatement.
- **Complexité :**
  - **Meilleur des cas** (avec drapeau d'échange sur liste déjà triée) : $1$ seul passage $\implies$ **$\Theta(n)$** (sinon $\Theta(n^2)$ sans arrêt anticipé).
  - **Pire des cas** (liste triée par ordre décroissant) : $\frac{n(n-1)}{2}$ comparaisons et échanges $\implies$ **$\Theta(n^2)$**.

# Tri par sélection (*Selection Sort*)

- **Principe :** à l'étape $i$ ($0 \le i < n$), chercher l'indice `m_index` du minimum dans la partie non triée `L[i:]`, puis l'échanger avec `L[i]`.
- **Invariant :** après l'itération $i$, les $i + 1$ premiers éléments `L[0:i+1]` sont les $i + 1$ plus petits éléments de `L`, déjà triés à leur position définitive.
- **Complexité :** toujours $\frac{n(n-1)}{2}$ comparaisons $\implies$ **$\Theta(n^2)$** dans le meilleur comme dans le pire des cas.

# Tri par insertion (*Insertion Sort*)

- **Principe :** à l'étape $i$ ($1 \le i < n$), insérer l'élément `cle = L[i]` à sa bonne place dans la partie gauche déjà triée `L[0:i]` en décalant vers la droite les éléments plus grands.
- **Invariant :** au début de l'itération $i$, le sous-tableau `L[0:i]` est trié (il contient les $i$ premiers éléments initiaux réordonnés).
- **Complexité :**
  - **Meilleur des cas** (liste déjà triée) : aucun décalage, $1$ comparaison par élément $\implies$ **$\Theta(n)$**.
  - **Pire des cas** (liste triée par ordre décroissant) : $i$ décalages à l'étape $i$ $\implies$ **$\Theta(n^2)$**.

# Tri par fusion (*Merge Sort*)

Le tri par fusion repose sur le paradigme **diviser pour régner** :
1. **Diviser :** couper la tranche `L[debut:fin+1]` en deux moitiés via `milieu = (debut + fin) // 2`.
2. **Régner :** trier récursivement la moitié gauche `(debut, milieu)` et la moitié droite `(milieu + 1, fin)` (cas de base : `debut >= fin`).
3. **Combiner (`fusion`) :** fusionner deux sous-listes triées en une seule liste triée en temps linéaire $\Theta(k)$ (en comparant les têtes des deux sous-listes, avec ou sans valeurs sentinelles `float('inf')`).

```python
def tri_par_fusion(L, debut, fin):
    if debut < fin:
        milieu = (debut + fin) // 2
        tri_par_fusion(L, debut, milieu)
        tri_par_fusion(L, milieu + 1, fin)
        fusion(L, debut, milieu, fin)
```

- **Complexité :** à chacun des $\approx \log_2(n)$ niveaux de récursion, les fusions parcourent au total $n$ éléments $\implies$ **$\Theta(n \log n)$** dans **tous les cas** (meilleur, moyen, pire).

## Tableau comparatif

| Algorithme | Meilleur cas | Pire cas | Remarque |
| :--- | :---: | :---: | :--- |
| **Tri à bulles** | $\Theta(n)$ (optimisé) | $\Theta(n^2)$ | Beaucoup d'échanges ($\mathcal{O}(n^2)$) |
| **Tri par sélection** | $\Theta(n^2)$ | $\Theta(n^2)$ | Peu d'échanges ($\mathcal{O}(n)$) |
| **Tri par insertion** | $\Theta(n)$ | $\Theta(n^2)$ | Très efficace sur listes presque triées |
| **Tri par fusion** | $\Theta(n \log n)$ | $\Theta(n \log n)$ | Diviser pour régner, nécessite mémoire auxiliaire |
