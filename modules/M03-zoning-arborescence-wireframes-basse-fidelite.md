# M03 — Zoning, arborescence et wireframes basse fidélité

**Cours P2 « Conception applicative et maquettes »** · Série Gestion de projet (Diginamic). Ce module vient après l'architecture applicative du système d'information (SI) cible et avant les parcours et les états d'écran. C'est le premier module du cours où l'on dessine : il installe le niveau de fidélité le plus bas — des zones, pas des écrans finis — et la contrainte d'usage héritée de l'outil en place.

## Sigles

| Sigle | Développé |
|---|---|
| BC03 | Bloc de compétences 03 du référentiel RNCP 40573, « Concevoir et développer une application informatique » |
| CDC | Cahier des charges fonctionnel |
| Lo-Fi | Basse fidélité (*low fidelity*) |
| Mid-Fi | Moyenne fidélité (*mid fidelity*) |
| RNCP | Répertoire national des certifications professionnelles |
| SI | Système d'information |

## Ancrage RNCP 40573

**BC03 « Concevoir et développer une application informatique » :**

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

Ce module porte la part **« afin de produire des maquettes représentatives »** : c'est son premier niveau de fidélité, celui sur lequel les suivants s'appuient, et celui qui décide si le reste du cours peut se discuter. Il porte aussi **« selon la complexité du système d'information existant »**, mais par son versant d'usage : ce que les trois personnes qui travaillent aujourd'hui sur l'outil en place ont appris, et qu'on ne casse pas sans raison.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. **Découper** un écran en grandes zones et **justifier** leur hiérarchie par le rôle qui l'utilise.
2. **Déduire** une arborescence de trois rôles à partir de leurs zonings, en tenant les règles de profondeur et de clics.
3. **Distinguer** ce que la continuité d'usage oblige à conserver de ce qu'elle oblige à changer, et l'argumenter par une contrainte écrite.
4. **Produire** un wireframe basse fidélité annoté, conforme aux règles du Lo-Fi et à la grille des cinq points.
5. **Employer** l'outil de maquettage pour les cinq gestes utiles, sans en faire un sujet.

## Contenu

### 1. Le zoning

