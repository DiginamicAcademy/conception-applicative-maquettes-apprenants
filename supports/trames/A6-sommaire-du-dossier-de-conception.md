# A6 — Assembler les pièces et préparer la revue

**Cours P2 « Conception applicative et maquettes » · Jour 2 · Module M06 — Atelier intégratif : maquettes
représentatives, dossier de conception et revue de validation**

**Durée : 1 h 30, par sous-groupe.**

**Ce que ce travail vaut : la moitié de la note du cours — l'autre moitié est le QCM. Note unique par
sous-groupe, moyenne de quatre critères de poids égal (voir la grille d'évaluation remise par le formateur
lors de la revue).**

Sous-groupe : _______________________________________________

**Le livrable — un dossier de conception assemblé, et rien de plus :**

1. ses **pièces réunies dans l'ordre du sommaire** du § 1, chacune à sa place ;
2. **1 à 2 maquettes représentatives dans le corps, le reste en annexes** — un partage à opérer, pas
   un quota (§ 2) ;
3. pour chaque maquette du corps, **une page-type complète** : l'écran, ses annotations, sa ligne de
   traçabilité, la décision attendue (§ 3) ;
4. la **traçabilité consolidée**, écran par écran (§ 4), et les **justifications** des choix rédigées
   (§ 5) ;
5. la **liste des décisions** que vous demanderez en revue, écrite de façon à pouvoir être tracée (§ 6).

**Ce que cette trame est, et ce qu'elle n'est pas.** Elle fixe le sommaire de la pièce et ce qui doit tenir.
Elle ne contient **ni maquette-modèle, ni dossier type, ni exemple rempli** : aucune page de ce document ne
se recopie dans le vôtre. Les tableaux se prolongent d'autant de lignes que nécessaire — **leur nombre n'est
pas un attendu**, ni un minimum.

---

## 1. Le sommaire du dossier, pièce par pièce

Cinq pièces sont produites dans ce cours ; deux ne le sont pas. Le tableau le dit pièce par pièce, pour que
personne ne cherche dans son dossier ce que le cours n'a jamais demandé.

| Pièce du dossier de conception | Produite dans ce cours ? | D'où elle vient | Ce qu'il vous reste à faire | Où elle se trouve |
|---|---|---|---|---|
| **Architecture applicative détaillée** — couches, composants, ressources | oui | atelier A2 | la sortir de l'atelier, la légender, la rendre lisible sans vous |  |
| **Maquettes et flux de données** | oui | ateliers A3, A3 bis, A4, A4 bis, A5 | compléter les écrans du corps, ranger les autres en annexes |  |
| **Traçabilité besoin → écran → composant** | oui | ouverte en A1, tenue à chaque atelier | la consolider : une ligne par écran, aucune orpheline (§ 4) |  |
| **Justification des choix**, dont les patrons retenus et le contre-choix écarté | oui | A2 pour les trois choix et le contre-choix écarté | rédiger les justifications qui manquent (§ 5) |  |
| **Registre de décisions et procès-verbal de revue** | oui | atelier A7, juste après celui-ci | prévoir leur place au sommaire : ils s'ajoutent en fin de revue |  |
| **Schématisation des processus métier** | **non** | cours « Processus métier côté métier », suivi en amont | rien — elle n'appartient pas à ce dossier-ci |  |
| **Environnement informatique, déploiement, maintien, indicateurs de performance** | **non** | hors du périmètre de ce cours | rien — ce n'est pas la compétence travaillée ici |  |

**Trois précisions qui évitent trois malentendus.**

- Le **dossier de besoins du commanditaire** n'est pas une pièce de votre dossier de conception : c'est une
  pièce **d'entrée**, celle que vous avez dépouillée au premier atelier. Elle se **cite** dans la
  traçabilité ; elle ne s'assemble pas.
- Les deux pièces marquées « non » ne sont pas des oublis à combler en fin de journée. Si un lecteur les
  cherche, votre sommaire doit lui dire **où elles vivent**, pas les inventer.
- La pièce d'architecture est **applicative** — couches, composants, ressources. L'infrastructure
  matérielle, les connexions réseau et le stockage **ne sont pas du périmètre de ce cours** : votre
  dossier n'a pas à les détailler, et leur absence n'est pas un manque.

---

## 2. Le format du dossier : un partage à opérer, pas un quota

