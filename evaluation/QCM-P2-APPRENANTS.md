# QCM — Conception applicative et maquettes (copie apprenante)

> **Consigne de rendu.** Ce QCM est **individuel** et se fait **sur Moodle** (test en ligne : vous répondez
> directement dans le test, sans dépôt de fichier). La **date de rendu est précisée en séance**.

- **Modalité** : remis en séance dans les quinze dernières minutes du J2, **à faire chez soi et à rendre
  quelques jours après le cours** — pas de quiz minuté en séance (durée indicative ~45 min).
- **Poids** : **50 % de la note du cours**, à parts égales avec le dossier de conception assemblé en A6.
- **Format** : 20 questions à choix multiple, 4 options, **1 seule bonne réponse** par question, juste ou
  faux.
- **Répartition** :

| Module | Thème du QCM | Questions | Niveaux |
|---|---|---|---|
| **M01** | dossier de besoins, acteurs et droits, critères d'acceptation, chaîne de traçabilité | Q1–Q4 (4) | ★, ★★, ★★, ★★★ |
| **M02** | couches, composants, ressources API, choix justifié et contre-choix | Q5–Q9 (5) | ★, ★★, ★★★, ★★, ★★★ |
| **M03** | zoning, arborescence et place de l'administration | Q10–Q11 (2) | ★, ★★ |
| **M04** | états d'écran, wireflow et flux de données, données affichées et minimisation | Q12–Q14 (3) | ★★, ★★★, ★★ |
| **M05** | exigence traduite en élément d'écran, traçabilité visible, accessibilité, sobriété | Q15–Q18 (4) | ★★, ★★★, ★★, ★ |
| **M06** | page de maquette au dossier, revue de validation et natures de retour | Q19–Q20 (2) | ★, ★★ |

- **Niveaux** : ★ facile (5) · ★★ moyen (10) · ★★★ exigeant (5) — le niveau figure dans le titre de
  chaque question.
- **Règle appliquée** : chaque question porte sur un contenu travaillé en séance (cours, démonstrations,
  ateliers). La provenance (module et section) figure sous chaque titre pour que vous puissiez y revenir.
- **Cas du cours** : DIGICHEESE (fromagerie, dix personnes, un gérant) et son dossier de besoins ; mêmes
  noms et mêmes faits que dans les modules et les pièces du dossier.

---

## Q1 — Ce qu'on ne trouvera jamais dans le dossier · ★ facile

*Module M01 — § 1*

**Énoncé.** Un sous-groupe cherche dans le dossier de besoins du commanditaire de quoi dessiner ses
premiers écrans. Laquelle de ces pièces ne s'y trouvera jamais ? *(1 bonne réponse)*

**Options.**
- A. Les refus explicites du commanditaire, qui bornent le périmètre.
- B. La description du travail d'aujourd'hui, dans les mots de la maison.
- C. Le modèle de données de la cible : quelles tables, quelles clés, quelles relations, pour quel usage.
- D. La liste des tables de l'application existante, telle que le cabinet l'a donnée.

---

## Q2 — L'exigence qui passe à la première lecture · ★★ moyen

*Module M01 — § 1*

**Énoncé.** En A1, un sous-groupe a lu le dossier une fois et rend ses notes : acteurs, parcours, volumes.
Le formateur fait retrouver une exigence de sécurité que personne n'avait relevée. Quelle passe l'aurait
attrapée, et pourquoi ? *(1 bonne réponse)*

**Options.**
- A. La passe 1, vue d'ensemble : les exigences de sécurité font partie de ce que le commanditaire refuse.
- B. La passe 2, acteurs et rôles : chaque rôle porte au moins un interdit explicite.
- C. La passe 3, parcours en langage métier : le chemin d'erreur est raconté dans le dossier.
- D. La passe 4, contraintes : elle se relit toujours deux fois, parce que le commanditaire mêle aux souhaits des exigences de sécurité, de réseau et de conservation sans les nommer.

---

## Q3 — « Non prévu » n'est pas « non » · ★★ moyen

*Module M01 — § 2*

**Énoncé.** Le tableau des droits porte « non prévu » sur la consultation des conditionnements par
l'Opérateur Colis. Que faut-il en faire dans la maquette ? *(1 bonne réponse)*

**Options.**
- A. Rien : c'est un refus, l'écran ne montre pas les conditionnements à ce rôle.
- B. C'est une permission accordée par défaut : la fonction existe, le rôle peut l'exercer.
- C. C'est une question posée à la conception : personne n'a écrit qui peut exercer la fonction, et une maquette ne la tranche pas.
- D. C'est une erreur du dossier, à corriger en cochant « interdit » avant de dessiner.

---

## Q4 — La table remplie dans le mauvais sens · ★★★ exigeant

