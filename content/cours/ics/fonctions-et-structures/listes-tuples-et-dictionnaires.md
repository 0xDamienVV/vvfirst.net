---
title: Listes, Tuples et Dictionnaires
order: 2
---

# Séquences : `tuple`, `str` et `list`

| Type | Syntaxe | Modifiable (mutable) ? |
| :--- | :--- | :--- |
| `tuple` | `(1, 2, 3)` | **Non** (immuable) |
| `str` | `"abc"` | **Non** (immuable) |
| `list` | `[1, 2, 3]` | **Oui** (mutable) |

## Indexage et découpage (*slicing*)

Pour une séquence `S` de longueur `n = len(S)` :
- **Indices positifs :** `S[0]` est le premier élément, `S[n - 1]` le dernier.
- **Indices négatifs :** `S[-1]` est le dernier élément, `S[-n]` le premier.
- **Slicing `S[debut:fin:pas]` :** extrait la sous-séquence de `debut` inclus à `fin` **exclu**, avec un pas `pas` (ex. `S[::-1]` inverse la séquence, `S[:]` crée une copie superficielle).

## Opérations et aliasing sur les listes

- **Méthodes principales :** `L.append(x)` (ajout en fin), `L.insert(i, x)`, `L.pop(i)` (retire et renvoie l'élément d'indice `i`), `L.remove(x)` (retire la première occurrence de `x`).
- **Tests et concaténation :** `x in L` teste l'appartenance ; `L1 + L2` crée une nouvelle liste concaténée.

> [!warning] Aliasing et effets de bord
> Écrire `L2 = L1` ne copie **pas** la liste : `L1` et `L2` désignent le **même objet** en mémoire. Modifier `L2[0]` modifie aussi `L1[0]`.  
> De même, passer une liste en paramètre à une fonction permet à celle-ci de la modifier *en place* (ex. algorithmes de tri). Pour copier une liste, utiliser `L1.copy()` ou `L1[:]`.

## Compréhensions de listes et matrices

Une **compréhension de liste** permet de construire une liste de manière concise :
```python
carres_pairs = [x ** 2 for x in range(10) if x % 2 == 0]
```
Une [[cours/algebre-lineaire/matrices/definition-et-operations|matrice]] $m \times n$ se représente par une **liste de listes** : `M[i][j]` désigne l'élément à la ligne `i` et la colonne `j`.

# Dictionnaires (`dict`)

Un **dictionnaire** associe des **clés** uniques (immuables) à des **valeurs** quelconques : `d = {"a": 1, "b": 2}`.

- **Accès et modification :** `d[cle]` lit ou modifie la valeur (lève `KeyError` si la clé est absente) ; `d.get(cle, defaut)` évite l'erreur.
- **Suppression :** `del d[cle]` ou `d.pop(cle)`.
- **Appartenance :** `cle in d` teste la présence d'une **clé** (en temps $\mathcal{O}(1)$ en moyenne).
- **Parcours :** `for k in d:` (clés), `for v in d.values():` (valeurs), `for k, v in d.items():` (couples clé-valeur).

> [!example] Application classique : dictionnaire de fréquences
> ```python
> freq = {}
> for x in sequence:
>     freq[x] = freq.get(x, 0) + 1
> ```
