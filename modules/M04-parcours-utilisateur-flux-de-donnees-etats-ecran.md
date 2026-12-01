# M04 — Parcours utilisateur, flux de données et états d'écran

**Cours P2 « Conception applicative et maquettes »** · Série Gestion de projet (Diginamic). Le module M03 vous a fait produire des écrans : zoning, arborescence, wireframes basse fidélité. Celui-ci les met en mouvement — un parcours relie les écrans, un flux de données dit ce qui circule entre eux, des états disent ce qui arrive quand ça se passe mal. Il livre la seconde moitié de la pièce « maquettes et flux de données » du dossier de conception ; le module M06 l'assemblera et la fera valider, le module M05 y portera la passe transverse de sécurité et d'accessibilité.

**Cas fil rouge.** DIGICHEESE, fromagerie fictive. Vous travaillez avec les documents que vous avez en main depuis le module M01 : le dossier de besoins, la fiche des rôles et de leurs droits, le catalogue des besoins d'action par rôle, et la représentation de l'écran existant.

## Sigles

| Sigle | Développé |
|---|---|
| API | *Application Programming Interface* — interface de programmation applicative |
| BC03 | Bloc de compétences 03 « Concevoir et développer une application informatique » |
| Hi-Fi | *high fidelity* — haute fidélité |
| Lo-Fi | *low fidelity* — basse fidélité |
| Mid-Fi | *medium fidelity* — moyenne fidélité |
| RGPD | Règlement général sur la protection des données |
| RNCP | Répertoire national des certifications professionnelles |
| UX | *user experience* — expérience utilisateur, au sens du titre de la référence citée |

## Ancrage RNCP 40573 (*Répertoire national des certifications professionnelles*) — BC03 (bloc de compétences 03) « Concevoir et développer une application informatique »

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

**Ce que ce module porte de cette phrase.** La seconde moitié de « afin de produire des maquettes représentatives » : un écran isolé ne prouve rien, c'est le parcours d'écrans qui prouve une intention, et ce sont les états qui prouvent qu'on a regardé ce qui arrive quand ça se passe mal. C'est aussi le critère du référentiel « maquettes (wireframes) claires pour interfaces utilisateur et flux de données » : les flux de données ne sont pas un supplément au livrable, ils en font partie.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. **lire et produire un wireflow** : une séquence d'écrans complète, avec ses embranchements, ses retours et ses impasses ;
2. **énumérer les états d'un écran** et rattacher chacun à un critère d'acceptation déjà écrit, jamais à une intuition ;
3. **tracer le trajet d'une donnée** de l'écran à la ressource puis à la table, et dire ce qu'un écran affiche, transporte, ou ne doit jamais recevoir ;
4. **minimiser l'affichage par rôle** en rattachant chaque donnée montrée à un droit du dossier ;
5. **passer au Mid-Fi** (*medium fidelity*, moyenne fidélité) sans perdre la discipline de la basse fidélité, avec des annotations numérotées qui renvoient à une ligne de traçabilité et à une ressource.

---

## 1. Parcours et wireflows

### 1.1 Pourquoi un écran isolé ne prouve rien

Un écran montre une composition : des zones, des libellés, des actions. Il ne montre ni d'où l'on vient, ni ce qui se passe après, ni ce qui reste à faire quand le geste échoue. Une maquette seule est donc une **illustration** : elle dit à quoi ressemblera une étape, jamais si le travail aboutit.

Un **parcours** est autre chose : la séquence complète d'écrans qu'un acteur traverse pour atteindre un résultat, depuis son arrivée jusqu'à ce que ce résultat soit visible. Il se lit toujours pour **un acteur** et **un objectif** — « l'Opérateur Colis prépare une commande » est un parcours ; « l'application de gestion » n'en est pas un.

Trois temps, toujours les mêmes, et chacun se vérifie à l'écran :

- **l'arrivée** — d'où je viens, sous quel rôle je suis connecté, ce que je vois en premier ;
- **l'action** — le geste principal, celui pour lequel l'écran existe ;
- **le résultat** — ce qui a changé, et comment je le constate sans avoir à le deviner.

