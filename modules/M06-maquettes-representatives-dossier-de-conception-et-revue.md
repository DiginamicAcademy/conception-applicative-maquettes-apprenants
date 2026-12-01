# M06 — Atelier intégratif : maquettes représentatives, dossier de conception et revue de validation

*Cours P2 « Conception applicative et maquettes » · Série Gestion de projet (Diginamic). Dernier module du cours : il n'apporte aucune méthode nouvelle, il fait tenir ensemble les pièces produites depuis la veille et il obtient une décision. Ce qui le précède : le dossier de besoins et la chaîne de traçabilité (M01), l'architecture applicative (M02), le zoning et le Lo-Fi (*low fidelity*, basse fidélité) au M03, les parcours, les états et le Mid-Fi (*mid fidelity*, fidélité moyenne) au M04, la passe transverse accessibilité, données personnelles et sobriété (M05). Ce qu'il prépare : la clôture de la journée, la remise du questionnaire, puis la construction de l'application validée.*

## Sigles

| Sigle | Développé |
|---|---|
| RNCP | Répertoire national des certifications professionnelles |
| BC03 | bloc de compétences n° 3 du RNCP 40573 |
| API | *Application Programming Interface*, interface de programmation applicative |
| Lo-Fi | *low fidelity*, basse fidélité |
| Mid-Fi | *mid fidelity*, moyenne fidélité |
| RGPD | Règlement général sur la protection des données |
| PSH | personne en situation de handicap |
| WCAG | *Web Content Accessibility Guidelines*, règles pour l'accessibilité des contenus web |
| RGAA | Référentiel général d'amélioration de l'accessibilité |
| RGESN | Référentiel général d'écoconception de services numériques |
| QCM | questionnaire à choix multiples |
| PV | procès-verbal |

## Ancrage RNCP 40573 (*Répertoire national des certifications professionnelles*) — BC03 (*bloc de compétences n° 3*) « Concevoir et développer une application informatique »

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

**Pont méthode → compétence.** Les cinq modules précédents ont produit la matière ; celui-ci porte la fin de la phrase, celle qui décide de la valeur du reste : des maquettes **représentatives**, qui **facilitent la validation**, d'un projet **validé par le commanditaire**. Une maquette que personne n'a validée n'est pas une maquette représentative : c'est une proposition.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. **Distinguer** les pièces d'un dossier de conception, dire lesquelles ce cours produit et lesquelles viennent d'ailleurs, et ne pas chercher dans son dossier une pièce qui n'était pas demandée.
2. **Assembler** un dossier où chaque maquette porte son écran, ses annotations, sa ligne de traçabilité et la décision attendue du commanditaire.
3. **Opérer** le partage entre le corps du dossier et ses annexes, en justifiant le choix des maquettes retenues.
4. **Conduire et subir** une revue de validation : demander une décision explicite écran par écran, l'enregistrer dans un registre, la restituer dans un PV (*procès-verbal*).
5. **Répondre** à une question du commanditaire par une ligne de traçabilité ou une exigence, et non par une préférence.

> L'atelier A6 produit la pièce notée. La revue A7 est **formative** : elle se joue pour être vécue, elle n'entre pas dans la note et n'est pas un critère de la grille.

## Contenu

### 1. Ce qu'est un dossier de conception, et ce que ce cours en produit

Un dossier de conception n'est pas un album de maquettes. C'est l'ensemble des pièces qui permettent à quelqu'un qui n'a pas suivi les deux journées de **construire** l'application et de **savoir pourquoi elle est faite ainsi**. Deux questions y trouvent leur réponse, et aucune autre : que faut-il construire ; pourquoi de cette façon plutôt que d'une autre.

Un dossier se lit seul. Ce qui n'existe qu'à l'oral — l'hésitation, l'arbitrage de couloir, la raison qu'on avait en tête — n'y est pas, et ne compte donc pas.

| Pièce du dossier | Produite ici ? | D'où elle vient | Ce qu'elle permet de décider |
|---|---|---|---|
| Architecture applicative détaillée : couches, composants, interactions, ressources API (*interface de programmation applicative*) | **oui** | A2 | ce que chaque écran peut promettre, et à quel prix |
| Maquettes et flux de données : écrans, états, parcours, annotations | **oui** | A3, A3 bis, A4 et A4 bis ; annotées en A5 | ce que l'utilisateur voit, et par où la donnée passe |
| Traçabilité besoin → écran → composant | **oui** | ouverte en A1, consolidée en A6 | pourquoi cet écran existe, et à quelle source il répond |
| Justification des choix (dont les patrons retenus et le contre-choix écarté) | **oui** | A2, complétée en A6 | pourquoi cette architecture, ce qui a été écarté et pour quelle raison |
| Registre et PV de validation | **oui** | A7 | qui a décidé quoi, quand, et sous quelle réserve |
| Schématisation des processus métier | non | cours « Processus métier côté métier » | — |
| Environnement informatique, déploiement, maintien, indicateurs de performance | non | hors du périmètre de ce cours | — |

