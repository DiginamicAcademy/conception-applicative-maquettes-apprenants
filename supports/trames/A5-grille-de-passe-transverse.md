# A5 — Grille de passe transverse

**Cours P2 « Conception applicative et maquettes » · Jour 2 · Module M05 — Accessibilité, sécurité et
sobriété dans l'interface**

**Atelier A5 · 30 minutes, par sous-groupe · atelier non noté.**

Sous-groupe : _______________________________________________

**À quoi sert cette trame.** Vos écrans existent : zonés, situés dans une arborescence, passés en moyenne
fidélité, avec leurs états dessinés. Cette trame ne vous fait rien dessiner de plus. Elle vous fait **passer
ces écrans au contrôle des exigences transverses** — sécurité, données personnelles, accessibilité, sobriété —
et rendre ce contrôle **lisible par quelqu'un qui n'était pas là**. Une exigence qui n'a pas d'écran n'est pas
encore une décision de conception : c'est une intention.

**Le livrable — deux pièces, et rien de plus :**

1. **la grille** : une ligne par écran, une colonne par exigence transverse, chaque case portant le critère
   visé et la décision prise ;
2. **le registre des exigences sans écran** : les exigences transverses qui n'ont trouvé aucun écran, et ce
   que vous en faites.

**Pièce du dossier de conception alimentée :** les **exigences transverses explicites** — c'est le quatrième
critère de la grille du dossier, et la seule trace notée de ce module. L'atelier lui-même n'est pas noté ; ce
qu'il laisse sur les écrans l'est.

**Aucun chiffre du cas n'est cité dans cette trame.** Les valeurs qui s'affichent sur vos écrans viennent des
données de référence du dossier, et d'elles seules.

---

## 1. Une première colonne pour l'écran, huit colonnes d'exigence

Les quatre premières colonnes sont les **quatre piliers de sécurité**, avec les quatre questions du module.
Les quatre suivantes sont les exigences transverses qui ne se rangent dans aucun pilier. Aucun autre
vocabulaire n'est employé : si une case a besoin d'une neuvième catégorie, c'est l'exigence qui est mal
nommée, pas la grille qui est incomplète.

| Code | Exigence | La question posée devant l'écran |
|---|---|---|
| **C** | confidentialité | Qui a le droit de voir cet écran et cette donnée ? |
| **I** | intégrité | Ce que l'écran affiche est-il exact, et le geste est-il réversible ? |
| **D** | disponibilité | Que se passe-t-il si le réseau tombe ou si la session s'interrompt ? |
| **T** | traçabilité | Peut-on retrouver qui a fait quoi, quand, et ce qu'il y avait avant ? |
| **Min** | minimisation | Cet écran montre-t-il une donnée dont l'acteur n'a pas besoin pour agir ? |
| **Masq** | masquage | Une donnée personnelle y apparaît-elle en clair alors qu'elle pourrait ne pas l'être ? |
| **PSH** | accessibilité — **PSH**, *personne en situation de handicap* | Les cinq contrôles de la fiche mémo sont-ils passés — contraste, clavier et focus, libellés, couleur, messages d'erreur ? |
| **Sob** | sobriété | Cet écran charge-t-il, imprime-t-il ou fait-il bouger quelque chose qui ne sert aucune décision ? |

Le détail de chaque colonne — ce qu'on y cherche, avec quels seuils et quels numéros de critère — est dans la
fiche mémo **« Sécurité et accessibilité à l'écran »**, à garder ouverte à côté de la grille.

---

## 2. La grille

**Une case se remplit en trois fragments, séparés par un tiret ou un point médian :**

> l'**élément d'écran** concerné · le **critère visé**, par son numéro et son intitulé court · la **décision
> prise**, en une phrase qui pourrait être contestée en revue.

Le contenu de la case appartient à votre sous-groupe : cette trame ne donne ni exemple rempli, ni écran
audité.

| Écran — nom et n° du wireflow | C | I | D | T | Min | Masq | PSH | Sob |
|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

**Trois points de tenue, pour cette grille :**

- **une ligne par écran produit** — ceux de votre sous-groupe aux ateliers précédents, et ceux qu'il a repris
  après une mise en commun. Un écran qui n'a pas sa ligne est un écran qui n'a pas été passé ;
- **chaque pilier qui concerne un écran a sa case remplie** ; un pilier qui ne le concerne pas porte « sans
  objet » et la raison, en trois mots — « aucun geste irréversible », par exemple ;
- **la grille tient sur une page** : sur papier, elle se tient en paysage, ou se recopie dans un tableur. Ce
  qui compte n'est pas le support, c'est que chaque case porte les trois fragments.

---

## 3. La règle de recevabilité

Cette grille ne se juge pas au remplissage, mais à la **recevabilité** de ce qu'elle contient. Cinq
conditions, et elles suffisent.

