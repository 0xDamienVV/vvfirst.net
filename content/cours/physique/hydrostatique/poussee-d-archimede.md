---
title: Poussée d'Archimède et Flottaison
order: 2
---

# Principe d'Archimède

Un objet immergé (totalement ou partiellement) dans un fluide subit sur toute sa surface des forces de pression. Comme la pression augmente avec la profondeur, la pression exercée sur le bas de l'objet est supérieure à celle exercée sur le haut : la résultante de toutes ces forces de pression est dirigée **vers le haut**.

> [!definition] Poussée d'Archimède
> Tout corps plongé dans un fluide (liquide ou gaz) au repos subit une force verticale dirigée vers le haut, appelée **poussée d'Archimède** $\vec{F}_A$, dont la norme est égale au **poids du volume de fluide déplacé** :
> $$\vec{F}_A = -\rho_{\text{fluide}}\,V_{\text{immergé}}\,\vec{g}$$
> de norme :
> $$F_A = \rho_{\text{fluide}}\,V_{\text{immergé}}\,g$$

> [!warning] Deux méthodes équivalentes (ne jamais les additionner !)
> La poussée d'Archimède **est** la résultante des forces de pression du fluide sur l'objet. Pour un solide simple (ex. un radeau parallélépipédique ou un bouchon), on peut :
> - soit calculer directement les forces de pression dessus/dessous via la [[pression-et-loi-hydrostatique|loi de l'hydrostatique]],
> - soit utiliser directement la poussée d'Archimède $\vec{F}_A$,
> **mais jamais les deux à la fois !**

# Équilibre d'un corps flottant

Un corps homogène de masse $m$, de volume total $V$ et de masse volumique $\rho_{\text{objet}}$ flotte en équilibre à la surface d'un liquide de masse volumique $\rho_{\text{liquide}}$ (en négligeant la poussée d'Archimède de l'air) si son poids compense la poussée d'Archimède :
$$m g = F_A \quad \Longleftrightarrow \quad \rho_{\text{objet}} V g = \rho_{\text{liquide}} V_{\text{immergé}} g$$
D'où la fraction du volume immergé :
$$\frac{V_{\text{immergé}}}{V} = \frac{\rho_{\text{objet}}}{\rho_{\text{liquide}}}$$

Un corps flotte si et seulement si $\rho_{\text{objet}} < \rho_{\text{liquide}}$ (sinon il coule au fond, où le soutien du fond compense l'excès de poids).

> [!example] Glaçon qui fond dans un verre d'eau
> Un glaçon de masse $m$ flottant dans l'eau déplace un volume d'eau tel que $\rho_{\text{eau}} V_{\text{immergé}} g = mg \implies V_{\text{immergé}} = \frac{m}{\rho_{\text{eau}}}$.  
> En fondant, la glace se transforme en une masse $m$ d'eau liquide, qui occupe un volume $V_{\text{fondu}} = \frac{m}{\rho_{\text{eau}}} = V_{\text{immergé}}$.  
> Le niveau d'eau dans le verre **ne varie pas** !

# Action-réaction sur le fluide (pesées hydrostatiques)

Par la [[cours/physique/dynamique/lois-de-newton#troisième-loi--principe-daction-réaction|troisième loi de Newton]], si le fluide exerce la poussée $\vec{F}_A$ (vers le haut) sur un objet immergé, alors l'objet exerce sur le fluide une force $-\vec{F}_A$ (vers le bas) de même norme.

Ainsi, si l'on plonge une masse $m$ suspendue à un fil dans un récipient d'eau posé sur une balance, l'indication de la balance augmente exactement de $F_A = \rho_{\text{eau}} V_m g$.