*Module M01 — § 5*

**Énoncé.** Un sous-groupe a dessiné cinq écrans en atelier, puis remplit la table de traçabilité en
partant de ces écrans pour retrouver, pour chacun, la source qui aurait pu le demander. Que dit le
module ? *(1 bonne réponse)*

**Options.**
- A. C'est l'ordre attendu : la table documente les écrans, elle se remplit donc après eux.
- B. La table se remplit dans l'ordre inverse de la facilité — la source d'abord, puis l'écran, puis le composant ; partir de l'écran, c'est dessiner d'abord et justifier après.
- C. L'ordre est indifférent : seules comptent les quatre colonnes renseignées à la fin.
- D. Il faut commencer par la colonne « composant », qui vient du module d'architecture, puis remonter.

---

## Q5 — Où se décide une règle de colisage · ★ facile

*Module M02 — § 3*

**Énoncé.** Qu'une pièce entière ne se coupe pas pour remplir un colis, qu'un colis isotherme ne dépasse
pas huit kilos : dans quelle couche ces règles se décident-elles ? *(1 bonne réponse)*

**Options.**
- A. Dans la présentation : l'écran de colisage affiche la limite et désactive le bouton qui la dépasse.
- B. Dans l'écran lui-même, comme aujourd'hui dans les formulaires : c'est là qu'elles sont le mieux placées, puisque c'est là qu'on les applique.
- C. Dans l'accès aux données : la table des conditionnements porte le poids maximal autorisé.
- D. Dans le domaine : il décide des règles, et la présentation ne décide ni d'un droit, ni d'un calcul, ni d'un prix.

---

## Q6 — Le journal écrit par l'affichage · ★★ moyen

*Module M02 — § 4*

**Énoncé.** Pour tracer les consultations, un sous-groupe propose d'écrire la ligne de journal depuis
l'écran : il sait qui est connecté, sous quel rôle, et à quel moment. Que répond le module ? *(1 bonne
réponse)*

**Options.**
- A. Le journal s'écrit depuis le service : une trace produite par l'affichage ne prouve rien, puisque l'affichage peut être contourné.
- B. C'est acceptable : l'en-tête de l'écran porte le compte et le rôle, la trace sera donc juste.
- C. Le journal s'écrit depuis l'accès aux données, seul composant à connaître les tables.
- D. Le journal s'écrit par une requête directe de l'interface vers une table dédiée, pour ne pas alourdir le service.

---

## Q7 — La ressource qui n'aurait pas dû exister · ★★★ exigeant

*Module M02 — § 5*

**Énoncé.** Le domaine calcule le poids d'un colis à partir des objets qu'il contient. Un sous-groupe
propose une ressource « poids-colis », lisible **et modifiable**, pour que l'écran puisse corriger le
calcul quand l'opérateur constate un écart. Que dit le module ? *(1 bonne réponse)*

**Options.**
- A. C'est juste : toute donnée affichée doit avoir une ressource, sans quoi l'écran l'invente.
- B. Le poids se range dans la ressource « commande », avec ses lignes, puisque c'est là qu'il se lit.
- C. Il faut deux ressources distinctes, une pour le calcul et une pour la correction.
- D. Le poids calculé n'est pas une donnée à écrire, c'est un résultat à lire : on ne met dans une ressource que ce que le domaine décide.

---

## Q8 — Jusqu'où pousser la maturité de l'API · ★★ moyen

*Module M02 — § 5*

**Énoncé.** Le modèle de Richardson numérote quatre niveaux de maturité pour une interface. Lequel
vise-t-on pour le SI cible, et pour quelle raison ? *(1 bonne réponse)*

**Options.**
- A. Le niveau 0 : un point d'entrée unique, plus simple à tenir par deux personnes sans astreinte.
- B. Le niveau 1 : des ressources distinctes suffisent, les verbes du protocole n'apportent rien ici.
- C. Le niveau 2 : une adresse stable par ressource, des verbes et des statuts — un refus s'y distingue d'une absence.
- D. Le niveau 3 : l'hypermédia, puisque le service indique lui-même les transitions possibles.

---

## Q9 — Ce qui fait tomber le contre-choix · ★★★ exigeant

*Module M02 — § 6*

**Énoncé.** Pour démarrer plus vite, un sous-groupe propose de mettre les règles dans l'écran et de
laisser l'interface interroger directement les tables existantes. Qu'est-ce qui fait tomber ce choix dans
le cas ? *(1 bonne réponse)*

