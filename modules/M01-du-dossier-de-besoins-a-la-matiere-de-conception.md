# M01 — Du dossier de besoins à la matière de conception

**Cours P2 « Conception applicative et maquettes »** · Série Gestion de projet (Diginamic). Ce module ouvre les deux jours du cours : il ne suppose
aucun livrable antérieur. Il installe la chaîne que les cinq modules suivants ne feront que remplir —
l'architecture applicative (M02), les maquettes (M03 et M04), les exigences transverses (M05) et le
dossier de conception (M06). La modélisation des processus métier, elle, reste en amont, au cours 4 :
ce module n'en refait pas, il en reçoit les cas d'utilisation.

*Cas fictif : l'entreprise, les personnes et les incidents du dossier sont inventés.*

## Sigles

| Sigle | Développé |
|---|---|
| BC03 | Bloc de compétences 3 du RNCP 40573, « Concevoir et développer une application informatique » |
| CDC | Cahier des charges |
| ENF | Exigence non fonctionnelle |
| RGPD | Règlement général sur la protection des données |
| RNCP | Répertoire national des certifications professionnelles |

## Ancrage RNCP 40573 — BC03 « Concevoir et développer une application informatique »

Le référentiel national des certifications professionnelles (RNCP) 40573 porte le bloc de compétences
3 (**BC03**). La compétence que ce module travaille dans ce bloc est **« Concevoir une architecture
applicative »** ; sa formulation est citée ci-dessous **sans retouche** :

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

**Pont méthode → compétence.** Ce module porte le segment « **en analysant les besoins fonctionnels et
les exigences de sécurité** ». Il ne conçoit encore rien : il transforme un dossier écrit par un
commanditaire en une matière exploitable — qui agit, sous quelles limites, pour quel résultat visible —
et il en tient la preuve dans une table de traçabilité. Sans cette matière, les maquettes des modules
suivants n'ont rien à représenter ni à défendre.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. **lire** un dossier de besoins en quatre passes et noter ce que chaque passe doit produire ;
2. **distinguer** un acteur, un rôle et un droit, et reconnaître un interdit explicite dans un texte
   qui ne le présente pas comme tel ;
3. **ranger** ce que le dossier énonce en besoins fonctionnels et en contraintes, sans transformer une
   contrainte en fonctionnalité ;
4. **écrire** une user story dont les trois critères d'acceptation sont observables à l'écran ;
5. **ouvrir et tenir** une ligne de traçabilité qui cite sa source dans le dossier.

La chaîne est simple, et elle se récite une fois : un **besoin** écrit par le commanditaire devient
une **action** attendue, cette action devient un **écran**, l'écran devient un **composant** qui doit
exister dans l'architecture. Les deux jours suivent cet ordre ; ce module en pose le premier maillon,
et il le pose avec ses preuves, parce qu'un maillon suivant sans citation ne vaut rien.

## 1. Ce qu'un dossier de besoins contient — et ce qu'il ne contient pas

Un dossier de besoins n'est pas un CDC (cahier des charges). Le CDC est un document de projet, relu,
structuré, dont chaque clause se discute ; le dossier de besoins est ce que le commanditaire a sous la
main — notes de réunion, propos recopiés de l'oral, description du travail d'aujourd'hui, liste de
souhaits, contraintes en vrac, annexes dont certaines manquent. Le vôtre (pièce `05`) se présente
exactement ainsi, et il l'annonce lui-même.

On ne le lit donc pas linéairement. On le lit en **quatre passes**, et chaque passe doit produire des
**notes**, pas une impression.

**Passe 1 — vue d'ensemble.** Que veut le commanditaire, en une phrase ? Qu'est-ce qu'il refuse
explicitement ? Les deux se trouvent dans les premières pages : le mot d'ouverture, la liste des
souhaits, la liste des refus. Une phrase qui ne tient pas sur une ligne annonce un projet que personne
n'a encore cadré.

**Passe 2 — acteurs et rôles.** Qui agit, sur quoi, pour qui — et qui n'entre jamais dans
l'application. Cette passe produit la matière de la section 2.

