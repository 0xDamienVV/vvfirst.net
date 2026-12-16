---
title: Définitions et Représentations
order: 1
---

# Vocabulaire de base

> [!definition] Graphe
> Un **graphe** $G = (V, E)$ est constitué d'un [[cours/algebre-lineaire/ensembles/definition-ensemble|ensemble]] fini $V$ de **sommets** (ou *nœuds*, de taille $n = |V|$) et d'un ensemble $E$ de relations entre ces sommets (de taille $m = |E|$) :
> - **Graphe non dirigé (non orienté) :** les éléments de $E$ sont des **arêtes** $\{u, v\}$ (relations symétriques). Le **degré** $\deg(v)$ d'un sommet $v$ est le nombre d'arêtes incidentes à $v$ (nombre de voisins). On a $\sum_{v \in V} \deg(v) = 2m$.
> - **Graphe dirigé (orienté) :** les éléments de $E$ sont des **arcs** (arêtes dirigées) $(u, v)$ allant de $u$ vers $v$. On distingue le **degré sortant** $\deg^+(v)$ (nombre d'arcs partant de $v$) et le **degré entrant** $\deg^-(v)$ (nombre d'arcs arrivant en $v$). On a $\sum_{v \in V} \deg^+(v) = \sum_{v \in V} \deg^-(v) = m$.

- **Chemin :** suite de sommets $(v_0, v_1, \dots, v_k)$ telle que chaque $(v_i, v_{i+1})$ soit une arête/un arc de $G$. Sa **longueur** est $k$.
- **Cycle :** chemin fermé ($v_0 = v_k$, $k \ge 1$) dont les arêtes sont distinctes. Un graphe dirigé sans cycle est un **DAG** (*Directed Acyclic Graph*).
- **Connexité (graphe non dirigé) :** $G$ est **connexe** s'il existe un chemin entre toute paire de sommets.
- **Arbre :** graphe non dirigé **connexe et acyclique** (il possède exactement $m = n - 1$ arêtes).

# Représentations en Python

Pour un graphe à $n$ sommets numérotés $0, 1, \dots, n-1$ :

## 1. Matrice d'adjacence
C'est une [[cours/ics/fonctions-et-structures/listes-tuples-et-dictionnaires|liste de listes]] $M$ de taille $n \times n$ telle que $M[u][v] = 1$ s'il existe une arête/un arc de $u$ vers $v$, et $0$ sinon.
- Pour un graphe **non dirigé**, $M$ est **symétrique** ($M[u][v] = M[v][u]$).
- **Mémoire :** $\Theta(n^2)$.
- **Tester si $(u, v) \in E$ :** $\Theta(1)$.
- **Parcourir tous les voisins de $u$ :** $\Theta(n)$ (il faut tester toute la ligne $u$).

## 2. Listes d'adjacence (dictionnaire)
C'est un [[cours/ics/fonctions-et-structures/listes-tuples-et-dictionnaires#dictionnaires-dict|dictionnaire]] `G` où chaque clé est un sommet `u` et `G[u]` est la liste de ses voisins (ou successeurs sortants) :
```python
G = {0: [1, 3], 1: [4], 2: [4, 5], 3: [1], 4: [3], 5: []}
```
*(Remarque : cette représentation n'est pas unique car l'ordre des voisins dans `G[u]` est quelconque.)*
- **Mémoire :** $\Theta(n + m)$ (très avantageux pour les graphes creux où $m \ll n^2$).
- **Tester si $(u, v) \in E$ :** $\mathcal{O}(\deg(u))$.
- **Parcourir tous les voisins de $u$ :** $\Theta(\deg(u))$ (parcours complet du graphe en $\Theta(n + m)$).

### Exemple : calcul des degrés
- **Par listes d'adjacence :** `len(G[u])` donne $\deg(u)$ (ou $\deg^+(u)$) en $\Theta(1)$, donc tous les degrés en **$\Theta(n)$** (ou $\Theta(n + m)$ pour les degrés entrants).
- **Par matrice d'adjacence :** sommer chaque ligne $u$ prend $\Theta(n)$ par sommet, donc **$\Theta(n^2)$** au total.
*(Voir [[cours/ics/algorithmique/complexite-asymptotique|complexité asymptotique]] pour les notations $\Theta$ et $\mathcal{O}$.)*