Si le dernier écran ne dit pas ce qui a changé, le parcours n'est pas terminé : il s'arrête sur une action, pas sur un résultat.

### 1.2 Le wireflow, et ce qu'il montre

Un **wireflow** est la représentation d'un parcours : des écrans et des liens. C'est le livrable d'expérience utilisateur (UX) décrit par Nielsen Norman Group dans l'article cité en Sources — le titre en est vérifié, le module n'en paraphrase pas la définition. Sa valeur ne tient pas au dessin mais à ce qu'il rend visible et qu'aucune maquette ne montre :

- **l'avancement** — le parcours progresse vers le résultat, et chaque lien porte l'action qui le déclenche ;
- **le retour arrière** — un lien explicite vers un écran nommé par son numéro, avec ce qu'on perd en revenant : la saisie, le contexte, la sélection ;
- **le rebouclage** — un écran qui renvoie à un écran déjà traversé pour recommencer l'action ; l'abandon et l'annulation passent par là, ils se dessinent au lieu de rester implicites ;
- **les impasses** — l'écran d'où aucun chemin ne mène au résultat attendu ; elles se déclarent, corrigées ou assumées.

Convention de la planche, à tenir d'un bout à l'autre du dossier quand vous la dessinez : **une page par écran**, un lien par transition, **l'action sur le lien** (« valider », « imprimer », « revenir »), un embranchement marqué là où le parcours se sépare, l'état d'erreur posé à côté de l'écran qui le produit. Les liens entre pages se posent dans l'outil du cours (draw.io) ; un lien n'est pas un écran de plus, c'est une transition.

```
[écran 1] --(action)--> [écran 2] --(action)--> [écran 3 : résultat]
                            |
                            +--(échec)---> [état d'erreur] --(retour)--> [écran 2]
```

Un wireflow couvre **un parcours**, pas l'application. Un schéma qui prétend montrer tous les écrans de tous les rôles ne se lit plus : c'est une arborescence déguisée, et l'arborescence a été produite au module M03 pour un autre usage.

### 1.3 La règle des trois clics se vérifie sur le parcours

La règle de profondeur vue au module M03 porte sur l'arborescence. Elle ne dit rien du parcours : une arborescence courte peut cacher un parcours long, dont chaque étape est nécessaire, et une arborescence profonde peut livrer un parcours en deux gestes. C'est donc **sur le parcours** qu'on compte, de l'arrivée au résultat — et si le compte est mauvais, on cherche l'écran qui ne sert à rien, pas la rubrique à supprimer.

### 1.4 Le parcours avant le détail

Un parcours se dessine **avant** de dessiner les écrans qu'il contient, et il se valide avant qu'on les détaille. L'ordre inverse — dessiner dix écrans, puis chercher comment ils s'enchaînent — produit des écrans justes au mauvais endroit, et un parcours qu'on rafistole avec des boutons « retour ». Le module M03 vous a fait produire un écran pivot ; ce module vous demande de dire **autour de quoi** il pivote.

### 1.5 Trois questions avant de tracer la première flèche

Elles se répondent par écrit, en trois lignes, et elles évitent un wireflow qui ne sait ni où il commence ni où il s'arrête :

- **Qui arrive, et d'où ?** L'entrée d'un parcours n'est pas l'écran d'accueil : on entre par la tâche en cours, pas par un menu. L'entrée se décrit donc par la situation qui amène l'acteur — ce qu'il a en main quand il ouvre l'application —, jamais par le seul nom d'un écran.
- **Quel est le résultat observable ?** Ce que l'acteur voit quand c'est fini — un statut changé, un bon imprimé, un colis consigné. Un parcours dont on ne sait pas nommer le résultat ne se termine jamais.
- **Que se passe-t-il si l'acteur s'arrête au milieu ?** Une commande à moitié saisie, un colisage à moitié consigné : le parcours doit dire dans quel état il laisse les données, sinon c'est l'implémenteur qui décidera à votre place.