**Ce tableau est aussi une consigne négative.** Les deux dernières lignes ne sont pas des oublis à réparer : elles nomment ce que ce cours ne demande pas. Personne n'a à chercher dans son dossier une pièce qui n'a jamais été commandée — ni à croire qu'il rend un dossier incomplet parce qu'une pièce voisine y manque.

**Le test du lecteur.** Le dossier est écrit pour quelqu'un qui n'a pas suivi les deux journées : un développeur qui arrivera dans six mois, un commanditaire, un tiers qui reprend le projet. S'il peut refaire le raisonnement — pourquoi cet écran, pourquoi cette architecture, pourquoi cette décision attendue et pas une autre — le dossier tient. S'il doit poser la question, la pièce qui manquait est identifiable : c'est celle-là qu'on complète, et non l'ensemble qu'on réécrit.

**Ce que le dossier n'est pas.** Ce n'est pas un cahier des charges : il ne fixe ni les technologies, ni les conditions d'exploitation, ni les engagements de service, et il ne remplace aucune des pièces voisines. Ce n'est pas un récit de la démarche : on n'y raconte ni les réunions, ni les hésitations, ni l'ordre dans lequel le travail s'est fait. Ce n'est pas un support de présentation : ce qui n'existe qu'à l'oral n'y est pas, et ce qui y est doit tenir sans personne pour le commenter.

**Pourquoi c'est ce livrable qui porte la compétence.** Le référentiel ne demande pas des maquettes : il demande des maquettes **représentatives** qui **facilitent la validation** et **l'implémentation** d'un projet **validé par le commanditaire**. Ces quatre exigences ne s'obtiennent pas écran par écran ; elles s'obtiennent en assemblant les pièces et en obtenant une décision. Un sous-groupe qui a produit de bons écrans mais ne peut pas montrer sur quelle source chacun s'appuie n'a pas encore produit de maquette représentative — il a produit des dessins justes.

### 2. Anatomie d'une page de maquette dans le dossier

Une maquette entre au dossier par une **page**, pas par une image. La page porte quatre éléments, et l'absence d'un seul change la nature du document : **l'écran**, ses **annotations**, sa **ligne de traçabilité** — complétée du **tableau de flux** de l'écran — et la **décision attendue**.

- **L'écran** — le dessin produit en atelier, avec ses états : nominal, vide, chargement, erreur de saisie, erreur technique, droits insuffisants, confirmation d'action irréversible. Un écran qui ne montre que son état nominal ne dit pas comment il se comporte.
- **Les annotations** — numérotées, et chacune nomme ce qu'elle vise : un droit du rôle, un état, une exigence transverse. Une annotation qui commente l'esthétique ne s'annote pas : elle se supprime.
- **La ligne de traçabilité** — la source, citée dans le dossier : le besoin d'action du catalogue, l'exigence de sécurité, la fonctionnalité. C'est le seul élément qui relie la page à la matière des deux journées. Elle ne s'arrête pas à la source : pour l'écran que la page présente, elle porte le **tableau écran → ressource → table** — la ressource qui sert cet écran, telle que la liste des ressources d'A2 l'a établie, et la table du dossier qu'elle lit ou écrit. Ce tableau est **obligatoire sur la page** : c'est lui qui rend vérifiable ce que le module des parcours enseigne sur les flux (M04, § 3), et sans lui le lecteur voit un dessin sans savoir par où passe la donnée.
- **La décision attendue** — la question posée au commanditaire, formulée pour recevoir une réponse : validé, validé sous réserve, refusé.

**C'est le quatrième élément qui rend une maquette représentative** au sens du référentiel. Une maquette sans décision attendue est une illustration : elle montre, elle ne fait rien décider. Et une maquette dont la question est « qu'en pensez-vous ? » ne fait pas mieux : elle demande un avis, et un avis ne se trace pas.

Une décision attendue nomme trois choses : l'écran concerné, ce qu'elle engage (un droit, un état, un enchaînement), et ce qu'elle n'engage pas. Elle ne propose pas deux possibilités dont on pourrait vouloir les deux — ce serait reporter la décision sur celui qui répond.

