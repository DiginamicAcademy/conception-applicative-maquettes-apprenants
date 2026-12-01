# M05 — Accessibilité, sécurité et sobriété dans l'interface

**Cours P2 « Conception applicative et maquettes »** · Série Gestion de projet (Diginamic). Ce module vient après les écrans de basse fidélité (zoning et
arborescence) et les parcours avec leurs états : il ne produit aucun écran nouveau, il passe les écrans
déjà produits au contrôle de trois familles d'exigences transverses — sécurité, accessibilité,
sobriété. Il prépare l'assemblage du dossier de conception et la revue de validation, où ces
exigences doivent être **explicites**, pas sous-entendues.

## Sigles

| Sigle | Développé |
|---|---|
| AA | niveau de conformité d'un critère WCAG 2.2 — le niveau A en est le seuil minimal |
| BC03 | bloc de compétences n° 3 du référentiel de certification |
| DICT | Disponibilité, Intégrité, Confidentialité, Traçabilité — les quatre piliers |
| PSH | personne en situation de handicap |
| RGAA | Référentiel général d'amélioration de l'accessibilité |
| RGESN | Référentiel général d'écoconception de services numériques |
| RGPD | Règlement général sur la protection des données |
| RNCP | Répertoire national des certifications professionnelles |
| WCAG | Web Content Accessibility Guidelines — directives pour l'accessibilité des contenus web |

## Ancrage RNCP 40573

**BC03 « Concevoir et développer une application informatique »** :

> « Concevoir une architecture applicative selon la complexité du système d'information existant en
> analysant les besoins fonctionnels et les exigences de sécurité, afin de produire des maquettes
> représentatives qui facilitent la validation et l'implémentation du projet validé par le
> commanditaire interne ou externe. »

Le **RNCP** (Répertoire national des certifications professionnelles) 40573 exige que les besoins
fonctionnels soient analysés **avec les exigences de sécurité** : le **BC03** (bloc de compétences
n° 3 de ce référentiel) fait de cette analyse une condition de la maquette. Ce module porte exactement
ce membre de phrase : il ne conçoit pas d'exigence, il vérifie que chaque exigence déjà écrite **se
voit sur un écran** — sans quoi la maquette reste une illustration et le dossier ne démontre rien.

## Objectifs

À l'issue de ce module, l'apprenant sait :

1. **identifier**, devant un écran donné, laquelle des quatre questions de sécurité cet écran traite ;
2. **traduire** une exigence du dossier de besoins en un élément de maquette, et **annoter** cet
   élément avec le critère visé et la décision prise ;
3. **distinguer**, dans une maquette, ce qui est interdit à un rôle de ce qui n'est simplement pas
   prévu pour lui ;
4. **vérifier** un contraste, un parcours au clavier et un libellé contre les seuils des référentiels
   cités, sans formule approximative ;
5. **justifier** une décision de sobriété par son usage et par son coût, sans la présenter comme une
   préférence esthétique.

---

## 1. Un seul vocabulaire pour la sécurité

Quatre questions, posées devant **chaque** écran de la maquette. Elles n'en appellent aucune autre :
ce sont les quatre piliers — confidentialité, intégrité, disponibilité, traçabilité — que l'acronyme
**DICT** (Disponibilité, Intégrité, Confidentialité, Traçabilité) range simplement dans un autre ordre.
On l'annonce une fois ici, on l'emploie partout : aucun second vocabulaire n'est introduit.

| La question, posée devant l'écran | Pilier | Ce qu'elle change sur la maquette |
|---|---|---|
| **Qui a le droit de voir cet écran et cette donnée ?** | confidentialité | un écran par rôle, des champs masqués, une mention d'accès restreint |
| **Ce que l'écran affiche est-il exact, et le geste est-il réversible ?** | intégrité | valeur avant / valeur après, confirmation avant l'irréversible, motif obligatoire |
| **Que se passe-t-il si le réseau tombe ou si la session s'interrompt ?** | disponibilité | saisie conservée, état « en attente », aucune perte au retour |
| **Peut-on retrouver qui a fait quoi, quand, et ce qu'il y avait avant ?** | traçabilité | journal horodaté, auteur affiché, historique de la ligne modifiée |

Une question sans réponse sur un écran n'est pas un oubli de rédaction : c'est un écran qui n'est pas
prêt à être montré à un commanditaire, parce qu'il ne dit pas ce qu'il fait des données qu'il montre.

## 2. Traduire une exigence en élément d'écran

C'est le cœur pratique du module. Une exigence du dossier de besoins ne devient une décision de
conception que lorsqu'elle a **un endroit où se voir**. La troisième colonne du tableau est celle que
votre sous-groupe doit remplir : une exigence reprise sans décision n'est pas une annotation.

