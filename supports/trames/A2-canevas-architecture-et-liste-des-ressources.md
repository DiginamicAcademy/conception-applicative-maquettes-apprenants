# A2 — Canevas d'architecture et liste des ressources

**Cours P2 « Conception applicative et maquettes » · Jour 1 · Module M02 — Architecture applicative du SI
cible**

**Atelier A2 — Architecture applicative du SI cible · 1 heure 15, par sous-groupe.**

Sous-groupe : _______________________________________________

**À quoi sert cette trame.** Elle porte les trois pièces de l'atelier : le canevas du schéma du SI
(*système d'information*) cible, en couches et en composants (§ 1), la grille de justification des choix
(§ 2), et la table des ressources de l'**API** — *Application Programming Interface*, l'interface de
programmation par laquelle les écrans parlent au service (§ 3). Elle sert pendant l'atelier, puis elle se
reprend au dossier de conception : les deux pièces qu'elle alimente y entrent telles quelles.

**Ce que ces trois pièces alimentent** : l'architecture applicative détaillée et la justification des choix
du dossier de conception.

**Ce que cette trame n'est pas.** Ce n'est pas une architecture-modèle à recopier : elle ne dit aucun
composant, aucune ressource, aucun découpage. Ce n'est pas un catalogue de patrons à réciter, ni une
comparaison d'architectures candidates — on justifie une cible, on ne départage pas deux candidates. Ce
n'est pas un plan d'infrastructure : le matériel, le réseau et le stockage ne sont pas le sujet et ne sont
pas attendus, ils n'entrent que comme contraintes du besoin. Ce n'est pas un exercice de développement :
aucune ligne de code, aucune requête, aucun fichier de configuration, aucune adresse d'interface écrite en
toutes lettres. Une ressource se décrit, elle ne se code pas.

**L'ordre compte.** Les composants d'abord, les justifications ensuite, les ressources en dernier. Une
ressource écrite avant les composants est une ressource tirée d'un écran déjà imaginé, pas d'un besoin.

---

## 1. Le canevas du schéma

### 1.1 Le niveau d'abstraction, et le plancher

Le schéma tient **sur une page**. Il se lit à trois niveaux, du plus large au plus fin, et **l'atelier
s'arrête au troisième** : au-delà, on n'est plus en conception, on est en train d'écrire le logiciel. La
fiche mémo « Architecture applicative en une page » rappelle ces niveaux ; le canevas ci-dessous les
dispose.

Ce que le canevas **ne doit pas** contenir : des classes ou des fonctions, un schéma de tables et ses
colonnes, des machines et du réseau, des écrans.

### 1.2 Le canevas — trois zones à remplir

```
══════════════════════════════════════════════════════════
ZONE 1 · CONTEXTE — le système et ce qui parle avec lui
   [ qui utilise ]   [ LE SI CIBLE ]   [ ce qu'il appelle ]
                                          [   au-dehors   ]

══════════════════════════════════════════════════════════
ZONE 2 · CONTENEURS — ce qui compose le système et se parle
   [            ]   [            ]   [            ]
         │                │                 │

══════════════════════════════════════════════════════════
ZONE 3 · COMPOSANTS — qui décide quoi, à l'intérieur
   Bande A · couche présentation
      [        ]   [        ]   [        ]
   Bande B · couche domaine
      [        ]   [        ]   [        ]
   Bande C · couche accès aux données
      [        ]   [        ]   [        ]
══════════════════════════════════════════════════════════
```

Trois points de tenue, pour ce canevas :

- **si votre sous-groupe corrige le découpage en couches**, la correction se dit dans la grille de
  justification (§ 2), pas en marge du dessin : le canevas garde une bande par couche que vous retenez ;
- **chaque boîte de la zone 3 porte un nom**, et ce nom dit ce dont le composant est responsable — un
  composant dont le nom est un verbe est une action déguisée en composant ;
- **les flèches disent qui appelle qui.** Une flèche qui traverse deux couches dans le mauvais sens est une
  décision d'architecture, pas un détail de dessin : elle se justifie comme les autres.

### 1.3 Ce que chaque composant doit pouvoir répondre

| Composant | Couche | Ce qu'il décide | Ce qu'il ne décide pas | Ce qu'il a le droit d'appeler | Besoins d'action (catalogue) et exigences (dossier) qu'il porte |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Chaque **besoin d'action du catalogue** et chaque **exigence du dossier** doit se retrouver dans la dernière
colonne d'une ligne au moins. Ce qui ne se retrouve nulle part est soit un composant oublié, soit un besoin
que vous avez écarté sans le dire — et c'est la seconde réponse qu'il faudra défendre.

---

## 2. La grille de justification des choix

**Trois choix justifiés**, dont l'un au moins s'accompagne du contre-choix écarté et de ce qu'il aurait
coûté ici. Au-delà de ces trois, la grille se prolonge librement : le nombre de lignes n'est pas un attendu.

| Choix retenu | Contrainte du besoin, de la sécurité ou de l'existant qui le fonde | Contre-choix écarté, et pourquoi — ce qu'il aurait coûté ici |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

### 2.1 La légende des colonnes

| Colonne | Ce qu'on y met | Ce qu'on n'y met pas |
|---|---|---|
| **Choix retenu** | un choix d'architecture qui engage, formulé au présent, avec sa portée | une intention (« faire propre »), un outil, une marque |
| **Contrainte qui le fonde** | la contrainte nommée **et sa source** : pièce du dossier et §, exigence de sécurité, ou fait de l'existant | « c'est plus moderne », « tout le monde fait comme ça », l'habitude d'un membre du sous-groupe |
| **Contre-choix écarté** | l'option que vous avez écartée, nommée, et ce qu'elle aurait coûté **dans ce cas** | « on n'y a pas pensé », une option que personne ne défendait |

**Un choix sans contre-choix n'est pas un choix : c'est une évidence recopiée.** Et une justification qui
s'appuie sur une préférence ne résiste pas à la première question du commanditaire — c'est pour cela que la
source est dans la colonne, pas dans votre tête.

---

## 3. La table des ressources API

| Ressource | Verbe | Besoin servi | Famille d'écrans |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

### 3.1 La légende des colonnes

| Colonne | Ce qu'on y met | Ce qu'on n'y met pas |
|---|---|---|
| **Ressource** | un nom stable, qui désigne ce que le service rend | un verbe, une action, un calcul isolé, un écran |
| **Verbe** | le verbe du protocole réellement employé pour cette ressource | la liste de tous les verbes possibles, un verbe « au cas où » |
| **Besoin servi** | le code du besoin d'action du catalogue, ou l'exigence du dossier que la ressource sert | un écran, une fonctionnalité attendue « plus tard » |
| **Famille d'écrans** | la famille à laquelle appartiennent les écrans qui l'appellent : le préalable commun, ou l'une des trois familles par rôle du catalogue | un écran unique non encore dessiné |

**Une ressource qui ne sert aucun besoin est une ressource inventée.** Et une ressource qui ne se rattache à
aucune famille d'écrans ne sera appelée par personne : elle peut rester dans la table, mais elle s'explique.

Les codes de retour, la forme des messages et la description du contrat d'interface ne sont pas demandés
ici : le module les traite, la table ne fait que **nommer** ce que le service rend et à quoi cela sert.

---

## 4. Ce qui doit tenir

- chaque **besoin d'action du catalogue** et chaque **exigence du dossier** est porté par un composant ;
- chaque **ressource se rattache à une famille d'écrans** ;
- chaque **justification s'appuie sur une contrainte** du besoin, de la sécurité ou de l'existant — **jamais
  sur une préférence**, et la source de la contrainte est écrite ;
- le schéma **tient sur une page** et s'arrête au niveau composant ;
- la cohérence entre les trois pièces se vérifie à l'œil : un composant que personne n'appelle, une
  ressource dont aucun composant ne parle, un choix qui ne se lit nulle part dans le schéma — l'un des trois
  manque.

## 5. Ce qui n'est pas demandé

- un **schéma exhaustif** : il doit être juste et lisible, pas complet ;
- une **comparaison d'architectures candidates** : la cible annoncée est un point de départ à justifier ou à
  corriger, pas un concours entre solutions ;
- l'**infrastructure** — matériel, réseau, stockage : hors du cours ;
- du **code**, sous quelque forme que ce soit ;
- le **choix du langage, de la base ou de l'hébergeur** : ce n'est pas l'objet de la grille ;
- une **maquette d'écran** : les écrans viennent après, et c'est précisément ce que ce schéma rend possible.
