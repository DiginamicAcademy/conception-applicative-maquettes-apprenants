# A3 — Trame de zoning : les grandes zones d'un écran pivot

**Cours P2 « Conception applicative et maquettes » · Jour 1 · Module M03 — Zoning, arborescence et
wireframes basse fidélité**

**Atelier A3 — durée : 20 minutes, par sous-groupe.**

Sous-groupe : _______________________________________________

**Le livrable** : le **zoning seul** de l'**écran pivot** du parcours d'un rôle — les grandes zones
délimitées dans un cadre, leur hiérarchie écrite, et rien d'autre.

**À quoi sert cette trame.** Poser le cadre d'un écran avant tout détail : quelles zones, où elles
s'arrêtent, laquelle commande la lecture, à quoi sert chacune. Le cadre rempli ici est la pièce d'entrée
de la mise en commun de A3 bis, où les zonings des sous-groupes deviennent une arborescence.

**Ce que cette trame n'est pas.** Ce n'est **pas une maquette** : ni composant dessiné, ni libellé
définitif, ni couleur, ni typographie, ni élément de bibliothèque graphique. Ce n'est **pas un écran à
recopier** : le cadre est vide, et le remplir d'exemples serait déjà avoir quitté le zoning. Elle ne dit
pas **comment** dessiner — le cadre se dessine dans draw.io, l'outil de la séance ; la trame fixe
seulement **ce que le zoning doit tenir**.

---

## 1. Le parcours retenu

**Rôle dont vous traitez le parcours** — Administratrice / Opérateur Colis / Opérateur Stock ; rayez les
deux autres :

________________________________________________________________________________

**L'écran pivot** — celui où le rôle fait son geste principal, pas celui où il consulte :

________________________________________________________________________________

**Ce que le rôle vient y faire**, en une phrase :

________________________________________________________________________________

**La référence du besoin d'action servi par cet écran**, telle qu'elle est écrite dans le catalogue que
vous avez en main :

________________________________________________________________________________

> **Un seul parcours, un seul écran.** Trois zonings ne tiennent pas dans vingt minutes, et un zoning
> partiel ne se met pas en commun. Si votre sous-groupe hésite entre deux écrans, prenez celui où le
> rôle agit.

---

## 2. Le cadre — les zones à délimiter

Aucune zone n'est prévue à l'avance : ni à sa place, ni à sa taille, ni dans un ordre imposé. C'est vous
qui délimitez, et c'est la délimitation qui se discute ensuite.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                 cadre de l'écran — les zones à délimiter                     │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

Les quatre zones que l'on rencontre le plus souvent — un écran n'a pas toujours les quatre :

| Zone | Ce qu'elle porte | La question à laquelle elle répond |
|---|---|---|
| **En-tête** | ce qui identifie l'écran et la session ouverte | où suis-je, et sous quelle identité ? |
| **Navigation** | ce qui permet d'aller ailleurs, et de revenir | d'où je viens, et où puis-je aller ? |
| **Zone de travail** | ce que le rôle est venu lire ou faire | quel est le geste principal de cet écran ? |
| **Zone d'action** | ce qui engage : valider, enregistrer, annuler | qu'est-ce qui change l'état, et est-ce réversible ? |

---

## 3. La fiche de chaque zone

Une ligne par zone délimitée sur votre cadre. Une zone sans intention écrite n'est pas une zone : c'est
un espace vide que quelqu'un remplira plus tard, sans savoir pourquoi.

| Zone | Où elle est délimitée | Ce qu'elle porte | L'intention, en une phrase | Pourquoi là — par l'usage du rôle, jamais par le goût |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

Le tableau se prolonge si votre cadre demande une zone de plus, ou se resserre si l'une des quatre ne
trouve pas sa place sur cet écran — mais alors, dites-le et dites pourquoi.

---

## 4. Les trois critères observables

