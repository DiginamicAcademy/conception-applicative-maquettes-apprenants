# M02 — Architecture applicative du SI cible

**Cours P2 « Conception applicative et maquettes »** · Série Gestion de projet (Diginamic). Ce module vient après le dépouillement du dossier
de besoins et la mise en place de la chaîne de traçabilité (M01) : il remplit la colonne « composant ou
ressource » de cette chaîne. Il précède le zoning et les wireframes (M03), les parcours et les états
d'écran (M04), la passe transverse (M05) et l'assemblage du dossier de conception (M06), qui s'appuient
tous sur ce qu'il décide.

*Cas fictif : l'entreprise, les personnes et les incidents du dossier sont inventés.*

## Sigles

| Sigle | Développé |
|---|---|
| API | interface de programmation d'application |
| BC03 | bloc de compétences 3 du RNCP 40573, « Concevoir et développer une application informatique » |
| C4 | modèle de description d'architecture en quatre niveaux d'abstraction (contexte, conteneurs, composants, code) |
| HTTP | HyperText Transfer Protocol — protocole de transfert hypertexte |
| REST | Representational State Transfer — style d'architecture des interfaces web |
| RNCP | répertoire national des certifications professionnelles |
| SI | système d'information |
| VBA | Visual Basic for Applications — langage des formulaires de l'application existante |

## Ancrage RNCP 40573

Le référentiel national des certifications professionnelles (RNCP) 40573 porte le bloc de compétences
3 (**BC03**). La compétence que ce module travaille dans ce bloc est **« Concevoir une architecture
applicative »** ; sa formulation est citée ci-dessous **sans retouche** :

**BC03 « Concevoir et développer une application informatique »** :

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

Ce module porte la part littérale de cette phrase : concevoir une architecture applicative, et la
concevoir **selon la complexité du système d'information (SI) existant** — pas dans l'abstrait. Les
maquettes des modules suivants n'auront le droit de promettre que ce que cette architecture est capable
de servir.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. distinguer ce que chaque couche d'une application décide et ce qu'elle ne décide pas ;
2. situer un schéma d'architecture au bon niveau d'abstraction, et s'arrêter au niveau composant ;
3. dériver les ressources d'une API (interface de programmation d'application) d'un besoin métier, et
   non d'un écran ;
4. justifier un choix d'architecture par une contrainte du besoin, de la sécurité ou de l'existant, et
   écarter un contre-choix par la même règle ;
5. reconnaître, dans un système existant, ce qu'il impose, ce qu'il interdit et ce qu'il recommande.

## 1. Pourquoi l'architecture précède l'écran

Un écran n'est pas un objet autonome : c'est le point de livraison d'un composant. Ce qu'il peut
afficher, à quel niveau de détail, et sous quelles conditions de droits se décide **avant** qu'on le
dessine. Un écran de colisage n'affiche un poids calculé que si un composant le calcule ; il ne propose
pas de corriger le colisage consigné si le service ne sait pas qui l'a modifié, ni quand.

Corollaire, à énoncer sans détour : **une maquette qui promet un écran que l'architecture ne peut pas
servir est un faux contrat.** Promettre un historique des modifications alors que rien ne journalise,
promettre des coordonnées bancaires masquées alors que le service les renvoie en clair, promettre un
accès depuis l'atelier alors que rien n'est accessible hors du poste du bureau : dans les trois cas, la
maquette est prête, l'implémentation ne vient pas, et la responsabilité est portée par la conception.

La chaîne du référentiel se lit dans cet ordre : analyser les besoins fonctionnels et les exigences de
sécurité, **concevoir l'architecture**, produire les maquettes représentatives, obtenir la validation
du commanditaire. Chaque ligne de traçabilité ouverte au M01 se termine par un composant ou une
ressource : c'est cette colonne que le présent module remplit.

Ce que ce module ne traite pas : le matériel, le réseau et le stockage. Ils n'entrent ici que comme
**contraintes du besoin** — un poste unique, un débit montant faible, des coupures — et jamais comme
sujet d'exposé.

## 2. L'existant comme contrainte de conception