### 1.6 Ce que le parcours et ses états deviennent dans le dossier

Un parcours ne se rend pas comme une image : il se rend comme une **pièce**, et tout ce qui la compose se dépose dans la trame de l'atelier A4.

- **Le wireflow**, sous l'une des **deux formes admises** — une **planche dessinée** (une page par écran, un lien par transition, l'action écrite sur le lien) ou les **deux tableaux** de la trame, les écrans puis les liens. Les deux se valent ; beaucoup de sous-groupes rendent les deux, la planche pour lire et les tableaux pour vérifier.
- **La grille des états**, une page par écran : les états que cet écran porte, le critère d'acceptation qui les justifie, et l'origine de ce critère.
- **La ligne de traçabilité de chaque écran** — celle ouverte en atelier A1 et prolongée au module M03 : elle ne se réécrit pas, elle s'étend à la ressource. Le **droit**, lui, n'a pas de colonne dans la table d'ouverture : il s'écrit dans la colonne « rôle et droit requis » de la grille de relecture A4 bis (§ 5), et c'est par là qu'il entre au dossier.

C'est cet ensemble qui rend une maquette « représentative » au sens du référentiel : l'écran seul illustre, le parcours prouve, la grille des états engage. Le module M06 assemble ces pièces et les fait valider écran par écran ; un état resté dans une note personnelle ne sera ni validé, ni implémenté.

---

## 2. Les états d'un écran

### 2.1 Un écran n'a pas un état, il en a plusieurs

Un écran nominal — celui qu'on dessine d'abord, avec des données présentes et un geste qui réussit — n'existe presque jamais tel quel en production. Il existe aussi quand il n'y a rien à montrer, quand la donnée arrive, quand la saisie est refusée, quand le service ne répond pas, quand le rôle n'a pas le droit, et quand l'action est irréversible. Ces situations ne sont pas des cas rares : ce sont des états de l'écran, et un écran qui n'en dessine aucun laisse l'implémenteur les inventer.

Sept familles, à passer en revue **pour le parcours** — les sept sont couvertes au moins une fois sur le parcours, et chaque état se rattache à l'écran ou aux écrans qui le portent. Un écran n'instruit que les états qui le concernent : un écran de consultation sans liste n'a rien à dire du vide, un écran de saisie n'a pas de confirmation d'action irréversible à porter. Le grain « par écran » n'est pas une consigne de production, c'est une question de relecture — un état oublié sur un écran qui aurait dû le porter.

| État | Quand il apparaît | Ce que l'écran doit porter |
|---|---|---|
| **Nominal** | données présentes, geste possible | la composition de référence, le geste principal visible |
| **Vide** | première utilisation, aucune donnée encore | ce qu'il faut faire pour commencer, jamais un cadre blanc |
| **Chargement** | la donnée est demandée, pas encore arrivée | la preuve que quelque chose se passe, et ce qui reste cliquable |
| **Erreur de saisie** | une valeur est refusée par une règle | le champ fautif nommé, la règle énoncée, la saisie conservée |
| **Erreur technique** | le service ne répond pas, la requête échoue | ce qui n'a pas abouti, ce qui est conservé, quoi faire ensuite |
| **Droits insuffisants** | le rôle n'a pas le droit sur cette action ou cette donnée | l'interdiction explicite, jamais une absence inexpliquée |
| **Confirmation d'action irréversible** | le geste ne se défait pas | l'objet nommé, l'effet annoncé, le choix de revenir en arrière |

### 2.2 Un état sans critère d'origine est un état inventé

Chaque état se rattache à un **critère d'acceptation déjà écrit** — ceux que vous avez rédigés en atelier A1, au format « étant donné… quand… alors… ». Le critère d'écriture ne change pas : c'est le même document qui dit ce que l'écran doit faire et qui justifie l'état qu'on dessine.

