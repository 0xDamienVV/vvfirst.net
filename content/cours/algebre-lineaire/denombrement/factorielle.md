---
title: Factorielle
order: 1
---

> [!definition] Définition
> Soit $n \in \mathbb{N}$. Si $n \geq 1$, on appelle **factorielle de $n$** (ou « $n$ factorielle ») et on note $n!$ le produit des entiers de $1$ à $n$ :
> $$n! = n \cdot (n-1) \cdot (n-2) \cdots 2 \cdot 1$$
> Par convention, on pose :
> $$0! = 1$$

### Exemples
- $1! = 1$
- $2! = 2 \cdot 1 = 2$
- $3! = 3 \cdot 2 \cdot 1 = 6$
- $4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$
- $5! = 5 \cdot 4! = 120$
- $6! = 6 \cdot 5! = 720$
- $7! = 7 \cdot 6! = 5040$

> [!tip] Propriété de récurrence
> Pour tout entier $n \geq 1$, on a $n! = n \cdot (n-1)!$.  
> Cette relation permet notamment de simplifier des quotients de factorielles sans tout calculer :
> $$\frac{7!}{5!} = \frac{7 \cdot 6 \cdot 5!}{5!} = 7 \cdot 6 = 42$$