**La convention de numérotation est ce qui rend la page lisible.** Chaque annotation porte un numéro, et ce numéro se retrouve à l'identique dans la ligne de traçabilité et dans le renvoi vers la ressource : le lecteur qui bute sur l'annotation 3 sait où chercher, et celui qui relit la table de traçabilité sait quel écran va la voir. Une page dont les annotations ne sont pas numérotées oblige à écrire « le bouton en haut à droite » — une description qui ne se cite pas et qui ne se retrouve pas d'une version à l'autre.

**Une page se juge sans son auteur.** Le test est simple : si le commanditaire doit demander « qu'est-ce que vous attendez de moi, exactement ? », la décision attendue était mal écrite. Elle se relit comme on relit une question posée à l'écrit : la réponse doit être possible, et son format doit être connu d'avance.

**Les pages se ressemblent, et c'est voulu.** Une page par écran, quatre éléments dans le même ordre, partout dans le dossier. Ce n'est pas une manie de présentation : c'est ce qui permet au lecteur de comparer deux écrans sans réapprendre où chercher. Un dossier dont chaque page est composée à sa façon se lit deux fois plus lentement, et le temps du lecteur est le seul budget qui compte ici.

### 3. 🎬 Démonstration — une page tenue en dossier

**L'artefact de la démonstration : une page de maquette complète, montée sur un écran qui n'est pas celui de votre atelier** — l'écran de saisie d'une demande de congés d'un cas de démonstration, avec trois annotations numérotées, sa ligne de traçabilité et la question posée au commanditaire.

La démonstration est une **soustraction**, et c'est tout son intérêt. Elle montre la page entière, puis retire la ligne de traçabilité et relit la page à voix haute : il ne reste qu'un dessin, qu'on peut trouver joli ou laid, et sur lequel personne ne peut décider. Elle retire ensuite les annotations : plus personne ne sait ce que l'écran protège ni ce qu'il masque. Elle retire enfin la question : on ne sait plus ce qu'on attend de celui qui lit.

**Pourquoi une démonstration courte, et une seule page.** Le geste à montrer est bref parce qu'il ne s'agit pas de produire un dossier devant vous : il s'agit de montrer ce qui se perd quand un des quatre éléments manque. Une page suffit, et l'exemple n'est pas votre cas — c'est ce qui vous laisse regarder le geste au lieu de comparer votre travail à un modèle.

**Ce que la démonstration ne fait pas.** Elle ne remplit pas le dossier de votre sous-groupe et elle n'utilise aucun de vos écrans. Si votre écran pivot ressemble à celui-ci, il n'y a rien à recopier : une page se juge à ce qu'elle permet de décider, pas à sa ressemblance avec l'exemple.

### 4. Le format du dossier : un partage à opérer, pas un quota

Le dossier se présente selon un format arrêté : **1 à 2 maquettes représentatives dans le corps, le reste en annexes**.

Ce n'est pas un quota, et ce n'est pas une limite au travail fourni. C'est un **partage à opérer**, et ce partage est un acte de conception à part entière.

- **Le corps porte la démonstration.** Assez de pages pour qu'un lecteur suive le raisonnement du besoin jusqu'à l'écran, et pour qu'il puisse décider sur pièce. Ni un catalogue d'écrans, ni un résumé de la démarche.
- **Les annexes portent le reste, complet.** Tous les écrans produits, tous les états, toutes les annotations. Rien ne se perd en passant en annexe : ce qui change, c'est la place, pas le contenu.
- **Une annexe n'est ni un refuge ni une pénalité.** Y ranger un écran n'est pas s'en débarrasser ; c'est dire qu'il ne porte pas la démonstration principale — et c'est une information utile au lecteur.

**Le critère de choix tient en une question : quel écran prouve le plus de choses à la fois ?** Un écran qui porte à lui seul un droit, un état et une exigence transverse, et dont le parcours traverse plusieurs rôles, en dit plus long que trois écrans simples. Ce critère ne se transforme pas en choix type : il n'y a pas deux écrans qu'il faudrait toujours mettre au corps, il y a un raisonnement à tenir et à écrire dans le dossier.

**Le partage s'écrit.** Le dossier dit pourquoi ces maquettes-là sont au corps. Et une annexe qu'on ne cite pas n'existe pas : le corps y renvoie par leur numéro, sans quoi le lecteur ne saura pas qu'elles sont là.

**Ce que le format ne mesure pas.** La grille ne compte jamais le nombre de maquettes : elle vérifie que celles du corps sont représentatives — annotées, tracées, justifiées. Un dossier qui met deux maquettes au corps et douze en annexes n'est pas plus pauvre qu'un dossier qui en met cinq au corps : il a opéré un partage, et il l'a écrit.