Le stock d'ouverture n'en fonde que trois, et il ne les fonde pas tous. Le **nominal** vient du critère nominal, l'**erreur de saisie** du critère d'erreur, les **droits insuffisants** du critère de sécurité. Les quatre autres familles — vide, chargement, erreur technique, confirmation d'action irréversible — n'ont pas de critère au stock. Un état n'a donc que trois issues, et aucune n'est le silence : soit le critère existe et se recopie ; soit il se **complète sur place et se date**, et il se déclare comme complété dans la colonne prévue de la grille des états ; soit l'état se porte comme **question ouverte** du dossier, et il ne se dessine pas.

Trois conséquences pratiques :

- un état qui n'a pas de critère ne se dessine pas « au cas où » : il se complète et se date, ou il se déclare en question ouverte ;
- un état se dessine **sur l'écran concerné**, pas dans une annexe : un état rangé ailleurs ne sera pas implémenté ;
- deux états peuvent se ressembler à l'écran mais pas au dossier : c'est le critère, pas le dessin, qui dit lequel est attendu.

### 2.3 Ce que les cas d'erreur du métier apportent

Les états les plus utiles ne viennent pas d'une liste générique : ils viennent des erreurs que le métier connaît déjà. Le dossier en nomme plusieurs, et l'écran existant en montre les dégâts.

