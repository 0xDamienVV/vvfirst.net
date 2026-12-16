---
title: Parcours en Largeur (BFS)
order: 2
---

Le **parcours en largeur** (*Breadth-First Search*, **BFS**) explore un [[definitions-et-representations|graphe]] `G` à partir d'un sommet source `s` couche par couche : d'abord les sommets à distance $1$ de `s`, puis à distance $2$, etc.

# Algorithme de base

Pour visiter les sommets par ordre de distance croissante, on utilise une **file** (FIFO : *First In, First Out*) via `collections.deque` (`append` en fin, `popleft` en tête) et un dictionnaire `vu` pour ne jamais revisiter un sommet :

```python
from collections import deque

def BFS(G, s):
    a_parcourir = deque([s])
    vu = {u: False for u in G}
    vu[s] = True
    while a_parcourir:
        sommet = a_parcourir.popleft()
        print(sommet)
        for u in G[sommet]:
            if not vu[u]:
                vu[u] = True
                a_parcourir.append(u)
```

> [!tip] Complexité de BFS
> - Avec des **listes d'adjacence** : chaque sommet est enfilé et défilé au plus une fois ($\mathcal{O}(n)$) et chaque liste d'adjacence est parcourue au plus une fois ($\mathcal{O}(m)$). Le temps de parcours est **$\Theta(n + m)$** (si tout le graphe est atteignable, sinon $\Theta(n + |E_{\text{atteignable}}|)$).
> - Avec une **matrice d'adjacence** : pour chaque sommet visité, on parcourt une ligne de taille $n$, ce qui donne une complexité en **$\Theta(n^2)$**.

# Distances et plus courts chemins

Le BFS calcule naturellement les **plus courts chemins** (en nombre d'arêtes/arcs) depuis `s` dans un graphe non pondéré.

## 1. Dictionnaire des distances (`BFS_distance`)
On maintient un dictionnaire `d` initialisé à `float("inf")` (et `d[s] = 0`). Lorsqu'on découvre un voisin `u` depuis `sommet`, on pose `d[u] = d[sommet] + 1`.

## 2. Dictionnaire des parents et reconstruction (`BFS_parents`)
Plutôt que de stocker tous les chemins complets (ce qui serait trop coûteux en mémoire et en temps), on mémorise pour chaque sommet `u` le sommet `parent[u]` depuis lequel il a été découvert pour la première fois :

```python
from collections import deque

def BFS_parents(G, s):
    a_parcourir = deque([s])
    vu = {u: False for u in G}
    vu[s] = True
    parent = {u: None for u in G}
    while a_parcourir:
        sommet = a_parcourir.popleft()
        for u in G[sommet]:
            if not vu[u]:
                vu[u] = True
                a_parcourir.append(u)
                parent[u] = sommet
    return parent
```

On reconstruit ensuite un plus court chemin de `s` à `u` en remontant les parents (en version itérative ou [[cours/ics/fonctions-et-structures/recursivite|récursive]]) :

```python
def plus_court_chemin(parent, s, u):
    if u != s and parent[u] is None:
        return []  # u n'est pas atteignable depuis s
    chemin = [u]
    while u != s:
        u = parent[u]
        chemin.append(u)
    chemin.reverse()
    return chemin
```

> [!definition] Graphe des parents et arbre couvrant
> - Le **graphe des parents** contient les arcs dirigés `(u, parent[u])` pour tout `u` tel que `parent[u] is not None`.
> - Si `G` est non dirigé et connexe, les arêtes `{u, parent[u]}` forment un **arbre couvrant** de `G` : un sous-graphe connexe et acyclique contenant tous les sommets de `G` (avec exactement $n - 1$ arêtes).
