# Design thinking et mini design sprint

**Cours P2 « Conception applicative et maquettes » · Lecture hors séance**

**Ce contenu n'est pas travaillé en formation et ne fait l'objet d'aucune question d'évaluation.**
Il est distribué pour la lecture personnelle. Il décrit une pratique ; il ne l'enseigne pas en séance
et ne la présente pas comme la méthode du cours. Les deux journées suivent une autre chaîne —
analyse des besoins, architecture applicative, écran, validation — et c'est à cette chaîne que se
rattache l'évaluation.

---

## 1. Ce que la pratique recouvre

Le design thinking désigne une démarche de conception qui part des personnes destinataires d'un
produit ou d'un service, plutôt que des fonctions à couvrir. Trois traits la caractérisent, et ils
sont plus importants que le nombre de phases :

- **le matériau vient du terrain** — des observations, des gestes, des phrases entendues — et non des
  opinions de la salle de réunion ;
- **le problème se reformule avant d'être résolu** : une partie du travail consiste à choisir la
  question, pas à trouver la réponse ;
- **le prototype est jetable** : il sert à rendre une hypothèse discutable à faible coût, pas à être
  livré.

Une démarche de ce type alterne des moments d'ouverture (produire beaucoup de matière sans juger) et
des moments de fermeture (choisir, trancher, réduire). Elle est itérative : rien n'interdit de revenir
à une phase antérieure quand une observation contredit ce qu'on croyait savoir.

## 2. Les cinq phases, telles qu'elles sont habituellement décrites

| Phase | Ce qu'on y fait | Ce qu'on en retire | Question à laquelle elle répond |
|---|---|---|---|
| Empathiser | observer et écouter les personnes concernées dans leur contexte d'usage | un matériau d'observations et de citations | Que vivent les personnes concernées ? |
| Définir | reformuler le problème du point de vue de ces personnes | un énoncé de problème, borné | Quel problème cherche-t-on à résoudre ? |
| Idéer | produire beaucoup de pistes, sans les juger pendant la production | une réserve de pistes, dont quelques-unes solides | Quelles réponses sont possibles ? |
| Prototyper | rendre une piste tangible, grossièrement et vite | un objet manipulable : croquis, maquette papier, écran schématique | À quoi ressemblerait une réponse ? |
| Tester | confronter le prototype à des personnes qui ne l'ont pas conçu | des observations d'usage et des corrections | La réponse tient-elle ? |

Les phases ne s'exécutent pas une fois dans l'ordre : une tournée de tests renvoie couramment à
« définir », parfois à « empathiser ». Ce qui circule d'une phase à l'autre est une trace écrite —
une observation, un énoncé, une piste — sans quoi la démarche se réduit à une suite de discussions.

## 3. Ce que la démarche apporte

- **un vocabulaire commun** entre les métiers et la technique, utile quand un écran doit être discuté
  par des personnes qui ne parlent pas le même langage ;
- **l'obligation d'aller chercher la matière** chez ceux qui travaillent, au lieu de la reconstituer
  de mémoire en réunion ;
- **le droit de se tromper tôt**, parce qu'un prototype grossier coûte peu et se jette ;
- **un rythme court** : la piste existe sous une forme discutable à la fin de la séance, pas à la fin
  du projet ;
- **l'habitude de reformuler la question** avant de produire une réponse, qui évite de résoudre
  proprement un problème mal posé.

## 4. Ce que la démarche ne remplace pas dans la chaîne du cours

C'est la partie utile à retenir : la pratique est complémentaire d'un travail d'analyse et
d'architecture, elle ne s'y substitue pas.

