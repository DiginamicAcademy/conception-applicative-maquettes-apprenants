# A4 — Parcours et états d'un scénario du dossier

**Cours P2 « Conception applicative et maquettes » · Jour 2 · Module M04 — Parcours utilisateur, flux de
données et états d'écran**

**Atelier A4 · 45 minutes, par sous-groupe · atelier non noté.**

Sous-groupe : _______________________________________________

**À quoi sert cette trame.** Elle fixe **ce qui doit tenir** dans les deux pièces que vous rendez : le
wireflow du parcours que vous avez choisi, et la grille des états d'écran qui va avec. Elle vous dit ce
qu'une pièce complète doit contenir et à quelles conditions elle se défend devant un commanditaire. Elle
ne vous dit **pas** comment la dessiner, ni combien d'écrans elle doit compter.

**Ce que cette trame n'est pas.** Ce n'est pas une maquette-modèle : aucune case de ce document ne
contient d'écran à recopier. Ce n'est pas un catalogue d'écrans, ni une liste de réponses, ni un gabarit
dont le nombre de lignes serait un attendu. Ce n'est pas une grille de notation — l'atelier n'est pas
noté ; ce que vous produisez ici nourrit le dossier assemblé plus tard dans le cours.

**Le livrable — deux pièces, et rien de plus :**

1. le **wireflow** du parcours : la séquence d'écrans d'un scénario complet, de l'arrivée au résultat,
   avec ses liens, ses retours arrière et ses impasses — **une planche dessinée ou les deux tableaux du
   § 2, les deux formes sont admises** ;
2. la **grille des états** : une page par écran du parcours, les états que cet écran porte, chacun
   rattaché à son critère d'acceptation d'origine — ou complété et daté, comme le § 4 le prévoit.

**Pièce du dossier de conception alimentée :** les maquettes et les flux de données, dans leur seconde
moitié — la première ayant été produite au module précédent.

**Aucun chiffre du cas n'est cité dans cette trame.** Les valeurs que vos écrans afficheront viennent des
données de référence du dossier, et d'elles seules.

---

## 1. Choisir le scénario — et l'annoncer avant de dessiner

Un scénario, ici, ce n'est pas « l'application » ni « le rôle » : c'est **une intention qui a un début et
une fin** — quelqu'un arrive avec quelque chose à faire, agit, et obtient un résultat qu'on peut nommer.

Trois conditions pour que le scénario porte l'atelier :

- il **traverse une décision** — un moment où l'acteur choisit, et où le parcours pouvait prendre un autre
  chemin ;
- il **comporte une action qui engage** — quelque chose qui, une fois fait, ne s'annule pas d'un simple
  retour en arrière ;
- il est **rattaché à un besoin d'action nommé du catalogue** — le catalogue désigne les besoins par
  famille (`T-` pour le préalable commun, `A-` pour la famille de l'Administratrice, `C-` pour celle de
  l'Opérateur Colis, `S-` pour celle de l'Opérateur Stock). Un scénario qui ne se rattache à aucune fiche
  du catalogue n'a pas d'origine : il n'y a pas de ligne de traçabilité à écrire pour lui.

**Écrivez le scénario en une phrase avant tout dessin**, sur le modèle : *« tel rôle, arrivant avec telle
situation, veut obtenir tel résultat — et doit décider de tel point en chemin. »* Si la phrase ne tient pas
en une ligne, le scénario est trop large : il n'est pas un parcours, c'est un module du SI.

**Un seul scénario par sous-groupe.** Un parcours coupé en deux ne se défend pas, et les états ne se
rattachent plus à rien.

---

## 2. Le wireflow — ce qu'il porte, et sous quelle forme

Le wireflow se lit comme un graphe, pas comme une galerie d'images : **des écrans, et des liens entre
eux**. **Deux formes sont admises, et aucune n'est imposée** : soit une **planche dessinée** dans l'outil
du cours — une page par écran, un lien par transition, l'action écrite sur le lien —, soit les **deux
tableaux** ci-dessous, qui disent la même chose en lignes. Rien n'oblige à choisir : beaucoup de
sous-groupes rendent les deux, la planche pour lire et les tableaux pour vérifier. Dans tous les cas, ce
qui fait la pièce est la cohérence entre les écrans et leurs liens — un écran numéroté qui n'apparaît dans
aucun lien est un écran hors parcours.

### 2.1 Les écrans du parcours

Un numéro par écran, jamais deux fois le même, et l'ordre du tableau suit l'ordre du parcours.

| N° | Phase (arrivée / action / résultat) | Rôle qui agit | Besoin du catalogue servi | Ligne de traçabilité | États portés (renvoi au §4) |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Le tableau se prolonge d'autant de lignes que le parcours compte d'écrans. **Leur nombre n'est pas un
attendu** : il n'y a ni minimum, ni quota.

