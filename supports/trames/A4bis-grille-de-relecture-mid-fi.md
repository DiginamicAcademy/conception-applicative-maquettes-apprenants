# A4 bis — Grille de relecture du Mid-Fi

**Cours P2 « Conception applicative et maquettes » · Jour 2 · Module M04 — Parcours utilisateur, flux de
données et états d'écran**

**Atelier A4 bis · 45 minutes, par sous-groupe · atelier non noté.**

Sous-groupe : _______________________________________________

**À quoi sert cette trame.** Vous avez produit un parcours et ses états. Il reste à en passer **un écran**
en moyenne fidélité, et à **le relire** avec la même discipline qu'au premier niveau : une grille qui dit
ce qu'un Mid-Fi doit tenir, et à quelles conditions il est refusé. Elle sert à relire, pas à dessiner : la
manière de produire l'écran appartient à votre sous-groupe.

**Ce que cette trame n'est pas.** Ce n'est pas une grille de notation — l'atelier n'est pas noté, et ce
que vous produisez ici nourrit le dossier assemblé plus tard. Ce n'est pas un guide de style : elle ne
fixe ni palette, ni typographie, ni composant, ni charte. Ce n'est pas une spécification de haute
fidélité, ni un modèle d'écran à recopier : le tableau des annotations est **vide**, il se remplit de
votre écran, pas du nôtre. Ce n'est pas non plus la passe d'accessibilité du cours — celle-ci vient au
module suivant, et elle est plus exigeante.

**Le livrable — deux pièces :**

1. **un écran du parcours en moyenne fidélité**, avec ses annotations numérotées ;
2. **cette grille remplie pour cet écran** : rôles des couleurs, contenu, annotations, renvoi aux
   ressources, et le verdict de relecture.

**Pièce du dossier de conception alimentée :** les maquettes et les flux de données, dans leur seconde
moitié — c'est l'écran qui entre au dossier, la grille reste votre outil de travail.

**Aucun chiffre du cas n'est cité dans cette trame.** Les valeurs qui s'affichent sur l'écran viennent des
données de référence du dossier, et d'elles seules.

---

## 1. Ce que le passage en moyenne fidélité change — et ce qu'il ne change pas

**Ce qui change :** le contenu devient réaliste, les couleurs deviennent porteuses d'un sens fonctionnel,
les annotations se numérotent et renvoient à des objets identifiés du dossier de conception.

**Ce qui ne change pas :** la structure. Les zones, l'arborescence, l'ordre des informations et les
décisions d'écran ont été discutés et arrêtés au module précédent, en basse fidélité. Le Mid-Fi les
habille, il ne les renégocie pas.

**La règle, énoncée une fois :** on ne passe jamais en moyenne fidélité avant que la structure ne soit
arrêtée. Ce qui se discute avec un commanditaire est une structure — pas une nuance de couleur. Un écran
Mid-Fi qui arrive avant la validation du zoning fait perdre la discussion sur le pixel.

**Une seule voie de retour, et elle est explicite :** si la structure ne tient pas à l'épreuve de l'écran
réel, on le dit et on redescend en basse fidélité. Ce n'est pas un échec, c'est le chemin prévu.

---

## 2. Les couleurs sont fonctionnelles, et rien d'autre

Quatre fonctions, pas une de plus. Une couleur qui ne porte aucune de ces quatre fonctions est une
décoration : elle sort de l'écran.

| Fonction | Ce qu'elle signale | Où elle est légitime | Ce qu'elle ne signale jamais |
|---|---|---|---|
| **Validé** | un état atteint, une décision rendue, une action aboutie | résultat d'une action, statut d'une ligne traitée | qu'un écran est « terminé » du point de vue du projet |
| **En attente** | quelque chose est en cours ou n'a pas encore été traité | statut d'une ligne, action différée, traitement non rendu | une erreur : l'attente n'est pas un défaut |
| **Refusé** | une décision négative, motivée | résultat d'une validation, ligne écartée avec son motif | une erreur de saisie de l'acteur |
| **Danger** | une action qui engage et ne s'annule pas | commande de suppression, d'annulation, d'écrasement | un simple avertissement sans conséquence |

### 2.1 Trois règles de relecture

1. **Aucune cinquième fonction.** Si un élément a besoin d'une couleur qui n'existe pas dans ces quatre
   lignes, c'est le sens de l'élément qui est mal défini, pas la palette qui est incomplète.
