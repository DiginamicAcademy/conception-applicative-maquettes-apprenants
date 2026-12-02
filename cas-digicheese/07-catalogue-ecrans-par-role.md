# DIGICHEESE — catalogue des besoins d'action par rôle

**Cas fictif.**

**Pièce 07 du dossier du cas** — socle commun des cours **P1 « Processus métier côté métier »** et
**P2 « Conception applicative et maquettes »** (en P2 : M01 atelier A1 pour la traçabilité, puis M03
atelier A3). Déduit de `02-roles-et-droits.md` (les rôles et leurs droits). Les fonctionnalités `F01` à
`F33` citées dans les fiches sont celles du cahier des charges fonctionnel — une référence tenue par
l'équipe projet, non diffusable. Aucun chiffre nouveau : les chiffres cités viennent de `00-donnees-de-reference.md`.

*Document destiné aux apprenants.*

---

## Avertissement

> **Ce catalogue n'est pas un découpage d'écrans.** C'est un inventaire de **besoins d'action** par
> rôle : il dit ce qu'une personne doit pouvoir décider ou faire, jamais combien d'écrans il faut pour
> cela. Regrouper plusieurs besoins dans un même écran, en éclater un sur deux, choisir les parcours et
> leur ordre : c'est votre travail — et ce catalogue ne classe rien par priorité.

Ce catalogue emploie les codes `P01` à `P08` : ils renvoient aux huit processus de l'entreprise. Ces
processus ont été **travaillés** dans le cours « Processus métier côté métier » — la carte des huit y
est projetée en séance, et chaque sous-groupe en approfondit un ; si le cours de maquettage est suivi
seul, la fiche de processus est fournie avec le dossier.

## Comment s'en servir

Chaque fiche décrit **un besoin**, pas un écran : l'intention (pourquoi le besoin existe), l'acteur (qui
doit pouvoir le satisfaire), ce que cela doit permettre de **décider ou de faire**, la fonctionnalité du
CDC à laquelle le besoin se rattache, et parfois un point de vigilance tiré du dossier.

Trois principes de lecture. **Un besoin n'est pas un écran** — et un écran n'est pas un besoin : le même
besoin peut demander plusieurs écrans, un seul écran peut en servir trois. **L'acteur est celui du CDC**,
pas forcément celui du geste réel : quand les deux divergent, c'est écrit dans la fiche, et c'est une
décision de conception à prendre. **La priorité ne figure pas ici** : les MoSCoW du CDC portent sur des
fonctionnalités, et les traduire en priorités d'écrans est justement une décision de conception.

---

## 1. Préalable commun

### T-1 — Ouvrir une session sous son propre nom

**Intention.** Que l'application sache qui agit, et qu'aucune action ne soit attribuée à quelqu'un d'autre.
**Acteur.** Les trois rôles, chacun avec son compte. **Fonctionnalités.** F01 · P08.
**Doit permettre de** se connecter avec un compte nominatif, savoir sous quel compte et quel rôle on
travaille, se déconnecter, et être déconnecté après une inactivité prolongée sans perdre la saisie en cours.
**Vigilance.** L'existant n'a qu'un compte partagé pour dix personnes (`00` § 1.2) : rendre la session
nominative ne se limite pas à un écran de connexion — cela change le journal, les motifs et les droits.

---

## 2. Famille Administratrice — comptes, droits, journal

Tenu par Sylvie, point de passage de l'entreprise : rien n'entre et rien ne sort sans elle. Les besoins
ci-dessous sont ceux sur lesquels le dossier est le plus muet — donc ceux où la conception décide le plus.

### A-1 — Tenir les comptes et les rôles