- **La commande incorrecte.** Aujourd'hui, l'écran de saisie n'a ni état ni lecture seule : tout reste modifiable en permanence et l'enregistrement écrase la valeur précédente, sans trace (pièce 06, « l'écran existant », § 5). Un état « corriger » implique donc de dessiner ce que l'écran montre *avant* la correction, et ce qu'il garde *après*.
- **Le colisage qui ne tombe pas juste.** Tous les objets ne se divisent pas : les tomes de 2,8 kg ne se coupent pas et occupent parfois un conditionnement à moitié vide, alors que la règle des 8 kg s'applique (données de référence, § 4.2). Un écran de colisage sans état « ce qui ne rentre dans aucun » renvoie l'opérateur au crayon.
- **La liste qu'on ne peut pas dérouler.** 123 000 commandes et 680 000 lignes dans l'existant (données de référence, § 3.3) : un écran de recherche sans état de chargement ni pagination est un écran qui ne s'ouvre pas.

### 2.4 Le vocabulaire pour en parler

Les dix heuristiques de Nielsen servent ici de **vocabulaire d'argumentation**, pas de programme à réciter (voir Sources). Trois suffisent pour défendre un état en revue : la **visibilité de l'état du système** — l'utilisateur doit savoir où en est la machine, d'où l'état de chargement ; la **prévention des erreurs** — mieux vaut empêcher que réparer, d'où la confirmation ; l'**aide à la reconnaissance plutôt qu'au rappel** — garder sous les yeux ce qui a été saisi plutôt que le faire mémoriser. Une revue ne demande pas « est-ce joli », elle demande « comment sais-tu que l'utilisateur voit où il en est ».

### 2.5 Ce que l'écran dit d'une interdiction

Quand un rôle n'a pas le droit sur une donnée ou une action, **l'écran dit l'interdiction** : il ne laisse pas une absence inexpliquée, qu'un lecteur prendra pour un oubli de maquette. Ce que l'écran en montre — une donnée retirée, un geste grisé et annoté, un accès refusé — est une décision de conception, et l'arbitrage entre ces traitements appartient au module M05, qui porte la passe transverse de sécurité. Le rôle et le droit, eux, s'écrivent dans la colonne « rôle et droit requis » de la grille de relecture A4 bis (§ 5) : c'est cette grille qui les fait entrer au dossier, pas la table de traçabilité d'ouverture.

### 2.6 Où poser un état dans le wireflow

Un état n'est pas un écran de plus : il **s'accroche** à l'écran qu'il concerne. Il se pose donc à côté de cet écran, relié par la transition qui le déclenche — le refus de validation, l'échec de la requête, le clic sur l'action irréversible. Deux erreurs symétriques, et elles coûtent cher toutes les deux : poser l'état sur le chemin nominal, ce qui rend le parcours illisible ; le renvoyer dans une annexe, où personne ne l'implémentera. La confirmation d'action irréversible est le seul cas où l'état est un écran à part entière : c'est un moment où l'acteur doit décider, pas une information à lire.

---

## 3. Les flux de données

### 3.1 De l'écran à la ressource, puis à la table

Un écran n'est pas l'application : il est le point où une donnée est lue, saisie et renvoyée. Trois étages, à nommer pour chaque écran du parcours :

- **l'écran** — ce que l'acteur voit et manipule ;
- **la ressource** — ce que l'écran interroge ou transmet, tel que la liste des ressources produite en atelier A2 l'a établi (une commande, un client, un conditionnement…). C'est ce que l'application expose au travers d'une interface de programmation, une **API** (*Application Programming Interface*). Une ressource n'est pas un écran : le même objet peut être servi à trois écrans différents ;
- **la table** — ce que le dossier nomme réellement. Les six tables du cas s'écrivent `Client`, `Objet`, `Entcde`, `Dltcode`, `Conditionnement`, `Rel_cond`.

**La correspondance écran → table se lit ; elle ne se devine pas.** Les noms de tables, et ce à quoi chacune sert, se relèvent dans l'écran existant (pièce 06, § 4 et § 5) quand il nomme ce qu'il manipule, et dans les besoins d'action du catalogue (pièce 07). Ces noms hérités ne se décodent pas à l'écran, et une maquette n'a pas à les afficher : ce que l'écran montre, ce sont les mots du métier — commande, ligne, objet, conditionnement, colisage. Ce que contient une table ne se déduit pas de son nom : on relève, on ne devine pas.

### 3.2 Trois questions par donnée

Pour chaque donnée qui traverse l'écran, trois questions, et trois réponses à écrire :

1. **Qu'affiche-t-il ?** — la donnée est lue et montrée ; elle exige un droit et un libellé compréhensible.
2. **Que transporte-t-il ?** — la donnée est saisie ou transmise sans être interprétée ; elle exige une règle de contrôle et un état d'erreur.
3. **Que ne doit-il jamais recevoir ?** — la donnée existe mais ne regarde pas ce rôle ; elle exige une décision explicite, pas un silence.

L'écran de saisie de l'existant (pièce 06, § 5) donne les trois cas d'un coup. Il **affiche** l'entête de la commande et ses lignes — jusqu'à 14 lignes par commande (données de référence, § 2.2) —, sans séparation entre l'entête, les lignes et les totaux. Il **transporte** des quantités, des poids et des conditionnements, sans contrôle de vraisemblance : une quantité fausse se recalcule et s'enregistre. Et il **reçoit ce qu'il ne devrait pas** : le prix de vente s'affiche à côté du poids pour quiconque ouvre le formulaire, alors que l'Opérateur Colis n'a pas à le voir (fiche des rôles, § 4).

### 3.3 Le flux n'est pas à sens unique

Un écran qui ne fait que lire est rare. Le plus souvent il renvoie aussi : le colisage réellement fait, corrigé de ce qui avait été proposé ; une quantité remplacée, avec son motif ; un statut avancé, avec sa date et son auteur. Ce retour-là doit être **visible à l'écran suivant**, sinon l'acteur ressaisit ce qu'il vient de saisir — c'est exactement le mécanisme du bon annoté au stylo que le bureau ressaisit le lendemain (pièce 06, § 6). Un flux qui ne revient pas est un flux qui se perd.

### 3.4 Le contexte porté d'un écran à l'autre

Un parcours qui repart de zéro à chaque écran oblige l'acteur à tout ressaisir — c'est le défaut constaté de l'existant, où le retour au menu efface le contexte et où « rien ne rappelle où l'on s'était arrêté » (pièce 06, § 3). Trois informations au minimum doivent traverser le parcours sans être redemandées : **qui agit** (le compte et le rôle sous lesquels on travaille), **sur quoi** (la commande, l'objet ou le conditionnement ouvert), et **où l'on en est** (l'étape atteinte et ce qui reste à faire). Ce sont trois lignes à écrire dans le wireflow, pas trois composants à dessiner.