2. **Une couleur ne porte jamais le sens à elle seule.** À la relecture, on cherche le libellé ou le
   symbole qui accompagne la couleur : une couleur seule ne se lit pas, et ne se lit pas de la même façon
   selon qui regarde.
3. **La couleur ne remplace pas l'annotation.** Une action irréversible signalée uniquement par une
   couleur rouge n'est pas signalée : elle est décorée. Elle porte une annotation, et cette annotation dit
   ce qui se passe après.

---

## 3. Le contenu est réaliste

« Réaliste » ne veut pas dire « joli » : réaliste veut dire **crédible pour un acteur du métier qui
reconnaît son travail**. Quatre exigences, et elles se vérifient à l'œil.

- **Les libellés sont ceux du métier**, pas des étiquettes génériques. Un champ, un bouton, un titre
  d'écran se lit comme le dirait la personne qui l'utilise.
- **Les valeurs existent dans le dossier.** Une quantité, un poids, un nombre de lignes, un montant
  affiché se retrouve dans les données de référence du cas — ou il n'est pas affiché. Un chiffre inventé
  pour « faire vrai » est un chiffre qui sera contredit en revue.
- **Le volume affiché est celui d'un écran réellement utilisé** : une liste pleine, une liste courte, une
  liste d'un seul élément ne se dessinent pas de la même façon. L'écran doit dire ce qu'il fait quand il
  y en a beaucoup.
- **Aucune personne réelle, aucun nom réel.** Le cas est fictif et le reste : les noms, les adresses, les
  coordonnées affichés sont ceux du dossier ou n'existent pas.

---

## 4. Les annotations sont numérotées, et elles renvoient

Une annotation est ce qui transforme un dessin en pièce de conception : sans elle, l'écran montre un
résultat, il ne dit pas pourquoi il est ainsi.

| N° | Élément annoté de l'écran | Ce que l'annotation dit | Ce à quoi elle renvoie (ligne de traçabilité / état de la grille des états (A4) / ressource / décision) |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

Le tableau se prolonge d'autant de lignes que l'écran porte d'annotations.

**Quatre règles de tenue.**

1. **La numérotation est continue et sans doublon**, et chaque numéro posé sur l'écran se retrouve dans ce
   tableau — et réciproquement.
2. **Une annotation porte une chose.** Une annotation qui explique à la fois un droit, un état et une
   ressource ne se contrôle pas.
3. **Une annotation sans renvoi ne se garde pas.** Si elle ne pointe vers ni une ligne de traçabilité, ni
   un état, ni une ressource, ni une décision tracée, elle exprime une préférence — et une préférence ne
   se défend pas.
4. **L'annotation est sur l'écran**, pas dans un document séparé qu'il faudrait ouvrir à côté.

---

## 5. Le renvoi à la ressource d'API

Le second critère du référentiel porte sur les **flux de données** autant que sur l'interface : un écran
qui ne dit pas d'où viennent ses données n'est pas conçu, il est illustré. La ressource d'**interface de
programmation applicative** (API) est ce qui relie l'écran aux données : c'est elle qu'on nomme ici, au
niveau d'abstraction où le module d'architecture l'a établie.

| N° d'annotation | Élément de l'écran | Ressource d'API employée (celle de votre liste de ressources) | Verbe | Sens (lecture / écriture) | Table du dossier concernée | Rôle et droit requis pour la voir ou la modifier |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

**La ressource se désigne, elle ne s'invente pas.** Elle vient de la liste de ressources d'API que votre
sous-groupe a produite au module d'architecture ; cette grille n'en propose aucune, et aucune adresse
d'appel n'y figure. Si un élément affiché ne se rattache à aucune ressource de cette liste, il n'a pas sa
place sur l'écran.

**Les trois natures d'une donnée, à distinguer sur chaque ligne** — c'est ce qui fait la différence entre
un écran qui transporte et un écran qui expose :

- ce que l'écran **affiche** : la donnée est visible de l'acteur, donc un droit la couvre ;
- ce que l'écran **ne fait que transporter** : la donnée traverse le formulaire sans être montrée, et elle
  n'a pas à s'afficher pour être transmise ;
- ce que l'écran **ne doit jamais recevoir** : la donnée n'a aucune raison d'arriver là, et sa présence
  serait un défaut de conception, pas un oubli de masquage.