| Exigence, dans les mots du dossier | Élément de maquette | Décision de conception à écrire |
|---|---|---|
| « arrêter le compte unique : un compte par personne, et qu'on sache qui s'est connecté » | bandeau de session permanent : nom et rôle lisibles en clair | où il se place, et ce qu'il affiche après une interruption de session |
| le compte unique, « un compte par personne » | page de connexion : un écran d'entrée distinct de l'application, et l'identité sous laquelle on entre | ce que l'écran d'entrée montre avant l'ouverture, et ce qu'il tait d'un compte inexistant |
| les coordonnées bancaires « ne doivent pas s'afficher comme ça à l'écran : il faut les cacher, et qu'on puisse les montrer seulement quand il faut » | champ masqué par défaut, révélation à la demande, révélation journalisée | que la révélation est un **geste** tracé, jamais un état par défaut |
| « pouvoir dire qui a modifié une ligne, quand, et ce qu'il y avait avant » | historique de ligne : avant, après, auteur, horodatage | que la valeur précédente est une donnée **affichée**, jamais écrasée |
| un journal consultable, filtrable par utilisateur, période, type d'action et objet | barre de filtres et lignes de journal lisibles en clair | ce qu'une ligne de journal dit au minimum, pour tenir sans mode d'emploi |
| les actions qui ne se défont pas | modale de confirmation, champ de motif obligatoire | si le motif est libre ou choisi dans une liste, et qui le relit |
| « que rien ne se perde quand le réseau tombe » | conservation de la saisie et état « en attente d'envoi » | ce que l'écran montre pendant la coupure, et ce qu'il montre au retour |
| « retrouver nos écrans et nos mots — objet, colisage, tournée, pas de l'anglais » | libellés des champs, des actions et des états | le lexique retenu, et qui le tient d'un écran à l'autre |
| une erreur de saisie sur une ligne de commande | message qui nomme le champ fautif et propose une correction | quel champ est désigné, et quelle correction est suggérée |
| une erreur d'accès ou de connexion | message d'erreur générique : ce qui n'a pas marché, sans révéler l'existence d'un enregistrement ou d'un compte | ce que le message tait, et qu'il ne distingue pas deux causes dont l'une est confidentielle |

## 3. Droits par rôle, à l'écran

Trois règles, toutes vérifiables sur une maquette.

**Ce qui n'existe pas pour le rôle ne s'affiche pas.** L'**Opérateur Stock** (Nadège Fabre) ne voit ni
les commandes clients ni leurs montants ; l'**Opérateur Colis** (Karim Belhadj) ne voit ni les prix
d'achat producteurs, ni les remises, ni les coordonnées bancaires, ni les prix de vente. Un écran qui
grise ces valeurs sans les masquer les a quand même montrées.

**Ce qui est désactivé est grisé et annoté, jamais simplement absent.** L'absence et l'interdiction ne
se lisent pas pareil : une action qui manque peut passer pour un défaut de l'écran, une action grisée
avec sa mention dit qu'une règle existe — une décision de conception, pas un détail d'affichage.

**L'écran ne fait que refléter une autorisation vérifiée côté service, comme vu au M02.** Masquer un
bouton ne protège rien : la maquette doit le dire, sinon une couleur tient lieu de droit.

Certaines lignes du tableau des droits de DIGICHEESE ne sont ni autorisées ni interdites — « **non
prévu** », c'est-à-dire que personne n'a écrit qui peut exercer la fonction. Ce n'est pas à l'écran de
trancher : c'est une décision de conception à prendre, à écrire et à assumer dans le dossier.

## 4. Traçabilité visible

Le commanditaire du cas a une phrase qui vaut un cahier des charges : *« Un client me conteste une
facture et je ne peux pas dire qui a modifié la ligne, ni quand, ni ce qu'il y avait avant. Alors je
paie. »* Un écran qui répond à cette phrase se reconnaît à trois choses.

- **L'auteur et l'horodatage sont sur la ligne**, pas dans un écran séparé qu'il faut aller chercher.
- **La valeur précédente est consultable** depuis la donnée contestée elle-même : on part de la
  commande, de la ligne ou du prix, et on remonte au geste.
- **Le motif est conservé** sur toute action qui ne se défait pas.

Ce que cela impose au journal : il est **filtré**, jamais déroulé. Le dossier porte sur 123 000
commandes et 680 000 lignes ; les écarts sont de 3 à 6 par semaine, dont 2 à 4 seulement signalés par le
client : le chemin de la recherche doit être plus court que le coup de téléphone.

## 5. Données personnelles à l'écran

Le lien avec le cours « Cahier des charges technique, RGPD et accessibilité PSH » est direct : les
exigences y sont écrites, ce module vérifie qu'elles **se voient**. On n'en crée aucune.