**Intention.** Que chaque personne qui doit agir ait un compte à son nom, et que personne d'autre n'en ait.
**Acteur.** Administratrice, avec le gérant pour la décision d'ouvrir ou de fermer un accès.
**Fonctionnalités.** F02 · P08.
**Doit permettre de** créer un compte, le modifier, lui affecter l'un des trois rôles, le désactiver.
**Vigilance.** Trois comptes pour dix personnes, et aucun départ n'a jamais donné lieu à une
désactivation (`00` § 1.2, P08) : le besoin n'est pas seulement un écran, c'est un geste que
personne ne fait aujourd'hui.

### A-2 — Choisir un rôle en sachant ce qu'il ouvre

**Intention.** Attribuer un rôle sans découvrir après coup ce qu'il autorise ou interdit.
**Acteur.** Administratrice. **Fonctionnalités.** F02, `02` § 4.
**Doit permettre de** voir, au moment du choix, ce que le rôle donne et ce qu'il ne donne pas — les prix
de vente, la correction d'une commande, les comptes.
**Vigilance.** `02` § 4 distingue **Non** (interdit écrit) et **Non prévu** (personne n'a écrit qui peut
l'exercer) : ce n'est pas la même chose, et la cible devra choisir ce qu'elle fait de chacun des deux.

### A-3 — Consulter le journal, filtré

**Intention.** Répondre à « qui a touché quoi » sans appeler le cabinet informatique.
**Acteur.** Administratrice. **Fonctionnalités.** F04, F03 · P08.
**Doit permettre de** filtrer par utilisateur, par période, par type d'action et par objet — une
commande, un objet, un compte — et de lire chaque ligne en clair.
**Vigilance.** 123 000 commandes et 680 000 lignes (`00` § 3.3) : un journal filtré, jamais une liste qu'on déroule.

### A-4 — Partir d'une donnée contestée et retrouver son auteur

**Intention.** Quand un client conteste une quantité, un prix ou un avoir, remonter au geste qui l'a
produit.
**Acteur.** Administratrice. **Fonctionnalités.** F03 · P02, P07.
**Doit permettre de** partir d'une commande, d'une ligne ou d'un prix d'objet et voir qui a modifié,
quand, et ce qu'il y avait avant.
**Vigilance.** 3 à 6 écarts par semaine, dont 2 à 4 seulement sont signalés (`00` § 2.4) : le chemin de
la recherche doit être plus court que le coup de téléphone au cabinet.

---

## 3. Famille Opérateur Colis — préparation, expédition, colisage

Tenu par Karim, à l'atelier, de 6h30 à 15h00 : la famille qui porte le plus de besoins, et celle où
l'écart entre le travail réel et l'outil est le plus large.

### C-1 — Retrouver ce qu'il y a à préparer

**Intention.** Ouvrir l'application et voir le travail du jour, sans avoir à le chercher.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F12, F22 · P03.
**Doit permettre de** retrouver les commandes à préparer d'un jour et d'une tournée, et en ouvrir une.
**Vigilance.** 45 commandes par jour, 90 en pointe (`00` § 2.2) : le départ n'est pas « une commande » mais « la pile du jour ».

### C-2 — Lire une commande sans quitter l'atelier

**Intention.** Savoir ce qui part, pour qui, où et quand — d'un coup d'œil.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F12, F05 (fiche client limitée à l'adresse).
**Doit permettre de** lire l'entête et toutes les lignes sans aller-retour, et voir l'adresse de
livraison sans ouvrir la fiche client.
**Vigilance.** Jusqu'à 14 lignes par commande (`00` § 2.2) : une vue qui en cache la moitié fait rater
un objet.

### C-3 — Décider le colisage

**Intention.** Décider combien de colis, de quel type, avec quelle glace — sans balance et sans calcul
de tête.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F17 · P03.
**Doit permettre de** voir, pour chaque ligne, le poids et les conditionnements compatibles, obtenir une
répartition proposée, et repérer ce qui ne rentre dans aucun.
**Vigilance.** La règle des 8 kg souffre des exceptions : isothermes fermés à 9,5 kg, tomes de 2,8 kg
insécables (`00` § 4.2). Un calcul qui refuse l'exception sera contourné dès la première semaine.

### C-4 — Consigner le colisage réellement fait

**Intention.** Que le colisage effectif s'enregistre là où il se décide, et non sur un bon au stylo.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F19 · P03.
**Doit permettre de** saisir nombre de colis, poids et pains de glace réellement utilisés, et voir
l'écart avec ce qui avait été proposé.
**Vigilance.** C'est le geste qui n'existe nulle part aujourd'hui. 23 colis par jour, 55 en pointe
(`00` § 2.2) : s'il coûte plus de quelques secondes par commande, il ne sera pas fait.

### C-5 — Éditer le bon de préparation

**Intention.** Disposer d'un support papier qui dise ce que le bon actuel ne dit pas.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F18 · P03.
**Doit permettre de** éditer un bon, le réimprimer sans perdre ce qui a été consigné, et y retrouver la
tournée, le secteur et les lignes de la commande.
**Vigilance.** « Un bon tient sur une page » est une exigence du cahier des charges (référence
tenue par l'équipe projet, non diffusable) : le contenu doit être arbitré, pas empilé jusqu'à ce que ça déborde.

### C-6 — Éditer les étiquettes d'expédition

**Intention.** Que chaque colis porte de quoi être identifié et remis au bon destinataire.
**Acteur.** Opérateur Colis. **Fonctionnalités.** F20 · P03, P04.
**Doit permettre de** éditer une étiquette par colis, avec destinataire, adresse et transporteur, sans
ressaisir ce qui est déjà dans la commande.

### C-7 — Faire avancer le statut d'une commande

**Intention.** Que l'état d'une commande soit lisible sans passer un coup de fil.
**Acteur.** Opérateur Colis, et Opérateur Stock pour la partie retour. **Fonctionnalités.** F22 · P04.
**Doit permettre de** marquer une commande préparée, expédiée, livrée ou retournée, avec la date et
l'auteur du geste.
**Vigilance.** Cinq états pour un geste de quelques secondes : reste à décider si un état peut être
sauté, et par qui.
**Point de vigilance.** Le tableau des droits (`02` § 4) refuse à l'Opérateur Stock *Consulter une
commande et son contenu* et *Suivre le statut d'une commande* : sur le retour, l'acteur retenu ici et
le tableau des droits divergent, et cette fiche n'est donc pas déduite de `02` sur ce point. L'écart
est à arbitrer, il n'est pas tranché.

### C-8 — Enregistrer un retour et décider de son sort

**Intention.** Qu'un retour rentre en stock ou reparte, et qu'on sache pourquoi.
**Acteur.** Opérateur Colis au constat, Opérateur Stock à la réintégration. **Fonctionnalités.** F23 ·
P04.
**Doit permettre de** enregistrer un retour rattaché à sa commande et à son objet, avec motif,
quantité, état, et le sort décidé — réintégration ou démarque.
**Vigilance.** 2 à 4 retours par semaine (`00` § 4.3), presque jamais saisis. Un besoin qu'on pratique
rarement doit être trouvable sans apprentissage.
**Point de vigilance.** Le tableau des droits (`02` § 4) refuse à l'Opérateur Stock *Suivre le statut
d'une commande* et *Consulter une commande et son contenu* — or un retour se rattache à une commande.
L'acteur retenu ici et le tableau divergent : écart à arbitrer, non tranché par ce catalogue.

### C-9 — Corriger une commande incorrecte

**Intention.** Qu'une erreur de saisie se corrige proprement, avec sa trace, au lieu de se rattraper à
la main.
**Acteur.** **À trancher.** Le CDC désigne l'Administratrice (F13) ; le tableau `02` § 4 laisse la ligne
« corriger une commande » en **Non prévu** côté Opérateur Colis.
**Fonctionnalités.** F13 · P02, P07.
**Doit permettre de** corriger une quantité, remplacer un objet ou annuler une ligne, avec un motif
obligatoire et sans effacer l'historique.
**Vigilance.** Deux lectures du dossier pour un seul geste : tant que la décision n'est pas prise, aucun
écran ne peut dire qui a le droit de corriger quoi.

---

## 4. Famille Opérateur Stock — conditionnements, liens, seuils

Tenue par Nadège, seule en cave, sans poste à elle : elle travaille en aller-retour vers le bureau. Le
stock n'a jamais été modélisé dans l'outil actuel — tout est à concevoir.

### S-1 — Consulter le stock par objet et par lot

**Intention.** Savoir ce qui reste, d'où ça vient, et jusqu'à quand ça tient.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F24 · P05, P06.
**Doit permettre de** voir la quantité disponible d'un objet, ses lots (producteur, date d'entrée, DLC)
et de chercher un objet autrement que par son code.

### S-2 — Enregistrer un mouvement et son motif

**Intention.** Que chaque entrée et chaque sortie laisse une trace, avec sa raison.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F25 · P05, P06.
**Doit permettre de** enregistrer une entrée, une sortie, une perte ou une démarque avec motif et
auteur, et de rattraper un mouvement erroné sans réécrire l'histoire.
**Vigilance.** Le cahier de cave est le registre unique (P05) : un mouvement qu'on ne peut pas
corriger proprement fera réapparaître le cahier à côté de l'application.

### S-3 — Réceptionner un producteur, refus partiel compris

**Intention.** Que ce qui entre en cave corresponde à ce qui est livré et à ce qui est bon.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F26 · P05.
**Doit permettre de** saisir une réception ligne par ligne, refuser une quantité ou une ligne avec son
motif, et mettre le stock à jour dans le même geste.
**Vigilance.** Le refus partiel est le cas qui casse les écrans conçus « tout ou rien ».

### S-4 — Créer et modifier un objet

**Intention.** Que le catalogue reste juste : un poids unitaire faux fait dérailler tout le colisage.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F09 · P05.
**Doit permettre de** créer un objet, corriger son libellé, sa famille et son poids unitaire, et le
désactiver sans faire disparaître l'historique des commandes qui le contiennent.
**Vigilance.** 260 références sont inactives pour 120 objets actifs (`00` § 2.2) : désactiver n'est pas
supprimer, et rien ne doit casser dans les commandes passées.

### S-5 — Tenir les conditionnements

**Intention.** Que le matériel d'emballage disponible soit décrit une fois, pour toutes les décisions de
colisage.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F10 · P03.
**Doit permettre de** créer et modifier un conditionnement — type, capacité — et le retirer du service
sans laisser de lien orphelin.
**Vigilance.** 14 conditionnements existent aujourd'hui, avec deux notions de capacité dont une n'est
jamais remplie (`00` § 2.2) : reprendre l'existant tel quel importe le défaut.

### S-6 — Décider quels objets vont dans quel conditionnement

**Intention.** Que la compatibilité objet / conditionnement soit une décision explicite, et non une
règle de trois devant l'étagère.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F10 · P03.
**Doit permettre de** associer des objets à un conditionnement, avec leur capacité, de voir depuis un
objet tous les emballages possibles, et de retirer un lien sans casser les autres.
**Vigilance.** 210 liens existent, dont certains pointent vers des objets qui n'existent plus : le besoin
d'intégrité est aussi un besoin d'écran.

### S-7 — Décider d'un réassort

**Intention.** Commander au producteur avec 2 jours de délai, sans tomber en rupture.
**Acteur.** Opérateur Stock, Administratrice pour la décision d'achat. **Fonctionnalités.** F27 · P06.
**Doit permettre de** voir les objets sous le seuil, comprendre d'où vient le calcul, et décider de
réapprovisionner ou non.
**Vigilance.** Le seuil s'exprime en jours de vente moyenne (3 jours d'alerte, 5 jours de
réapprovisionnement) et le dossier ne dit pas sur quelle période cette moyenne se calcule : la règle de
calcul fait partie du besoin.

### S-8 — Savoir ce qui va être perdu

**Intention.** Traiter une DLC avant qu'elle ne devienne une perte.
**Acteur.** Opérateur Stock. **Fonctionnalités.** F28 · P06.
**Doit permettre de** voir les objets dont la DLC approche, par famille, et décider de ce qu'on en fait.
**Vigilance.** Les DLC sont de 21, 30 ou 90 jours selon la famille (`00` § 5), et le dossier ne dit pas
à combien de jours il faut alerter : c'est une décision à prendre, pas une case à recopier.

---

## 5. Ce que ces trois familles ne détaillent pas

Ces fonctionnalités sont dans le périmètre du CDC. Elles ne sont pas détaillées ici parce que l'atelier
porte sur les trois familles — mais elles restent **matière à zoning** : rien n'interdit à un groupe de
les traiter, rien ne l'y oblige. `F11`, la saisie d'une commande, est l'écran que le groupe traitera de
toute façon en atelier : c'est celui que décrit `06-ecran-existant-access.md`.

| Besoin, formulé comme une action | Acteur | Processus | Fonctionnalité |
|---|---|---|---|
| Rechercher un client et lire sa fiche, ses adresses, ses conditions de règlement | Administratrice, Opérateur Colis (adresse seule) | P01 | F05 |
| Créer ou modifier un client, gérer plusieurs adresses de livraison | Administratrice | P01 | F06 |
| Afficher à la demande les coordonnées bancaires, masquées par défaut et journalisées | Administratrice | P07 | F07 |
| Consulter le catalogue des objets | tous | P05 | F08 |
| Saisir une commande dans la limite de RM-01 : entête et lignes | Administratrice | P01, P02 | F11 |
| Signaler qu'un objet n'est pas disponible à la date demandée, avant validation | Administratrice | P01 | F14 |
| Repérer une commande en doublon et proposer sa fusion | Administratrice | P01 | F15 |
| Établir un avoir rattaché à une commande, avec son motif | Administratrice | P02, P07 | F16 |
| Éditer la feuille de tournée d'un secteur et d'un départ | Opérateur Colis | P04 | F21 |
| Générer une facture en vérifiant que la commande est livrée | Administratrice | P07 | F29 |
| Suivre les règlements et repérer les impayés de plus de 30 jours | Administratrice | P07 | F30 |
| Exporter les ventes d'un mois pour le cabinet comptable | Administratrice | P07 | F31 |
| Voir un tableau de bord : commandes du jour, colis à faire, alertes de stock | Administratrice, gérant | P03, P06 | F32 |

Deux fonctionnalités ne sont pas des besoins d'écran et ne figurent donc pas dans ce tableau : **F33**,
la reprise des données de l'existant, est une opération de bascule ; **F01** est traité plus haut, en T-1.

---

## 6. Ce que ce catalogue ne décide pas

Pour que la ligne de crête soit nette, voilà ce qui reste explicitement ouvert — et qui appartient au
groupe, pas au document :

- **Combien d'écrans** servent ces besoins, et lesquels sont des écrans à part entière.
- **Quels besoins se regroupent** dans un même écran, et lesquels exigent d'être séparés.
- **Quel ordre** un parcours enchaîne, et par où l'on entre dans l'application.
- **Quelles priorités** entre les besoins, et ce qui serait livré d'abord.
- **Quels états** chaque écran doit représenter, et lesquels restent implicites.
- **Quelle part de l'existant** on conserve : cela se lit dans `06-ecran-existant-access.md`.

Ce qui n'est pas ouvert : un besoin listé ici existe, il vient du CDC, et un écran qui l'ignore laisse un
geste sans outil — exactement ce que le dossier reproche à Access aujourd'hui.
