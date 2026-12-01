---
title: Unités, Conversions et Méthode
order: 1
---

# Le Système International d'unités (SI)

En physique, toute grandeur mesurable s'exprime par un **nombre** accompagné d'une **unité**. Les calculs utilisent par défaut les unités du **Système International (SI)** :

| Grandeur | Unité SI | Symbole |
| :--- | :--- | :--- |
| Longueur | mètre | $\text{m}$ |
| Masse | kilogramme | $\text{kg}$ |
| Temps | seconde | $\text{s}$ |
| Force | newton | $\text{N} = \text{kg}\cdot\text{m}\cdot\text{s}^{-2}$ |
| Pression | pascal | $\text{Pa} = \text{N}\cdot\text{m}^{-2} = \text{kg}\cdot\text{m}^{-1}\cdot\text{s}^{-2}$ |
| Énergie / Travail | joule | $\text{J} = \text{N}\cdot\text{m} = \text{kg}\cdot\text{m}^2\cdot\text{s}^{-2}$ |
| Puissance | watt | $\text{W} = \text{J}\cdot\text{s}^{-1}$ |

## Préfixes décimaux usuels

| Préfixe | Symbole | Facteur | Préfixe | Symbole | Facteur |
| :--- | :--- | :--- | :--- | :--- | :--- |
| giga | $\text{G}$ | $10^9$ | déci | $\text{d}$ | $10^{-1}$ |
| méga | $\text{M}$ | $10^6$ | centi | $\text{c}$ | $10^{-2}$ |
| kilo | $\text{k}$ | $10^3$ | milli | $\text{m}$ | $10^{-3}$ |
| hecto | $\text{h}$ | $10^2$ | micro | $\mu$ | $10^{-6}$ |
| déca | $\text{da}$ | $10^1$ | nano | $\text{n}$ | $10^{-9}$ |

# Conversions d'unités

Pour convertir une unité composée ou élevée à une puissance (surface, volume, vitesse, masse volumique), on remplace chaque unité par son équivalent **avant** d'appliquer l'exposant.

> [!definition] Équivalences de volume et masse volumique à retenir
> - $1\,\ell = 1\,\text{dm}^3 = 10^{-3}\,\text{m}^3$ (donc $1\,\text{m}^3 = 10^3\,\ell$)
> - $1\,\text{cm}^3 = 10^{-3}\,\text{dm}^3 = 10^{-3}\,\ell = 1\,\text{m}\ell$
> - $1\,\text{m}\ell = 10^{-3}\,\ell = 10^{-3}\,\text{dm}^3 = 10^{-3}\,(10^2\,\text{mm})^3 = 10^3\,\text{mm}^3$
> - $1\,\text{g}\,\ell^{-1} = 10^{-3}\,\text{kg}\cdot(10^{-3}\,\text{m}^3)^{-1} = 1\,\text{kg}\,\text{m}^{-3}$
> - $1\,\text{m}\,\text{s}^{-1} = 3.6\,\text{km}\,\text{h}^{-1}$ (on divise par $3.6$ pour passer des $\text{km}\,\text{h}^{-1}$ aux $\text{m}\,\text{s}^{-1}$)

> [!example] Exemples de conversion
> - $1\,\text{m}^3 = (10\,\text{dm})^3 = 10^3\,\text{dm}^3 = 10^3\,\ell$
> - $1\,\text{cm} = 10^{-2}\,\text{m} = 10^{-5}\,\text{km}$
> - $10\,\mu\text{m} = 10 \cdot 10^{-6}\,\text{m} = 10^{-5}\,\text{m}$

# Méthode générale de résolution

Dans tout problème de physique, on procède systématiquement dans l'ordre suivant :

1. **Modéliser et schématiser :** faire un dessin soigné pour visualiser la situation et définir les notations.
2. **Écrire l'expression symbolique :** résoudre le problème algébriquement avec les lettres avant d'introduire des chiffres.
3. **Application numérique (AN) :** remplacer chaque symbole par sa valeur numérique **avec ses unités** (converties en SI).
4. **Simplifier les unités et vérifier la cohérence :** l'unité obtenue doit correspondre à la grandeur physique cherchée (analyse dimensionnelle).
5. **Vérifier l'ordre de grandeur :** contrôler si le résultat est physiquement réaliste.

> [!example] Vérification dimensionnelle : rayon de Schwarzschild
> Le rayon en dessous duquel la Terre deviendrait un trou noir vaut $r_S = \frac{2GM_T}{c^2}$, avec $G = 6.67 \cdot 10^{-11}\,\text{N}\,\text{m}^2\,\text{kg}^{-2}$, $M_T = 5.97 \cdot 10^{24}\,\text{kg}$ et $c = 3 \cdot 10^8\,\text{m}\,\text{s}^{-1}$.  
> En remplaçant $1\,\text{N} = 1\,\text{kg}\,\text{m}\,\text{s}^{-2}$ :
> $$\frac{[\text{N}\,\text{m}^2\,\text{kg}^{-2}]\cdot[\text{kg}]}{[\text{m}\,\text{s}^{-1}]^2} = \frac{\text{kg}\,\text{m}^3\,\text{s}^{-2}\,\text{kg}^{-1}}{\text{m}^2\,\text{s}^{-2}} = \text{m}$$
> On obtient bien des mètres : $r_S \approx 8.84 \cdot 10^{-3}\,\text{m} = 8.84\,\text{mm}$.
