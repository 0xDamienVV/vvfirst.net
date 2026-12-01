---
title: Racines et Équations Irrationnelles
order: 3
---

# Racines $n$-ièmes

> [!definition] Définition
> Soit $n \in \mathbb{N}^*$. On dit que $a$ est la **racine $n$-ième** de $x$, notée $a = \sqrt[n]{x}$, si :
> 1. $a^n = x$ ;
> 2. $\operatorname{sgn}(a) = \operatorname{sgn}(x)$ (ou $a = x = 0$).

- Si $n$ est **pair**, $\sqrt[n]{x}$ est définie pour $x \geq 0$ et $\sqrt[n]{x} \geq 0$.
- Si $n$ est **impair**, $\sqrt[n]{x}$ est définie pour tout $x \in \mathbb{R}$.

> [!warning] Piège classique
> Pour tout $x \in \mathbb{R}$ :
> $$\sqrt[n]{x^n} = \begin{cases} |x| & \text{si } n \text{ est pair} \\ x & \text{si } n \text{ est impair} \end{cases}$$
> En particulier, $\sqrt{x^2} = |x| \neq x$ en général (voir [[valeurs-absolues|valeurs absolues]]).

## Règles de calcul sur les puissances et racines
Pour $n, m \in \mathbb{N}^*$ et $a, b \geq 0$ :
- $(ab)^n = a^n b^n$ et $a^n a^m = a^{n+m}$
- $\big(\sqrt[n]{a}\big)^n = a$, $\sqrt[n]{a^m} = \big(\sqrt[n]{a}\big)^m = a^{\frac{m}{n}}$, et $\frac{1}{\sqrt[n]{a^m}} = a^{-\frac{m}{n}}$ ($a > 0$)
- $\sqrt[n]{ab} = \sqrt[n]{a}\sqrt[n]{b}$ et $\sqrt[m]{\sqrt[n]{a}} = \sqrt[mn]{a}$

> [!tip] Rationaliser un dénominateur
> Pour supprimer les racines au dénominateur, on multiplie numérateur et dénominateur par l'expression conjuguée :
> - Pour $\sqrt{a} - \sqrt{b}$, on utilise $(\sqrt{a} - \sqrt{b})(\sqrt{a} + \sqrt{b}) = a - b$.
> - Pour $\sqrt[3]{a} - \sqrt[3]{b}$, on utilise $(\sqrt[3]{a} - \sqrt[3]{b})(\sqrt[3]{a^2} + \sqrt[3]{ab} + \sqrt[3]{b^2}) = a - b$.

# Équations irrationnelles : $\sqrt{f(x)} = g(x)$

L'élévation au carré n'est une équivalence que lorsque les deux membres ont le **même signe** (ou sont nuls). Comme $\sqrt{f(x)} \geq 0$, il faut imposer $g(x) \geq 0$ :
$$\forall x \in D_{\text{def}} = \{x \in \mathbb{R} \mid f(x) \geq 0\}, \quad \sqrt{f(x)} = g(x) \Longleftrightarrow g(x) \geq 0 \text{ et } f(x) = g^2(x)$$

### Exemple : $\sqrt{x^2 - 3x + 6} = 4x - 6$
1. $D_{\text{def}} = \mathbb{R}$ car $\Delta = 9 - 24 < 0$ et $a = 1 > 0$ (voir [[trinomes-du-second-degre|trinômes]]).
2. $D_{\text{pos}} = \{x \in \mathbb{R} \mid 4x - 6 \geq 0\} = \left[\frac{3}{2}, +\infty\right[$.
3. Élévation au carré : $x^2 - 3x + 6 = 16x^2 - 48x + 36 \Longleftrightarrow 15x^2 - 45x + 30 = 0 \Longleftrightarrow (x - 1)(x - 2) = 0$.
4. En intersectant avec $D_{\text{pos}}$, seul $x = 2$ convient : $S = \{2\}$.

# Inéquations irrationnelles

Sur $D_{\text{def}} = \{x \in \mathbb{R} \mid f(x) \geq 0\}$ :

1. **Sens $\leq$ :**
   $$\sqrt{f(x)} \leq g(x) \Longleftrightarrow g(x) \geq 0 \text{ et } f(x) \leq g^2(x)$$

2. **Sens $\geq$ (disjonction de cas) :**  
   Si $g(x) < 0$, l'inégalité $\sqrt{f(x)} \geq g(x)$ est automatiquement vraie (car $\sqrt{f(x)} \geq 0 > g(x)$) :
   $$\sqrt{f(x)} \geq g(x) \Longleftrightarrow \begin{cases} g(x) < 0 \\ \text{ou} \\ g(x) \geq 0 \text{ et } f(x) \geq g^2(x) \end{cases}$$
