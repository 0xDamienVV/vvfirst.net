---
title: Équations Linéaires et Critères de Bioche
order: 2
---

# Équations linéaires : $a\cos(x) + b\sin(x) = c$

Soient $a, b, c \in \mathbb{R}$ avec $(a, b) \neq (0, 0)$. Géométriquement, résoudre $a\cos(x) + b\sin(x) = c$ revient à chercher l'intersection de la [[cours/geometrie-analytique/droites-en-coordonnees/equations-cartesiennes-et-parametriques|droite]] d'équation $aX + bY = c$ avec le cercle unité $X^2 + Y^2 = 1$.

## Méthode de résolution par normalisation

1. **Calculer la [[cours/geometrie-analytique/vecteurs/definition-et-operations|norme]]** du vecteur $(a, b)$ : $R = \sqrt{a^2 + b^2}$.
2. **Normaliser l'équation** en divisant par $R$ :
   $$\frac{a}{\sqrt{a^2 + b^2}}\cos(x) + \frac{b}{\sqrt{a^2 + b^2}}\sin(x) = \frac{c}{\sqrt{a^2 + b^2}}$$
3. **Tester l'existence de solutions :** si $\frac{c}{\sqrt{a^2 + b^2}} \notin [-1, 1]$ (c'est-à-dire $|c| > \sqrt{a^2 + b^2}$), il n'y a **aucune solution** ($S = \emptyset$).
4. **Reconnaître un angle $\alpha$ :** comme $\left(\frac{a}{R}\right)^2 + \left(\frac{b}{R}\right)^2 = 1$, le point $\left(\frac{a}{R}, \frac{b}{R}\right)$ est sur le cercle trigonométrique :
   - *Variante cosinus :* choisir $\alpha$ tel que $\cos(\alpha) = \frac{a}{R}$ et $\sin(\alpha) = \frac{b}{R}$. L'équation devient :
     $$\cos(\alpha)\cos(x) + \sin(\alpha)\sin(x) = \cos(\alpha - x) = \frac{c}{R}$$
   - *Variante sinus :* choisir $\alpha$ tel que $\sin(\alpha) = \frac{a}{R}$ et $\cos(\alpha) = \frac{b}{R}$. L'équation devient :
     $$\sin(\alpha)\cos(x) + \cos(\alpha)\sin(x) = \sin(\alpha + x) = \frac{c}{R}$$
5. **Résoudre** comme une [[equations-et-inequations-fondamentales|équation fondamentale]].

> [!example] Exemple
> Résoudre $\cos(x) + \sqrt{3}\sin(x) = 1$ :  
> On calcule $\sqrt{1^2 + (\sqrt{3})^2} = 2$. En divisant par $2$ :
> $$\frac{1}{2}\cos(x) + \frac{\sqrt{3}}{2}\sin(x) = \frac{1}{2} \iff \cos\left(\frac{\pi}{3} - x\right) = \frac{1}{2} = \cos\left(\frac{\pi}{3}\right)$$
> D'où $\frac{\pi}{3} - x = \pm \frac{\pi}{3} + 2k\pi$, soit $x = 2k\pi$ ou $x = \frac{2\pi}{3} + 2k\pi$ ($k \in \mathbb{Z}$).

La même méthode s'applique aux **inéquations linéaires** (ex. $\sin(2x) + \cos(2x) \ge 1 \iff \cos\left(2x - \frac{\pi}{4}\right) \ge \frac{\sqrt{2}}{2}$).

# Équations rationnelles et critères de Bioche

Lorsqu'une équation mêle $\sin(x)$, $\cos(x)$, $\tan(x)$ (éventuellement au carré ou en quotient), un mauvais [[cours/analyse-1/algebre-reelle-et-equations/racines-et-irrationnelles|changement de variable]] peut faire apparaître des racines carrées pénibles. Les **critères (ou règles) de Bioche** indiquent quel changement de variable rationnel choisir.

On note $E(x)$ l'équation écrite sous la forme $f(x) = 0$ (après détermination du domaine $D_{\text{def}}$).

> [!definition] Les trois tests de Bioche
> 1. **Test en $-x$ :** si l'équation est invariante lorsqu'on remplace $x$ par $-x$, on pose **$z = \cos(x)$**.
> 2. **Test en $\pi - x$ :** si l'équation est invariante lorsqu'on remplace $x$ par $\pi - x$, on pose **$z = \sin(x)$**.
> 3. **Test en $\pi + x$ :** si l'équation est invariante lorsqu'on remplace $x$ par $\pi + x$, on pose **$z = \tan(x)$**.

## Cas particuliers et précautions

- **Si les 3 tests sont positifs :** il est souvent encore plus rapide de poser **$z = \cos(2x)$** (ou $\sin^2 x$, $\cos^2 x$).
- **Si aucun des 3 tests ne fonctionne :** on utilise le changement de variable universel **$t = \tan\left(\frac{x}{2}\right)$** (voir [[cours/analyse-2/trigonometrie-et-formules/formules-trigonometriques#paramétrage-rationnel-en-t--tanleftfracx2right|paramétrage rationnel]]).

> [!warning] Valeurs interdites du changement de variable !
> - Si on pose **$z = \tan(x)$**, ce changement n'est pas défini en $x = \frac{\pi}{2} + k\pi$ ($k \in \mathbb{Z}$). Il faut donc **tester manuellement** si $\frac{\pi}{2} + k\pi$ est solution de l'équation initiale (si elle appartient à $D_{\text{def}}$).
> - Si on pose **$t = \tan\left(\frac{x}{2}\right)$**, il faut **tester manuellement** $x = \pi + 2k\pi$ ($k \in \mathbb{Z}$).
> - De plus, lorsqu'on remplace $\sin(x)$ par $\pm\sqrt{1 - z^2}$ (avec $z = \cos x$), il faut veiller au signe ou vérifier les solutions obtenues dans l'équation de départ.

> [!example] Exemple (Test en $\pi + x$)
> Résoudre $\cot(x) + 2\sin^2(x) - 2 = 0$ sur $D_{\text{def}} = \mathbb{R} \setminus \{k\pi,\ k \in \mathbb{Z}\}$ :
> 1. **Test de Bioche :** en remplaçant $x$ par $\pi + x$, $\cot(\pi + x) = \cot(x)$ et $\sin^2(\pi + x) = (-\sin x)^2 = \sin^2(x)$ : l'équation est **invariante**. On pose $z = \tan(x)$.
> 2. **Test des valeurs exclues :** pour $x = \frac{\pi}{2} + k\pi$, $\cot\left(\frac{\pi}{2}\right) + 2\sin^2\left(\frac{\pi}{2}\right) - 2 = 0 + 2 - 2 = 0$. Donc $\frac{\pi}{2} + k\pi$ **est solution**.
> 3. **Réécriture avec $z = \tan(x)$ :** $\cot(x) = \frac{1}{z}$ et $\sin^2(x) = \frac{z^2}{1 + z^2}$ :
>    $$\frac{1}{z} + \frac{2z^2}{1 + z^2} - 2 = 0 \iff \frac{1 + z^2 + 2z^3 - 2z - 2z^3}{z(1 + z^2)} = 0 \iff z^2 - 2z + 1 = 0 \iff (z - 1)^2 = 0 \iff z = 1$$
>    Ainsi $\tan(x) = 1 \iff x = \frac{\pi}{4} + k\pi$.
> 4. **Conclusion :** $S = \left\{\frac{\pi}{2} + k\pi,\ \frac{\pi}{4} + k\pi \;\middle|\; k \in \mathbb{Z}\right\}$.
