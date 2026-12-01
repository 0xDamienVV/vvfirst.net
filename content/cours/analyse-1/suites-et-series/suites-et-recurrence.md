---
title: Suites et Raisonnement par Récurrence
order: 1
---

> [!definition] Définition
> Une **suite réelle** est une [[cours/algebre-lineaire/applications/definition-application|application]] $S : \mathbb{N}^* \to \mathbb{R}$ (ou $\mathbb{N} \to \mathbb{R}$), notée $(S_n)_{n \in \mathbb{N}^*}$ ou $(a_n)$.

### Exemples
- Suite des nombres pairs : $0, 2, 4, 6, \dots, 2n$.
- Suite des nombres premiers : $2, 3, 5, 7, 11, 13, \dots$
- Suite des sommes des $n$ premiers entiers : $1, 3, 6, 10, 15, \dots$, donnée par $S_n = \sum_{k=1}^n k = \frac{n(n+1)}{2}$.

# Raisonnement par récurrence

Pour démontrer qu'une propriété $P(n)$ est vraie pour tout $n \geq n_0$ (par exemple $n_0 = 1$) :
1. **Initialisation :** montrer que $P(n_0)$ est vraie.
2. **Hérédité :** montrer que pour tout $n \geq n_0$, $P(n) \implies P(n+1)$ *(on suppose $P(n)$ vraie et on en déduit $P(n+1)$)*.
3. **Conclusion :** $P(n)$ est vraie pour tout $n \geq n_0$.

### Exemple 1 : Somme des entiers
Montrons par récurrence que $S_n = \frac{n(n+1)}{2}$ pour tout $n \in \mathbb{N}^*$ :
- **Initialisation :** pour $n = 1$, $S_1 = 1 = \frac{1(1+1)}{2}$.
- **Hérédité :** supposons $S_n = \frac{n(n+1)}{2}$. Alors :
  $$S_{n+1} = S_n + (n+1) = \frac{n(n+1)}{2} + (n+1) = \frac{(n+1)(n+2)}{2}$$
- **Conclusion :** la formule est vraie pour tout $n \in \mathbb{N}^*$.

### Exemple 2 : Suite de Fibonacci et formule de Binet (récurrence double)
La suite de Fibonacci est définie par $F_0 = 0$, $F_1 = 1$ et $F_{n+1} = F_n + F_{n-1}$.  
En posant $\Phi_+ = \frac{1+\sqrt{5}}{2}$ et $\Phi_- = \frac{1-\sqrt{5}}{2}$ (les racines de $x^2 - x - 1 = 0$, qui vérifient donc $\Phi_\pm + 1 = \Phi_\pm^2$), on montre par récurrence à deux pas que :
$$F_n = \frac{1}{\sqrt{5}}\left(\Phi_+^n - \Phi_-^n\right)$$
1. **Initialisation :** $F_0 = \frac{1}{\sqrt{5}}(1 - 1) = 0$ et $F_1 = \frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2} - \frac{1-\sqrt{5}}{2}\right) = 1$.
2. **Hérédité :** si la formule est vraie aux rangs $n-1$ et $n$, alors :
   $$F_{n+1} = F_n + F_{n-1} = \frac{1}{\sqrt{5}}\Big(\Phi_+^{n-1}(\Phi_+ + 1) - \Phi_-^{n-1}(\Phi_- + 1)\Big) = \frac{1}{\sqrt{5}}\left(\Phi_+^{n+1} - \Phi_-^{n+1}\right)$$

> [!example] Irrationalité de $\sqrt{2}$ (preuve par l'absurde)
> Montrons que $\forall r \in \mathbb{Q},\ r^2 \neq 2$.  
> Supposons par l'absurde qu'il existe $r \in \mathbb{Q}$ tel que $r^2 = 2$. On peut choisir $r > 0$ et l'écrire $r = \frac{n}{m}$ avec $n, m \in \mathbb{N}^*$.  
> En décomposant $n$ et $m$ en facteurs premiers ($n = p_1 \cdots p_\ell$, $m = q_1 \cdots q_k$), l'égalité $n^2 = 2m^2$ donne :
> $$p_1^2 p_2^2 \cdots p_\ell^2 = 2\, q_1^2 q_2^2 \cdots q_k^2$$
> Dans la décomposition en facteurs premiers du membre de gauche, le facteur $2$ apparaît un nombre **pair** de fois, alors qu'à droite il apparaît un nombre **impair** de fois : c'est une contradiction par unicité de la factorisation en nombres premiers.
