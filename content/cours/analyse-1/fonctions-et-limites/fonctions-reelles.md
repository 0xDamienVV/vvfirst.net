---
title: Fonctions Réelles
order: 1
---

> [!definition] Définition
> Une **fonction réelle à variable réelle** est une relation $f : A \subseteq \mathbb{R} \to \mathbb{R}$ qui associe à tout $x \in A$ **au plus une** image $y = f(x) \in \mathbb{R}$.
> - **Domaine de définition :** $D_f = \{x \in A \mid \exists y \in \mathbb{R} \text{ tel que } y = f(x)\}$.
> - **Image :** $\operatorname{Im}(f) = \{y \in \mathbb{R} \mid \exists x \in D_f \text{ avec } y = f(x)\}$ (voir [[cours/algebre-lineaire/applications/image-directe-et-reciproque|image directe]]).
> - **Graphe de $f$ :** $G_f = \{(x, y) \in \mathbb{R}^2 \mid x \in D_f \text{ et } y = f(x)\}$.

### Exemples classiques
- $f(x) = x^2$ : $D_f = \mathbb{R}$, $\operatorname{Im}(f) = \mathbb{R}_+$.
- $f(x) = \frac{1}{x}$ : $D_f = \mathbb{R}^*$, $\operatorname{Im}(f) = \mathbb{R}^*$.
- **Fonction partie entière** $E : \mathbb{R} \to \mathbb{R}$ : $E(x)$ (ou $\lfloor x \rfloor$) est le plus grand entier inférieur ou égal à $x$. Elle vérifie toujours :
  $$\forall x \in \mathbb{R}, \quad x - 1 < E(x) \leq x$$

# Propriétés des fonctions

## Parité et imparité
Soit $f$ telle que $D_f$ est **symétrique par rapport à $0$** ($\forall x \in D_f,\ -x \in D_f$) :
- $f$ est **paire** si $\forall x \in D_f,\ f(-x) = f(x)$ *(graphe symétrique par rapport à l'axe $Oy$, ex. $x^2$, $\cos x$)*.
- $f$ est **impaire** si $\forall x \in D_f,\ f(-x) = -f(x)$ *(graphe symétrique par rapport à l'origine, ex. $x^3$, $\sin x$)*.

## Périodicité
Soit $T \in \mathbb{R}^*$. On dit que $f$ est **$T$-périodique** si $\forall x \in D_f$, $x + T \in D_f$ et $f(x + T) = f(x)$.  
Le plus petit $T > 0$ vérifiant cette propriété est appelé la **période fondamentale** de $f$.  
*(Exemple : $f(x) = \sin(x)\cos(x) = \frac{1}{2}\sin(2x)$ est de période fondamentale $\pi$).*

## Monotonie, majoration et minoration
Soit $A \subseteq D_f$ :
- $f$ est **croissante** (resp. **strictement croissante**) sur $A$ si $\forall x_1, x_2 \in A,\ x_1 < x_2 \implies f(x_1) \leq f(x_2)$ (resp. $f(x_1) < f(x_2)$).
- $f$ est **décroissante** (resp. **strictement décroissante**) sur $A$ si $\forall x_1, x_2 \in A,\ x_1 < x_2 \implies f(x_1) \geq f(x_2)$ (resp. $f(x_1) > f(x_2)$).
- $f$ est **monotone** (resp. **strictement monotone**) sur $A$ si elle est soit croissante soit décroissante (resp. strictement) sur $A$.

> [!tip] Lien avec l'injectivité
> Si $f$ est **strictement monotone** sur $A$, alors $f$ est **[[cours/algebre-lineaire/applications/injectivite-surjectivite-bijectivite#injectivité|injective]]** sur $A$.

- $f$ est **majorée** sur $A$ si $\exists M \in \mathbb{R},\ \forall x \in A,\ f(x) \leq M$ ; **minorée** si $\exists m \in \mathbb{R},\ \forall x \in A,\ f(x) \geq m$ ; **bornée** si elle est à la fois majorée et minorée ($\exists B \geq 0,\ \forall x \in A,\ |f(x)| \leq B$).

# [[cours/algebre-lineaire/applications/composition|Composition]] et transformations de graphes
- $x \mapsto f(x) + a$ ($a > 0$) : **translation verticale** de $+a$ vers le haut.
- $x \mapsto f(x + a)$ ($a > 0$) : **translation horizontale** de $a$ vers la **gauche** (et vers la droite pour $f(x - a)$).
- $x \mapsto |f(x)|$ : les parties où $f(x) < 0$ sont symétrisées par rapport à l'axe $Ox$.