**Options.**
- A. Rien : c'est un choix d'organisation de l'équipe, que le module ne juge pas.
- B. Trois contraintes du cas : les droits ne sont plus vérifiables, le journal ne peut plus être tenu faute d'action passant par le service, et la règle de colisage serait réécrite à chaque nouvel écran.
- C. Son coût : il faudrait des licences et du matériel que le budget du cas ne permet pas.
- D. Il rend la présentation dépendante du domaine, ce qui interdit de changer un libellé d'écran.

---

## Q10 — Ce qu'un zoning règle · ★ facile

*Module M03 — § 1*

**Énoncé.** Que décide un zoning d'écran, et que laisse-t-il à la maquette ? *(1 bonne réponse)*

**Options.**
- A. Il décide des composants — tableau, liste, champ, onglet — et laisse la hiérarchie à la maquette.
- B. Il décide des libellés définitifs et des états d'erreur, et laisse les zones au Lo-Fi.
- C. Il décide de la hiérarchie et des priorités ; les composants, les libellés définitifs et les états viennent après, à la fidélité suivante.
- D. Il décide de la place des écrans les uns par rapport aux autres, et non de celle des choses dans un écran.

---

## Q11 — Le journal à côté de la saisie · ★★ moyen

*Module M03 — § 2*

**Énoncé.** Une arborescence place « Journal des modifications » et « Comptes » à côté de « Saisie de
commande », et rend le journal accessible depuis l'écran de commande. Que dit le module ? *(1 bonne
réponse)*

**Options.**
- A. Les sections d'administration sont séparées : une entrée distincte, aucune imbrication avec les écrans de production, une profondeur courte.
- B. C'est acceptable : l'Administratrice a besoin du journal quand elle traite une commande contestée.
- C. Les trois écrans doivent être placés au troisième niveau, puisque l'arborescence compte trois niveaux de profondeur.
- D. Le journal doit être un écran de lignes, l'historique se consultant ligne à ligne.

---

## Q12 — Le flux qui ne revient pas · ★★ moyen

*Module M04 — § 3.3*

**Énoncé.** Dans son wireflow, un sous-groupe dessine l'écran de préparation comme une simple lecture :
l'opérateur y consulte le colisage proposé, corrige une quantité et avance le statut du colis, mais le
tableau du flux ne porte aucune sortie vers l'écran suivant. Que dit le module ? *(1 bonne réponse)*

**Options.**
- A. C'est correct : un écran qui ne fait que lire ne renvoie rien, seul l'écran de saisie écrit quelque chose.
- B. Il manque le retour : ce que l'écran renvoie — le colisage réellement fait, la quantité remplacée avec son motif, le statut avancé avec sa date et son auteur — doit être visible à l'écran suivant, sans quoi l'acteur ressaisit ce qu'il vient de saisir.
- C. Le retour suffit à être enregistré : sa reprise par l'écran suivant relève de l'ergonomie, pas du flux.
- D. Le flux de retour se déclare ailleurs : une ligne du tableau de flux ne peut porter qu'une ressource lue, jamais une ressource écrite.

---

## Q13 — Où accrocher un état dans le wireflow · ★★★ exigeant

*Module M04 — § 2.6*

**Énoncé.** Dans son wireflow, un sous-groupe a posé l'état « droits insuffisants » sur le chemin
nominal, entre l'écran 2 et l'écran 3, et renvoyé la confirmation de suppression d'un colis dans une
annexe. Que dit le module ? *(1 bonne réponse)*

**Options.**
- A. Les deux placements sont justes : un état est un écran comme un autre, sa place est libre.
- B. Les deux placements sont faux, dans l'autre sens : la confirmation est un message dans l'écran qui déclenche l'action, jamais un écran.
- C. Les deux placements sont faux, dans le même sens : tout état se range en annexe pour ne pas alourdir le parcours.
- D. Un état s'accroche à l'écran qu'il concerne, relié par la transition qui le déclenche ; la confirmation d'action irréversible est le seul cas où l'état est un écran à part entière.

---

## Q14 — Le prix affiché « pour information » · ★★ moyen

*Module M04 — § 4*

**Énoncé.** L'écran de préparation des colis affiche le prix de vente à côté du poids, grisé, avec la
mention « pour information ». Que dit le module ? *(1 bonne réponse)*

**Options.**
- A. Le prix ne s'affiche pas sur l'écran de préparation : chaque donnée affichée doit avoir un droit associé et un usage.
- B. C'est correct : l'information est grisée, donc elle n'est pas utilisée par ce rôle.
- C. C'est acceptable si le rôle n'a aucun bouton pour modifier le prix.
- D. C'est acceptable à condition que la consultation du prix soit journalisée.

---

## Q15 — Une exigence reprise n'est pas une décision · ★★ moyen

*Module M05 — § 2*