Le **RGPD** (Règlement général sur la protection des données) se traduit à l'écran par trois gestes
seulement :

- **minimiser** — chaque rôle ne voit que ce dont il a besoin : l'adresse de livraison suffit à
  l'atelier, la fiche client complète ne lui appartient pas ;
- **masquer par défaut, révéler à la demande, tracer la révélation** — c'est le traitement des
  coordonnées bancaires dans le cas, et c'est un choix d'écran avant d'être une règle ;
- **ne pas introduire ce que le dossier ne collecte pas** — aucune donnée de santé, aucun numéro
  d'identification, aucune donnée de paiement par carte. Un écran de maquette qui ajoute un champ
  « date de naissance » pour faire joli crée une collecte que personne n'a demandée.

Les durées de conservation ne s'inventent pas à l'écran : le dossier les déclare non tranchées, et une
maquette n'a pas à les fixer. Ce qu'elle doit montrer, c'est ce qui reste **consultable** et par qui.

Le **RGAA** (Référentiel général d'amélioration de l'accessibilité) ajoute un point qui recoupe
directement ce chapitre : sur un formulaire qui modifie ou supprime des données, ou dont la validation a
des conséquences financières ou juridiques, ce qui a été saisi doit pouvoir être modifié, mis à jour ou
récupéré (critère 11.12). Cela se voit sur un écran, ou cela ne se voit pas.

## 6. Accessibilité : cinq contrôles, pas un cours

Cinq points, chacun avec son numéro de critère, et son seuil quand il en a un. Les **WCAG** (*Web
Content Accessibility Guidelines*) 2.2 et le RGAA 4.1.2 les portent. Un seul repère de contexte :
l'**Opérateur Stock** (Nadège Fabre) porte des verres progressifs et travaille dans une cave à
l'éclairage faible — ce n'est pas un détail de confort, cela décide de la taille des textes et du contraste.

| Contrôle | Seuil, et d'où il vient | Ce qui se vérifie sur la maquette |
|---|---|---|
| **1. Contraste** | texte courant : rapport d'au moins **4,5:1** ; grand texte (à partir de 18 pt, ou 14 pt en gras) : **3:1** — WCAG 2.2, critère 1.4.3, niveau AA ; RGAA 4.1.2, critère 3.2 ; composants d'interface et éléments graphiques porteurs d'information : **3:1** — WCAG 2.2, critère 1.4.11, niveau AA ; RGAA 4.1.2, critère 3.3 | les deux couleurs posées l'une sur l'autre, mesurées à l'outil, pas estimées à l'œil : texte sur fond, bordure de champ, icône d'état, indicateur de sélection et de focus |
| **2. Navigation au clavier et ordre de focus** | parcours complet au clavier, sans souris — WCAG 2.2, critère 2.1.1, niveau A ; ordre de tabulation cohérent — WCAG 2.2, critère 2.4.3, niveau A ; RGAA 4.1.2, critère 12.8 ; prise de focus visible — WCAG 2.2, critère 2.4.7, niveau AA ; RGAA 4.1.2, critère 10.7 ; focus non masqué par un bandeau ou une modale — WCAG 2.2, critère 2.4.11, niveau AA | l'ordre dans lequel on traverse l'écran, ce qui reçoit le focus dans une modale et où il revient à sa fermeture |
| **3. Libellés visibles et persistants** | chaque champ porte une étiquette — WCAG 2.2, critère 3.3.2, niveau A ; RGAA 4.1.2, critère 11.1 | un libellé qui reste affiché **après** la saisie : une invite qui s'efface à la première frappe n'est pas un libellé |
| **4. Information jamais portée par la couleur seule** | WCAG 2.2, critère 1.4.1, niveau A ; RGAA 4.1.2, critère 3.1 | un statut de commande en pastille colorée porte aussi son libellé |
| **5. Messages d'erreur nommant le champ** | le message identifie nommément le champ fautif — WCAG 2.2, critère 3.3.1, niveau A ; RGAA 4.1.2, critère 11.10 ; il suggère la correction — WCAG 2.2, critère 3.3.3, niveau AA ; RGAA 4.1.2, critère 11.11 | le message dit **quel** champ et **quoi écrire**, sans faire reprendre tout le formulaire |

Deux exigences de forme se vérifient aussi sur une maquette : une cible d'action d'au moins
**24 × 24 px** (WCAG 2.2, critère 2.5.8, AA) — l'opérateur de l'atelier travaille debout, avec des
gants ; un texte redimensionnable à **200 %** (1.4.4, AA) et utilisable à **320 px** (1.4.10, AA). Un
dernier critère recoupe le besoin le plus ancien du dossier : **ne pas faire ressaisir une information
déjà saisie** (3.3.7, A) — « qu'on arrête de noter deux fois la même commande » s'annote comme tel.

