# DIGICHEESE — l'écran existant : l'application Access

**Cas fictif.**

**Pièce 06 du dossier du cas** — socle commun des cours **P1 « Processus métier côté métier »** et
**P2 « Conception applicative et maquettes »** (en P2 : M03, ateliers A3 et A3 bis). Les chiffres cités viennent de
`00-donnees-de-reference.md` ; les gestes décrits sont ceux de `02-roles-et-droits.md`. Index :
`README.md`.

*Document de travail destiné aux apprenants.*

---

## 1. Ce que ce document est — et ce qu'il n'est pas

C'est la représentation de l'**outil d'aujourd'hui** : l'application Access/VBA mise en service en 2014,
telle qu'elle se présente à ceux qui l'ouvrent tous les jours. Rien ici n'anticipe la cible.

- **Ce n'est pas une maquette** : ni des écrans cibles, ni un modèle à recopier, ni un brouillon à
  corriger. C'est le point de départ, avec ses défauts assumés — constatés, pas expliqués.
- **C'est une pièce de terrain.** On ne décide pas de ce qu'on change avant d'avoir regardé ce que les
  gens ont sous les yeux : les trois utilisateurs y passent leur journée, et c'est cette mémoire des
  gestes qu'un écran de remplacement doit ménager, ou rompre. Le document est aussi **incomplet par
  nature** : rien n'a été écrit, et plus personne ne sait ce que certains libellés veulent dire.

---

## 2. D'où il vient, et comment le lire

Le cabinet informatique a photographié les formulaires en novembre 2026, à la demande du gérant, « pour
que la refonte ne se fasse pas de mémoire ». Les croquis reprennent ces captures : **les libellés sont
exacts, les proportions sont grossières** ; un croquis montre des zones et du texte, pas la typographie.

Quatre questions, toujours les mêmes : **quelles zones** (ce qui est délimité, ce qui se touche) ·
**quels libellés** (les mots du métier et ceux qui ne veulent plus rien dire) · **quel enchaînement** (par
où l'on entre, ce qu'on perd en sortant) · **que manque-t-il** (un écran sans état ni trace laisse faire).

---

## 3. L'enchaînement réel des écrans

Il n'y a pas d'arborescence : un menu, six boutons de même poids, et des formulaires qui s'ouvrent
par-dessus. À l'écran, on ne sait jamais d'où l'on vient.

```
   [ ouverture du fichier .MDB — un seul poste, le bureau ]
                     │
                     ▼
        ┌────────────────────────────┐
        │  F_MENU  « DIGICHEESE »    │
        └──┬────────┬────────┬───────┘
           │        │        │
     ┌─────┘        │        └──────┐
     ▼              ▼               ▼
 F_ENTCDe       F_CLIENT        F_COND
 (saisie)       (fiche)        (référentiel)
     │                              │
     ▼                              ▼
 [ état « bon de              [ sous-forme REL_COND ]
   préparation » ]                (objets × conditionnements)
     │
     ▼
 ... le papier prend le relais : stylo, balance, tableau blanc, cahier de
     cave. Ces trois-là ne sont dans aucun écran.
```

Deux conséquences, visibles telles quelles : **le retour au menu efface le contexte** (après une
saisie, rien ne rappelle où l'on s'était arrêté), et **l'atelier n'a pas d'écran à lui** — le seul poste
qui porte l'application est celui du bureau (`00` § 3.4), donc tout ce qui s'y passe entre 6h30 et
15h00 revient au bureau sous forme de papier, et remonte à l'écran le lendemain, ou jamais.

---

