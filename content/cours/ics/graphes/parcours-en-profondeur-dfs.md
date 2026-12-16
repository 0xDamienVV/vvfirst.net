---
title: Parcours en Profondeur (DFS)
order: 3
---

Le **parcours en profondeur** (*Depth-First Search*, **DFS**) explore un [[definitions-et-representations|graphe]] `G` en s'enfonçant le plus loin possible le long d'un chemin avant de revenir en arrière (*backtracking*). Il s'écrit naturellement de manière [[cours/ics/fonctions-et-structures/recursivite|récursive]].

# Algorithme de base

```python
def DFS_start(G, s):
    parcouru = {u: False for u in G}
    DFS(G, s, parcouru)

def DFS(G, u, parcouru):
    parcouru[u] = True
    for v in G[u]:
        if not parcouru[v]:
            DFS(G, v, parcouru)
```

> [!tip] Complexité de DFS
> Comme pour [[parcours-en-largeur-bfs|BFS]], avec des listes d'adjacence, chaque sommet est visité au plus une fois et chaque arête/arc est examiné au plus une fois (deux fois en non dirigé) : la complexité temporelle est **$\Theta(n + m)$**.

Comme pour BFS, on peut enregistrer `parent[v] = u` avant l'appel récursif `DFS(G, v, parcouru, parent)` pour obtenir le dictionnaire des parents (et un arbre couvrant si `G` est non dirigé et connexe).

# Applications du DFS

## 1. Test de connexité (graphe non dirigé)
Un graphe non dirigé `G` (non vide) est **connexe** si et seulement si, en lançant `DFS_start` (ou `BFS`) depuis un sommet quelconque `s`, tous les sommets `u` de `G` ont été parcourus (`all(parcouru.values())`).

## 2. Tri topologique (graphe dirigé acyclique / DAG)
Dans un graphe dirigé sans cycle, un **tri topologique** est un ordre linéaire des sommets tel que pour tout arc $(u, v)$, $u$ apparaît **avant** $v$ dans l'ordre.

On parcourt tout le graphe avec `DFS_tri` en ajoutant chaque sommet `u` à une liste `fin` **à la fin** de son appel récursif (après avoir exploré tous ses descendants), puis on **inverse** la liste `fin` :

```python
def DFS_tri(G, u, parcouru, fin):
    parcouru[u] = True
    for v in G[u]:
        if not parcouru[v]:
            DFS_tri(G, v, parcouru, fin)
    fin.append(u)

def tri_topologique(G):
    parcouru = {u: False for u in G}
    fin = []
    for u in G:
        if not parcouru[u]:
            DFS_tri(G, u, parcouru, fin)
    fin.reverse()
    return fin
```

## 3. Détection de cycle dans un graphe dirigé

Un simple booléen `parcouru` ne suffit pas pour détecter un cycle dans un graphe dirigé : tomber sur un sommet déjà `terminé` (visité lors d'une branche précédente) ne forme pas un cycle ! Il y a cycle si et seulement si on rencontre un voisin dont l'appel `DFS` est encore **`'en cours'`** (arc arrière).

On utilise donc un dictionnaire `etat` à **trois états** : `'pas vu'`, `'en cours'`, `'terminé'` :

```python
def a_un_cycle_DFS(G, u, etat):
    etat[u] = "en cours"
    for v in G[u]:
        if etat[v] == "en cours":
            return True
        if etat[v] == "pas vu":
            if a_un_cycle_DFS(G, v, etat):
                return True
    etat[u] = "terminé"
    return False

def a_un_cycle(G):
    etat = {u: "pas vu" for u in G}
    for u in G:
        if etat[u] == "pas vu":
            if a_un_cycle_DFS(G, u, etat):
                return True
    return False
```