**La correspondance écran → table se lit dans le dossier**, elle ne se devine pas : les tables du système
d'information existant y sont nommées, et c'est ce nom-là qui s'écrit dans la colonne.

---

## 6. Les trois motifs de rejet

Un écran est refusé à la relecture pour l'un de ces trois motifs, et pour eux seuls. Ils se constatent,
ils ne se discutent pas.

### 6.1 Une donnée affichée sans droit associé

Un élément de l'écran montre une donnée, et aucun rôle ne justifie qu'il la voie. Deux cas, tous deux des
rejets : la donnée est affichée à un rôle qui ne doit pas la connaître ; ou elle est affichée sans qu'on
puisse dire **qui** a le droit de la voir. Le second cas est le plus fréquent, et c'est le plus grave en
revue : on ne peut pas répondre à la question « pourquoi elle est là ».

### 6.2 Un état sans critère d'origine

Un état est dessiné sur l'écran — un vide, une erreur, une confirmation — et il ne se rattache à aucun
critère d'acceptation : ni un critère du stock du module d'ouverture, ni un critère complété et daté dans
la grille des états de l'atelier précédent. C'est un état inventé : il ne défend rien, et il fait porter à
l'implémentation un comportement que personne n'a demandé. Un critère **complété et déclaré comme tel**,
avec sa date, n'est pas un rejet : c'est une lacune du stock d'ouverture, traitée. Le renvoi se fait vers
la grille des états de l'atelier précédent, ligne par ligne.

### 6.3 Un écran hors parcours

Un écran apparaît dans le dossier sans figurer dans aucun lien du wireflow : on ne sait pas comment
l'acteur y arrive, ni comment il en sort. Ou, à l'inverse, le parcours saute un écran que les liens
traversent. Dans les deux cas, la chaîne est rompue, et un écran qu'on ne peut pas situer ne se valide
pas.

### 6.4 Ce qui n'est pas un motif de rejet

Le contrôle se fait contre ces trois motifs, pas contre le goût de celui qui relit. Ne sont **pas** des
rejets : la qualité graphique de l'écran, le nombre d'écrans du parcours, la teinte exacte retenue pour une
des quatre fonctions, le fait que l'écran soit plus dense ou plus sobre qu'un autre. En revanche, une
**cinquième fonction de couleur** est un rejet de sens (§2.1) et non une question de goût.

---

## 7. Ce qui doit tenir

- **aucun état muet sur son origine** — renvoi à la grille des états de l'atelier précédent, ligne à
  ligne : le critère y est repris du stock du module d'ouverture, ou complété et daté ;
- **le verdict de relecture est rendu**, et il ne s'appuie que sur les trois motifs du § 6 — il n'y en a
  pas de quatrième ;
- **aucune donnée affichée sans droit associé** — chaque élément visible a son rôle et son droit, écrits
  dans le tableau du §5 ;
- **le parcours est complet du premier au dernier écran**, et l'écran passé en moyenne fidélité s'y situe
  par son numéro ;
- **chaque annotation est numérotée et renvoie** à une ligne de traçabilité, un état, une ressource ou une
  décision ;
- **les couleurs ne portent que les quatre fonctions**, et aucune d'elles ne porte le sens à elle seule ;
- **le contenu est réaliste et traçable** : les libellés sont ceux du métier, les valeurs viennent des
  données de référence du dossier.

---

## 8. Bornes de l'atelier

- **Pas de haute fidélité** : ni visuel abouti, ni déclinaison, ni état de survol exhaustif.
- **Pas de prototype interactif** au-delà du lien entre pages : on relie des écrans, on ne simule pas
  l'application.
- **Aucun outil n'est prescrit par cette trame** : celui employé en séance a été présenté au module
  précédent, et cette grille ne le remplace pas.
- **Pas de design** : la trame ne fixe ni palette, ni typographie, ni composant, ni charte. Les quatre
  fonctions de couleur sont des **sens**, pas des valeurs graphiques imposées.
- **Pas de sécurité au-delà de ce qui se voit à l'écran** : le module suivant conduit la passe complète —
  contrastes, navigation au clavier, exigences transverses.
- **Pas de test utilisateur, pas de méthode d'observation** : ce que le commanditaire comprendra se jouera
  à la revue de validation.
- **Aucun chiffre du cas n'est produit ici** : ceux qui s'affichent viennent des données de référence du
  dossier.