### 3.5 Le tableau à tenir par écran

Quatre colonnes suffisent à décrire le flux, et elles se remplissent pour **chaque** écran du parcours : la donnée, la ressource qui la porte, la table du dossier, le rôle et le droit requis. La grille de relecture A4 bis (§ 5) en compte sept, et les trois qu'elle ajoute ne sont pas décoratives : le numéro d'annotation qui relie la ligne à l'écran, le verbe, et le sens — lecture ou écriture —, c'est-à-dire ce qui distingue ce que l'écran affiche de ce qu'il renvoie. Ce tableau n'est pas un document séparé : il prend la ligne de traçabilité ouverte en atelier A1 — source, besoin du catalogue, écran, composant ou ressource, décision — et il la complète. C'est lui que l'atelier A4 bis utilise pour annoter l'écran Mid-Fi.

**Ce tableau ne reste pas dans un classeur à part : il entre au dossier de conception.** La page de maquette d'un écran — celle qui est décrite au module M06, § 2 — **porte le tableau écran → ressource → table de l'écran qu'elle présente**, en plus du dessin, de ses annotations et de sa décision attendue. Une page qui montre l'écran sans ce tableau ne dit pas par où la donnée passe : le lecteur voit un dessin, il ne peut pas vérifier que l'écran est servi par une ressource et qu'il lit bien une table du dossier. C'est ce tableau qui fait la différence entre une maquette représentative et une illustration.

---

## 4. Données affichées et minimisation

Le principe tient en une phrase : **chaque donnée affichée doit avoir un droit associé et un usage**. Une donnée qui ne sert à aucune décision de l'acteur n'a rien à faire à l'écran — elle alourdit, elle distrait, et elle expose.

Par rôle, le strict nécessaire. Deux exemples pris au dossier, et ce qu'ils imposent à l'écran — si votre parcours est celui de l'Opérateur Stock, la ligne se construit de la même façon, à partir du même tableau des droits (fiche des rôles, § 4) :

| Rôle | Ce qu'il voit à l'écran | Ce qu'il ne doit pas voir | Traitement dans la maquette |
|---|---|---|---|
| **Administratrice** | commandes, lignes, clients, objets, prix, comptes, journal | rien n'est interdit, mais tout n'a pas à s'ouvrir d'emblée | les coordonnées bancaires d'un client sont **masquées** — la fiche des rôles ne dit que cela ; les ouvrir sur un geste, et journaliser l'ouverture, est une décision de conception à justifier en annotation, pas un état du dossier |
| **Opérateur Colis** | l'entête et les lignes de la commande, l'adresse de livraison, le poids | les prix de vente | le prix n'apparaît pas sur l'écran de préparation ; l'adresse se lit sans ouvrir la fiche client |

La consultation des conditionnements par l'Opérateur Colis n'est ni accordée ni refusée par la fiche des rôles : c'est une question ouverte du dossier, qu'une maquette ne tranche pas.

Trois règles qui en découlent :

- **masquage par défaut** : ce qui est sensible s'ouvre sur un geste explicite, jamais à l'ouverture de l'écran ;
- **rien de personnel dans un écran de supervision** : un tableau de bord montre des compteurs — commandes du jour, colis à faire, alertes — pas des personnes ni des adresses ;
- **un écran n'est pas un export** : la possibilité de voir une donnée n'est pas la possibilité de la sortir en liste.

Le lien avec le RGPD (règlement général sur la protection des données) est direct : ce sont des exigences **déjà écrites** au dossier que vous traduisez à l'écran, pas de nouvelles exigences que vous créez. Le module M05 reprend la question comme passe transverse, avec son critère et sa décision.

---

## 5. Le Mid-Fi

### 5.1 La règle absolue