### 2.2 Les liens entre écrans

Un lien se décrit par ce qui le **déclenche** — une action de l'acteur, une décision, ou un événement —
jamais par sa seule position sur la planche.

| Depuis (n°) | Vers (n°) | Ce qui déclenche le passage | Nature du lien (avancement / retour arrière / rebouclage) | Ce que devient la saisie en cours |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

Trois espèces de liens, et il faut les distinguer :

- **l'avancement** : le parcours progresse vers le résultat ;
- **le retour arrière** : un lien **explicite** vers un écran **nommé par son numéro** — jamais une flèche
  « retour » qui ne dit pas où elle mène, et jamais un retour qui laisse croire que la saisie est
  conservée quand elle ne l'est pas ;
- **le rebouclage** : un écran qui renvoie à un écran déjà traversé pour recommencer l'action — c'est un
  cas légitime, à condition d'être dessiné.

### 2.3 Le registre des impasses

Une impasse est un écran, ou une branche, **d'où aucun chemin ne mène au résultat attendu** : l'acteur
reste bloqué, ou doit sortir du parcours pour s'en sortir. Un wireflow qui n'en montre aucune n'a pas été
regardé de près.

| Écran (n°) | En quoi c'est une impasse | Ce que vous en faites (corrigée dans le parcours / assumée et justifiée) | Ce que l'acteur peut faire, à défaut |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

Une impasse **corrigée** est une bonne nouvelle : elle se raconte, elle montre que le parcours a été
parcouru. Une impasse **assumée** se justifie par une contrainte du dossier, pas par « on n'a pas eu le
temps ».

---

## 3. Ce qu'un wireflow fait voir qu'aucune maquette ne montre

C'est la raison d'être de la pièce : un écran isolé ne prouve rien, il montre un état du monde à un
instant. Le wireflow prouve une **intention** — et il est le seul à porter ces quatre choses.

1. **Le rebouclage.** Une décision qui renvoie à un écran déjà traversé pour recommencer l'action, avec la
   saisie conservée ou perdue : le parcours doit le dire, parce que c'est là que se joue l'expérience réelle
   de l'acteur.
2. **Les retours arrière.** Un lien arrière qui mène à un écran identifié, et non un « retour » générique
   qui laisse le lecteur deviner.
3. **Les impasses.** Voir le §2.3 : un parcours sans impasse déclarée est un parcours qu'on n'a pas
   éprouvé.
4. **La complétude.** L'écran d'arrivée et l'écran de résultat sont tous les deux là, et il existe un
   chemin continu du premier au dernier. Un parcours qui commence à l'écran « qui va bien » et s'arrête
   avant la confirmation n'est pas un parcours, c'est un extrait.

**La règle de profondeur vue au module précédent se vérifie ici, sur le parcours entier** — de l'arrivée
au résultat — et non sur un écran. C'est le wireflow qui la rend mesurable : un écran a l'air court, un
parcours ne l'est jamais par accident.

---

## 4. La grille des états d'écran

Les sept familles ci-dessous sont la liste à couvrir, **pas le gabarit de la grille**. Elles se passent en
revue **pour le parcours**, pas pour chaque écran : les sept sont couvertes au moins une fois sur le
parcours, et un écran n'instruit que les états qui le concernent — un écran de consultation sans liste n'a
rien à dire du vide, un écran de saisie n'a pas de confirmation d'action irréversible à porter.

| Famille | Quand elle concerne un écran | Ce que l'écran doit porter |
|---|---|---|
| **Nominal** | données présentes, geste possible | la composition de référence, le geste principal visible |
| **Vide — première utilisation** | première utilisation, aucune donnée encore | ce qu'il faut faire pour commencer, jamais un cadre blanc |
| **Chargement** | la donnée est demandée, pas encore arrivée | la preuve que quelque chose se passe, et ce qui reste cliquable |
| **Erreur de saisie** | une valeur est refusée par une règle | le champ fautif nommé, la règle énoncée, la saisie conservée |
| **Erreur technique** | le service ne répond pas, la requête échoue | ce qui n'a pas abouti, ce qui est conservé, quoi faire ensuite |
| **Droits insuffisants** | le rôle n'a pas le droit sur cette action ou cette donnée | l'interdiction explicite, jamais une absence inexpliquée |
| **Confirmation d'action irréversible** | le geste ne se défait pas | l'objet nommé, l'effet annoncé, le choix de revenir en arrière |

**La grille, elle, est prolongeable : une page par écran du parcours.** Elle ne se lit pas comme un
tableau de sept lignes fermé — une page peut n'avoir qu'une ligne, et une même famille peut ouvrir
plusieurs lignes quand elle se décline différemment sur deux écrans du même parcours. Ce que vous rendez,
c'est l'ensemble des pages des écrans que votre parcours traverse.