**L'erreur symétrique : tout mettre au corps.** Elle est fréquente, et elle vient d'une bonne intention — ne rien cacher. Un dossier qui verse tous ses écrans dans le corps ne démontre plus rien : il fait travailler le lecteur, qui doit trouver seul où se joue la décision. Le corps n'est pas la place des écrans qu'on aime le plus ; c'est la place de ceux qui font décider.

**Ce que le partage change pour le lecteur.** Il lui dit où lire. Un dossier dont le corps est choisi se parcourt : on y suit un raisonnement, puis on descend en annexe vérifier un détail. Un dossier qui n'a pas opéré de partage se consulte au hasard, et c'est celui qui décide qui paie le temps perdu.

**Ce que le partage coûte à écrire.** Une demi-page, à l'ouverture du dossier : pourquoi ces maquettes-là sont au corps, ce que les annexes contiennent, et comment on y accède. Ce n'est pas un ornement de sommaire ; c'est la preuve que le partage a été décidé plutôt que subi — un dossier dont le corps s'est rempli au fil de l'eau ne sait pas expliquer son propre choix.

### 5. La revue de validation n'est pas une présentation

Ce qui se joue ici n'est pas de convaincre : c'est de **faire décider**. Une présentation se termine par des applaudissements ou des remarques ; une revue se termine par des décisions écrites, chacune avec un nom en face.

Le protocole tient en cinq temps.

1. **Le contexte** — le problème du dossier, en trois phrases : ce qui ne va pas aujourd'hui, pour qui, et ce que cela empêche.
2. **Le parcours** — l'enchaînement d'écrans tel qu'il a été dessiné au M04, du premier au dernier, avec ses retours et ses impasses.
3. **Les choix et leurs raisons** — l'architecture du M02, ce qu'elle impose à l'écran, la continuité avec l'interface en place conservée au M03.
4. **La demande de décision** — écran par écran, dans la forme du § 2.
5. **Les retours** — ce qui revient, et sous quelle des deux formes du § 7.

Chaque temps prépare le quatrième. Si le quatrième n'arrive pas, la revue a échoué, même si elle s'est bien passée : une revue agréable dont personne ne sort décidé n'a rien produit.

**Le temps se défend mal.** Il est fréquent que les trois premiers temps mangent celui qui restait : le contexte s'étire, le parcours se commente écran par écran, les raisons deviennent un historique de la veille. C'est le quatrième temps qui paie, et c'est celui pour lequel la revue existe. Un sous-groupe qui n'a pas obtenu sa décision n'a pas « manqué de temps » : il a laissé le temps partir ailleurs.

**Trois décisions, et trois seulement : validé, validé sous réserve, refusé** — chacune avec son motif et le nom de qui décide. Une réserve nomme le point qui la lève. Un refus dit ce qui manquait, sans quoi il ne se rattrape pas.

| Décision | Ce qu'elle engage | Ce qui s'écrit au registre |
|---|---|---|
| **Validé** | l'écran est acquis tel qu'il est dessiné, avec ses états et ses annotations ; il passe à la construction | l'écran, la date, le nom de qui décide |
| **Validé sous réserve** | l'écran est acquis, mais un point nommé doit être traité ; la réserve n'est pas un « oui » mou, c'est une condition | le point qui lève la réserve, et ce qui se passe s'il n'est pas levé |
| **Refusé** | l'écran, ou le choix qu'il porte, n'est pas retenu ; il retourne en conception, avec un motif | ce qui manquait, et par quoi l'écran doit être remplacé |

**Ce que la distinction évite.** « Validé sous réserve » n'est pas une politesse : c'est la seule des trois décisions qui crée une dette, et une dette qui n'a pas de point de levée identifié ne se paie jamais. Une réserve acceptée sans savoir ce qui la lève est un refus qu'on n'a pas eu le courage d'écrire — et le dossier la portera jusqu'à la construction.

Le tableau de suivi des retours devient un **registre de décisions** : une ligne par maquette, avec l'écran, la décision, le motif, qui décide, la date et la suite. Ce registre n'est pas un compte rendu de réunion : c'est la pièce qui dit ce qui est acquis et ce qui ne l'est pas. Il se tient pendant la revue, pas après.

**Qui décide, et de quoi.** Le commanditaire décide du **périmètre** : ce qui entre, ce qui sort, ce qui attend. Il ne tranche pas votre découpage en couches, ni le choix d'une ressource, ni l'ordre d'un parcours — il peut les contester, et c'est même utile qu'il le fasse ; mais la décision qu'il prend, et qu'on trace sous son nom, porte sur ce que l'application doit faire, pas sur la manière de la concevoir.

