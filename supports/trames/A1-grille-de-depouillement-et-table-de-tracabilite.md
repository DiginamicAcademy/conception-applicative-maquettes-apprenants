# A1 — Grille de dépouillement et table de traçabilité

**Cours P2 « Conception applicative et maquettes » · Jour 1 · Module M01 — Du dossier de besoins à la
matière de conception**

**Atelier A1 — Dépouiller le dossier et poser la chaîne · 45 minutes, par sous-groupe.**

Sous-groupe : _______________________________________________

**À quoi sert cette trame.** Elle porte les trois pièces de l'atelier : la grille de dépouillement du
dossier de besoins en quatre passes (§ 1), la fiche de rédaction des user stories (§ 2), et l'ouverture de
la table de traçabilité (§ 3). Elle sert pendant l'atelier, puis elle se reprend au dossier de conception
du deuxième jour : c'est la même table qui continue, pas une table à refaire.

**Ce que ces trois pièces alimentent** : la traçabilité besoin → écran → composant du dossier de
conception.

**Ce que cette trame n'est pas.** Ce n'est pas une grille de lecture corrigée : elle ne dit nulle part ce
que le dossier contient, ni ce qu'il faut y trouver. Ce n'est pas un modèle de table remplie : les lignes
laissées vides le sont pour de bon. Ce n'est pas non plus une liste d'écrans à produire ni un découpage de
l'application. Elle fixe ce que vos notes doivent pouvoir justifier ; elle ne décide pas à votre place.

**L'ordre compte.** Le dépouillement d'abord, les user stories ensuite, les premières lignes de la table en
dernier. Une ligne de traçabilité écrite avant la lecture du dossier ne trace que ce que le sous-groupe
savait déjà en arrivant.

**Les tableaux se prolongent** d'autant de lignes que nécessaire : leur nombre n'est pas un attendu, ni un
minimum.

---

## 1. Les quatre passes de lecture

Chaque passe a son tableau. Une case vide dans la colonne « Où c'est écrit » est une case qui manque : une
note sans source ne survivra pas à la mise en commun, encore moins au dossier.

### 1.1 Passe 1 — Vue d'ensemble

*Ce que la passe doit produire :* en une phrase, ce que le commanditaire veut obtenir ; le ou les
déclencheurs ; ce qui entre dans le périmètre et ce qui en reste dehors.

| Ce que nous retenons | Où c'est écrit (pièce, §) | Ce que le dossier ne dit pas |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

### 1.2 Passe 2 — Acteurs et rôles

*Ce que la passe doit produire :* les acteurs tels que le dossier les nomme, ce que chacun doit pouvoir
faire, et **ce qu'il ne doit pas pouvoir faire**. Un interdit écrit est le signe qu'un dossier est lisible.
Un acteur sans interdit n'est pas un acteur sans limite : c'est une limite que le dossier n'a pas
formulée — elle se note dans « À trancher », jamais dans la colonne des droits.

**Acteur ou rôle ?** L'acteur est celui qui agit ; le rôle est ce qui est autorisé. Les confondre est la
première cause d'écran faux : on dessine alors pour une personne ce qui devrait être dessiné pour un droit.

| Acteur, tel que le dossier le nomme | Ce qu'il doit pouvoir faire | Ce qu'il ne doit pas pouvoir faire | Où c'est écrit (pièce, §) | À trancher |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### 1.3 Passe 3 — Parcours

*Ce que la passe doit produire :* les parcours racontés en langage métier, dans l'ordre où le dossier les
raconte, avec les mots du dossier.

Traduire tout de suite en écrans fait perdre l'étape qui manque : un parcours noté en écrans ne dit plus
ce que le métier attend **entre** deux d'entre eux.

| Le parcours décrit | Qui le vit | Les étapes, dans l'ordre du dossier | Où c'est écrit (pièce, §) | Ce que le dossier enchaîne sans le dire |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### 1.4 Passe 4 — Contraintes

*Ce que la passe doit produire :* ce qui borne la conception. Une contrainte n'est pas une fonctionnalité :
elle ne s'ajoute pas à la liste des choses à faire, elle réduit ce qu'on a le droit de faire.

**Cette passe se relit toujours deux fois.** C'est là que se cachent les exigences que le dossier n'a pas
classées : des phrases qui ne sont ni une fonctionnalité ni du décor, et qui décident pourtant d'un écran
entier.

| La contrainte lue | Sa nature | Ce qu'elle borne pour la conception | Où c'est écrit (pièce, §) |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