Ces trois critères sont ce sur quoi votre zoning sera regardé en mise en commun. Ils se vérifient sur le
cadre et sur la fiche du § 3, sans avoir à défendre votre dessin.

### 4.1 La hiérarchie des zones est écrite

**Ce que ça oblige** : dire quelle zone commande la lecture, laquelle vient ensuite, et pourquoi — par
l'usage du rôle, pas par l'esthétique. Un cadre où tout a le même poids ne hiérarchise rien.

**Comment on le vérifie** : un lecteur qui n'a pas vu votre travail lit le § 3 et peut nommer, dans
l'ordre, ce que le rôle regarde en premier, en deuxième, en troisième.

Ordre que vous retenez, du premier au dernier :

________________________________________________________________________________

### 4.2 Une intention par zone

**Ce que ça oblige** : une phrase, un métier. Une zone qui porte deux intentions — « consulter une liste
et modifier une ligne » — en porte en réalité une seule et délègue l'autre : soit elle se dédouble, soit
la seconde intention va dans la zone de travail ou dans la zone d'action.

**Comment on le vérifie** : relisez la colonne *Intention* du § 3. Une phrase qui enchaîne deux verbes
de nature différente signale une zone à redécouper.

### 4.3 Le zoning est celui du rôle qui utilise l'écran

**Ce que ça oblige** : le cadre est celui de l'écran **tel que le rôle nommé au § 1 le vit**. Ce que ce
rôle ne fait pas n'a pas de zone sur son écran. Ce qu'il fait sans avoir où le faire est une zone
manquante.

**Comment on le vérifie** : reprenez la ligne de ce rôle dans le tableau des droits que vous avez en
main. Ce qui y est « non prévu » ne s'affiche pas sur le cadre ; ce qui y est autorisé et qui n'a ni
zone ni place est un manque à combler avant la mise en commun.

---

## 5. Grille de contrôle — avant de passer à A3 bis

À remplir par le sous-groupe, sur son propre cadre, avant la mise en commun. C'est cette grille — et elle
seule — qui occupe les cinq dernières minutes de l'atelier : elle dit si le zoning est prêt pour la mise en
commun. Elle ne reprend aucun des cinq points de la grille du Lo-Fi : ceux-là se vérifient sur un wireframe,
pas sur un zoning.

| Point à vérifier | Oui / non | Ce qui le prouve sur le cadre |
|---|---|---|
| les zones présentes sont délimitées et nommées ; toute zone des quatre qui manque est justifiée en une ligne |  |  |
| l'ordre de lecture est écrit au § 4.1 et se lit sur le cadre |  |  |
| chaque zone porte une intention, en une phrase, sans second métier |  |  |
| rien n'est dessiné que le rôle n'a pas le droit de faire |  |  |
| aucun composant, aucun libellé définitif, aucune couleur : le zoning n'a pas glissé vers la maquette |  |  |

---

## 6. Ce qui doit tenir

- les **zones** sont délimitées et nommées — **au plus quatre, au moins deux** —, sur un cadre qui reste un
  cadre ; toute zone des quatre qui manque est justifiée en une ligne ;
- la **hiérarchie** est écrite et se défend par l'usage du rôle ;
- **une intention par zone**, formulée en une phrase ;
- le zoning est **celui du rôle nommé**, et le tableau des droits le confirme ;
- rien de ce qui relève de la maquette — composant, libellé définitif, couleur — n'est entré dans le
  cadre.

---

## 7. Ce que devient ce cadre

Le cadre et sa fiche sont **affichés tels quels** pour la mise en commun de **A3 bis** : les zonings des
sous-groupes y sont comparés, et c'est de leur comparaison que se déduit l'arborescence des trois rôles.

Ce que le zoning **ne décide pas** et qui n'est pas attendu ici : les composants et les libellés de
l'écran, les états de l'écran, le niveau de fidélité supérieur, les autres écrans du parcours. Le zoning
règle la hiérarchie et les priorités d'un écran ; tout le reste vient après, et vient d'ailleurs.
