# A3 bis — Trame d'arborescence à trois niveaux, et grille de relecture du Lo-Fi

**Cours P2 « Conception applicative et maquettes » · Jour 1 · Module M03 — Zoning, arborescence et
wireframes basse fidélité**

**Atelier A3 bis — durée : 35 minutes, par sous-groupe, en deux temps : arborescence 15 minutes, puis
Lo-Fi 20 minutes.**

Sous-groupe : _______________________________________________

**Les deux livrables :**

1. l'**arborescence des trois rôles** — une seule arborescence, à trois niveaux, celle que les parcours
   des trois rôles partagent ;
2. le **Lo-Fi annoté** de l'écran pivot du parcours traité en A3, relu avec la grille du § 7.

**À quoi sert cette trame.** Elle outille la mise en commun : les zonings produits en A3 sont comparés,
leur comparaison devient une arborescence, et l'écran pivot passe au premier niveau de fidélité. C'est
le moment où les trois points de vue sur les mêmes données se rejoignent — chacun a regardé son rôle,
le sous-groupe regarde l'ensemble.

**Ce que cette trame n'est pas.** Elle ne contient **ni arborescence d'exemple, ni écran rempli, ni
maquette-modèle**. Elle ne dit pas **combien** d'écrans produire : le nombre n'est pas un attendu, et il
n'y a pas de quota à remplir. Elle ne dit pas non plus **comment** dessiner — arborescence et écran se
dessinent dans draw.io, l'outil de la séance. Elle fixe **ce que l'arborescence et le Lo-Fi doivent
tenir** pour être recevables.

---

**Temps 1 — l'arborescence des trois rôles (15 minutes).**

## 1. La mise en commun des zonings

Les cadres produits en A3 sont affichés côte à côte. On n'y cherche pas le plus beau : on y cherche ce
qui se répète et ce qui s'oppose.

| Ce qu'on compare | Ce qu'on note |
|---|---|
| Les zones présentes chez les trois rôles |  |
| Les zones présentes chez un seul rôle |  |
| Les écrans pivots qui se ressemblent |  |
| Ce qu'un rôle peut atteindre et qu'un autre ne peut pas |  |

Ce que la comparaison fait apparaître est la matière de l'arborescence : une branche commune aux trois
rôles, des branches propres à un rôle, et des fonctions qui ne se mélangent pas.

## 2. Le cadre de l'arborescence — à construire

Rien n'est pré-rempli. Les niveaux sont numérotés, les branches et leurs intitulés sont à vous.

```
[ entrée du rôle — la première page ouverte après la connexion ]

│
├── niveau 1 : _____________________________________________
│   │
│   ├── niveau 2 : _________________________________________
│   │   │
│   │   ├── niveau 3 : _____________________________________  → écran …
│   │   └── niveau 3 : _____________________________________  → écran …
│   │
│   └── niveau 2 : _________________________________________
│       │
│       └── niveau 3 : _____________________________________  → écran …
│
├── niveau 1 : _____________________________________________
│   └── … autant de niveaux 2 et de niveaux 3 que votre arborescence en demande
│
└── … autant de branches de niveau 1 que les parcours des trois rôles en exigent
```

Le squelette ne fixe que les **niveaux**. Le nombre de branches, leur ordre, leurs intitulés et ce que
chacune contient sont votre production — et c'est elle qui sera regardée au § 5.

## 3. La table de l'arborescence

Une ligne par écran atteignable, quel que soit son rôle. Le tableau se prolonge autant que votre
arborescence en demande — c'est le nombre d'écrans qui décide, pas la trame.

| Niveau 1 | Niveau 2 | Niveau 3 | Écran atteint, avec son n° de ligne de traçabilité | Rôle(s) qui l'atteignent | Clics depuis l'entrée du rôle |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

## 4. Les règles à respecter, et comment on les vérifie

### 4.1 Trois niveaux de profondeur

**Ce que la règle oblige** : l'arborescence s'arrête au troisième niveau. Un écran qui demanderait un
quatrième niveau n'est pas une exception à inscrire : c'est un écran mal placé, ou une branche qui
manque au-dessus.

**Comment on la vérifie** : comptez la profondeur de chaque branche sur le cadre du § 2. Une branche à
quatre niveaux se reprend, elle ne se justifie pas.

### 4.2 Trois clics maximum

**Ce que la règle oblige** : tout écran d'un parcours s'atteint en trois clics au plus depuis l'entrée
du rôle — la première page ouverte après la connexion. Le décompte se fait sur le **chemin**, pas sur
l'écran : un écran « simple » posé au fond d'une branche reste un écran à quatre clics.

**Comment on la vérifie** : la dernière colonne du § 3 est remplie pour chaque ligne. Toute valeur
au-dessus de trois désigne un écran à repositionner ou une branche à ouvrir plus haut.

### 4.3 Sections d'administration séparées

**Ce que la règle oblige** : la tenue des comptes, des droits et la consultation du journal ne partagent
pas une branche avec les gestes d'atelier. La séparation se voit dans l'arborescence du premier coup
d'œil, et s'explique en une phrase.

**Comment on la vérifie** : suivez le parcours d'un rôle d'atelier dans votre arborescence. S'il traverse
une branche d'administration pour atteindre son écran pivot, la séparation n'est pas faite.

Ce que vous retenez comme séparation, en une phrase :