Chez DIGICHEESE, l'application en place est une application Access et VBA (Visual Basic for
Applications) : une base de cinquante à soixante mégaoctets, onze ans d'historique, un seul poste qui la
porte (celui du bureau), trois à cinq incidents par mois et des lenteurs dès qu'une liste dépasse
quarante mille lignes. Un seul compte partagé, dont le mot de passe est noté dans un tiroir. La
sauvegarde se fait le vendredi à 17 h 00, quand on y pense. C'est cette application-là qu'il faut
remplacer, et c'est elle qui fixe le prix d'entrée.

**Ce que l'existant impose.** Six tables portent le modèle métier : `Client`, `Objet`, `Entcde`,
`Dltcode`, `Conditionnement`, `Rel_cond`. On ne le réinvente pas : c'est ce modèle que la reprise devra
relire, et c'est lui qui détient l'historique dont l'entreprise a besoin quand un client conteste une
livraison. Deux conséquences de conception. Les noms hérités restent des noms hérités — l'un d'eux,
`Dltcode`, n'est compris par personne dans l'entreprise — et une architecture qui prétend les traduire
dans tous ses composants les rendra illisibles partout ; il vaut mieux un seul endroit qui les connaisse.
Et la reprise de cent vingt-trois mille commandes et de six cent quatre-vingt mille lignes est une
**contrainte de volume et de forme**, pas un sujet de ce module.

**Ce que l'existant interdit**, et que la cible devra donc apporter : le multi-utilisateur concurrent
(les trois rôles doivent travailler en même temps, chacun sur son poste), les droits fins (prix d'achat
invisibles à l'atelier, coordonnées bancaires masquées, catalogue modifiable par le seul Opérateur
Stock) et l'accès distant. Ces trois manques sont déjà écrits comme des besoins d'action dans le
catalogue : ouvrir une session sous son propre nom, tenir les comptes et les rôles, consulter le journal
filtré. Une architecture qui les traite comme des détails d'écran les manquera tous les trois.

**Ce que l'existant recommande** : la continuité de service pendant la bascule. Les bons papier restent
imprimés et conservés pendant la vérification, la formation se fait sur les postes avec les données de
l'entreprise, et l'on ne change pas d'outil en pleine pointe de décembre. Une architecture qui suppose
un basculement instantané n'est pas une architecture pour cette entreprise.

## 3. Les couches

Le découpage de référence sépare trois responsabilités : la **présentation**, le **domaine** et l'**accès
aux données** (Martin Fowler, *Presentation Domain Data Layering*, 2015). Ce n'est pas une formalité de
vocabulaire : chaque couche répond à un problème nommé du cas.

**La présentation** décide de ce qui est montré, dans quel état — en chargement, vide, en erreur,
refusé — et sous quelle forme. Elle ne décide ni d'un droit, ni d'un calcul, ni d'un prix. Ce qu'elle
affiche, elle le reçoit.

**Le domaine** décide des règles : qu'un colis isotherme ne dépasse pas huit kilos ni une caisse bois
vingt kilos, qu'une pièce entière ne se coupe pas pour remplir un colis, qu'un seuil d'alerte se compte
en trois jours de vente moyenne et un réapprovisionnement en cinq, qu'au-delà de trois colis on bascule
en palette ou en tournée et que cette bascule est une décision de l'opérateur. Il ne décide ni de
l'apparence, ni de la manière dont les tables sont lues et rangées.

**L'accès aux données** décide de la lecture et de l'écriture des six tables existantes, et de la
correspondance entre les objets du domaine et ces tables. Il ne décide ni d'un droit, ni d'une règle
métier : il transporte et il range.

Pourquoi ce découpage plutôt qu'un autre : dans l'application en place, les règles vivent dans les
formulaires VBA — la limite de poids, le calcul des pains de glace, l'arrondi au kilo supérieur sont
dans l'écran qui les affiche. Résultat : la règle ne se vérifie qu'en ouvrant l'écran, ne se teste pas,
et change de comportement quand l'écran change. Sortir les règles des formulaires rend possible ce que
l'entreprise demande explicitement : savoir qui a modifié quoi, et appliquer la même règle quel que soit
l'écran qui la déclenche.