**Passe 3 — parcours en langage métier.** Le dossier raconte le travail dans les mots de la maison,
jamais dans ceux de l'informatique, et il faut conserver ces mots : dans le cas, « commande »,
« ligne de commande », « objet », « colisage » ont un sens précis, donné par le vocabulaire de
l'entreprise (01 § 7), et un écran qui les renomme se fait rejeter. Cette passe produit la liste des
parcours, chacun avec son chemin normal **et** son chemin d'erreur quand le dossier le raconte.

**Passe 4 — contraintes.** Cette passe se relit **toujours deux fois**. C'est là que se cachent les
exigences non classées : un dossier rédigé par un commanditaire mêle aux souhaits des exigences de
sécurité, des contraintes de réseau, des règles de conservation, sans les ranger ni les nommer. Une
première lecture les voit passer ; la seconde les attrape. Ce que vous ne notez pas là ressortira en
revue, sous la forme d'un « et la confidentialité, vous y avez pensé ? ».

**Ce qu'un dossier de besoins ne contient jamais** : ni liste d'écrans, ni ordre de priorité, ni modèle
de données de la cible, ni maquette. Il peut en revanche nommer l'existant : le vôtre porte en annexe la
liste des tables de l'application d'aujourd'hui, telle que le cabinet l'a donnée — partielle et non
vérifiée. Nommer ce qui existe n'est pas décrire ce qu'il faut. Ce que le dossier ne porte jamais, c'est
le modèle de la cible — quelles tables, quelles clés, quelles relations, pour quel usage. Ce n'est pas
une lacune à signaler comme un manque : c'est la frontière exacte du travail qui commence. Le document
s'arrête où votre conception démarre — et si vous cherchez dans le dossier la réponse à une question de
conception, vous ne la trouverez pas : vous trouverez de quoi la poser.

## 2. Acteurs, rôles et droits

Trois mots qu'on emploie l'un pour l'autre et qui ne se recouvrent pas.

- L'**acteur** est celui qui agit. Il peut être hors de l'application — un livreur, un producteur — et
  il compte quand même, parce qu'un écran devra peut-être préparer son travail.
- Le **rôle** est ce que l'application autorise. C'est le rôle, et non la personne, qui se configure.
- Le **droit** est une ligne : un acte, et une réponse (autorisé, interdit, non prévu).

La confusion entre les trois est la première cause d'écran faux : un écran dessiné pour une personne
cesse d'être juste dès qu'un remplaçant arrive ou qu'une absence réorganise la journée. Le dossier du
cas donne d'ailleurs les deux échelles en même temps — l'entreprise compte **dix personnes** et la
cible ne prévoit que **trois comptes** (00 § 1.2), parce que les autres travaillent sur papier. Un
acteur du dossier n'est donc pas forcément un compte de l'application : c'est une information de
conception, pas un détail.

**Le signe qu'un dossier est lisible** : chaque rôle porte **au moins un interdit explicite** — une
phrase qui dit ce qu'il ne doit ni voir ni faire. Sans interdit, il n'y a pas de droit, il y a une
intention. Et un interdit formulé en creux vaut un interdit formulé en toutes lettres : un geste que
l'organisation rend impossible à un moment donné, une habilitation jamais citée, un « on se débrouille »
qui tient lieu de règle — il faut seulement le traduire en acte.

Deux distinctions à garder quand vous lirez le tableau des droits de la pièce `02` (§ 4) :

- **« Non » et « non prévu » ne sont pas la même chose.** « Non » est un interdit écrit ; « non prévu »
  dit que la fonction existe et que personne n'a écrit qui peut l'exercer. Le second est une question
  posée à la conception, pas une permission accordée.
- **Un tableau de droits décrit des droits, pas des usages.** Entre la ligne écrite et la journée
  réelle, il y a l'organisation : une absence, un remplaçant, une urgence. Un écart constaté n'est pas
  une erreur à corriger dans votre coin : c'est une question à poser, et peut-être un acte à écrire et
  à tracer.

**Ce que cette passe doit produire, pour chaque rôle** : sa mission en une ligne, ce qu'il doit pouvoir
faire, ce qu'il ne doit ni voir ni faire, et **la phrase du dossier qui le dit**. Une ligne de droits
sans citation est une supposition.

## 3. Besoins fonctionnels et contraintes

Un **besoin fonctionnel** dit ce que l'application doit permettre : saisir une commande, la corriger,
consulter un stock, établir une facture. Une **contrainte** ne permet rien : elle **borne ce que vous
avez le droit de concevoir** — un débit réseau, une heure limite, une règle de conservation, un
matériel ancien, un budget.