## 4. Écran 1 — le menu

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  DIGICHEESE - GESTION COMMERCIALE            base : C:\DG\GESTION.MDB        │
├──────────────────────────────────────────────────────────────────────────────┤
│    [ Commandes ]        [ Clients ]        [ Objet ]     [ Conditionnement ] │
│                                                                              │
│    [ Dltcode ]          [ Rel_cond ]       [ États ]     [ Sauvegarde ]      │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│  utilisateur : DG            poste : BUREAU          30/11/2026              │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Ce qu'on y observe.** Neuf boutons de taille identique, sans ordre apparent ni regroupement. Quatre
portent un mot du métier (« Commandes », « Clients », « Objet », « Conditionnement »), deux le nom
d'une table de la base (`Dltcode`, `Rel_cond`), deux sont des fonctions diverses (« États »,
« Sauvegarde »). Le fichier de base est affiché avec son chemin sur le disque. « utilisateur : DG » ne
change jamais : c'est le compte partagé, un seul mot de passe pour tout le monde, noté dans le tiroir
du bureau (`00` § 3.1 ; processus d'administration des comptes et des droits).

**Défauts constatés.**

- **Aucune hiérarchie visuelle** : rien ne distingue ce qu'on fait vingt fois par jour de ce qu'on
  touche deux fois par an ; « Sauvegarde », qui est une décision, a le poids d'une saisie de commande.
- **Aucune adaptation au rôle** : le même menu s'ouvre quel que soit celui qui travaille — rien ne cache
  une zone interdite, rien ne prévient non plus.
- **Deux langues dans le même écran** : le vocabulaire de l'entreprise et des noms de tables hérités de
  2014 que plus personne ne décode — l'utilisateur ne lit pas ces boutons, il les reconnaît de place.
- **Pas de porte d'entrée sur le travail du jour** : le premier geste de la matinée — retrouver ce qu'il
  y a à préparer — n'a pas d'accès direct ; on passe par « Commandes » puis par une recherche.

---

## 5. Écran 2 — la saisie de commande

```
┌─ ENTCDe ─────────────────────────────────────────────────────────────────────┐
│  N° cde  [2026-12-0114]   Dte cde [01/12/26]   Canal [TOURNEE  ▼]  ☐ Avoir   │
│  Cli     [BROYAT ET FILS                     ]   ☐ Nouveau client           │
│  Adr liv [12 rue des Halles - 12000 RODEZ                                   ]│
│  Dte liv [01/12/26]       Rglt [30 J FDM ▼]    Statut [2 ▼]                  │
├─ Dltcode ────────────────────────────────────────────────────────────────────┤
│  Cd obj   Libellé                   Qte    Pds U     Px kg    Cond   Mt HT   │
│  0142     TOME DE BREBIS 2,8          4     2,800    12,80    8I    143,36   │
│  0087     COMTE 18 MOIS               2     4,100    12,80    8I    105,00   │
│  0142     TOME DE BREBIS 2,8         40     2,800    12,80    8I  1 433,60   │
│  [      ] [                     ]   [   ]  [     ]   [     ]  [ ] [       ] │
│  [      ] [                     ]   [   ]  [     ]   [     ]  [ ] [       ] │
├──────────────────────────────────────────────────────────────────────────────┤
│  Total lignes [1 681,96]    Nbr colis [     ]    Pds total [ 131,4 ]         │
│  [ Enreg. ]   [ Suppr. ligne ]   [ Impr. bon ]   [ Fermer ]                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Ce qu'on y observe.** Une seule fenêtre : l'entête, les lignes, les totaux, les boutons, sans
séparation entre eux. C'est le formulaire que Sylvie pratique depuis des années — l'ordre des champs,
de haut en bas, est celui de son geste ; une contrainte de reprise impose de le garder (mêmes intitulés
d'écrans, même ordre des champs sur la saisie de commande). Deux titres sont des noms de tables (`ENTCDe`,
`Dltcode`), trois colonnes des abréviations, et statut comme conditionnement s'affichent en code :
`2`, `8I`. Les deux zones du bas — « Nbr colis », « Pds total » — ne sont reliées à rien : on y
recopie à la main ce que l'atelier a noté sur le bon.

**Défauts constatés.**

- **Aucun état, aucune lecture seule.** Tout reste modifiable en permanence, y compris une commande
  passée et la ligne d'une autre personne : pas de champ grisé, pas de bouton inactif, pas de mode
  consultation.
- **Aucun contrôle de date.** La date de commande est celle du jour de la livraison, et rien à l'écran
  ne signale qu'une commande est enregistrée après l'heure qu'annonce la fiche procédure — le cas
  d'environ une commande sur deux (processus de prise de commande, `00` § 2.3).
- **Aucun contrôle de vraisemblance.** Une quantité de 40 tapée à la place de 4 ne déclenche rien : le
  total se recalcule, la ligne s'enregistre, le bon s'imprime.
- **Aucune trace.** Pas de « modifié par », pas de date, pas d'historique : « Enreg. » écrase la valeur
  précédente, définitivement (processus de traitement d'une commande incorrecte).
- **Confidentialité inexistante.** Le prix de vente s'affiche à côté du poids pour quiconque ouvre le
  formulaire, alors que l'opérateur colis n'a pas à le voir (`02` § 2, `02` § 4).
- **Densité et navigation.** Une dizaine de zones de saisie, cinq lignes visibles dans le détail pour des
  commandes qui vont jusqu'à 14 lignes (`00` § 2.2) : on fait défiler sans voir l'ensemble, et la seule
  sortie oblige à tout reprendre pour la commande suivante.

---

## 6. Écran 3 — la préparation : le bon, et ce qui se passe autour

L'application ne connaît **ni le colisage, ni le stock, ni le statut de livraison** (`00` § 3.1). Son
seul apport au travail de l'atelier est une impression.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  DIGICHEESE - 12 route de la Cave - AVEYRON         BON DE PREPARATION       │
│  N° 2026-12-0114                    TOURNEE 2  -  13h30       SECTEUR NORD   │
├──────────────────────────────────────────────────────────────────────────────┤
│  Client   BROYAT ET FILS                        Livraison   01/12/26         │
│  Adresse  12 rue des Halles - 12000 RODEZ       Rglt        30 J FDM         │
├──────────────────────────────────────────────────────────────────────────────┤
│  Objet   Libellé                              Qte    Pds U      Cond         │
│  0142    TOME DE BREBIS 2,8                     4     2,800      8I          │
│  0087    COMTE 18 MOIS                          2     4,100      8I          │
│  0142    TOME DE BREBIS 2,8                    40     2,800      8I          │
├──────────────────────────────────────────────────────────────────────────────┤
│  Total 3 lignes                                             Pds  131,4 kg    │
├──────────────────────────────────────────────────────────────────────────────┤
│    Colis ......   Pds ......   Glace ......          [annoté au stylo]        │
└──────────────────────────────────────────────────────────────────────────────┘
     imprimé sur l'A4 du bureau, posé dans la bannette « atelier »
     (un bon par commande du jour — 45 commandes par jour, `00` § 2.2)
```

**Ce qu'on y observe.** Le bon ne dit pas **comment** partir, il dit **ce qui** doit partir. Ni nombre
de colis, ni type d'emballage, ni pains de glace : trois blancs que Karim remplit au stylo après coup,
pour que le bureau les ressaisisse (processus de colisage et de préparation des colis). Le colisage se
fait donc entièrement hors application : à la balance ou de tête, à l'œil pour l'emballage, avec la
règle des 8 kg appliquée « en gros » — il arrive qu'un isotherme 8 kg soit fermé à 9,5 kg plutôt que
d'ouvrir un troisième colis (processus de colisage, `00` § 4.2). Une tome de 2,8 kg ne se coupant pas,
elle occupe parfois un colis à moitié vide.

**Défauts constatés.**

- **Aucune proposition de colisage.** L'application connaît le poids unitaire et les conditionnements
  compatibles (210 liens), et n'en fait rien au moment où la décision se prend.
- **Aucune consignation du colisage réel.** Nombre de colis, poids, pains de glace n'existent que sur
  le papier : ni rapprochement du poids facturé, ni total de colis partis dans le mois (processus de
  colisage).
- **Pas de statut.** Le bon ne dit pas si la commande est à préparer, préparée ou partie ; l'écran non
  plus. Le seul état connu est celui du papier, et il tient dans une bannette.
- **Un bon perdu, une commande invisible** (processus de prise de commande) — et une réimpression
  produit une feuille identique à la précédente, sans les annotations au stylo.

---

## 7. Écran 4 — le référentiel des conditionnements

```
┌─ CONDITIONNEMENT ────────────────────────────────────────────────────────────┐
│  Cd cond [8I]   Lib [ISOTHERME 8 KG            ]   Cap kg [8,0]  U [0]       │
│  Typ     [ISOTHERME ▼]      Actif ☑         Dte créa [12/03/2019]            │
├─ REL_COND ───────────────────────────────────────────────────────────────────┤
│  Cd obj   Libellé objet                        Qte max   Pds max   Remarque  │
│  0142     TOME DE BREBIS 2,8                      2       5,600              │
│  0087     COMTE 18 MOIS                           1       4,100              │
│  0103     CROTTIN DE CHEVRE                       6       4,320              │
│  0231     (objet supprimé)                        .       .                  │
│  0247     (objet supprimé)                        .       .                  │
├──────────────────────────────────────────────────────────────────────────────┤
│  [ Ajouter ]    [ Suppr. ]    [ Enreg. ]    [ Fermer ]                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Ce qu'on y observe.** Deux niveaux : un conditionnement en haut, la liste de ses liens avec les
objets en bas. Quatorze conditionnements actifs, 210 liens (`00` § 2.2), dont deux pointent vers un
objet qui n'existe plus et que rien n'a nettoyés. Trois notions de capacité cohabitent : les kilos
(`Cap kg`), un nombre d'unités (`U`) qui vaut zéro partout et que personne ne remplit, et sur chaque
lien deux plafonds de plus (`Qte max`, `Pds max`) redondants avec les premiers.

**Défauts constatés.**

- **Pas de règle visible.** Rien à l'écran ne dit ce qu'un conditionnement a le droit de devenir, ni ce
  qu'il advient des liens quand on le retire : la règle appliquée depuis la reprise de 2019 existe
  ailleurs, et nulle part ici (`01` § 7).
- **Suppression directe.** « Suppr. » efface sans confirmation, sans trace, sans dire ce qui casse.
- **Aucune vue d'ensemble.** Pour savoir dans quoi un objet peut partir, il faut ouvrir les
  conditionnements un par un et chercher son code dans 210 lignes.

---

## 8. Les contournements

Réponses à des manques, en place depuis des années : à connaître avant de les remplacer.

| Contournement | Ce qu'il tient à la place de l'application | Effet constaté |
|---|---|---|
| **Bloc papier + double saisie** | la prise de commande en direct : note au téléphone, saisie 2 à 4 h plus tard | la commande peut changer entre-temps sans que le papier suive (processus de prise de commande) |
| **Bon annoté au stylo** | le colisage : nombre de colis, poids, pains de glace | ces données ne reviennent à l'écran que ressaisies, quand le bon revient (processus de colisage) |
| **Tableau blanc de l'atelier** | le stock des 4 à 5 références critiques de la semaine | le reste du stock n'existe nulle part (`02` § 3 ; processus de tenue du stock et de réassort) |
| **Cahier de cave** | le stock par objet, les lots, les DLC, les entrées et sorties | registre unique : perdu, il n'y a pas de double (processus de réception et de mise en cave) |
| **Carnet du livreur** | le statut de livraison et les retours | les 2 à 4 retours par semaine ne sont presque jamais saisis (processus d'expédition et de livraison) |
| **Avoir sur un cahier séparé** | le rattachement d'un dédommagement à sa commande | impossible de dire ce que coûtent les erreurs (processus de traitement d'une commande incorrecte ; processus de facturation et d'encaissement) |
| **Mot de passe du tiroir** | les droits et le compte nominatif | n'importe qui ouvre n'importe quel formulaire, sans trace (`02` § 2 ; processus d'administration des comptes et des droits) |

Quatre absences traversent ces écrans sans être des oublis de dessin : **qui agit** (seulement `DG`),
**où l'on en est** (aucun état de commande, de colis ou de préparation), **ce qui reste** (le stock n'a
jamais été modélisé), **ce qui est permis** (une barrière humaine, franchie chaque vendredi).