**Comment la revue se joue ici.** Le commanditaire est joué par une seule personne, qui tient ce rôle du début à la fin. Le commanditaire décide et signe ; votre sous-groupe trace. Le temps attribué à chaque sous-groupe est arrêté en séance, selon les sous-groupes présents.

**Qui tient le registre, dans le sous-groupe.** Quelqu'un écrit pendant que la revue se joue, et ce n'est pas forcément celui qui parle : une décision non notée sur le moment se reconstitue de mémoire, et se reconstitue mal. Celui qui tient le registre note la décision, son motif et le nom de qui décide, dans les mots du commanditaire chaque fois que c'est possible — c'est cette formulation-là qui sera opposable plus tard.

**Elle est formative.** Elle n'entre pas dans la note du dossier et n'est pas un critère de la grille. Le registre et le PV qu'elle produit sont pourtant des pièces du dossier : on ne note pas leur qualité, on note le dossier assemblé en A6.

### 6. Argumenter : répondre par une source, pas par un goût

Les questions qui reviennent, dans les mots mêmes où elles viennent : « pourquoi ce bouton est là ? », « pourquoi ces données sont masquées ? », « peut-on ajouter ceci ici ? ».

**La règle est unique : chaque réponse renvoie à une ligne de traçabilité ou à une exigence.** Une réponse d'argumentation est une citation, pas une opinion.

- « **Pourquoi ce bouton est là ?** » — parce que le besoin d'action du catalogue qui le fonde est celui-là, et qu'il a été rattaché à cet écran en A1 ; la ligne de traçabilité le dit, et elle est dans le dossier.
- « **Pourquoi ces données sont masquées ?** » — parce que le rôle n'y a pas droit, ou parce que l'exigence de minimisation du dossier le demande. On montre l'annotation, pas la conviction.
- « **Peut-on ajouter ceci ici ?** » — la réponse se fait en deux temps : ce que cela coûte (une ligne de traçabilité de plus, un état de plus, un droit de plus), puis la décision. C'est une décision de périmètre : elle appartient au commanditaire, on l'inscrit au registre et on ne la prend pas à sa place.
- « **Pourquoi un seul écran et pas deux ?** » — parce que le besoin d'action qui les fonde est le même, ou parce que le parcours ne supporte pas une rupture de plus. La ligne de traçabilité et le parcours dessiné au M04 répondent ; l'avis sur l'esthétique de deux écrans ne répond pas.

**Ce que coûte une réponse sans source.** Elle se discute indéfiniment : chacun a une préférence, aucune ne tranche, et la revue se termine sur un désaccord poli. Une réponse adossée à une ligne du dossier ne clôt pas le débat par autorité — elle le clôt parce qu'elle montre où la question a déjà été traitée, ou qu'elle n'a pas été traitée du tout.

**Quand la réponse n'existe pas**, elle n'existe pas : la question est alors une décision à prendre, pas un argument à trouver. On le dit, on l'inscrit au registre avec ce qui la rouvrira, et on ne remplit pas le vide par une préférence.

**Le vocabulaire pour nommer ce qui casse.** Les dix heuristiques d'utilisabilité de Jakob Nielsen donnent des mots à ce qu'un écran rate : visibilité de l'état du système (un chargement qui ne dit rien), prévention de l'erreur (une suppression sans confirmation), contrôle et liberté (une impasse sans retour), correspondance avec le monde réel (un intitulé qui parle la langue du concepteur). Ce vocabulaire sert à **nommer** un défaut de maquette dans une revue ; il ne sert pas à noter un écran, et il ne remplace pas la ligne de traçabilité.

Ce module n'enseigne ni l'art de parler en public ni la négociation : le protocole et la règle de réponse font le travail. On ne vient pas arracher un accord, on vient recueillir une décision.

### 7. Les deux natures de retour

Tout ce qui revient d'une revue n'est pas de la même nature, et confondre les deux coûte cher dans les deux sens.

| Ce que vous entendez | Ce que c'est | Ce que vous en faites |
|---|---|---|
| « je ne vois pas où je suis », « je ne comprends pas cet écran », « il manque quelque chose quand… » | **défaut de maquette** : le dessin ne dit pas ce qu'il devait dire | on corrige la maquette — un libellé, un état, un chemin trop long |
| « je voudrais aussi pouvoir… », « et si on ajoutait… », « on pourrait en profiter pour… » | **décision de périmètre** : le besoin n'était pas au dossier | on l'inscrit au registre, on ne le dessine pas sur place |