### 4.1 La page de grille, à recopier pour chaque écran

Écran n° ______ — nom de l'écran : _______________________________________________

| État | Ce qui le déclenche, en une phrase observable | Origine du critère — du stock du module d'ouverture, ou complété ici (le …) | Critère d'acceptation d'origine — référence et formulation recopiée | Cas d'erreur du métier auquel il se rattache, s'il en existe un | Ce que la maquette doit montrer pour que le critère soit vérifiable |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

### 4.2 Quatre règles de tenue

1. **Un état ne s'invente pas — il déclare son origine.** Le stock du module d'ouverture fonde trois
   familles : nominal, erreur de saisie, droits insuffisants. Les quatre autres — vide, chargement, erreur
   technique, confirmation d'action irréversible — n'y ont pas de critère. Deux issues, et aucune n'est le
   silence : soit le critère **se complète et se date**, et la colonne « origine du critère » porte la
   mention *complété ici* avec sa date ; soit l'état se déclare en **question ouverte**, et il ne se
   dessine pas. Un état muet sur son origine est un état inventé, et il ne se défend pas en revue.
2. **Un état se rattache à un écran nommé du parcours.** Pas « l'application » : un numéro du § 2.1 — celui
   de la page de grille où il figure, et les deux pages si le même état se décline sur deux écrans. Un état
   qui ne se pose sur aucun écran n'a pas d'endroit où se voir.
3. **Un état s'écrit par ce qui le déclenche, pas par ce qu'il ressent.** « La liste ne contient encore
   rien parce que la première commande n'est pas saisie » se discute ; « écran vide » ne dit rien.
4. **Quand un cas d'erreur du métier existe, il se nomme.** Le dossier en porte — la commande qui ne
   correspond pas à ce qui est préparé, le colisage qui ne rentre pas dans le conditionnement prévu. Un
   état d'erreur qui s'appuie sur un cas réel du dossier vaut mieux qu'un état d'erreur générique : il se
   défend par le métier, pas par la prudence.

### 4.3 Ce que la dernière colonne attend

Elle n'attend pas une description de l'écran, elle attend **la preuve visible du critère** : ce qu'un
lecteur doit pouvoir constater sur la maquette pour dire « oui, ce critère est tenu ». Si vous ne savez
pas quoi y mettre, c'est que le critère n'est pas observable à l'écran — et un critère qui ne se voit pas
n'est pas un critère d'acceptation, c'est un vœu.

---

## 5. Ce qui doit tenir

- **aucun état muet sur son origine** — chaque ligne de la grille du § 4 porte son critère d'acceptation,
  repris du stock du module d'ouverture ou complété et daté, comme le § 4.2 le prévoit ;
- **aucune donnée affichée sans droit associé** — pour chaque donnée que montre un écran du parcours, le
  rôle qui a le droit de la voir est nommé ; ce point se contrôle à la relecture de l'écran produite
  ensuite ;
- **le parcours est complet** du premier au dernier écran : arrivée, action, résultat, et un chemin
  continu entre les trois ;
- **chaque écran du wireflow porte sa ligne de traçabilité** vers un besoin du catalogue — un écran sans
  ligne est un écran que personne n'a demandé ;
- **chaque lien dit ce qui le déclenche** et chaque retour arrière dit vers quel écran il mène ;
- **les impasses sont déclarées**, corrigées ou justifiées.

---

## 6. Bornes de l'atelier

- **Pas de haute fidélité** et **pas de prototype interactif** au-delà du lien entre pages : on enchaîne
  des écrans, on ne simule pas une application.
- **Aucun outil n'est prescrit par cette trame.** Celui employé en séance a été présenté au module
  précédent ; la trame ne s'y substitue pas et n'en propose aucun autre.
- **Aucun nouvel état ; un critère peut être complété, à condition d'être déclaré et daté.** Les critères
  du module d'ouverture sont la base : cet atelier les fait descendre jusqu'à l'écran. Quand un état n'est
  fondé par aucun d'eux — c'est le cas des quatre familles que le stock d'ouverture ne couvre pas —, son
  critère se complète **dans la grille du § 4**, colonne « origine du critère », daté, et il se déclare
  comme complété. Ce qui reste interdit, c'est le critère inventé en silence, et l'état dessiné sans
  origine.
- **Aucun test utilisateur, aucune méthode d'observation.** Ce que le commanditaire comprendra ou non se
  jouera à la revue de validation, plus tard dans le cours.
- **Pas de sécurité au-delà de ce qui se voit à l'écran** : le module suivant en fait une passe complète,
  on ne la commence pas ici.
- **Aucun chiffre du cas n'est produit ici** : ceux qui s'affichent viennent des données de référence du
  dossier.