La confusion coûte cher dans les deux sens. Une contrainte prise pour une fonctionnalité produit un
écran qui affiche un réglage là où il fallait une règle. Une fonctionnalité prise pour une contrainte
fait disparaître un besoin du périmètre sans que personne l'ait décidé.

**Un refus est un cadrage.** Quand le commanditaire écrit ce qu'il ne veut pas, il ne décrit pas une
absence : il trace une limite de périmètre. Le brief du cas le dit lui-même de ses propres refus — ils
valent autant que ses demandes : « À charge de les discuter, pas de les prendre pour des exigences »
(01 § 6). Un refus se note comme une contrainte, jamais comme un oubli.

**Un besoin sans ordre de grandeur ne se conçoit pas.** Le dossier livre les volumes élémentaires, et
ce sont eux qui décident de la forme d'un écran : **45 commandes par jour ouvré**, **90 en pointe**,
**5,5 lignes par commande en moyenne, de 1 à 14** (00 § 2.2) — soit environ 250 lignes saisies par
jour. Une liste de quinze lignes et une saisie de deux cent cinquante lignes dans la journée ne sont
pas le même objet à concevoir. Tant que le chiffre n'est pas posé, la maquette est une impression.

Ce module **consomme** les ENF (exigences non fonctionnelles) sans les réenseigner : leur typologie et
leur chiffrage ont été travaillés au cours 3 — cahier des charges technique, données personnelles
(règlement général sur la protection des données, RGPD), accessibilité. Ici, on les **reconnaît** dans
un texte qui ne les a pas classées, on les range par famille, et on les traite pour ce qu'elles sont :
des contraintes qui s'imposeront à chaque écran, que le M05 reprendra une par une.

## 4. User stories et critères d'acceptation

Une **user story** (récit utilisateur) est une phrase qui tient un besoin du point de vue de celui qui
l'exerce : « en tant que [rôle], je veux [action], afin de [résultat] ». Elle ne décrit pas un écran,
elle décrit une intention. C'est ce qui la rend utile : le même besoin peut recevoir plusieurs écrans,
et c'est la maquette qui tranchera — mais elle ne tranchera jamais du besoin.

Ce qui rend une story vérifiable, ce sont ses **critères d'acceptation**, écrits au format
« **Étant donné** … **quand** … **alors** … ». Trois suffisent, et ce sont toujours les mêmes familles.

| Critère | Ce qu'il décrit | Ce qu'il produira plus tard |
|---|---|---|
| nominal | le déroulement attendu, de bout en bout | le parcours et l'état d'écran par défaut (M04) |
| erreur | ce qui doit se passer quand la saisie ou l'action est fautive | les états d'erreur, de reprise et de confirmation (M04) |
| sécurité | ce que le rôle ne doit pas voir, obtenir ou laisser derrière lui | les écrans restreints, le masquage, la journalisation (M05) |

Le déplacement d'usage est là, et il fait tout le cours : **les critères d'acceptation sont la matière
première des états d'écran** du M04 — nominal, erreur, sécurité — et la matière première des
annotations du M05. C'est aussi le premier maillon de la traçabilité, et c'est pourquoi on les écrit
en atelier plutôt que de les garder en tête.

La règle qui en découle : **un critère qui ne se voit pas à l'écran n'est pas un critère
d'acceptation, c'est un vœu.** « L'application doit être sécurisée » n'en est pas un. « Quand un
responsable ouvre la demande d'un agent qui n'est pas dans son équipe, l'écran affiche la mention
*accès restreint* et n'offre aucun bouton de décision » en est un — il nomme un rôle, un cas, et ce qui
se voit. Le second se dessine, se contrôle et se discute ; le premier, non.

## 5. La chaîne de traçabilité

Quatre objets, chaînés : **besoin d'action** du catalogue → **cas d'utilisation** (cours 4, modélisation
des processus) → **écran** → **composant ou ressource** (M02).