**Les deux erreurs symétriques.** Prendre un défaut pour un changement de périmètre, c'est élargir le projet pour réparer un libellé — le plus coûteux des malentendus. Prendre un changement de périmètre pour un défaut, c'est redessiner en séance et ne plus savoir, à la fin, ce qui avait été demandé ni par qui.

C'est pour cette distinction que la revue se joue et ne se raconte pas. Un sous-groupe qui n'a jamais vu un commanditaire changer d'avis en cours de route ne sait pas encore laquelle des deux réponses il est en train de donner.

**Et quand vous ne comprenez pas la réponse ?** Une réserve dont le point n'est pas clair se fait préciser sur place : « quelle est la réserve, et qu'est-ce qui la lèverait ? ». Ce n'est pas de l'insistance, c'est la condition pour que le registre serve à quelque chose. Un registre qui porte « validé sous réserve — à voir » ne dit rien à celui qui construira.

### 8. Ce qui est noté, et ce qui ne l'est pas

Le dossier assemblé en A6 est noté. **Une note unique par sous-groupe**, sans modulation individuelle : c'est le travail d'un collectif, et la convention vaut pour tous les travaux d'équipe de la série. Le dossier pèse la moitié de la note du cours ; l'autre moitié est le QCM (*questionnaire à choix multiples*), remis en fin de journée et fait à la maison.

**Quatre critères de poids égal** : la note du dossier est **la moyenne des quatre**, chaque critère apprécié
sur quatre paliers — 0, 7, 14 ou 20 —, et la note du cours est la moyenne de celle du dossier et de celle du
QCM.

| Critère | Ce que le lecteur regarde | Où ça se voit |
|---|---|---|
| **1. Traçabilité tenue de bout en bout** | chaque écran du dossier remonte à un besoin d'action et à une exigence ; aucune ligne orpheline, aucune source approximative | la table de traçabilité, recoupée avec les pages |
| **2. Architecture applicative justifiée** | couches, composants, interactions, ressources API ; chaque choix s'appuie sur le besoin, la sécurité ou l'existant, **avec le contre-choix écarté et sa raison** — jamais sur une préférence ; **deux points se défendent explicitement** : l'interface et le service séparés plutôt qu'un rendu serveur, et le rôle des patrons de séparation des responsabilités | la pièce d'architecture, ses justifications et le contre-choix écarté |
| **3. Maquettes annotées et lisibles au format retenu** | états représentés, annotations numérotées, renvoi à la ressource ; le corps porte la démonstration, les annexes sont citées | le corps et les annexes, lus ensemble |
| **4. Transverses explicites** | accessibilité PSH (*personne en situation de handicap*), données personnelles (RGPD, *Règlement général sur la protection des données*) et sobriété, **avec le critère visé et la décision prise** | les annotations écran par écran, posées en A5 |

Ce que chacun de ces critères n'est pas, en une phrase — c'est là que se jouent les malentendus :

- **Traçabilité** : une table remplie après coup, en repartant des écrans déjà dessinés, ne vaut rien ; elle dit ce qu'on a fait, pas ce qui l'a demandé. Ce qui est regardé, c'est qu'une ligne existait **avant** l'écran qu'elle justifie.
- **Architecture** : un schéma sans justifications n'est pas une architecture, c'est une figure. Chaque couche, chaque composant, chaque ressource appelée répond à une contrainte nommée — un besoin, une exigence de sécurité, une limite de l'existant.
- **Lisibilité** : lisible ne veut pas dire propre. Un écran aux traits nets dont les états manquent est illisible **au sens de ce critère** : le lecteur ne peut pas décider d'un comportement qu'il ne voit pas.
- **Transverses** : une mention générale d'accessibilité ou de sobriété, en fin de dossier, ne remplit pas le critère. Ce qui est cherché est une trace sur un écran : le critère visé, l'annotation qui le porte, la décision qu'il a entraînée.