1. **Une annotation sans critère nommé n'est pas une annotation.** « Contraste vérifié » ne dit pas contre
   quel seuil ; « conforme » ne dit pas à quoi. On écrit le numéro et l'intitulé court du critère — un
   critère d'accessibilité, un critère d'écoconception, ou l'exigence du dossier dont la décision découle.
2. **Une exigence citée sans écran n'est pas une exigence.** Elle ne s'inscrit pas dans une colonne vide pour
   faire nombre : elle va au registre du § 4, avec ce que vous décidez d'en faire.
3. **Une case sans décision n'est pas une annotation.** « Vérifié », « OK », « conforme », « à revoir » ne
   sont pas des décisions. Une décision dit ce que l'écran **fait** : ce qui est masqué, révélé, grisé,
   horodaté, écrit ou retiré.
4. **Aucune affirmation d'accessibilité non vérifiable.** « Écran accessible » ne s'écrit pas : on écrit le
   critère visé et ce qui a été fait. Un seuil se mesure, il ne s'estime pas à l'œil.
5. **Une case vide se déclare.** Elle porte « sans objet » et sa raison, ou elle porte une question à poser en
   revue. Une case laissée blanche par omission se lit comme un oubli, pas comme un choix.

**Deux annotations recevables valent mieux que huit cases remplies de « conforme ».** Si le temps manque, on
réduit le nombre d'écrans passés, jamais l'exigence de critère sur ceux qui le sont.

---

## 4. Le registre des exigences sans écran

Une exigence transverse qui n'a trouvé aucun écran n'est pas une exigence : c'est une intention. Elle ne
disparaît pas pour autant — elle se consigne ici, avec la raison et la suite qu'on lui donne. C'est ce
registre qui vous évitera, en revue, de répondre « on n'a pas eu le temps ».

| Exigence transverse, citée dans les mots du dossier | Où elle est écrite (pièce, §) | Aucun écran ne la porte : pourquoi | Ce qu'on en fait |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Trois suites possibles, et pas une quatrième :** un **écran à produire** — nommé, avec le module où il
viendra ; un **hors périmètre assumé** — écrit avec sa raison, et défendable devant le commanditaire ; une
**question à poser en revue** — parce que la réponse appartient au commanditaire, pas à l'équipe.

Un registre vide se déclare « **aucune exigence transverse sans écran** ». Il ne se laisse pas vide par
omission.

---

## 5. Ce qui doit tenir

- **chaque écran produit a sa ligne**, et chaque ligne nomme son écran comme dans le wireflow ;
- **chaque case remplie porte les trois fragments** : élément d'écran, critère visé, décision prise ;
- **chaque pilier qui concerne un écran a sa case** — remplie, ou « sans objet » avec sa raison ;
- **aucune annotation sans critère nommé** ;
- **aucune exigence transverse citée sans écran** : celles qui restent sont au registre du § 4 ;
- **aucune affirmation d'accessibilité non vérifiable** ;
- **le registre du § 4 est rempli ou déclaré vide.**

---

## 6. Bornes de l'atelier

- **Aucun écran nouveau.** La passe annote ce qui existe ; un écran qui manque va au registre, il ne se
  dessine pas ici.
- **Les parcours ne se remettent pas en cause.** Une incohérence de parcours se signale en une ligne, elle ne
  se corrige pas pendant la passe.
- **Aucune colonne ajoutée au dossier.** Les annotations rejoignent les écrans ; elles ne créent pas un
  chapitre séparé, et un paragraphe d'accessibilité ajouté à la fin du dossier ne dit rien des écrans.
- **Aucun outil n'est prescrit par cette trame** : le maquettage a été présenté au module M03, la mesure se
  fait avec l'outil de votre poste.
- **Pas de design** : ni palette, ni typographie, ni charte. La passe ne juge que ce qui se voit et se mesure.
- **Pas de test utilisateur**, pas de méthode d'observation : ce que le commanditaire comprendra se jouera à
  la revue de validation.
- **Atelier non noté** : ce qui est noté, c'est ce que le dossier en garde.

---

## Sources

Les seuils, les numéros de critère et les neuf représentations d'écran sont réunis dans la fiche mémo
**`fiche-securite-accessibilite-ecran.md`**, distribuée avec cette trame. Les référentiels cités sont :

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*, Recommendation du 12 décembre 2024 —
  <https://www.w3.org/TR/WCAG22/>
- *RGAA 4.1.2* (*Référentiel général d'amélioration de l'accessibilité*) —
  <https://accessibilite.numerique.gouv.fr/>
- *Référentiel général d'écoconception de services numériques (RGESN) 2024* —
  <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/>

Le dossier de cas DIGICHEESE est fictif ; les valeurs affichées sur les écrans viennent de sa pièce de
données de référence.