**Énoncé.** Le dossier demande : « les coordonnées bancaires ne doivent pas s'afficher comme ça à
l'écran : il faut les cacher, et qu'on puisse les montrer seulement quand il faut ». Quelle traduction en
fait une **décision de conception**, et pas une simple reprise de l'exigence ? *(1 bonne réponse)*

**Options.**
- A. Un champ grisé portant la mention « confidentiel ».
- B. Un champ supprimé de l'écran : ce qui est sensible ne s'affiche jamais.
- C. Un champ masqué par défaut, une révélation à la demande, et une révélation journalisée — la révélation est un geste tracé, jamais un état par défaut.
- D. Un champ affiché, avec une annotation qui renvoie à l'exigence du dossier.

---

## Q16 — La traçabilité qui se voit à l'écran · ★★★ exigeant

*Module M05 — § 4*

**Énoncé.** L'écran de journal d'un sous-groupe présente l'historique complet en liste déroulante, et
affiche l'auteur et la date dans une fiche que l'on ouvre depuis chaque ligne. Que dit le module ?
*(1 bonne réponse)*

**Options.**
- A. C'est conforme : l'information existe et elle est consultable.
- B. Le journal est filtré, jamais déroulé, et l'auteur comme l'horodatage sont sur la ligne, pas dans un écran séparé qu'il faut aller chercher.
- C. Il suffit d'ajouter une pagination : un historique de cette taille ne se charge pas d'un coup.
- D. Il suffit de déplacer le journal dans les sections d'administration ; le reste est correct.

---

## Q17 — Le champ qui n'a que son invite · ★★ moyen

*Module M05 — § 6*

**Énoncé.** Dans un écran de saisie, chaque champ n'a de nom que sous la forme d'une invite, qui s'efface
dès la première frappe. Quel contrôle d'accessibilité est enfreint, et que demande-t-il ? *(1 bonne
réponse)*

**Options.**
- A. Le contraste : le texte de l'invite n'atteint pas le rapport de 4,5:1 exigé pour du texte courant.
- B. La navigation au clavier : l'invite ne reçoit pas le focus à l'ouverture de l'écran.
- C. L'information jamais portée par la couleur seule : l'invite est écrite en gris.
- D. Les libellés visibles et persistants : chaque champ porte une étiquette qui reste affichée **après** la saisie — une invite qui s'efface à la première frappe n'est pas un libellé.

---

## Q18 — Tenir sur une page, et à quel prix · ★ facile

*Module M05 — § 7*

**Énoncé.** Un écran de préparation empile ses rubriques jusqu'à ce que le bon de préparation déborde sur
deux pages. Un sous-groupe propose de réduire la police pour le faire tenir sur une. Que dit le module ?
*(1 bonne réponse)*

**Options.**
- A. La sobriété, ici, c'est d'arbitrer le contenu, pas de réduire la police : le papier est un consommable du cas et le bon tient sur une page, par exigence écrite.
- B. Réduire la police d'un cran : le bon tient alors sur une page, l'exigence écrite est respectée et aucun contenu n'est perdu.
- C. C'est inutile : le papier n'a pas d'impact, seul compte ce que consomment les serveurs.
- D. Il faut retirer du bon les mentions obligatoires pour gagner la place nécessaire.

---

## Q19 — Ce que porte une page de maquette · ★ facile

*Module M06 — § 2*

**Énoncé.** Une maquette entre au dossier de conception par une page, pas par une image. Quels quatre
éléments cette page porte-t-elle ? *(1 bonne réponse)*

**Options.**
- A. L'écran, ses annotations, sa ligne de traçabilité, la décision attendue.
- B. L'écran, son mode d'emploi, le nom de son auteur, sa date de version.
- C. L'écran, ses états, son gabarit de départ, la charte graphique appliquée.
- D. L'écran, ses variantes, sa légende, la question « qu'en pensez-vous ? ».

---

## Q20 — Deux retours, deux natures · ★★ moyen

*Module M06 — § 7*

**Énoncé.** En revue, le commanditaire dit d'abord : « je ne vois pas où je suis », puis, plus loin :
« et si on ajoutait l'export des tournées ? ». Que fait le sous-groupe ? *(1 bonne réponse)*

**Options.**
- A. Il traite les deux de la même façon : le premier est un libellé à corriger, le second un écran à ajouter.
- B. Il corrige la maquette pour le premier — c'est un défaut de maquette — et inscrit le second au registre comme décision de périmètre, sans le dessiner sur place.
- C. Il inscrit les deux au registre : une revue ne se corrige jamais en séance.
- D. Il note les deux et les traite après la revue, pour ne pas interrompre le commanditaire.

---

*Document apprenant — 20 questions, 4 options, une seule bonne réponse par question. Aucune note chiffrée
n'est portée dans ce fichier : la note est calculée par Moodle à partir du test en ligne.*