Sur le quatrième critère, une précision qui vaut pour les trois autres : **on note la trace, pas une expertise séparée**. Ce qui est regardé, c'est que chaque écran nomme le critère qu'il vise — un seuil de contraste WCAG (*Web Content Accessibility Guidelines*), un critère RGAA (*Référentiel général d'amélioration de l'accessibilité*), un critère RGESN (*Référentiel général d'écoconception de services numériques*), ou une exigence du dossier — et la décision que cela a entraînée. Un paragraphe d'accessibilité ajouté à la fin du dossier ne dit rien des écrans : il dit qu'on a lu une consigne.

**Les quatre critères ne se compensent pas.** Un dossier dont l'architecture est excellente et la traçabilité absente n'est pas un bon dossier à moitié : c'est un dossier qu'on ne peut pas construire, parce que personne ne saura d'où vient un écran. Chaque critère est apprécié pour lui-même, sur les quatre paliers, et la note du sous-groupe en tient compte telle quelle.

**Ce qui n'est jamais noté.**

- **La revue de A7** : formative, elle n'est ni un critère ni une bonification.
- **La qualité graphique**, et l'esthétique d'un écran.
- **Le respect d'une charte graphique** : ce n'est pas un critère du référentiel.
- **Le nombre d'écrans** produits.
- **Le nombre de maquettes au dossier** : le format se respecte, il ne se compte pas.
- **L'outil utilisé**, quel qu'il soit.
- **La qualité de la présentation orale** : on évalue un document, pas une aisance à l'oral.
- **La contribution individuelle** dans le sous-groupe : la note est unique, sans modulation.

**La règle qui rend la note juste.** Rien n'est noté qui n'ait été produit et travaillé avant : A1 à A5 ne sont pas notés, A6 l'est. Et il n'y a pas de dossier type : la grille dit ce que le lecteur cherche, jamais à quoi un bon dossier ressemble écran par écran.

### 9. Atelier A6 — Assembler les pièces et préparer la revue *(1 h 30)*

> **Pièce du dossier de conception alimentée par cet atelier** : le dossier assemblé — architecture, maquettes et flux, traçabilité, justification des choix — et les décisions à demander.

**En 1 h 30, produisez, par sous-groupe, le dossier de conception de votre application, au format retenu : les maquettes qui portent la démonstration dans le corps, le reste en annexes.**

**Livrable attendu** : le dossier assemblé, et la liste des décisions que vous venez demander — au moins une par maquette du corps, formulée comme au § 2.

**Ce qui doit tenir :**

- chaque écran du dossier est **traçable, annoté et justifié** ;
- chaque question posée au commanditaire attend une **décision**, pas un avis ;
- le **partage corps / annexes** est opéré **et écrit** : le dossier dit pourquoi ces maquettes-là sont au corps.

**Ce que cet atelier n'est pas.** Ce n'est pas une production d'écrans supplémentaire : on complète ceux qui existent, on ne rouvre pas le dessin. Ce n'est pas une mise en page : le fond se range, il ne se décore pas. Ce n'est pas une reprise de l'analyse : rien ne se ré-étudie ici. Une heure et demie ne suffit pas à tout redessiner ; elle suffit à tout **relier**, et c'est cela qui est demandé.

**Ce qui manque s'écrit comme manquant.** Un dossier qui invente une ligne de traçabilité pour boucher un trou se démonte à la première question de la revue. Un point resté incertain, écrit comme incertain, se discute ; un point inventé fait perdre la confiance sur tout le reste du dossier.

**Ce qui n'est pas une décision attendue.** « Validez-vous notre travail ? » n'en est pas une : elle porte sur l'ensemble, elle ne peut recevoir qu'un oui ou un non global, et ni l'un ni l'autre ne dit quoi construire. « Sommes-nous sur la bonne voie ? » non plus : c'est une demande de réassurance, et le commanditaire y répondra par politesse. Une décision attendue porte sur **un écran et un point**, et sa réponse change une ligne du dossier.

**Le dossier est celui du sous-groupe**, pas l'addition des travaux individuels de ses membres. Un dossier monté en collant des productions côte à côte se voit tout de suite : les pages ne se répondent pas, deux numérotations cohabitent, et la table de traçabilité renvoie à des écrans qu'un autre membre a redessinés. La reliure se fait à plusieurs, avant de rendre.

**La trame A6 vous est remise avec le sujet.** Elle porte le sommaire du dossier et le partage corps / annexes ; elle fixe ce qui doit tenir, jamais la manière de le produire.

**Deux pièges, et ce qu'ils coûtent.** Le premier est de rouvrir le dessin : un écran qu'on retouche attire les autres, et l'heure et demie y passe sans qu'une seule page soit reliée à sa source. Le second est de traiter les annexes comme un vide-ordures : y verser les écrans dont on n'est pas content, sans les citer, revient à les supprimer — et le lecteur qui les cherchera ne les trouvera pas. Dans les deux cas, c'est la reliure qui manque, et c'est elle qu'on était venu faire.

### 10. Atelier A7 — Revue de validation jouée *(45 min)*

> **Pièces du dossier de conception alimentées par cet atelier** : le registre de décisions et le PV — pièces du dossier, jamais notées.

**En 45 minutes, chaque sous-groupe passe en revue : vous présentez, le commanditaire tranche, et ce qui doit sortir de la salle est une décision par maquette présentée.**

**Livrable attendu** : le **registre de décisions** tenu pendant la revue, et le **PV** signé par le commanditaire — ce qui a été décidé, sous quelle réserve, avec quel motif, et par qui.

**Ce qui doit tenir :**

- chaque maquette présentée repart avec une **décision explicite** — validé, validé sous réserve ou refusé —, son **motif** et le **nom de qui décide** ;
- chaque retour est classé dans l'une des **deux natures** du § 7 ;
- registre et PV sont **tenus pendant** la revue, pas reconstitués après.

**Ce que cet atelier n'est pas.** Ce n'est pas une soutenance : personne ne vient défendre un travail, on vient faire décider. Ce n'est pas une correction en séance : ce qui est refusé ne se redessine pas là, il retourne en conception. Ce n'est pas un exercice d'éloquence : le protocole parle à votre place.

**La trame A7 vous est remise avec le sujet.** Elle porte le registre de décisions et le procès-verbal, et fixe ce que ces deux pièces doivent tenir : une ligne par écran, une décision avec son motif, son auteur et sa date. **La grille de revue** l'accompagne : elle dit ce que chacune des trois décisions engage, et **qui décide de quoi** — ce que le commanditaire tranche (le périmètre), ce qu'il ne tranche pas (la conception), et les cas qui ressemblent à l'un et qui sont l'autre. Sa **fiche de rôle** reste au § 2 de la grille, là où elle sert pendant la revue, plutôt que de circuler en support séparé. Elle outille la revue ; elle ne la note pas.

**Après la revue, ce que vous rangez.** Le registre et le PV rejoignent le dossier, avec leur date. Ce qui a été validé sous réserve fait apparaître, sur la page concernée, la réserve et le point qui la lève — sans quoi le dossier dira à la construction quelque chose que le commanditaire n'a pas dit. Ce qui a été refusé reste au dossier, avec son motif : c'est la trace de ce qui a été écarté, et elle vaut autant que ce qui a été retenu.

**Si le temps manque.** Ce qui n'a pas été examiné reste au registre comme point ouvert, et se rouvre à la reprise : cela ne devient jamais un accord tacite. Une décision qu'on n'a pas obtenue ne se remplace pas par l'absence de refus — c'est la même règle que pour une réserve dont le point de levée n'est pas écrit.

### 11. La clôture du cours, et ce qui reste entre vos mains *(15 min, hors des 2 h 45)*

Ce qui est **validé** passe à la construction. Ce qui est **validé sous réserve** se rouvre sur le point nommé, et ce point est écrit. Ce qui est **refusé** retourne en conception — et ce retour n'est pas un échec : c'est le résultat normal d'une revue qui a servi. Un dossier dont rien n'a été refusé n'a pas été regardé.

Le QCM est remis en séance et se fait à la maison. Il porte sur ce qui a été manipulé pendant les deux journées : lecture d'un dossier de besoins, chaîne de traçabilité, architecture en couches et ressources, zoning et wireframe, états d'écran, droits et sécurité à l'écran, accessibilité et sobriété justifiées, pièces du dossier de conception et validation.

**Ce que ces deux journées ont tenu ensemble.** Un dossier de besoins qu'on dépouille, une chaîne de traçabilité qu'on tient, une architecture qu'on justifie, un écran qu'on dessine à trois niveaux de fidélité, des états qu'on n'oublie plus, des exigences transverses qu'on annote au lieu de les proclamer — et, à la fin, une décision qu'on fait prendre par quelqu'un d'autre. Aucune de ces pièces ne vaut seule : c'est le dossier qui les relie qui permet de construire, et c'est la revue qui le rend vrai.

**Ce que ce cours ne fait pas, et qu'il faut aller chercher ailleurs.** Il ne code pas l'application et ne choisit pas ses technologies : c'est la construction qui vient après, avec ce dossier comme entrée. Il ne fait pas la schématisation des processus métier, qui appartient au cours voisin de la série. Il ne traite ni l'environnement informatique, ni l'exploitation, ni le maintien en condition de service : ces pièces-là sont hors du périmètre de ce cours, et le tableau du § 1 dit lesquelles. Il n'évalue pas la qualité graphique, et il ne prétend pas former au design : il forme à **concevoir pour faire valider**, ce qui est autre chose, et qui est exactement ce que le référentiel demande.