| Objet de la chaîne du cours | Ce que le design thinking n'y apporte pas |
|---|---|
| Analyse des besoins fonctionnels | un périmètre priorisé. Des observations ne disent pas ce que le système doit faire, ni dans quel ordre le faire. |
| Exigences de sécurité et exigences non fonctionnelles | des exigences opposables. Elles se formulent contre un cadre — droits par rôle, données sensibles, accessibilité, sobriété — et non par empathie. |
| Architecture applicative | une structure. Aucune phase ne dit où vit une règle métier, quel composant expose quelle ressource, ni comment un écran obtient sa donnée. |
| Traçabilité exigence → écran → critère d'acceptation | un lien vérifiable. Une table de traçabilité se tient par des identifiants, pas par un récit. |
| Validation par le commanditaire | une décision. Un usager observé ne dispose pas du périmètre ; il ne peut pas engager le projet à sa place. |
| Économie de la preuve | une pièce contrôlable. Un dossier se juge sur des pièces que quelqu'un d'autre peut vérifier. |

Deux différences de point de départ méritent d'être nommées. La démarche centrée sur les personnes
part de l'usage pour découvrir ce qu'il faudrait construire ; la chaîne du cours part d'un besoin
déjà écrit et d'exigences déjà formulées, pour établir comment le système les porte. L'une explore,
l'autre engage. Un projet a besoin des deux, à des moments différents, et un dossier de conception
n'est pas le lieu où l'exploration se raconte.

## 5. Le mini design sprint — une heure, groupes de trois à quatre

Le principe : une question unique, une heure, un prototype grossier, une restitution. Le format
ci-dessous est complet ; il se rejoue hors séance, sans matériel spécifique.

**Rôles.** Un facilitateur, qui tient le temps et rappelle la question à chaque dérive ; un scribe,
qui trace les décisions et les questions ouvertes ; les autres produisent. Les rôles tournent d'un
sprint à l'autre.

**Matériel.** Des feuilles, des marqueurs, un mur ou un tableau partagé. Rien d'autre : le format
perd son intérêt s'il demande une préparation.

| Temps | Étape | Ce qu'on produit |
|---|---|---|
| 0 – 5 | Cadrer la question | la question à laquelle le sprint doit répondre, en une phrase, et ce qu'on ne traite pas |
| 5 – 15 | Rassembler ce qu'on sait | par participant, quelques observations concrètes (un geste observé, une phrase entendue, une gêne constatée), affichées sans discussion |
| 15 – 25 | Produire en silence | des croquis individuels, une idée par feuille, sans débat : on cherche le nombre, pas l'accord |
| 25 – 35 | Décider | une piste retenue, choisie contre un critère explicite : répond-elle à la question du temps 1 ? |
| 35 – 50 | Maquetter | la piste rendue manipulable, en papier ou dans l'outil de la séance, avec les seuls écrans que le parcours minimal exige |
| 50 – 60 | Restituer | trois minutes par groupe : la piste, ce qu'elle suppose, ce qui reste à vérifier |

**Quatre règles qui font la différence entre un sprint et une réunion.**

1. Pas de débat pendant la production : le désaccord se manifeste au moment de décider, pas avant.
2. On critique les idées, jamais les personnes — et une critique porte sur un usage, pas sur un goût.
3. Toute affirmation sur les personnes concernées s'adosse à une observation affichée ; ce qui n'est
   pas su s'écrit comme question, pas comme évidence.
4. Le temps est tenu par le facilitateur, sans négociation : c'est la contrainte qui produit la
   décision.

**Ce que le sprint produit.** Une piste argumentée, la liste explicite de ce qu'elle suppose, et les
questions qu'elle laisse ouvertes. C'est un matériau de discussion.

**Ce qu'il ne produit pas.** Ni une maquette validée, ni une décision, ni une architecture, ni une
preuve de besoin. Dans la chaîne du cours, une piste de sprint entre comme **hypothèse à confronter**
au dossier de besoins — elle ne remplace aucune des pièces que ce dossier exige, et elle ne s'ajoute
pas au dossier de conception comme si elle avait été commandée.

## 6. Repères à vérifier

- **L'attribution historique** de la démarche (écoles, agences, ouvrages fondateurs) et la liste
  exacte de ses phases varient selon les auteurs. Ces éléments ne sont pas vérifiés dans la passe de
  références du cours : à contrôler avant toute citation en formation.
- **Les durées du sprint** proposées ici sont un choix de format, pas une norme : d'autres découpages
  circulent, avec des durées très différentes selon l'ampleur de la question traitée.
