---
title: Types, Variables et Conditions
order: 1
---

# Variables et types de base

Une **variable** associe un nom à une valeur en mémoire via l'opérateur d'affectation `=`.

| Type Python | Description | Exemples |
| :--- | :--- | :--- |
| `int` | Entier relatif ($\in \mathbb{Z}$) | `0`, `-42`, `1024` |
| `float` | Nombre à virgule flottante ($\approx \mathbb{R}$) | `3.14`, `-0.5`, `2.0` |
| `bool` | Booléen ([[cours/algebre-lineaire/verite/enonce|valeur de vérité]]) | `True`, `False` |
| `str` | Chaîne de caractères | `"bonjour"`, `'ICS'` |

## Opérations arithmétiques

- `+`, `-`, `*` : addition, soustraction, multiplication.
- `/` : **division réelle** (renvoie toujours un `float`, ex. `6 / 2 == 3.0`).
- `//` : **division euclidienne (entière)** — quotient entier (ex. `17 // 5 == 3`, `-7 // 2 == -4`).
- `%` : **modulo** — reste de la division euclidienne (ex. `17 % 5 == 2`).
- `**` : **puissance** (ex. `2 ** 3 == 8`).

> [!warning] Opérateur `=` vs `==`
> `=` est l'**affectation** (modifie la variable), tandis que `==` est le **test d'égalité** (renvoie un `bool`).

# Comparaisons et opérateurs logiques

- **Comparaisons :** `==`, `!=` (différent), `<`, `<=`, `>`, `>=`.
- **[[cours/algebre-lineaire/verite/operateurs-logiques|Opérateurs logiques]] :** `and` (conjonction $\land$), `or` (disjonction $\lor$), `not` (négation $\lnot$).

> [!example] Évaluation paresseuse (*short-circuit*)
> Dans `A and B`, si `A` est `False`, Python n'évalue pas `B`. Dans `A or B`, si `A` est `True`, Python n'évalue pas `B`. Cela permet d'écrire sans erreur `x != 0 and 10 / x > 2`.

# Structures conditionnelles (`if`, `elif`, `else`)

Python utilise l'**indentation** (4 espaces par convention) pour délimiter les blocs d'instructions :

```python
if condition_1:
    # exécuté si condition_1 est True
elif condition_2:
    # exécuté si condition_1 est False et condition_2 est True
else:
    # exécuté si toutes les conditions précédentes sont False
```

- `elif` et `else` sont optionnels.
- On peut **imbriquer** des `if` à l'intérieur d'autres blocs `if` / `else` pour raffiner des cas (ex. classification d'un nombre, calcul du maximum).
- Attention à l'ordre des `elif` : dès qu'une branche est vraie, les suivantes sont **ignorées**.