Une couche ne parle qu'à sa voisine. La présentation ne lit jamais une table directement, et c'est
précisément cette discipline qui rend l'autorisation vérifiable : s'il n'existe qu'un chemin, il n'y a
qu'un endroit où contrôler.

## 4. Les composants et leurs interactions

Le modèle C4 — quatre niveaux d'abstraction emboîtés, le contexte, les conteneurs, les composants et le
code, chacun avec son diagramme — décrit une architecture. Trois niveaux nous servent ici ; le
quatrième non.

**Le contexte** : le SI cible, les trois rôles qui s'y connectent — Administratrice, Opérateur Colis,
Opérateur Stock — et les systèmes avec lesquels il échange, comme l'export mensuel des ventes attendu
par le cabinet comptable, plus deux flux qui restent sur papier aujourd'hui : le bordereau remis au
transporteur et le bon de préparation. Le contexte dit qui est dedans et qui est dehors ; il ne dit rien
de l'intérieur.

**Les conteneurs** : l'interface, le service, la base relationnelle. Des applications, pas des machines :
l'hébergement reste hors du sujet.

**Les composants** : à l'intérieur de chaque conteneur — l'interface comme le service — les unités qui
portent chacune une responsabilité. C'est ici qu'on s'arrête. Le niveau du code ne se dessine pas dans
un dossier de conception : **une page lisible, pas quatre.**

Où couper ? Là où une responsabilité change pour une raison propre. La règle de colisage ne changera
pas pour les mêmes raisons que la tenue des comptes, ni les comptes pour les mêmes raisons que les
seuils de stock. Les quatre familles du catalogue d'écrans — préalable commun, Administratrice,
Opérateur Colis, Opérateur Stock — ne donnent pas le découpage : elles indiquent quatre raisons de
changer, ce qui n'est pas la même chose qu'un plan de composants.

Les interactions, ensuite. La présentation appelle le service ; le service appelle l'accès aux données ;
l'accès aux données parle aux six tables. Deux règles en découlent. **Le journal s'écrit depuis le
service**, jamais depuis l'écran : une trace produite par l'affichage ne prouve rien, puisque
l'affichage peut être contourné. Et **aucun composant ne lit une table sans passer par le service** :
un raccourci direct vers la base contourne le contrôle des droits — exactement le contournement que
l'existant a installé avec le mot de passe du tiroir.

## 5. L'API

L'API est le contrat entre l'interface et le service : elle dit ce que le service promet, à quelles
conditions et sous quelle forme — jamais comment cela s'affiche.

Une **ressource** est une chose du métier, nommée au singulier, identifiée et adressable : une commande,
un client, un objet du catalogue, un conditionnement, une ligne de commande, un lot reçu, un compte.
Trois règles pour les dériver sans se tromper. On les dérive **d'un besoin**, pas d'un écran : deux
écrans peuvent lire la même ressource, un écran peut en lire trois. On les nomme **avec les mots de
l'entreprise** : elle dit « objet », « colisage », « tournée », et ne veut pas d'anglais. Et on ne met
dans une ressource **que ce que le domaine décide** : un poids calculé n'est pas une donnée à écrire,
c'est un résultat à lire.

Les **verbes** sont ceux du protocole HTTP (HyperText Transfer Protocol) et disent l'intention : lire,
créer, remplacer, corriger partiellement, supprimer. Les **statuts** disent le sort de la demande :
succès, création, requête invalide, accès refusé, ressource absente, conflit, erreur du service. Le
**contrat d'interface** s'arrête là : il ne contient aucune mise en page, aucune couleur, aucune phrase
d'écran.