Ces cinq contrôles sont une passe, pas un programme : l'objectif n'est pas de devenir expert, c'est de
ne plus livrer un écran sans les avoir posés. Les seuils exacts et leurs intitulés sont sur la fiche
mémo *Sécurité et accessibilité à l'écran*, que vous gardez ouverte pendant l'atelier A5.

## 7. Sobriété

La sobriété se décide à l'écran, pas dans un discours. Trois endroits, trois décisions.

**Ce que l'écran charge sans l'afficher.** Une image décorative, une capture d'écran là où du texte
suffirait, un visuel lourd dans un en-tête : chacun coûte à l'affichage et n'aide aucune décision. Une
image qui ne sert aucun geste se retire, et elle se retire **aussi** parce qu'elle coûte.

**Ce que l'écran imprime.** Le papier est un consommable du cas, à hauteur d'environ 180 € par mois, et
le bon de préparation tient sur une page — c'est une exigence écrite, pas une préférence. Un écran qui
empile ses rubriques jusqu'à ce que ça déborde fabrique du papier en plus : la sobriété, ici, c'est
d'**arbitrer le contenu**, pas de réduire la police.

**Ce que l'écran fait bouger.** Aucun contenu qui se déplace sans possibilité de l'arrêter (WCAG 2.2,
critère 2.2.2, niveau A) ; aucune animation qui ne serve une décision. La sobriété graphique rejoint ici
la continuité avec l'existant : retrouver les écrans et les mots de l'entreprise, ce n'est pas ajouter
du décor, c'est en retirer.

Le **RGESN** (Référentiel général d'écoconception de services numériques), édition 2024, fournit les
critères citables sur une maquette — c'est aussi lui que cite la fiche mémo du cours.

## 8. 🎬 Démo — audit en direct d'un écran

La démonstration porte sur un écran d'un **autre dossier** que DIGICHEESE : un tableau de bord de
suivi de livraisons et son journal. On y fait trois gestes, dans cet ordre.

1. **Un contraste mesuré** — un texte gris sur un fond gris clair : on relève les deux couleurs, on
   mesure le rapport, on le compare aux 4,5:1 du texte courant.
2. **Un parcours au clavier** — on tabule dans l'écran jusqu'à la modale de confirmation : on montre
   où le focus se perd, et ce qu'il faut voir pour s'en apercevoir.
3. **Un libellé manquant** — un champ dont le nom n'existe que sous forme d'invite, qui s'efface dès
   la première frappe : à la relecture, personne ne sait plus ce que le champ attendait.

On montre ce qui casse, pas ce qui est beau. La démonstration ne porte jamais sur les écrans que votre
sous-groupe a produits : elle montre la **méthode**, jamais la réponse de l'atelier.

## 9. Atelier A5 — passe transverse sur les écrans du corps (30 min)

**Pièce du dossier de conception alimentée : les exigences transverses explicites** — c'est le
quatrième critère de la grille du dossier, et c'est la seule trace notée de ce module. L'atelier
lui-même n'est pas noté ; c'est ce qu'il laisse dans le dossier qui l'est.

**En 30 minutes**, reprenez **les écrans du corps du dossier — deux au plus**, ceux que votre sous-groupe
retient pour porter la démonstration, et **pas les annexes**. Pour chacun, annotez ses exigences
transverses. La borne est une décision, pas un confort : deux écrans annotés sérieusement valent mieux
que huit traversés en diagonale, et une annexe passée en plus est un bonus, jamais un dû. Une annotation
dit trois choses, et trois seulement :

- **le critère visé** — son numéro et son intitulé court (WCAG, RGAA), son critère d'écoconception
  (RGESN), ou l'exigence du dossier de besoins dont il découle ;
- **l'élément d'écran** qu'elle engage — un champ, un bouton, un bandeau, une modale, une ligne de
  journal ;
- **la décision prise** — ce que votre sous-groupe a choisi de faire, en une phrase qui pourrait être
  contestée en revue.

**Livrable.** Chacun des écrans du corps porte au moins une annotation par pilier qui le concerne, et
aucune annotation ne reste sans décision. Les écrans annotés rejoignent le dossier de conception, au
corps, avec leurs annotations numérotées.

**Ce qui doit tenir.** Aucune affirmation d'accessibilité non vérifiable — on n'écrit pas « écran
accessible », on écrit le critère et ce qu'on a fait. Aucune annotation sans critère. Aucune exigence
transverse citée sans écran : une exigence qui n'a pas d'écran n'est pas encore une décision de
conception, c'est une intention.

**Ce que l'atelier ne fait pas.** Il ne produit aucun écran nouveau, il ne passe pas les écrans laissés en
annexe, il ne remet pas en cause les parcours validés, et il n'ajoute pas de colonne au dossier : il
annote ce qui existe.

---

