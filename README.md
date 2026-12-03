# P2 — Conception applicative et maquettes

**Support apprenant** — 2 jours de cours (RNCP 40573, bloc de compétences **BC03 « Concevoir et
développer une application informatique »**).

Ce dossier contient tout ce qui vous est distribué pour ce cours : les six modules, les six pièces du
dossier de cas DIGICHEESE, les neuf trames d'atelier avec les deux fiches mémo et la grille de revue,
et les quatre lectures hors séance.

## Organisation du dossier

| Dossier / fichier | Contenu |
|---|---|
| `modules/` | Les six modules du cours, M01 à M06 |
| `cas-digicheese/` | Les six pièces du dossier de cas (`00`, `01`, `02`, `05`, `06`, `07`) |
| `supports/trames/` | Les neuf trames d'atelier, A1 à A7 |
| `supports/` | Les deux fiches mémo (architecture applicative ; sécurité et accessibilité à l'écran) et la grille de revue de validation |
| `reserves/` | Les quatre lectures hors séance — décrites plus bas |
| `evaluation/` | Le QCM de fin de cours — vingt questions, remis en séance et fait à la maison |

Le dossier de cas se lit dans l'ordre de ses numéros. Les pièces `03`, `04` et `08` n'en font pas
partie : la cartographie des processus et le cahier des charges fonctionnel sont tenus en interne, et
leurs codes (`Pxx`, `ENF-xx`, `Fxx`) peuvent être cités dans les pièces que vous avez en main sans que
vous ayez à aller les chercher.

## Sommaire des modules

| Module | Titre | Apporte |
|---|---|---|
| **M01** | Du dossier de besoins à la matière de conception | Lire un dossier de besoins en quatre passes ; distinguer acteur, rôle et droit ; séparer besoins fonctionnels et contraintes ; écrire une user story dont les critères se voient à l'écran ; ouvrir la chaîne de traçabilité |
| **M02** | Architecture applicative du SI cible | Les couches, les composants et leurs interactions, l'API et ses ressources ; justifier un choix par une contrainte du besoin, de la sécurité ou de l'existant, et écarter un contre-choix par la même règle |
| **M03** | Zoning, arborescence et wireframes basse fidélité | Le passage du besoin au dessin : le zoning d'un écran, l'arborescence d'un rôle, le wireframe basse fidélité et ses annotations ; la prise en main de draw.io / diagrams.net |
| **M04** | Parcours utilisateur, flux de données et états d'écran | Le parcours et le wireflow, les états d'un écran (vide, erreur, chargement, confirmation), les flux de données entre écrans, la minimisation de ce qui s'affiche, le Mid-Fi |
| **M05** | Accessibilité, sécurité et sobriété dans l'interface | Traduire une exigence transverse en élément d'écran : droits par rôle, traçabilité visible, données personnelles, cinq contrôles d'accessibilité, sobriété — une passe transverse sur les écrans déjà produits |
| **M06** | Atelier intégratif : maquettes représentatives, dossier de conception et revue de validation | Assembler les pièces en un dossier de conception, partager le corps et les annexes, et obtenir une décision lors de la revue de validation |

## Le déroulé des deux journées

- **Jour 1** — M01 à M03 : du dossier de besoins à la chaîne de traçabilité, puis l'architecture
  applicative, puis les premiers dessins — zoning, arborescence, wireframes basse fidélité.
- **Jour 2** — M04 à M06 : les parcours et les états d'écran, la passe transverse accessibilité,
  données personnelles et sobriété, puis l'assemblage du dossier et la revue de validation.

Chaque module associe un exposé, une démonstration 🎬 — toujours prise sur un cas **distinct** du
vôtre — et un ou deux ateliers. Les durées indiquées dans les modules sont des **contraintes de
réalisation** : la durée de production d'un livrable, par exemple « 45 minutes, par sous-groupe ».

## Le dossier de cas DIGICHEESE

Fromagerie artisanale de l'Aveyron : achat de fromages fermiers à onze producteurs, affinage léger en
cave, reconditionnement en colis, vente à des professionnels. Neuf salariés plus le gérant, une seule
administratrice au bureau, une application de gestion installée en 2014.

| Pièce | Titre | Ce qu'elle contient |
|---|---|---|
| `00` | Données de référence | L'entreprise, les horaires de la journée, le système d'information existant, le colisage, le stock, les coûts, les données personnelles en jeu — les chiffres du cas, avec leur statut (fait établi, hypothèse de cas, arbitrage rendu) |
| `01` | Brief d'entreprise | Le brief remis par le commanditaire : l'activité, l'organisation, le parc de matériel, l'application en place et ce qui ne tient plus, le déclencheur, ce que le gérant veut et ne veut pas, le vocabulaire de la maison |
| `02` | Rôles et droits | Les fiches des trois rôles — Administratrice, Opérateur Colis, Opérateur Stock : ce que chacun fait, sa journée, ses interdits — et le tableau des droits par rôle et par fonction |
| `05` | Dossier de besoins | Les notes brutes ramassées par l'administratrice à la demande du gérant : notes de réunion, verbatims, description du travail d'aujourd'hui, ce qu'ils veulent, les contraintes, et les annexes — dont les six tables de l'application, une fiche de procédure recopiée, le référentiel des conditionnements et les questions qu'eux-mêmes se posent encore |
| `06` | L'écran existant : l'application Access | Les croquis de l'application en place — le menu, la saisie de commande, la préparation et le bon de préparation, le référentiel des conditionnements —, l'enchaînement réel des écrans et les contournements qui les entourent |
| `07` | Catalogue des besoins d'action par rôle | Pour chaque rôle, l'inventaire de ce qu'une personne doit pouvoir décider ou faire — un inventaire de besoins, pas un découpage d'écrans |

Le dossier se lit comme un dossier de commanditaire : il dit beaucoup, il ne dit pas tout, et il ne
range pas ses phrases dans l'ordre où vous en aurez besoin. Repérer ce qui manque fait partie du
travail — un dossier de besoins est une matière à dépouiller, pas un cahier des charges.

## Les trames d'atelier et les fiches

`supports/` contient ce sur quoi vous produisez, atelier par atelier. Une trame dit **ce qui doit
tenir** dans le livrable ; elle ne donne ni les réponses, ni le contenu à recopier.

| Support | Atelier | À quoi il sert |
|---|---|---|
| `supports/trames/A1-grille-de-depouillement-et-table-de-tracabilite.md` | A1 | Dépouiller le dossier de besoins et ouvrir la table de traçabilité besoin → écran → composant |
| `supports/trames/A2-canevas-architecture-et-liste-des-ressources.md` | A2 | Poser l'architecture applicative du SI cible : couches, composants, interactions, ressources, et la justification de chaque choix |
| `supports/trames/A3-trame-de-zoning.md` | A3 | Produire le zoning de l'écran pivot d'un parcours, et le relire avec sa grille de contrôle |
| `supports/trames/A3bis-trame-d-arborescence.md` | A3 bis | Construire l'arborescence des trois rôles, puis le wireframe basse fidélité d'un écran pivot |
| `supports/trames/A4-wireflow-et-grille-des-etats.md` | A4 | Rendre le parcours et ses états : le wireflow sous l'une des deux formes admises, et le tableau des états |
| `supports/trames/A4bis-grille-de-relecture-mid-fi.md` | A4 bis | Produire un écran en moyenne fidélité et le relire avec sa grille |
| `supports/trames/A5-grille-de-passe-transverse.md` | A5 | Passer les écrans produits au contrôle sécurité, accessibilité et sobriété, écran par écran |
| `supports/trames/A6-sommaire-du-dossier-de-conception.md` | A6 | Assembler le dossier : son sommaire et le partage entre le corps et les annexes |
| `supports/trames/A7-registre-de-decisions-et-pv.md` | A7 | Tenir le registre de décisions et le procès-verbal pendant la revue de validation |
| `supports/fiche-architecture-applicative.md` | M02, puis le dossier | L'architecture applicative en une page : les couches, les composants, ce qu'un schéma doit porter pour être discutable |
| `supports/fiche-securite-accessibilite-ecran.md` | M05, puis le dossier | La sécurité et l'accessibilité à l'écran : les contrôles à passer et les critères à citer |
| `supports/grille-revue-validation.md` | A7 | Les trois décisions de la revue et ce que chacune engage — ce que le commanditaire tranche et ce qu'il ne tranche pas |

Les ateliers A1 à A5 ne sont pas notés : ils produisent les pièces que le dossier assemble. L'atelier
A6 produit la pièce notée ; la revue A7 se joue pour être vécue et n'entre pas dans la note.

## Les quatre lectures hors séance

Ces quatre textes ne sont pas traités en séance et ne sont pas au QCM : ils complètent le cours pour
qui veut aller plus loin sur la conception centrée sur l'utilisateur. Ils se lisent quand le besoin
s'en fait sentir, pas dans l'ordre du dossier.

| Lecture | Ce qu'elle apporte |
|---|---|
| `reserves/design-thinking-et-mini-design-sprint.md` | D'où vient la démarche de conception centrée utilisateur, et comment un atelier court fait diverger puis converger un groupe |
| `reserves/personas-et-cartes-d-empathie.md` | Décrire un utilisateur par ce qu'il fait et ce qu'il craint, plutôt que par son intitulé de poste |
| `reserves/tri-de-fiches.md` | Classer des besoins par un tri de fiches : ce que la méthode apprend, et ce qu'elle ne prouve pas |
| `reserves/tests-utilisateurs.md` | Faire essayer une maquette à quelqu'un et recueillir ce qu'il fait vraiment, sans le guider |

## L'évaluation

Le dossier de conception assemblé en A6 compte pour la moitié de la note du cours, avec le QCM. La
note du dossier est **la moyenne de quatre critères de poids égal**, chacun apprécié sur quatre
paliers — 0, 7, 14 ou 20 — et les critères ne se compensent pas : traçabilité tenue de bout en bout,
architecture applicative justifiée (contre-choix écarté compris), maquettes annotées et lisibles au
format retenu, exigences transverses explicites (accessibilité, données personnelles, sobriété) avec
le critère visé et la décision prise. **Une note unique par sous-groupe**, sans modulation
individuelle.

Le QCM de fin de cours constitue l'autre moitié. Il est remis en séance et se fait **à la maison**,
rendu quelques jours après : ce n'est pas un quiz minuté. Il porte sur ce qui a été manipulé pendant
les deux journées.

## Mentions

- **Cas fictif.** L'entreprise DIGICHEESE, les personnes qui y travaillent, les incidents et les
  chiffres sont inventés pour les besoins du cours ; toute ressemblance avec une entreprise réelle
  serait fortuite. Les pièces du cas le rappellent chacune en tête.
- **Chiffres.** Ceux du cas sont portés par `00-donnees-de-reference.md` ; les autres pièces les
  citent sans les arrondir ni les recomposer.
- **Outil de maquettage.** Le cours n'en nomme qu'un : **draw.io / diagrams.net**. Le maquettage est un
  moyen de rendre une décision visible, pas un sujet du cours.
- **Année et diffusion.** Support de cours Diginamic, 2026. Diffusion réservée au cadre de la
  formation ; reproduction ou réutilisation hors de ce cadre non autorisée.
- **Illustrations.** Les croquis d'écran de la pièce `06` sont des reconstitutions : libellés exacts,
  proportions approximatives, densité fidèle à l'application décrite.