Le modèle de Richardson décrit la maturité d'une telle interface en quatre niveaux successifs, numérotés
de 0 à 3 : le niveau 0, un point d'entrée unique par lequel tout passe ; le niveau 1, des ressources
distinctes ; le niveau 2, les verbes et les statuts du protocole ; le niveau 3, l'hypermédia — le
service qui indique lui-même, dans sa réponse, les transitions possibles. **Viser le niveau 2 suffit
ici**, et ce n'est pas de la paresse : c'est le niveau où une ressource a une adresse stable, où un
refus se distingue d'une absence, et où l'interface peut afficher un vrai état d'erreur au lieu d'un
message unique. Le niveau 3 coûterait sans rien apporter : il suppose une interface qui découvre ses
actions à l'exécution, donc plus complexe à écrire et à maintenir, alors que les parcours des trois
rôles sont courts, connus et stables — et que la cible devra rester tenable par deux personnes, sans
astreinte.

## 6. Les choix justifiés, et le contre-choix

La cible de référence — une API REST (*Representational State Transfer*, style d'architecture des
interfaces web) en couches, un service et une interface séparés, une base relationnelle, et un
hébergement externalisé, élément de la cible annoncée que ce module ne traite pas — est le point de
départ de l'argumentation, pas son résultat. Un choix ne vaut que par la contrainte qu'il sert. La
question à poser à chaque fois est : **quelle phrase du dossier tomberait si je faisais l'inverse ?**

**Service et interface séparés, plutôt que des pages rendues par le service.** Parce que les trois rôles
lisent les mêmes données dans des contextes opposés — l'Opérateur Colis consigne le colisage debout à
l'atelier, l'Administratrice saisit assise au bureau. Parce que l'autorisation doit être tenue en un
seul endroit vérifiable, et non répétée dans chaque page. Parce que la présentation doit pouvoir évoluer
sans qu'on retouche les règles.

**Une base relationnelle.** Parce que le modèle existant est relationnel et que la reprise doit rester
lisible : les six tables, leurs liens, les deux cent dix liens entre objets et conditionnements. Ce
n'est pas un choix de modernité, c'est la conséquence d'une contrainte de continuité.

**Un découpage en couches.** Parce que les règles sont aujourd'hui noyées dans les formulaires VBA, et
que l'entreprise demande de savoir qui a modifié quoi — ce qu'aucune règle enfermée dans un écran ne
permet d'obtenir.

Deux mécanismes de séparation méritent d'être nommés, chacun pour le besoin qu'il sert. Un **point
d'accès unique aux tables existantes** : les noms hérités ne sont lisibles qu'à un seul endroit, et le
jour où la lecture d'une table mal nommée doit être revue, on ne cherche pas dans toute l'application.
Une **séparation nette entre ce qui décide et ce qui affiche** : elle permet de vérifier un droit sans
ouvrir d'écran, seule manière de prouver qu'il est tenu.

Le **contre-choix à écarter** est celui qui revient toujours : mettre les règles dans l'écran et
laisser l'interface interroger les tables directement. Il est plus rapide à démarrer, et il tient tant
que rien ne change. Il tombe sur trois contraintes du cas : les droits ne sont plus vérifiables —
masquer un prix d'achat à l'écran ne l'empêche pas d'arriver dans la réponse ; le journal ne peut plus
être tenu, puisque aucune action ne passe par le service ; et la règle de colisage serait réécrite à
chaque nouvel écran qui en a besoin.

Une justification qui tient sans le cas ne justifie rien. « C'est plus moderne » n'est pas un argument ;
« le débit montant est de zéro virgule huit mégabit par seconde et le service est appelé depuis
l'atelier » en est un.

## 7. Ce que l'architecture impose à la maquette

C'est le pont vers les modules suivants, et il se lit en cinq conséquences.

**Des états, pas un écran réussi.** Toute lecture peut être en chargement, vide ou en erreur. Le réseau
tombe une à trois fois par mois, de dix minutes à deux heures : un écran sans état d'erreur est un écran
qui ment une fois par mois.

**De la pagination sur les listes longues.** Cent quatre-vingts clients actifs et quarante-cinq
commandes par jour, mais cent vingt-trois mille commandes d'historique et six cent quatre-vingt mille
lignes : une liste qui charge tout ne tient ni le débit ni le poste. Le nombre de résultats affichés est
une décision d'architecture avant d'être une décision d'écran.