*Les natures à distinguer* : **exigence non fonctionnelle** — déjà typée et chiffrée en amont du cours, on
la consomme, on ne la réargumente pas ; **règle de gestion** — ce que le métier applique et que l'outil doit
faire respecter ou constater ; **décision de rédaction** — une valeur retenue pour écrire le dossier, pas
une loi du métier ; **limite de l'existant** — ce que l'application en place ne sait pas faire aujourd'hui.

---

## 2. Les user stories — une par rôle

Une user story par rôle, **trois critères par user story** : nominal, erreur, sécurité.

| Rôle | User story — « En tant que… je veux… afin de… » | Critère nominal — « Étant donné… quand… alors… » | Critère d'erreur — « Étant donné… quand… alors… » | Critère de sécurité — « Étant donné… quand… alors… » |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### 2.1 Ce que chacun des trois critères doit rendre observable

| Critère | Ce qu'il doit rendre observable |
|---|---|
| **nominal** | le parcours qui se passe comme prévu, du premier au dernier geste : ce que l'écran montre à chaque étape, et à quel moment il change d'état |
| **erreur** | ce que le métier fait de travers — une saisie incomplète, une valeur impossible, une commande qui ne tient pas — et ce que l'écran en dit à celui qui agit |
| **sécurité** | ce qu'un rôle ne peut pas obtenir ou déclencher, et comment l'écran le montre plutôt que de laisser croire que c'est possible |

**Un critère qui ne se voit pas à l'écran n'est pas un critère d'acceptation : c'est un vœu.** Ces
critères ne servent pas à clore l'atelier — ils sont la matière première des états d'écran travaillés au
deuxième jour, et c'est pourquoi ils s'écrivent maintenant, à froid.

---

## 3. La table de traçabilité — ouverture

Une ligne par écran, de maintenant jusqu'au dossier de conception. Elle ne se termine pas aujourd'hui : on
l'ouvre ici, on la remplit en avançant.

| Source dans le dossier (pièce, §) | Besoin d'action du catalogue | Écran | Composant ou ressource | Décision |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### 3.1 La légende des colonnes

| Colonne | Ce qu'on y met | Ce qu'on n'y met pas |
|---|---|---|
| **Source dans le dossier** | la pièce et le § où la phrase a été lue ; le cas d'utilisation, quand le dossier en fournit un | « le dossier », « le cahier des charges », une page sans § |
| **Besoin d'action du catalogue** | le code du besoin, tel qu'il figure au catalogue | une reformulation maison, un écran déguisé en besoin |
| **Écran** | le nom de l'écran que vous projetez, et son numéro de ligne | « l'écran de gestion », une famille d'écrans entière |
| **Composant ou ressource** | ce que l'écran appelle côté service, nommé comme il le sera au schéma d'architecture | « la base », « le serveur », une table ou une colonne |
| **Décision** | ce que vous tranchez et qui n'était écrit nulle part, avec son motif en quelques mots | une case vide sans explication, un « à voir » sans porteur |

**Une ligne dont la colonne « Écran » reste vide aujourd'hui est une ligne ouverte, pas une ligne fausse** :
elle se remplit quand l'écran est dessiné. Une ligne sans source, elle, ne se remplit jamais — c'est une
ligne qui perdra sa place dans le dossier.

### 3.2 Ce que la table ne fait pas

Elle ne compte pas les écrans, elle ne les dessine pas, elle ne les classe pas par priorité. Elle répond à
une seule question : **de quoi cet écran est-il la conséquence ?** Un écran dont on ne sait pas répondre
n'est pas encore une pièce de conception, c'est un dessin.

---

## 4. Ce qui doit tenir

- chaque rôle porte **au moins un interdit explicite** ;
- chaque user story porte **un critère de sécurité**, distinct du critère nominal ;
- chaque ligne de traçabilité **cite sa source dans le dossier** — pièce et §, ou code du catalogue ;
- aucune contrainte lue n'a été transformée en fonctionnalité ;
- la table reste **ouverte** : ce qui n'est pas encore décidé est écrit comme tel, avec son motif.

## 5. Ce qui n'est pas demandé

- un **nombre d'écrans**, ni un nombre de lignes à la table ;
- une **mise en forme** : la trame se remplit à la main, en texte, sans soin graphique ;
- un **profil type complet** : on lit des acteurs dans un dossier, on n'en fabrique pas ;
- un **avis sur l'architecture ou sur les écrans** — c'est le travail des deux ateliers suivants, et il
  demande ce que vous produisez ici.
