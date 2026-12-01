---
title: Boucles et Itérations
order: 2
---

# La boucle `for`

La boucle `for` permet de parcourir les éléments d'une séquence (`tuple`, `list`, `str`) ou d'un intervalle généré par `range` :

```python
for element in sequence:
    # instructions exécutées pour chaque élément
```

## La fonction `range`

- `range(n)` : génère les entiers de `0` à `n - 1` ($n$ valeurs).
- `range(a, b)` : génère les entiers de `a` inclus à `b` **exclu** (`[a, b[`).
- `range(a, b, pas)` : avance de `pas` à chaque itération (le pas peut être négatif pour compter à rebours, ex. `range(10, 0, -1)`).

**Exemple :** somme des entiers pairs de $0$ à $n$ inclus :
```python
s = 0
for i in range(0, n + 1, 2):
    s += i
```

# La boucle `while`

La boucle `while` répète un bloc d'instructions **tant qu'une condition reste vraie** :

```python
while condition:
    # instructions (doivent faire évoluer la condition !)
```

On l'utilise notamment lorsque le nombre d'itérations n'est pas connu à l'avance (ex. saisie utilisateur valide, division par soustractions successives, recherche dichotomique).

> [!warning] Boucle infinie
> Si la condition du `while` ne devient jamais `False`, le programme boucle indéfiniment. Il faut toujours s'assurer qu'une variable progresse vers la condition d'arrêt.

# Contrôle de boucle : `break` et `continue`

- **`break` :** interrompt immédiatement la boucle en cours et passe à l'instruction qui la suit.
- **`continue` :** saute la fin de l'itération courante et passe directement à l'itération suivante.

> [!example] Recherche d'un élément ou d'un diviseur
> Pour tester si un entier $n \ge 2$ est [[cours/algebre-lineaire/ensembles/ensembles-de-nombres#nombres-premiers|premier]], on cherche un diviseur $d$ entre $2$ et $\lfloor\sqrt{n}\rfloor$. Dès qu'on en trouve un (`n % d == 0`), on peut conclure que $n$ n'est pas premier et sortir immédiatement avec `break` (ou `return False` dans une fonction).