Le dossier attendu se présente selon un format arrêté : **1 à 2 maquettes représentatives dans le corps, le
reste en annexes**. Cette contrainte ne vient pas du cours : elle vient de la certification que le dossier prépare.
Le cours n'a aucun quota à faire respecter, et le nombre de maquettes n'est jamais compté (voir la grille
d'évaluation) — ce qui est demandé, c'est que celles du corps **portent la démonstration**.

### 2.1 Le critère de choix

Un seul critère, et il se pose écran par écran : **quel écran prouve le plus de choses à la fois ?** Les
questions ci-dessous ne désignent aucun écran à votre place ; elles mesurent ce qu'un écran est capable de
montrer à un lecteur qui n'ouvrira pas les annexes.

| Question à poser à chacun de vos écrans | Ce qu'elle révèle |
|---|---|
| Combien de lignes de traçabilité passent par cet écran ? | sa densité de besoin : un écran qui en sert trois en démontre trois |
| Porte-t-il une décision structurante (une règle de gestion, un arbitrage de périmètre) ? | ce que le commanditaire devra trancher, et donc ce que la revue doit voir |
| Combien d'états avez-vous dessinés pour lui ? | si l'écran prouve qu'on a regardé ce qui se passe quand ça se passe mal |
| Combien d'exigences transverses y sont annotées, avec leur critère ? | sa capacité à démontrer l'accessibilité, les données personnelles, la sobriété |
| Le flux de données y est-il lisible : ce qu'il affiche, ce qu'il transporte, ce qu'il ne doit pas recevoir ? | le second volet du critère du référentiel, « interfaces **et flux de données** » |
| Sert-il un rôle ou plusieurs ? | la démonstration de la séparation des droits |

### 2.2 Le partage, écrit noir sur blanc

| Emplacement | Écran ou ensemble d'écrans | Pourquoi il est là | Ce qu'il prouve |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

La colonne « Emplacement » reçoit **corps** ou **annexes**. Le tableau se prolonge d'autant de lignes que
votre dossier compte de maquettes : **il ne fixe aucun nombre de lignes au corps** — c'est le partage qui le
décide, et il se justifie ligne par ligne.

**Trois règles pour que le partage tienne.**

1. **Le corps se lit seul.** Un lecteur qui n'ouvre que lui doit pouvoir dire ce que l'application promet,
   à qui, sous quelles conditions, et ce qui reste à décider. S'il doit ouvrir une annexe pour comprendre
   une maquette du corps, le partage est à refaire.
2. **Une annexe n'est ni un refuge, ni une pénalité.** Elle range ce qui n'a pas à encombrer la
   démonstration ; elle ne dispense de rien : un écran en annexe reste **annoté, tracé et justifié** comme
   un écran du corps.
3. **Le partage se justifie.** Chaque ligne du tableau ci-dessus porte une raison. « Il ne rentrait pas » est
   une raison de mise en page, pas une raison de dossier.

---

## 3. La page-type d'une maquette au dossier

Une maquette au dossier ne s'y trouve pas comme une image : elle s'y trouve comme une **page**, avec quatre
blocs, dans cet ordre. C'est ce format qui la rend « représentative » — et c'est ce qui la distingue d'une
illustration.

| Bloc | Ce qu'il contient | Ce qui le rend recevable |
|---|---|---|
| **1. L'écran** | la maquette elle-même, avec son niveau de fidélité et **l'état qu'elle représente** | on sait de quel état on parle : nominal, vide, chargement, erreur de saisie, erreur technique, droits insuffisants, confirmation d'action irréversible |
| **2. Les annotations** | des renvois numérotés dans la maquette, et la liste qui les développe | chaque annotation porte **sa source** : une ligne de traçabilité, une exigence du dossier, un critère d'accessibilité ou de sobriété. Une annotation sans source est un commentaire |
| **3. La ligne de traçabilité** | besoin d'action du catalogue → cas d'utilisation → écran → composant ou ressource | elle est **complète** : les quatre maillons, ou celui qui manque est nommé |
| **4. La décision attendue du commanditaire** | ce que vous proposez, et ce qu'il doit trancher | c'est une **décision**, pas un avis : elle énonce ce qui est proposé et ce que le commanditaire doit décider — un avis ne se trace pas |

**Une maquette sans décision attendue est une illustration.** C'est le seul point sur lequel une page-type se
juge d'un coup d'œil : si le bloc 4 reste vide, l'écran n'a rien à faire dans le corps du dossier.

### 3.1 La page-type, vierge — à recopier une fois par maquette du corps

**Maquette n° ____ — écran : ______________________________________________**

| | |
|---|---|
| Niveau de fidélité |  |
| État représenté |  |
| Rôle(s) destinataire(s) |  |

**Annotations** — une ligne par numéro porté sur la maquette :

| N° | Ce que l'annotation montre | Sa source (ligne de traçabilité, exigence, critère) |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

**Ligne de traçabilité :**

| Besoin d'action du catalogue | Cas d'utilisation | Écran | Composant ou ressource |
|---|---|---|---|
|  |  |  |  |

**Décision attendue du commanditaire :**

- ce que je propose : ______________________________________________
- ce que vous devez trancher : ______________________________________________
- ce sur quoi vous pouvez vous appuyer pour trancher : ______________________________ (ligne de
  traçabilité, exigence, règle de gestion)

---

## 4. Consolider la traçabilité avant d'assembler

La traçabilité ne se remplit pas à la fin : elle se **vérifie** à la fin. Six trous possibles, et pour
chacun ce qu'il faut en faire — un trou nommé vaut mieux qu'un trou recouvert par une belle page.

| Le trou | Comment il se voit | Ce qu'il faut faire |
|---|---|---|
| un écran sans ligne de traçabilité | l'écran existe, personne ne sait de quel besoin il vient | le rattacher, ou le retirer du dossier |
| une ligne sans écran | le besoin d'action est tracé, mais rien ne le sert | soit un écran manque, soit le besoin n'est pas servi ici : le dire |
| un état sans critère d'acceptation | l'état est joli, mais aucun critère ne l'avait annoncé | le rattacher à son critère, sinon il ne se défend pas |
| une annotation sans source | l'annotation dit « important », sans dire pour qui ni pourquoi | la sourcer, ou la supprimer |
| une décision demandée qui est un avis | « qu'en pensez-vous ? », « est-ce que ça vous plaît ? » | la reformuler en décision : ce qui est proposé, ce qui est à trancher |
| une justification par préférence | « c'est plus moderne », « c'est plus clair » | la refaire par une contrainte : besoin, sécurité, existant (§ 5) |

**Une ligne par écran.** C'est la règle du cours depuis le premier atelier et elle ne change pas ici : ce
n'est pas la maquette qui fait d'un dessin une pièce de conception, c'est sa ligne de traçabilité.

---

## 5. Les justifications à rédiger

Une justification répond à une contrainte, jamais à un goût. Trois familles d'arguments, et un choix se
défend par l'une des trois :

| Famille | La justification commence par… | Ce qui la rend faible |
|---|---|---|
| **le besoin** | un besoin du dossier, cité | « l'utilisateur veut… » sans pièce qui le dise |
| **la sécurité** | une exigence de confidentialité, d'intégrité, de disponibilité ou de traçabilité | « c'est plus sûr » sans dire ce qui serait exposé sinon |
| **l'existant** | ce que l'application en place impose, interdit ou recommande | « on repart de zéro » ou « on garde tout » |

**Le contre-choix écarté fait partie de la justification.** Vous l'avez produit à l'atelier A2 : il vient au
dossier avec la raison de son écartement. Un choix qui n'a pas de contre-choix n'a pas été arbitré — il a été
suivi.

---

## 6. Préparer les décisions de la revue

La revue qui suit cet atelier n'est pas une présentation (voir la trame A7 et la grille de revue). Elle est
**formative** : ni le registre ni le procès-verbal qui en sortent ne sont notés — ce sont des pièces du
dossier, pas une note. Ce que vous préparez ici, ce sont les **décisions** que vous allez demander, une par
écran du corps, prêtes à être tracées.

| Écran | Décision demandée | Ce que je propose | Sur quoi le commanditaire peut s'appuyer |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Deux tests avant de considérer une ligne comme prête.**

- Si la réponse peut être « oui, c'est joli » sans que rien ne change dans le dossier, ce n'est pas une
  décision : c'est un avis.
- Si la question ne renvoie à aucune ligne de traçabilité ni à aucune exigence, elle ne se défendra pas en
  revue : c'est le moment de la reformuler, pas celui de la poser.

---

## 7. Ce qui doit tenir

- **chaque écran du dossier est traçable, annoté et justifié** — y compris ceux qui sont en annexes ;
- **chaque question posée au commanditaire attend une décision, pas un avis** ;
- le dossier s'ouvre sur un **sommaire qui dit, pièce par pièce, ce qui est produit ici et ce qui vient
  d'ailleurs** ;
- le **partage corps / annexes est justifié écran par écran**, par ce que l'écran prouve ;
- une maquette du corps sans **décision attendue** n'est pas une page de dossier : c'est une illustration.

**Ce qui n'est pas demandé** : un nombre d'écrans, un nombre de maquettes au dossier, un niveau de finition
graphique, une mise en page soignée, un outil particulier. On assemble un dossier qui permet de **décider et
d'implémenter** ; on ne prépare pas un concours de maquettes.
