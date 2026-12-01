---
title: Fonctions et Portée
order: 1
---

# Définition d'une fonction

Une **fonction** regroupe un bloc d'instructions réutilisable, paramétré par des entrées et produisant éventuellement une valeur de retour :

```python
def aire_disque(rayon, pi=3.14159):
    """Calcule l'aire d'un disque de rayon donné."""
    return pi * rayon ** 2
```

- **Docstring (`"""..."""`) :** chaîne de documentation placée en première ligne du corps, accessible via `help(aire_disque)`.
- **Paramètres optionnels :** un paramètre avec valeur par défaut (ex. `pi=3.14159`) peut être omis lors de l'appel. Les paramètres obligatoires doivent toujours précéder les paramètres optionnels.
- **Arguments nommés (*keyword arguments*) :** lors de l'appel, on peut spécifier les noms des paramètres (`aire_disque(rayon=2, pi=3.14)`), ce qui permet aussi de changer l'ordre.

# `return` vs `print`

> [!warning] Ne pas confondre `return` et `print` !
> - **`return val`** termine immédiatement l'exécution de la fonction et **renvoie** `val` à l'appelant (qui peut la stocker dans une variable ou la réutiliser dans un calcul).
> - **`print(val)`** affiche `val` à l'écran mais **ne renvoie rien**.
> - Une fonction sans `return` (ou avec un `return` vide) renvoie implicitement **`None`**.

# Portée des variables (*scope*)

- Une variable définie à l'intérieur d'une fonction est **locale** : elle n'existe que pendant l'exécution de cette fonction et n'affecte pas les variables du même nom à l'extérieur.
- Une variable définie au niveau principal du programme est **globale** (accessible en lecture dans les fonctions, mais à éviter pour les modifications : privilégier les paramètres et `return`).

# Entrées / Sorties : `print()` et `input()`

- `print(a, b, sep=", ", end="\n")` : `sep` définit le séparateur entre les arguments (par défaut un espace `" "`) et `end` le caractère de fin (par défaut un retour à la ligne `"\n"`).
- `input("Message : ")` : met le programme en pause, affiche le message et renvoie la saisie utilisateur sous forme de **`str`**. Pour obtenir un nombre, il faut convertir explicitement avec `int(...)` ou `float(...)`.