Le catalogue du dossier (`07`) numérote les besoins d'action par famille : `T-` pour le préalable
commun (transverse aux trois rôles), `A-` pour l'Administratrice, `C-` pour l'Opérateur Colis, `S-` pour
l'Opérateur Stock. C'est votre point d'entrée, et il est bien fait : il nomme des actions, jamais des
écrans — parce qu'un écran peut porter plusieurs actions, et qu'une action peut traverser plusieurs
écrans. Les codes que portent les fiches — `F` pour les fonctionnalités du cahier des charges, `P` pour
les processus — sont expliqués en tête du catalogue : ils renvoient à des références tenues par l'équipe
projet, qui ne se distribuent pas et qu'on ne reconstitue pas.

La table se tient **une ligne par écran**, avec quatre colonnes au minimum.

| Source citée dans le dossier | Écran | Composant ou ressource | Décision |
|---|---|---|---|
| l'action du catalogue **et** la phrase du dossier qui la fonde | le nom de l'écran, quand il existera | ce qui sert l'écran (M02) | ce qui reste à trancher |

C'est cette table — et non le dessin — qui fait d'une maquette une **pièce de conception**. Un dessin
isolé ne se discute que sur son apparence ; une ligne de traçabilité oblige à répondre à « pourquoi cet
écran existe » par une citation du dossier. La table se remplit jusqu'au M06, où elle devient le cœur
du dossier de conception et le premier des quatre critères de sa grille : une ligne vide en fin de
cours est une maquette qui ne se défend pas.

Elle se remplit **dans l'ordre inverse de la facilité** : d'abord la source (elle est écrite), ensuite
l'écran, enfin le composant. Commencer par l'écran, c'est dessiner d'abord et justifier après — l'ordre
exact que la revue de validation du M06 démonte en dix minutes.

## 🎬 Démo — dépouiller à voix haute un dossier d'un autre cas

La démonstration dépouille devant vous un dossier de **demande d'outil de gestion des ressources humaines**
— un autre cas que celui du cours, volontairement : on montre une lecture, jamais la réponse de votre
atelier.

Trois gestes, dans cet ordre.

1. **Déduire les acteurs d'un texte qui ne les nomme pas.** Le dossier parle de « l'équipe », de « la
   direction », de « celui qui reçoit les demandes » : trois formulations, trois acteurs distincts,
   aucun n'est écrit comme un rôle. Chaque acteur retenu est énoncé à voix haute avec la phrase qui le
   porte.
2. **Repérer un interdit formulé en creux.** Une phrase anodine — une contrainte d'organisation qui
   rend un geste impossible à un moment donné, une habilitation jamais citée, un « on se débrouille »
   — se traduit en acte interdit ou en question ouverte. Le commentaire porte sur le raisonnement, pas
   sur la conclusion.
3. **Annoncer ce qu'on n'a pas trouvé.** À la fin sont listés les manques à relever
   auprès du commanditaire : une annexe annoncée et absente, un volume jamais donné, un acteur sans
   droit écrit. Un dépouillement qui ne produit aucune question n'a pas été fait.

## Atelier A1 — Dépouiller le dossier et poser la chaîne (45 min)

> **Pièce du dossier de conception alimentée** : la traçabilité besoin → écran → composant, dans ses
> premières lignes — elle sera complétée jusqu'au M06.

En 45 minutes, avec le dossier de besoins du cas et le catalogue d'écrans que vous avez en main, votre
sous-groupe produit trois choses.

1. **Les acteurs et leurs droits** — un tableau par rôle : sa mission en une ligne, ce qu'il doit
   pouvoir faire, ce qu'il ne doit ni voir ni faire.
2. **Une user story par rôle, à trois critères** — un nominal, un d'erreur, un de sécurité, au format
   « étant donné … quand … alors … ».
3. **Les premières lignes de la table de traçabilité** — une ligne par écran que vous jugez nécessaire
   à cette story, avec sa source citée.

**Ce qui doit tenir** :

- chaque rôle porte **au moins un interdit explicite**, adossé à une phrase du dossier ;
- chaque user story porte **un critère de sécurité** qui se voit à l'écran ;
- chaque ligne de traçabilité **cite sa source** — la pièce et la phrase, pas « le dossier dit que » ;
- ce que vous n'avez pas trouvé est **posé en question**, jamais comblé par une supposition.

**Ce qui n'est pas demandé** : un nombre d'écrans, une mise en forme, un portrait d'utilisateur
complet. Le rendu est un texte et un tableau ; la maquette vient au M03.

Cette production reste **non notée** : elle est reprise et complétée jusqu'au M06, où le dossier
assemblé, lui, est évalué.