**Jamais de Mid-Fi avant que la structure ne soit validée.** C'est le Lo-Fi (*low fidelity*, basse fidélité) qui se discute — zones, hiérarchie, parcours —, pas le pixel. Un Mid-Fi produit trop tôt fige des choix que la discussion n'a pas encore tranchés, et la revue se met à parler de ce qui se voit au lieu de ce qui se décide. Vous arrivez donc ici avec un écran pivot en basse fidélité validé au module M03, et un parcours dessiné : le Mid-Fi ne fait que rendre cet écran lisible pour un commanditaire qui devra **décider**.

Quatre choses doivent être en main avant de passer au Mid-Fi, et aucune ne se remplace par du goût : l'écran pivot en basse fidélité validé au module M03 ; le wireflow du parcours et sa grille des états (atelier A4) ; la liste des ressources établie en atelier A2 ; la ligne de traçabilité de l'écran, avec le besoin dont il vient.

### 5.2 Trois écarts avec la basse fidélité, et rien de plus

- **Des teintes fonctionnelles.** Quatre au plus, et chacune veut dire quelque chose : validé, en attente, refusé, danger. Ce ne sont pas des goûts : une teinte qui ne porte pas un sens est retirée.
- **Un contenu réaliste.** Des libellés du métier — commande, objet, conditionnement, colisage, tournée, bon de préparation — et des valeurs plausibles, prises aux données de référence. Le contenu en faux texte fait rater exactement ce qu'on cherche à vérifier : la longueur d'un libellé, le nombre de lignes, l'alignement d'une quantité.
- **Des annotations numérotées.** Chaque numéro renvoie à une ligne écrite : la ligne de traçabilité d'où vient l'écran, la ressource API qu'il interroge, l'état qu'il porte, la décision attendue du commanditaire. Une annotation qui renvoie à une intention vague ne vaut rien.

### 5.3 Une annotation, quatre natures

Un numéro posé sur un écran ne vaut que par la ligne écrite à laquelle il renvoie. Quatre natures, qui ne se mélangent pas :

| Le numéro renvoie à | Ce qu'on écrit à côté | Ce que cela prouve |
|---|---|---|
| la **ligne de traçabilité** | la source du besoin et l'écran qu'elle a produit | que l'écran vient d'un besoin, pas d'une intuition |
| la **ressource API** | le nom de la ressource interrogée ou transmise | que la donnée a une source et un contrat |
| l'**état** | l'état dessiné ou la variante qui le porte | que le défaut a été regardé |
| la **décision attendue** | la question posée au commanditaire | que la revue a quelque chose à trancher |

Une annotation qui ne relève d'aucune des quatre est une remarque de goût : elle se retire avant la revue.

### 5.4 Ce que le Mid-Fi ne fait pas

Il ne choisit ni les caractères, ni les marges, ni le style des composants : ces décisions ne se prennent pas dans ce cours. Il ne remplace pas non plus le parcours : un Mid-Fi sans wireflow derrière lui est une image. Enfin, il s'arrête au lien entre pages — **pas de Hi-Fi** (*high fidelity*, haute fidélité), **pas de maquette interactive au-delà de la navigation d'une page à l'autre**. Une démonstration qui a besoin d'un prototype pour convaincre est une démonstration qui n'a pas de traçabilité.

---

## 🎬 Démo

Un formulaire de demande de congés, pris sur un **autre cas** que DIGICHEESE — un dossier de ressources humaines. La démonstration projette quatre choses et les commente dans cet ordre :

1. **le formulaire à l'état nominal**, puis **le même à l'état d'erreur de saisie** : ce qui change, ce qui est conservé, ce que le message nomme ;
2. **l'écran après enregistrement** : ce qui a changé est visible sans qu'on le demande ;
3. **le journal des actions** : qui a fait quoi, quand — la preuve que l'action a laissé une trace ;
4. **la modale de suppression** : l'objet nommé, l'effet annoncé, la sortie possible.

Le commentaire porte sur ce qui **casse** quand l'état manque, pas sur ce qui brille : le formulaire qui perd la saisie au premier refus, la suppression qui ne dit pas ce qu'elle emporte, le journal absent qui rend l'action irresponsable. On montre une méthode de lecture ; la réponse de l'atelier, c'est vous qui la produirez, sur DIGICHEESE.

