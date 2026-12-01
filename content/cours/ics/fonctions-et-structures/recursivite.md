---
title: Récursivité
order: 3
---

# Principe de la récursivité

Une fonction est **récursive** lorsqu'elle s'appelle elle-même. C'est l'équivalent algorithmique du [[cours/analyse-1/suites-et-series/suites-et-recurrence#raisonnement-par-récurrence|raisonnement par récurrence]].

> [!definition] Structure d'une fonction récursive
> Toute fonction récursive correcte doit comporter :
> 1. **Un ou plusieurs cas de base** (conditions d'arrêt) qui renvoient directement un résultat sans appel récursif.
> 2. **Un ou plusieurs appels récursifs** sur un sous-problème strictement **plus petit** (qui se rapproche du cas de base).

```python
def factorielle(n):
    if n == 0:          # Cas de base
        return 1
    return n * factorielle(n - 1)   # Appel récursif
```

# Pile d'appels (*call stack*) et comparaison avec l'itératif

À chaque appel récursif, Python empile un nouveau contexte d'exécution (variables locales et adresse de retour) sur la **pile d'appels** (*call stack*). Les calculs en attente ne sont effectués qu'au moment où les appels retournent (dépilement).

> [!warning] Risques de la récursivité
> - **Absence de cas de base** (ou mauvais progrès vers le cas de base) $\implies$ récursion infinie et erreur `RecursionError` (dépassement de la taille maximale de la pile).
> - **Redondance des calculs :** une implémentation récursive naïve de la [[cours/analyse-1/suites-et-series/suites-et-recurrence|suite de Fibonacci]] (`fib(n-1) + fib(n-2)`) recalcule exponentiellement les mêmes termes, alors qu'une boucle itérative s'exécute en temps linéaire $\Theta(n)$.

> [!example] Exemples classiques en récursif
> - **Maximum d'une liste non vide :** $\max(L) = L[0]$ si `len(L) == 1`, sinon $\max(L[0], \text{max\_rec}(L[1:]))$.
> - **Inversion d'une chaîne `s` :** `""` si `len(s) <= 1`, sinon `reverse(s[1:]) + s[0]`.