________________________________________________________________________________

### 4.4 Intitulés compréhensibles par un non-technicien

**Ce que la règle oblige** : chaque nœud porte le mot du métier, celui que l'opérateur emploie déjà, et
non le nom d'une table, d'un code ou d'une abréviation qu'il faudrait expliquer. Un intitulé exact mais
illisible pour l'atelier est un intitulé à réécrire.

**Comment on la vérifie** : faites lire votre arborescence, sans commentaire, par un autre sous-groupe.
S'il ne peut pas dire ce qu'il trouverait derrière chaque branche, l'intitulé est en cause, pas le
lecteur.

### 4.5 Continuité avec l'interface en place

**Ce que la règle oblige** : l'application en place a des repères que les rôles connaissent — des
libellés métier, un ordre d'enchaînement, des gestes installés. Ce qui est conservé se nomme et se
justifie ; ce qui change se nomme et se justifie aussi. L'écran existant que vous avez en main se lit en
usager, pas en concepteur.

**Comment on la vérifie** : au moins **un** écran de votre arborescence porte explicitement son relevé de
continuité, ci-dessous rempli.

| Élément repris de l'interface en place | Pourquoi on le conserve | Élément changé | Pourquoi on le change |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

## 5. Ce qui doit tenir — arborescence

- **trois niveaux**, pas quatre, sur toutes les branches ;
- **trois clics maximum** de l'entrée du rôle à chaque écran, chemin compté ;
- **administration séparée** des gestes d'atelier, et la séparation s'explique en une phrase ;
- **chaque intitulé** se comprend sans le dossier sous les yeux ;
- **chaque écran** porte son numéro de ligne de traçabilité ;
- la **continuité** avec l'interface en place est explicitée sur au moins un écran ;
- **aucun quota** : le nombre d'écrans n'est ni un minimum ni un maximum.

---

**Temps 2 — le Lo-Fi de l'écran pivot (20 minutes).**

## 6. Avant de relire — ce que l'écran doit déjà respecter

Ces règles de forme viennent du module ; elles ne se rediscutent pas ici, elles se constatent.

- **gris uniquement** : aucune couleur, aucune nuance porteuse d'information ;
- **contenu entre crochets** : `[désignation]`, `[quantité]`, `[date]` — on décrit la nature de la
  donnée, on ne la remplit pas ;
- **trois annotations au moins — A, B, C** — sur l'écran, chacune avec sa ligne de légende sous le cadre ;
  davantage si l'écran en demande ;
- **pas de design** : ni palette, ni typographie, ni jeu d'icônes — le Lo-Fi ne décide rien de tout cela.

**Le numéro de ligne de traçabilité de l'écran**, reporté du § 3 :

________________________________________________________________________________

## 7. La grille de relecture — les cinq points

Les cinq points se vérifient sur l'écran, un par un. Chacun se lit **sur l'écran lui-même** — l'intitulé, le
repère de session, l'accès à la sortie — ou renvoie à une **annotation** posée sur le dessin. Trois
annotations au moins, **A, B et C**, et davantage si l'écran en demande : un point qui n'est ni sur l'écran
ni dans une annotation est un point non traité, pas un point réussi.

| # | Point | Ce qu'on regarde sur l'écran | Sur l'écran ou dans une annotation | Présent / absent / à corriger | Si absent, ce que le rôle en subit |
|---|---|---|---|---|---|
| 1 | **Où je suis** | le repère de l'écran dans l'ensemble : son intitulé, sa place dans l'arborescence |  |  |  |
| 2 | **En tant que qui** | l'identité de la session : le nom porté par le rôle et le rôle lui-même |  |  |  |
| 3 | **Déconnexion** | l'accès à la sortie de session, depuis cet écran |  |  |  |
| 4 | **Données sensibles masquées** | quelles données de cet écran sont sensibles, lesquelles sont masquées, et par quel droit |  |  |  |
| 5 | **Action irréversible confirmée** | quelle action de cet écran ne se défait pas, et comment elle est confirmée |  |  |  |

### 7.1 La légende des annotations

Une ligne par lettre posée sur le dessin. Une lettre sans légende est une décoration.

```
A → 
B → 
C → 
```

### 7.2 Ce que la grille ne demande pas

Elle ne demande pas de noter l'écran, ni de le trouver beau, ni de le comparer à un modèle. Elle demande
de dire, point par point, ce qui est là et ce qui manque — et de le montrer sur l'écran ou par une
annotation.

## 8. Ce qui doit tenir — Lo-Fi

- l'écran porte son **numéro de ligne de traçabilité** et ses **annotations de sécurité** légendées ;
- les **cinq points** de la grille sont renseignés, aucun laissé vide, et chacun se lit sur l'écran ou dans
  une annotation ;
- les règles de forme du § 6 sont tenues : gris, crochets, pas de design ;
- l'écran est celui de **l'écran pivot du parcours traité en A3**, pas un écran choisi pour sa facilité.

## 9. Restitution

Le Lo-Fi est présenté aux autres sous-groupes. On y regarde trois choses : **où les trois parcours se
rejoignent** dans l'arborescence commune, **où ils divergent** et pourquoi, et **ce qui a changé de
place** par rapport à l'interface en place. Les désaccords ne se tranchent pas en séance au plus fort :
ils deviennent des points à vérifier, que vous emportez vers le module suivant.