Un **zoning** est le découpage d'un écran en grandes zones, avant tout détail. Quatre zones suffisent à en parler : **en-tête** (ce qui ne bouge pas et dit où l'on est), **navigation** (ce qui permet d'aller ailleurs), **zone de travail** (ce sur quoi on agit), **zone d'action** (ce qu'on peut déclencher). Un écran n'a pas toujours les quatre : ce qu'il ne faut pas, c'est qu'une zone en cache une autre sans que personne l'ait décidé.

**Ce qu'un zoning règle.** Deux choses, et ce sont les deux seules : la **hiérarchie** — ce qui est fréquent, ce qui est engageant, ce qui est rare — et les **priorités** — ce qui se voit sans rien faire, ce qui demande un clic. La question de travail n'est jamais « où mettre ce bouton », elle est « à quelle fréquence cette personne en a besoin, et qu'est-ce que cela engage ».

**Ce qu'un zoning ne règle pas.** Les composants — tableau, liste, champ, onglet —, les libellés définitifs, les états de l'écran. Un zoning qui descend à ce niveau n'est plus un zoning : il est déjà une maquette, et la structure n'a pas encore été discutée.

**L'écran existant du dossier** montre ce que produit une absence de zoning. Son menu présente des boutons de taille identique, sans ordre ni regroupement ; « Sauvegarde », qui est une décision, a le poids d'une saisie de commande ; rien ne distingue ce qu'on fait vingt fois par jour de ce qu'on touche deux fois par an ; et le premier geste de la matinée — retrouver ce qu'il y a à préparer — n'a aucun accès direct, il faut passer par les commandes puis par une recherche (`06` §4). Aucun de ces défauts ne porte sur le dessin d'un bouton : tous portent sur la place qu'on a donnée aux choses.

**Pourquoi cela ne se rattrape pas plus tard.** À la fidélité suivante, la discussion change d'objet : on ne parle plus de place mais d'aspect et de contenu, et une correction de structure coûte alors tout le travail déjà fait. Une zone mal placée coûte davantage qu'elle-même : dans l'outil en place, le retour au menu efface le contexte et rien ne rappelle où l'on s'était arrêté (`06` §3) — le défaut n'est pas dans un écran, il est dans l'absence d'une zone qui porte le travail du jour.

**Deux signaux d'alerte**, à connaître avant de dessiner : une zone **vide** ne sert à rien ou signale un besoin oublié ; une zone qui **contient tout** signifie qu'aucune hiérarchie n'a été prise.

**Produire un zoning, dans l'ordre.** Cinq étapes, et elles ne se sautent pas :

1. **Nommer le rôle et son geste.** Un zoning se dessine pour quelqu'un qui a une intention : « je prépare la tournée de l'après-midi », « je corrige une quantité contestée ».
2. **Lister ce que ce rôle doit décider ou faire sur cet écran**, sans se préoccuper de la forme. La matière vient du catalogue `07` et du dossier, jamais de l'imagination.
3. **Trier cette liste par fréquence, puis par engagement** : ce qu'on fait cent fois, ce qu'on fait une fois et qui ne se défait pas, ce qui est rare et sans conséquence. C'est ce tri — et lui seul — qui produit la hiérarchie.
4. **Regrouper en zones** : ce qui se consulte ensemble va ensemble ; ce qui engage ne se met pas sous un doigt qui passait par là.
5. **Nommer chaque zone et écrire son intention en une ligne.** Une zone qu'on ne peut pas nommer est une zone qu'on n'a pas décidée.

Le résultat tient sur une page et ne contient aucun composant. Si, à l'étape 4, deux groupes se disputent la même zone, c'est la hiérarchie de l'étape 3 qui n'est pas tranchée — on y retourne, on ne dessine pas plus fin.

**La capacité d'une zone de travail est une décision, pas un réglage.** Un écran de saisie de commande doit montrer jusqu'à 14 lignes, quand l'outil en place n'en montre que cinq et oblige à faire défiler sans jamais voir l'ensemble (`06` §5 ; `00` §2.2). Ce n'est pas une question d'affichage : c'est le choix de faire de la zone de travail une vue d'ensemble ou un guichet.

**Zoning d'un écran, zoning d'un parcours.** Les deux se ressemblent et ne servent pas à la même chose. Le zoning d'un écran décide de la place des choses **dans** un écran ; le zoning d'un parcours décide de la place des écrans **entre eux** — ce qui mérite un écran à part, ce qui reste un panneau dans un écran qui existe déjà. La question est la même des deux côtés — fréquence et engagement —, mais la réponse ne se dessine pas au même endroit : un panneau se juge sur un écran, un écran se juge sur une carte. C'est une raison de plus pour que l'arborescence vienne après les zonings, et non avant.

**Ce que les chiffres du dossier interdisent.** Quatre ordres de grandeur suffisent à écarter les mauvaises réponses avant de dessiner :

| Ce que dit le dossier | Ce que cela interdit dans un zoning |
|---|---|
| 45 commandes par jour ouvré (`00` §2.2) | une entrée qui fait chercher une commande ligne à ligne, sans vue du jour |
| 14 lignes au maximum par commande (`00` §2.2) | une zone de travail qui n'en montre qu'une partie, sans total ni repère |
| 180 clients actifs et 120 objets actifs (`00` §2.2) | une liste déroulante unique comme seul moyen de choisir |
| 14 conditionnements et 210 liens objet ↔ conditionnement (`00` §2.2) | un écran qui oblige à ouvrir chaque élément pour savoir ce qu'il contient |

Ces chiffres ne disent pas où poser les zones. Ils disent ce qu'un écran ne peut pas se permettre, et c'est déjà beaucoup : la moitié des défauts de l'outil en place viennent de là.

### 2. L'arborescence

Une **arborescence** est la carte des écrans : par où l'on entre, ce qui est à un clic, ce qui est à trois. Elle ne dit pas ce que contient chaque écran — c'est le zoning qui le dit —, elle dit où chaque écran se trouve et comment on y arrive.

**Quatre règles, et elles se vérifient en comptant.**

- **Trois niveaux de profondeur** : l'entrée, un domaine de travail, l'écran. Au-delà, on ne sait plus où l'on est et le retour en arrière devient un chemin.
- **Trois clics maximum** : depuis l'écran d'arrivée, ce sur quoi on agit est atteint en trois clics. C'est une règle de parcours, pas de dessin : elle se compte sur l'arborescence ici, et sur le parcours réel au module suivant.
- **Sections d'administration séparées** : les besoins de la famille `A-` du catalogue — comptes, rôles, journal — ne sont pas le travail de production. Les poser à côté des commandes met un écran de journal au même niveau qu'une saisie de commande : c'est exactement le défaut du menu actuel.
- **Intitulés compréhensibles par un non-technicien** : le titre d'un écran s'écrit dans les mots du métier. `Entcde`, `Dltcode`, `Rel_cond` sont des noms de tables : les utilisateurs ne les lisent pas, ils les reconnaissent de place (`06` §4). Un intitulé qu'on reconnaît n'est pas un intitulé qu'on comprend.

**Comment elle se déduit.** Le catalogue `07` est un inventaire de **besoins d'action** par rôle : il dit ce qu'une personne doit pouvoir décider ou faire, jamais combien d'écrans il faut pour cela — son avertissement le dit explicitement. On ne peut donc pas le prendre à plat et en tirer une carte. Les fiches renvoient à des fonctionnalités du cahier des charges fonctionnel (CDC), qui n'est pas dans votre dossier : c'est un rattachement, pas une matière à cartographier — la carte se dessine sur les besoins, pas sur la liste des fonctionnalités. On part de ce que chaque rôle doit **trouver en arrivant** — pour l'Opérateur Colis, `C-1` « retrouver ce qu'il y a à préparer » ; pour l'Opérateur Stock, `S-1` « consulter le stock par objet et par lot » ; pour l'Administratrice, ce que son bureau traite en premier —, puis des zonings produits en atelier, qui disent quelles zones existent et ce qu'elles portent. Une entrée par rôle, les domaines que les zonings ont fait apparaître, un troisième niveau par écran. L'ordre de grandeur impose la question : l'entrée d'un rôle ne peut pas être un écran unique quand le travail du jour se compte en dizaines de commandes (`00` §2.2).

**Trois objets qu'on confond, et qu'il faut tenir séparés.**

- L'**arborescence** est la carte : où sont les écrans, et par où l'on y arrive. Elle se lit hors de l'application.
- Le **menu** est un des chemins possibles dans cette carte, celui qu'on affiche. Il peut changer sans que la carte change.
- Le **parcours** est la suite d'écrans qu'une personne traverse pour mener une intention à son terme. Il emprunte l'arborescence, et il est traité au module suivant.

Confondre les trois produit deux erreurs opposées : une arborescence dessinée comme un menu — aussi large que l'écran, donc sans profondeur —, ou un parcours inventé avant la carte, qui oblige à rouvrir l'arborescence à chaque écran ajouté.

**Comment on la dessine.** Une ligne par niveau, les intitulés tels qu'ils apparaîtront à l'écran, et sous chaque intitulé d'écran son nom de page. Rien d'autre : ni contenu, ni nombre de boutons. Une arborescence qui déborde d'une page n'est pas une arborescence, c'est un inventaire.

**La section d'administration, et pourquoi elle est séparée.** Les quatre besoins de la famille `A-` du catalogue ne sont pas seulement rares : ils sont **structurellement différents**. Tenir les comptes (`A-1`), choisir un rôle en sachant ce qu'il ouvre (`A-2`), consulter le journal filtré (`A-3`), retrouver l'auteur d'une donnée contestée (`A-4`) : aucun ne produit de commande, aucun ne se fait dans l'urgence d'une tournée, et tous portent sur les règles plutôt que sur le travail. Trois conséquences pour la carte :

1. **Une entrée distincte**, pas un bouton parmi les autres. L'outil en place a choisi l'inverse : sa « Sauvegarde » voisine avec la saisie de commande, et rien ne dit que l'une est un geste de tous les jours, l'autre une décision.
2. **Aucune imbrication avec les écrans de production.** Un écran d'administration atteint depuis une commande fait dépendre la règle du travail, alors que c'est le travail qui dépend de la règle.
3. **Une profondeur courte.** Ces écrans se consultent rarement : plus ils sont profonds, moins on les trouve, et moins on les utilise — ce qui, pour un journal, revient à ne pas l'avoir.

Le journal mérite une ligne à part : l'historique du dossier se compte en centaines de milliers de lignes — de l'ordre de 123 000 commandes pour 680 000 lignes (`00` §3.3). Un écran de journal est donc un écran de **filtres** avant d'être un écran de lignes, et cela se voit dès le zoning — ou ne se voit jamais.

**Un écran placé sous un rôle qui n'a pas le droit de l'ouvrir est un écran mort.** Le tableau des droits (`02` §4) et l'acteur retenu par le catalogue ne concordent pas toujours : `C-7`, `C-8` et `C-9` signalent explicitement l'écart. L'arborescence n'a pas à trancher à leur place, mais elle ne peut pas l'ignorer : un écran accessible depuis l'entrée d'un rôle qui se le voit refuser est une impasse, et l'impasse se découvre à l'usage.

**Trois questions à poser à une arborescence avant de la rendre.**

- **Par où entre chaque rôle, et cet écran d'arrivée lui donne-t-il son travail du jour ?** Une entrée qui oblige à chercher n'est pas une entrée.
- **Combien de clics pour le geste le plus fréquent ?** C'est celui-là qu'on compte, pas le plus rare.
- **Quel intitulé ne comprendrait pas quelqu'un qui n'a jamais vu la base de données ?** Si la réponse est « aucun », l'arborescence parle encore le langage du schéma.

**Ce que produit une arborescence fausse : des écrans justes au mauvais endroit.** L'écran est bien dessiné, la zone de travail est la bonne, et personne ne le trouve — il est derrière une entrée qui ne correspond à aucun geste, ou au quatrième niveau. Ce n'est pas un défaut de maquette mais un défaut de carte, et il ne se corrige pas en redessinant l'écran. La conséquence est connue d'avance : les contournements recensés au dossier (`06` §8) tiennent chacun à un geste qui n'a pas trouvé son écran.

L'arborescence se produit **en mise en commun, après les zonings** — pas avant, et pas à partir d'un classement abstrait de contenus.

**L'écran pivot d'un parcours** est celui où le rôle fait son geste principal, pas celui où il consulte. C'est lui que le zoning traite d'abord, et lui que le Lo-Fi dessine ensuite.

### 3. La continuité avec l'interface en place

Les trois personnes qui travaillent sur l'outil en place y passent leur journée : ce qu'elles savent déjà est une donnée de conception, pas un obstacle. Trois choses se transmettent, et il faut les traiter séparément.

- **Les repères** : l'ordre des champs d'une saisie de commande, de haut en bas, est celui du geste de la personne qui la pratique depuis des années — et une contrainte de reprise impose de le garder (`06` §5). Un repère déplacé coûte du temps à chaque commande, toute la journée.
- **Les libellés métier** : commande, objet, conditionnement, colisage, tournée, bon de préparation. Ce sont les mots du travail ; ils ne se traduisent pas en vocabulaire d'informatique.
- **L'enchaînement** : par où l'on entre, ce qu'on perd en sortant. C'est là que se joue la perte de contexte décrite plus haut.

**La règle d'arbitrage, et elle vaut dans les deux sens.** Ce qui se conserve se justifie par une **contrainte écrite** du dossier ou par le **coût du réapprentissage** ; ce qui change se justifie par un **défaut nommé** de l'existant. Jamais par un goût : ni « c'est plus moderne », ni « c'était mieux avant ».

**Ce que la continuité ne veut pas dire.** Conserver n'est pas recopier. Recopier l'outil en place, libellés opaques compris, produit un écran que personne ne lit ; à l'inverse, redessiner sans compter produit un écran qui rompt des repères que rien n'obligeait à rompre. Entre les deux, il y a une décision par repère — et c'est cette décision, écrite et citée, qui est attendue dans le livrable.

**Un repère familier n'est pas forcément un repère à garder.** Les codes `Statut [2]`, `Cond [8I]`, les titres `ENTCDe`, `REL_COND` sont familiers — et personne ne les décode : on les reconnaît de place (`06` §4, §5). Ce n'est pas la mémoire du geste, c'est la mémoire du schéma. La question à poser est toujours la même : **quel mot du métier est derrière ce titre, et qui le lit ?**

**Lire l'écran existant en usager, pas en concepteur.** La pièce `06` fournit quatre questions à poser dans cet ordre : **quelles zones** (ce qui est délimité, ce qui se touche) · **quels libellés** (les mots du métier et ceux qui ne veulent plus rien dire) · **quel enchaînement** (par où l'on entre, ce qu'on perd en sortant) · **que manque-t-il**. La quatrième est celle qui compte pour la maquette : un écran sans état ni trace laisse faire.

**La sobriété n'est pas un choix esthétique.** Un écran chargé n'est pas seulement moins beau : il est moins reconnaissable, et la personne qui travaille dessus retrouve ses repères plus lentement. C'est une décision de continuité d'usage avant d'être une décision d'impact — le second versant est traité au M05.

### 4. Les règles du Lo-Fi

Le Lo-Fi — basse fidélité — est le niveau de fidélité le plus bas : il ne montre **que** la structure. Ses règles sont des interdits, et c'est ce qui le rend utilisable.

1. **Gris uniquement.** Aucune couleur, aucune nuance porteuse de sens. Une couleur sur un écran basse fidélité est une décision graphique prise avant d'avoir été discutée — et elle occupe la discussion à la place de la structure.
2. **Contenu entre crochets.** On écrit `[n° de commande]`, `[nom du client]`, `[poids]` : pas un vrai nom, pas un vrai montant. Un contenu inventé fait croire que la donnée est décidée.
3. **Annotations A, B, C.** Trois repères au moins, posés sur l'écran, développés dans une légende sous l'écran. Une annotation dit une **décision** — ce qui est masqué et pour qui, ce qui est grisé, ce qui demande confirmation — et elle porte le **numéro de ligne de traçabilité** de l'écran, sans quoi elle ne se rattache à rien.
4. **15 à 20 minutes par écran.** C'est une durée de production, pas une limite de qualité : au-delà, on n'ajoute plus de structure, on ajoute du décor.

**Trois mots, trois niveaux — et l'on n'en confond pas deux.** Le **zoning** donne les zones, sans contenu. Le **wireframe basse fidélité** donne les zones, le contenu indicatif entre crochets et les annotations : c'est lui qu'on produit ici. La **maquette Mid-Fi** — moyenne fidélité — ajoute un contenu réaliste et les états d'écran ; elle vient au module suivant et suppose la structure déjà arrêtée. Un écran basse fidélité qui contient des données plausibles est déjà au niveau suivant sans en avoir les moyens : il sera discuté comme une maquette et non comme une structure.

**La grille des cinq points.** À chaque écran produit, cinq questions, et une seule réponse possible par question : oui ou non.

| # | Question | Où cela se voit |
|---|---|---|
| 1 | Sait-on où l'on est ? | le titre de l'écran et son repère |
| 2 | Sait-on sous quel compte et quel rôle on est connecté ? | l'en-tête |
| 3 | Peut-on se déconnecter ? | une action accessible depuis l'écran |
| 4 | Les données sensibles sont-elles masquées ? | ce qui est affiché, et pour quel rôle |
| 5 | Les actions irréversibles sont-elles confirmées ? | l'action elle-même |

Ces cinq points ne sont pas une décoration : ce sont les défauts que l'écran existant présente à la fois — un compte partagé affiché `DG` alors que la cible prévoit trois comptes nominatifs pour dix personnes (`00` §1.2), le prix de vente affiché à côté du poids pour quiconque ouvre le formulaire alors que l'Opérateur Colis n'a pas à le voir, `Suppr.` qui efface sans confirmation et sans trace (`06` §4, §5, §7).

**Une légende d'annotations, en clair.** Sur un écran de liste d'un cas de démonstration, la légende placée sous l'écran ne décrit pas ce qui se voit — « champ de recherche », « bouton ». Elle dit ce qui a été décidé et qu'on ne peut pas deviner :

> **A** — la liste est filtrée par défaut sur les éléments ouverts ; le filtre reste visible et modifiable, il n'est pas rangé dans un menu.
> **B** — le montant est masqué tant que le rôle n'y a pas droit ; il reste dans la réponse du service, et l'écran ne l'affiche pas.
> **C** — « clôturer » exige un motif et une confirmation ; l'élément reste consultable après clôture.

Une annotation qui ne dit rien de vérifiable n'est pas une annotation, c'est un commentaire. Et une annotation sans le numéro de ligne de traçabilité de son écran ne se rattache à aucun besoin : elle ne sera ni relue ni vérifiée.

**Ce qu'on écrit dans une zone, et rien de plus.** Quatre choses, et elles suffisent à rendre un écran discutable :

- le **titre** de la zone, dans les mots du métier ;
- le **libellé** de ce qu'on y fait, à l'infinitif — « préparer », « corriger », « consulter » ;
- le **contenu indicatif** entre crochets — `[n° de commande]`, `[poids total]` ;
- l'**état** de ce qui doit être vu comme inactif ou interdit, écrit en clair — « grisé pour ce rôle », « masqué ».

Tout le reste — bordures, alignements, tailles relatives — relève du dessin et se décide quand la structure est acceptée.

**Le numéro de ligne de traçabilité, et ce qu'il tient.** Chaque écran produit porte un numéro de ligne renvoyant à la table de traçabilité **ouverte en A1** : besoin d'action du catalogue → cas d'utilisation → écran → composant, la colonne « composant » venant du module précédent. Ce numéro n'est pas une référence administrative, il fait trois choses :

- il **rattache l'écran à un besoin** — un écran sans numéro est un écran que personne n'a demandé ;
- il **rend les annotations vérifiables** : une annotation de sécurité qui ne se rattache à aucune ligne ne peut pas être contrôlée, donc elle ne l'est pas ;
- il **permet de retirer un écran** sans perdre la trace de ce qu'il servait, quand la revue de validation le demande.

Un écran peut porter plusieurs numéros si un même écran sert plusieurs besoins — c'est fréquent et ce n'est pas une anomalie : c'est le signe qu'un regroupement a été décidé. Ce qui est une anomalie, c'est un écran dont la ligne de traçabilité renvoie à un besoin qu'aucun rôle ne porte.

**Ce que le Lo-Fi n'est pas.** Ni un brouillon, ni un écran laid. Il est provisoire **par décision** : c'est parce qu'il ne peut pas être beau qu'on peut le discuter.

### 5. La prise en main de l'outil (20 minutes)

Cette séquence vient en premier : on touche l'outil avant d'en entendre parler, pour que la suite s'appuie sur des gestes déjà faits.

Un seul outil est employé dans ce cours : **draw.io**. On l'ouvre, on n'y crée pas de compte, on ne l'installe pas. C'est un moyen : ce module ne contient ni formation à l'outil, ni catalogue de fonctionnalités, ni comparaison d'outils.

**Cinq gestes, et ce sont les cinq seuls dont le cours a besoin.**

1. **Poser un cadre.** La page, c'est l'écran. Une page, un écran ; le nom de la page est le titre de l'écran.
2. **Poser un rectangle.** Une zone. C'est le geste du zoning : il délimite, il ne décore pas.
3. **Poser un texte.** Le libellé de la zone, le titre, le contenu entre crochets.
4. **Poser une annotation.** Le repère A, B ou C à côté de ce qu'il commente, et sa légende sous l'écran.
5. **Poser un lien entre pages.** Une flèche d'une page à une autre : c'est ce geste qui fait passer du dessin au parcours.

**Vingt minutes, pas davantage.** Ce qui n'est pas maîtrisé à la vingtième minute s'apprendra en dessinant : les cinq gestes ci-dessus suffisent à produire tout ce que le cours demande.

Deux disciplines à prendre dès le premier trait : **nommer ses pages comme on nomme ses écrans**, en accolant le code du besoin à l'intitulé métier — « `C-3` — décider le colisage » —, parce qu'une arborescence se relit par ses noms et qu'un code seul ne nomme rien : le code rattache la page à son besoin, l'intitulé la nomme ; et **rester en gris**, parce qu'une couleur ajoutée au début ne s'enlève plus.

**Trois erreurs de première prise en main, et ce qu'elles coûtent.**

- **Dessiner l'écran au lieu des zones.** On pose des champs, des colonnes, des boutons — et la discussion démarre sur le troisième bouton. Coût : la structure n'est jamais discutée, et elle se révèle au module suivant.
- **Partir de l'écran existant et le refaire à l'identique.** C'est le réflexe le plus fréquent, et le plus coûteux : on hérite des défauts en même temps que des repères. Coût : les cinq points de la grille restent faux, et on ne le découvre qu'à l'atelier suivant.
- **Refaire la page pour un détail.** Une page dupliquée, renommée, retouchée : l'arborescence ne correspond plus au fichier. Coût : la mise en commun de l'atelier suivant ne recompose rien, elle compare des fichiers.

### 6. Ce que ce module ne traite pas

Quatre objets sont délibérément laissés de côté, et chacun a son module — les nommer évite de les traiter deux fois :

- **Le contenu réaliste et les états d'écran** — chargement, erreur, vide, succès : c'est le passage en moyenne fidélité, au module suivant.
- **Les règles d'accessibilité chiffrées et les décisions de sécurité à l'écran** : la grille des cinq points posée ici les signale ; leur traitement est au M05.
- **Les parcours détaillés et les flux de données** : l'arborescence dit où sont les écrans, pas par où passe la donnée.
- **La présentation au commanditaire et la validation** : A3 bis présente aux autres sous-groupes, ce n'est pas une revue de validation — c'est l'objet du M06.

Ce module ne traite pas non plus de design : aucune palette, aucune typographie, aucun jeu d'icônes n'est décidé ici. Le gris du Lo-Fi n'est pas un choix graphique, c'est la condition pour que la structure reste le seul sujet.

## 🎬 Démonstration

**Première partie — la frontière de fidélité.** Le même écran — un catalogue — est montré côte à côte en basse et en moyenne fidélité, sur un cas commercial distinct de DIGICHEESE. Un seul écran suffit : ce que la démonstration cherche est le contraste entre deux niveaux de fidélité, pas la variété des écrans, et l'état de confirmation d'un panier appartient au M04. Ce qui change d'un niveau à l'autre n'est pas la beauté : c'est **ce qu'on peut discuter**. En basse fidélité, un désaccord porte sur la structure et se corrige en une minute ; en moyenne fidélité, le contenu est réaliste, les états commencent à apparaître, et le désaccord peut encore porter sur la structure — mais il coûte plus cher. La moyenne fidélité n'est pas traitée dans ce module : elle vient au M04. Ce que cette comparaison fixe ici tient en une phrase : c'est la basse fidélité qui se discute, et elle se discute avant que le contenu ne devienne réaliste.

**Seconde partie — d'un rôle vers des zones.** Le zoning d'un écran est construit en direct, en partant du rôle et non de l'écran. L'écran choisi est **l'ouverture de session** — besoin `T-1` du catalogue : un écran que les trois rôles partagent, et qui n'est l'écran pivot d'aucun parcours. On part de ce que `T-1` demande — se connecter avec un compte nominatif, savoir sous quel compte et quel rôle on travaille, se déconnecter, être déconnecté après une inactivité prolongée sans perdre la saisie en cours — et l'on regarde quelles zones cela fait apparaître, dans quel ordre de priorité, et pourquoi la zone de travail d'un écran de connexion n'est pas celle d'un écran de production.

Ce que la démonstration montre est **le chemin**, pas le résultat : comment une exigence de rôle devient une zone, comment une zone qu'on ne peut pas remplir se retire, comment une zone qui contient tout se scinde. Aucun zoning produit en démonstration ne sert de modèle pour l'atelier : l'écran pivot d'un parcours n'est pas celui-là, et son zoning n'existe pas encore — c'est l'objet de A3.

## Atelier A3 — Zoning d'un seul parcours (20 min)

**Pièce du dossier de conception alimentée** : maquettes et flux de données (première moitié).

**En 20 minutes**, votre sous-groupe prend **le parcours d'un rôle** — Administratrice, Opérateur Colis ou Opérateur Stock — et produit **le zoning seul** de l'écran pivot de ce parcours : les grandes zones, sans détail. La répartition des rôles entre les sous-groupes se fait en séance.

**Matière d'entrée** : la pièce `07` pour les besoins d'action du rôle choisi, la pièce `02` §4 pour ce que ce rôle a le droit de faire — et de ne pas faire —, la pièce `06` pour ce que l'outil en place montre déjà des écrans qu'il faudra remplacer.

**Livrable** : le zoning de l'écran pivot du parcours d'un rôle, sur une page, quatre zones au plus, une intention par zone.

**Ce qui doit tenir** : les zones sont nommées et rattachées à leur fonction — en-tête, navigation, travail, action ; chaque zone porte une intention en une ligne, pas un composant ; la **hiérarchie** est écrite, du premier au dernier, et se défend par l'usage du rôle — un lecteur qui n'a pas vu le travail peut nommer ce que le rôle regarde en premier, en deuxième, en troisième ; l'écran pivot est justifié en une phrase, par ce qui, dans le parcours du rôle, ne tient pas sans lui ; le zoning tient sur une page et se lit sans explication orale.

**Comment les 20 minutes se tiennent** : cinq minutes de lecture des pièces, dix de production, cinq de relecture par la **grille de contrôle de la trame A3** (§5). La relecture n'est pas facultative — c'est elle qui dit si le zoning est prêt pour la mise en commun. Les annotations, elles, se posent au temps 2 de A3 bis : c'est le wireframe qui les porte, pas le zoning.

**Ce que le sous-groupe apporte à la mise en commun** : son zoning, le rôle et le parcours qu'il a retenus, l'écran pivot et la phrase qui le justifie, et les zones qu'il a hésité à garder. Les hésitations se disent : c'est sur elles que l'arborescence de A3 bis se décide.

**Ce qui n'est pas demandé** : des composants, des libellés définitifs, un écran par besoin, une mise en forme, un nombre d'écrans.

## Atelier A3 bis — Arborescence des trois rôles, puis Lo-Fi d'un écran pivot (35 min)

**Pièce du dossier de conception alimentée** : maquettes et flux de données (première moitié).

**Temps 1 — 10 minutes : l'arborescence des trois rôles.** Mise en commun des zonings produits en A3 : chaque sous-groupe présente ses zones et l'écran pivot qu'il a retenu. De cette confrontation se déduit **une** arborescence, celle des trois rôles — les trois points de vue sur les mêmes données sont ainsi reconstitués collectivement. Les quatre règles du §2 s'y vérifient en comptant : trois niveaux, trois clics, sections d'administration séparées, intitulés lisibles par un non-technicien.

**Temps 2 — 25 minutes : le Lo-Fi de l'écran pivot** du parcours traité en A3, aux règles du §4, puis présenté aux autres sous-groupes. La répartition interne est écrite, et elle se tient : **quinze minutes** pour l'écran lui-même — c'est le bas de la fourchette de 15 à 20 minutes que le §4 donne par écran ; **cinq minutes** pour reprendre la grille des cinq points sur l'écran produit et poser les annotations qu'elle fait apparaître ; **cinq minutes** pour la présentation aux autres sous-groupes, qui ne se prend pas sur le dessin. C'est ici, et pas avant, que la relecture produit les annotations : chaque annotation retenue porte son repère et sa légende sous le cadre.

**Livrable** : l'arborescence des trois rôles, et le Lo-Fi annoté de l'écran pivot de votre parcours.

**Ce qui doit tenir** : chaque écran porte un **numéro de ligne de traçabilité** et ses **annotations de sécurité** ; l'arborescence respecte les règles de profondeur et de clics ; les **sections d'administration** ne partagent aucune branche avec les gestes d'atelier, et chaque **intitulé** se comprend sans le dossier sous les yeux ; la **continuité avec l'existant est explicitée sur au moins un écran** ; la grille des cinq points est renseignée pour l'écran produit.

**Comment les deux temps se tiennent** : le temps 1 se joue sur les zonings déjà produits, sans les redessiner — on compare des zones, pas des captures. Les dix minutes n'autorisent qu'une comparaison : les cadres doivent être affichés côte à côte à l'entrée de l'atelier, sinon le temps 1 se consume en présentations. Le temps 2 commence par la reprise du zoning retenu en A3, sans le refaire : on ajoute le contenu entre crochets et les annotations, rien d'autre. Ses cinq minutes de présentation ne se prennent pas sur le dessin : un écran arrêté à l'heure dite et présenté en trois points vaut mieux qu'un écran fini que personne n'a vu.

**Ce qui n'est pas demandé** : un quota d'écrans, ni une maquette de chaque besoin du catalogue.

**Ce qu'il faut retenir avant de passer au module suivant.**

- Un zoning décide de la **place** des choses, jamais de leur forme ; une zone qu'on ne peut pas nommer n'a pas été décidée.
- Une arborescence tient en **trois niveaux et trois clics**, sépare l'administration, et s'écrit dans les mots du métier.
- Une continuité se justifie par une **contrainte écrite** ou le coût du réapprentissage ; un changement, par un **défaut nommé**. Jamais par un goût.
- Le Lo-Fi est **gris, entre crochets, annoté A/B/C**, produit en 15 à 20 minutes par écran.
- La **grille des cinq points** se répond par oui ou par non, sur chaque écran, sans exception.
- Chaque écran porte son **numéro de ligne de traçabilité** : sans lui, ni ses annotations ni son existence ne sont vérifiables.
- Un écran qui ne sert aucun besoin de rôle n'est pas un écran : c'est une intention, et elle se range dans le dossier, pas dans l'arborescence.