**Un état « droits insuffisants ».** L'autorisation se vérifie côté service ; l'écran ne fait que la
refléter. Ce qui n'existe pas pour le rôle ne s'affiche pas, et ce qui est refusé se dit. Un écran qui
se contente de cacher un bouton n'a rien réglé : la ressource reste joignable par le même service.

**Un coût de transport assumé.** Le débit montant est de zéro virgule huit mégabit par seconde : ce que
l'écran envoie compte autant que ce qu'il affiche.

**Un masquage décidé en amont.** Les coordonnées bancaires s'affichent masquées par défaut et se
dévoilent à la demande, avec une trace : le service doit donc savoir répondre aux deux cas et écrire le
journal du dévoilement. Un écran ne peut pas promettre ce que le service ne sait pas distinguer.

Ces cinq points deviennent, dans les modules suivants, des exigences d'écran : états et parcours (M04),
traduction des exigences de sécurité et d'accessibilité (M05), décisions à faire valider (M06).

## 🎬 Démonstration — construire le schéma à partir des cas d'utilisation

La démonstration part des cas d'utilisation du cours de modélisation des processus, **jamais des
écrans** : c'est l'inverse de l'ordre habituel, et c'est tout son intérêt. Ce qui est montré est un
geste, pas un schéma abouti ; aucun schéma complet n'est projeté, et le résultat appartient au travail
des sous-groupes.

Le déroulé, à voix haute. Prendre un cas d'utilisation et poser une seule question : **quelle décision
ce cas tranche-t-il ?** La réponse donne une responsabilité, donc un composant — et non l'inverse. Puis
deux questions de contrôle, dans cet ordre : **qui a le droit de déclencher ce cas ?** — ce qui fait
apparaître le contrôle des droits et le journal ; **quelles données faut-il lire, et lesquelles
écrire ?** — ce qui fait apparaître les ressources de l'API. Recommencer avec le cas suivant et regarder
si le composant existe déjà : s'il existe, on ne le duplique pas ; s'il n'existe pas, on se demande
s'il manquait ou si le découpage précédent était faux.

La démonstration se termine par ce qu'elle n'a pas su placer et par ce qu'elle laisse ouvert.
C'est la partie la plus utile : un schéma honnête dit aussi ce qu'il ne couvre pas.

## Atelier A2 — Architecture applicative du SI cible (1 h 15)

> **Pièce du dossier de conception alimentée** : architecture applicative détaillée et justification
> des choix.

En une heure et quinze minutes, votre sous-groupe produit trois choses : un **schéma en couches et en
composants** du SI cible, la **liste des ressources de l'API** avec les verbes réellement utilisés, et
**trois choix justifiés dont un contre-choix écarté**. La répartition du temps à l'intérieur de l'heure
et quart appartient au sous-groupe : c'est le livrable qui est contraint, pas la méthode.

**Ce qui doit tenir.**

- Chaque besoin d'action du catalogue et chaque exigence du dossier de besoins est porté par un
  composant nommé. Un besoin sans composant est un geste sans outil — exactement ce que le dossier
  reproche à l'application en place. Cela ne fixe **aucun nombre** : une douzaine de composants bien
  nommés vaut mieux que trente, et un composant qui ne porte qu'un seul geste se fusionne avec son
  voisin. Ce qui se compte, ce n'est pas le nombre de boîtes : c'est le nombre de besoins qui n'en ont
  aucune.
- Chaque ressource de l'API se rattache à une famille d'écrans. Une ressource que personne n'affiche
  n'a pas lieu d'exister ; un écran dont aucune ressource ne porte les données ne peut pas exister.
- Chaque justification s'appuie sur une contrainte du besoin, de la sécurité ou de l'existant —
  **jamais sur une préférence**. Le test est simple : si la phrase tient sans le cas, elle ne justifie
  rien.

**Ce qui n'est pas demandé.** Un schéma exhaustif, un **quota de composants** — le découpage se juge à
ce qu'il porte, pas au nombre de boîtes —, une comparaison d'architectures candidates, un choix de
langage, de base ou d'hébergeur, du code, de la requête de base de données, un schéma de déploiement. Le
niveau attendu est celui du composant, pas celui du code.