## Atelier A4 — Parcours et états d'un scénario du dossier (45 min)

*Pièce du dossier de conception alimentée : maquettes et flux de données (seconde moitié).*

**En 45 minutes, produisez deux choses et deux seulement.** Choisissez avec votre sous-groupe **un scénario du dossier** — un récit métier complet, avec son acteur et son objectif, et rattaché à un besoin du catalogue, sans quoi il n'a pas d'origine — et produisez :

1. le **wireflow du parcours**, du premier au dernier écran, sous l'une des deux formes que la trame admet — planche dessinée ou tableaux —, avec ses liens, ses retours et ses impasses ;
2. la **grille des états** du parcours, une page par écran, les sept familles couvertes au moins une fois, chaque état rattaché à un **critère d'acceptation** — repris du stock d'ouverture, ou complété et daté.

Répartition indicative, à ajuster : une vingtaine de minutes pour le wireflow, le reste pour les états.

**Ce qui doit tenir**

- aucun état ne reste muet sur son origine : le critère d'origine est recopié, ou il se complète et se date en se déclarant dans la colonne prévue de la grille — un état sans critère se déclare en question ouverte ;
- aucune donnée affichée sans droit associé — pour chaque donnée montrée, le rôle qui y a droit est nommé ;
- le parcours est complet du premier au dernier écran : arrivée, action, résultat, et ce que devient le geste quand il échoue ;
- chaque écran du wireflow porte sa ligne de traçabilité vers un besoin du catalogue ;
- chaque lien dit ce qui le déclenche, et chaque retour arrière dit vers quel écran il mène ;
- les impasses sont déclarées, corrigées ou justifiées.

**Ce qui n'est pas demandé** : un nombre d'écrans, une mise en forme soignée, la maquette des écrans du parcours — c'est l'objet de A4 bis, et un seul écran y suffit.

## Atelier A4 bis — Mid-Fi d'un écran du parcours (45 min)

*Pièce du dossier de conception alimentée : maquettes et flux de données (seconde moitié).*

**En 45 minutes, produisez deux pièces, et un seul écran.** Choisissez dans le wireflow de A4 **l'écran qui porte la décision** — celui sans lequel le parcours ne prouve rien — et produisez :

- **le Mid-Fi de cet écran** : contenu **réaliste**, libellés du métier, valeurs plausibles ; teintes **fonctionnelles** seulement ; **annotations numérotées**, chacune renvoyant à une ligne écrite — ligne de traçabilité, ressource API, état porté, décision attendue du commanditaire ;
- **sa grille de relecture remplie** (trame A4 bis) : rôles des couleurs, contenu, annotations, renvoi aux ressources, et le **verdict** de relecture — accepté, ou refusé pour l'un des trois motifs.

Répartition indicative, à ajuster : dix minutes pour choisir l'écran et relire ses critères, le reste pour le dessin, l'annotation et la relecture.

**Ce qui doit tenir**

- la **grille de relecture** est remplie pour cet écran et son **verdict** est rendu : un écran n'est refusé que pour trois motifs — une donnée affichée sans droit, un état sans critère d'origine, un écran hors parcours — et il n'y en a pas de quatrième ;
- chaque annotation renvoie à une **ressource** de la liste produite en atelier A2, pas à un écran ;
- les états de l'écran sont dessinés ou explicitement renvoyés à des variantes — un état annoncé et non dessiné est un état qui sera oublié ;
- aucune donnée affichée ne contredit le tableau « donnée / ressource / table / rôle et droit » de la section 3.5.

**Ce qui n'est pas demandé** : un rendu graphique soigné, une maquette interactive, plusieurs écrans. Un écran bien annoté vaut mieux que cinq écrans muets.

> La distinction entre « le commanditaire n'a pas compris » et « le commanditaire veut autre chose » ne se traite pas ici : elle appartient à la revue de validation du module M06.

---

