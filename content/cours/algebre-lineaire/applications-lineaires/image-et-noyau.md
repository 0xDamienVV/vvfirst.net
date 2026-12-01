---
title: Image et Noyau
order: 2
---

> [!definition] Définition
> Soit $f : \mathbb{R}^2 \to \mathbb{R}^2$ une [[definition-et-caracterisation|application linéaire]].
> - L'**image** de $f$ est l'[[cours/algebre-lineaire/applications/image-directe-et-reciproque#image-directe|image directe]] de $\mathbb{R}^2$ par $f$ :
>   $$\operatorname{Im}(f) = f(\mathbb{R}^2) = \{f(x, y) \mid (x, y) \in \mathbb{R}^2\}$$
> - Le **noyau** de $f$ (noté $\ker(f)$, de l'anglais *kernel*) est l'[[cours/algebre-lineaire/applications/image-directe-et-reciproque#image-réciproque|image réciproque]] du vecteur nul :
>   $$\ker(f) = f^{-1}(\{(0, 0)\}) = \{(x, y) \in \mathbb{R}^2 \mid f(x, y) = (0, 0)\}$$

$\operatorname{Im}(f)$ et $\ker(f)$ sont toujours des [[cours/algebre-lineaire/espaces-vectoriels/structure-et-sous-espaces#classification-des-sous-espaces-vectoriels-de-mathbbr2|sous-espaces vectoriels]] de $\mathbb{R}^2$.

### Exemples

1. **Cas $\operatorname{rg}(A) = 1$ :** Soit $f : \mathbb{R}^2 \to \mathbb{R}^2, \ (x, y) \mapsto (3x - 3y,\ x - y)$.  
   Sa matrice en $\mathcal{B}_{\text{can}}$ est $A = \begin{pmatrix} 3 & -3 \\ 1 & -1 \end{pmatrix} = \begin{pmatrix} 3 \\ 1 \end{pmatrix} \begin{pmatrix} 1 & -1 \end{pmatrix}$, qui est de rang $1$.
   - Pour tout $(x, y) \in \mathbb{R}^2$, $f(x, y) = (x - y)(3, 1)$, donc :
     $$\operatorname{Im}(f) = \operatorname{Vect}\big((3, 1)\big)$$
   - Pour $(a, b) \in \mathbb{R}^2$, résolvons $f(x, y) = (a, b)$ :
     $$\begin{cases} 3x - 3y = a \\ x - y = b \end{cases} \Longleftrightarrow \begin{cases} 3b = a \\ x - y = b \end{cases}$$
     Ainsi :
     $$f^{-1}(\{(a, b)\}) = \begin{cases} \varnothing & \text{si } a \neq 3b \\ \{(x, y) \in \mathbb{R}^2 \mid y = x - b\} & \text{si } a = 3b \end{cases}$$
     En particulier, pour $(a, b) = (0, 0)$ :
     $$\ker(f) = \{(x, y) \in \mathbb{R}^2 \mid y = x\} = \operatorname{Vect}\big((1, 1)\big)$$

2. **Cas $\operatorname{rg}(A) = 2$ :** Soit $f : \mathbb{R}^2 \to \mathbb{R}^2, \ (x, y) \mapsto (2x - y,\ x + y)$.  
   Sa matrice est $A = \begin{pmatrix} 2 & -1 \\ 1 & 1 \end{pmatrix}$ avec $\det(A) = 3 \neq 0$, donc $\operatorname{rg}(A) = 2$ ($A$ est inversible).  
   Pour tout $(a, b) \in \mathbb{R}^2$ :
   $$f(x, y) = (a, b) \Longleftrightarrow A \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} a \\ b \end{pmatrix} \Longleftrightarrow \begin{pmatrix} x \\ y \end{pmatrix} = A^{-1} \begin{pmatrix} a \\ b \end{pmatrix} = \frac{1}{3} \begin{pmatrix} 1 & 1 \\ -1 & 2 \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = \frac{1}{3} \begin{pmatrix} a + b \\ -a + 2b \end{pmatrix}$$
   Donc :
   - $f^{-1}(\{(a, b)\}) = \left\{\left(\frac{a+b}{3},\ \frac{-a+2b}{3}\right)\right\}$ *(bijective !)*
   - $\ker(f) = \{(0, 0)\}$
   - $\operatorname{Im}(f) = \mathbb{R}^2$

# Étude générale selon le rang de $A$

Soit $f : \mathbb{R}^2 \to \mathbb{R}^2$ linéaire de matrice $A$ en $\mathcal{B}_{\text{can}}$. Trois cas se présentent selon le [[cours/algebre-lineaire/matrices/rang-et-systemes-lineaires|rang]] de $A$ :

- **Si $\operatorname{rg}(A) = 0$** ($A = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$, i.e. $f(x, y) = (0, 0)$) :
  - $\operatorname{Im}(f) = \{(0, 0)\}$ *(dimension $0$)*
  - $\ker(f) = \mathbb{R}^2$ *(dimension $2$)*

- **Si $\operatorname{rg}(A) = 1$** ($A$ se décompose en $A = \begin{pmatrix} \lambda \\ \mu \end{pmatrix} \begin{pmatrix} \gamma & \sigma \end{pmatrix}$) :  
  Alors $[f(x, y)]_{\mathcal{B}_{\text{can}}} = \begin{pmatrix} \lambda \\ \mu \end{pmatrix} \begin{pmatrix} \gamma & \sigma \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = (\gamma x + \sigma y) \begin{pmatrix} \lambda \\ \mu \end{pmatrix}$, d'où :
  - $\operatorname{Im}(f) = \operatorname{Vect}\big((\lambda, \mu)\big)$ *(droite vectorielle, dimension $1$)*
  - $\ker(f) = \{(x, y) \in \mathbb{R}^2 \mid \gamma x + \sigma y = 0\}$ *(droite vectorielle, dimension $1$)*
  - Pour tout $(a, b) \in \mathbb{R}^2$ :
    $$f^{-1}(\{(a, b)\}) = \begin{cases} \varnothing & \text{si } (a, b) \notin \operatorname{Vect}((\lambda, \mu)) \\ \{(x, y) \in \mathbb{R}^2 \mid \gamma x + \sigma y = t\} & \text{si } (a, b) = t(\lambda, \mu) \text{ pour un } t \in \mathbb{R} \end{cases}$$

- **Si $\operatorname{rg}(A) = 2$** ($\det(A) \neq 0$, $A$ inversible) :
  - $\operatorname{Im}(f) = \mathbb{R}^2$ *(dimension $2$)*
  - $\ker(f) = \{(0, 0)\}$ *(dimension $0$)*
  - $f$ est [[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#bijectivité|bijective]] et l'unique antécédent de $(a, b)$ est donné par $\big[f^{-1}(\{(a, b)\})\big]_{\mathcal{B}_{\text{can}}} = A^{-1} \begin{pmatrix} a \\ b \end{pmatrix}$.

> [!tip] Théorème du rang (en dimension $2$)
> Dans tous les cas, on observe que :
> $$\dim(\operatorname{Im}(f)) + \dim(\ker(f)) = 2$$
