# A7 — Registre de décisions et procès-verbal de revue

**Cours P2 « Conception applicative et maquettes » · Jour 2 · Module M06 — Atelier intégratif : revue de
validation**

**Durée : 45 minutes pour l'ensemble des sous-groupes** — le temps de chacun est arrêté en séance ;
aucune revue n'est simultanée.

Sous-groupe : _______________________________ · Date : _______________________

**Les deux pièces que la revue produit :**

1. le **registre de décisions** — une ligne par écran présenté (§ 1) ;
2. le **procès-verbal de revue** — les cinq temps du protocole, écrits pendant la revue, pas après (§ 2).

**Ce que la revue est.** Un acte de validation : elle ne cherche pas à convaincre, elle vise à **obtenir une
décision tracée écran par écran** — validé, validé sous réserve ou refusé, avec son motif et le nom de qui
décide. **Ce qu'elle n'est pas** : une présentation, un oral noté, une soutenance. La revue est
**formative** : elle se joue pour être vécue, elle n'entre pas dans la note du dossier.

**Ce que ces deux pièces deviennent.** Des pièces du dossier de conception : elles s'ajoutent au sommaire de
la trame A6, en fin de dossier. Leur qualité de rédaction n'est pas notée ; **leur présence n'est pas un
critère de la note** : elle atteste seulement que la revue a eu lieu, et que le dossier a été confronté à son
commanditaire.

---

## 1. Le registre de décisions

Une ligne par écran présenté. Pas une ligne par remarque : une remarque qui ne change ni le périmètre ni
l'écran n'est pas une décision, elle va au procès-verbal (§ 2), au temps des retours.

| Écran | Source de traçabilité | Décision demandée | Décision obtenue | Motif | Qui décide | Date |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

Le tableau se prolonge d'autant de lignes que vous présentez d'écrans : **leur nombre n'est pas un attendu**,
ni un minimum, ni un maximum. Une revue à trois écrans bien tenus vaut mieux qu'une revue à douze lignes
dont la moitié reste vide.

### 1.1 Ce que chaque colonne reçoit — et ce qu'elle ne reçoit pas

| Colonne | Ce qu'on y met | Ce qu'on n'y met pas |
|---|---|---|
| **Écran** | l'écran tel qu'il est identifié dans le dossier (son numéro et son nom) | « la page des commandes » si le dossier en compte trois |
| **Source de traçabilité** | la ligne qui rattache l'écran à un besoin : besoin d'action du catalogue, cas d'utilisation, composant | « demandé par le client » |
| **Décision demandée** | ce que vous proposez et ce que le commanditaire doit trancher | « présentation de l'écran », « avis général » |
| **Décision obtenue** | l'une des trois valeurs du § 1.2, écrite telle quelle | « OK », « à peu près », « on verra » |
| **Motif** | la raison de la décision, dans les mots du commanditaire | « pas convaincu », « bof » |
| **Qui décide** | le nom de la personne qui a tranché, et sa qualité de commanditaire | rien — une décision sans auteur n'engage personne |
| **Date** | la date de la revue | la date de rédaction du compte rendu |

### 1.2 Les trois décisions, et ce qu'elles engagent

| Décision obtenue | Ce qu'elle dit | Ce qu'elle engage | Ce qu'elle ne dit pas |
|---|---|---|---|
| **validé** | l'écran répond au besoin tel qu'il est écrit dans le dossier | l'écran passe à l'implémentation en l'état | que l'écran est le meilleur possible, ni que le dossier entier est validé |
| **validé sous réserve** | le principe est accepté, une condition reste à lever | l'écran avance, mais la réserve est **écrite**, avec qui la lève et quand | qu'on peut l'implémenter en oubliant la réserve |
| **refusé** | le besoin tel qu'il est maquetté n'est pas accepté | l'écran retourne en conception, avec son motif | que l'écran doit être supprimé — sauf si le motif le dit |

**Et la quatrième valeur, celle qui ne s'écrit pas comme une décision : aucune.** Une ligne dont la colonne
« Décision obtenue » reste vide dit une chose vraie et utile : la revue s'est arrêtée sans trancher. Elle ne
se comble pas après coup, et **une case vide n'est jamais un accord**. Si un écran n'a pas été vu, on l'écrit
« non présenté en revue » plutôt que de laisser croire à un accord tacite.

### 1.3 Ce qu'un motif contient

Un motif est une **raison de métier ou de périmètre**, pas un sentiment. Il doit permettre à quelqu'un qui
n'était pas là de comprendre la décision et de la contester utilement.

- Un motif faible : « ça ne me plaît pas », « je préférerais autrement », « à revoir ».
- Un motif utilisable : ce qui est refusé, par rapport à quoi (une règle de gestion, un usage de l'entreprise,
  une contrainte de l'existant), et ce qui devrait être vrai pour que l'écran passe.

**Quand une décision porte sur plusieurs écrans à la fois**, elle s'écrit sur une seule ligne, et chaque
écran concerné porte la référence de cette ligne dans sa propre ligne. Un renvoi explicite vaut mieux qu'une
décision recopiée de travers à six endroits.

---

## 2. Le procès-verbal de revue

Le procès-verbal (PV) se remplit **pendant** la revue. Un PV reconstitué le soir dit ce qu'on a compris de la
revue, pas ce qui s'y est dit — et c'est justement ce qui se perd.

### 2.1 Les cinq temps du protocole

| Temps | Ce qui se dit | Ce qui s'écrit au PV |
|---|---|---|
| **1. Contexte** | où en est le dossier, ce qui a été produit depuis le début, ce qui est présenté aujourd'hui | les pièces présentées, et celles qui ne le sont pas |
| **2. Parcours** | la démonstration écran par écran, dans l'ordre du parcours de l'utilisateur | la liste des écrans vus, dans l'ordre |
| **3. Choix et leurs raisons** | pour chaque choix structurant : la contrainte qui l'a dicté — besoin, sécurité, existant | les choix exposés, et la contrainte invoquée pour chacun |
| **4. Demande de décision** | pour chaque écran : ce qui est proposé, ce qui est à trancher | les décisions obtenues — c'est le registre du § 1 qui les porte |
| **5. Retours** | ce que le commanditaire ajoute, corrige, conteste, et qui n'est pas encore une décision | les retours, et **ce qu'on en fait** : une correction, une décision à venir, ou rien |

Le temps 5 est celui qu'on saute quand on est pressé, et c'est celui qui fait vivre le dossier ensuite. Un
retour qui n'est suivi d'aucune mention de son sort est un retour perdu.

**Pendant qu'un sous-groupe passe, les autres préparent leur PV ; la personne qui joue le commanditaire
circule.** Aucune revue n'est simultanée : une seule personne joue le commanditaire, et le temps attribué à
chaque sous-groupe est arrêté en séance.

### 2.2 Le PV, vierge

**Sous-groupe :** _______________________________ **Date :** ____________________

**Qui tient le PV :** _______________________________ (le sous-groupe trace)

**Qui décide :** _______________________________ (le commanditaire décide)

**Écrans présentés :** ____________________________________________________________

---

#### 1. Contexte

*Ce que le commanditaire doit savoir pour décider : où en est le dossier, ce qui a été produit, ce qui est
présenté aujourd'hui, ce qui ne l'est pas.*

&nbsp;

&nbsp;

&nbsp;

#### 2. Parcours

*Les écrans, dans l'ordre du parcours de l'utilisateur. On annonce ce qu'on montre avant de le montrer.*

&nbsp;

&nbsp;

&nbsp;

#### 3. Choix et leurs raisons

*Pour chaque choix structurant : ce qui a été décidé, et la contrainte qui l'a dicté — un besoin du dossier,
une exigence de sécurité, une contrainte de l'existant. Jamais une préférence.*

| Choix exposé | La contrainte qui le justifie | La pièce du dossier où elle se lit |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

#### 4. Demande de décision

*Une décision par écran — renvoi au registre de décisions, qui les porte toutes.*

| Écran | Décision demandée | Décision obtenue |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

#### 5. Retours

*Tout ce que le commanditaire ajoute et qui n'est pas encore une décision. Pour chaque retour : ce qu'on en
fait.*

| Retour formulé | Ce que c'est : une correction, une décision de périmètre, une question | Ce qu'on en fait, et qui |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

---

**Le commanditaire décide et signe ; le sous-groupe trace.**

| | Nom | Date |
|---|---|---|
| Commanditaire (décision) |  |  |
| Sous-groupe (tenue du PV) |  |  |

---

## 3. Classer un retour

La colonne « Ce que c'est » du temps 5 demande de classer chaque retour. La règle tient en une phrase : **un
retour qui change ce que l'utilisateur peut faire est une décision de périmètre — il va au registre ; un
retour qui ne change que la façon de le montrer est une correction — il va au PV.**

La distinction complète — les signes qui trahissent un commanditaire qui n'a pas compris, ceux qui annoncent
un commanditaire qui veut autre chose, et ce que chacun engage — est portée par la **grille de revue de
validation**, qui sert pendant la revue et qui vaut pour les deux côtés de la table.

---

## 4. Ce qui doit tenir

- **une ligne par écran** au registre, et pas une ligne pour deux écrans ni deux lignes pour un seul ;
- **chaque ligne porte une décision**, ou dit explicitement qu'il n'y en a pas eu ;
- **chaque décision a un motif, un auteur et une date** — une décision anonyme n'engage personne ;
- le **PV est rempli pendant la revue**, avec les retours et le sort qui leur est donné ;
- **aucun retour ne reste sans suite** : il devient une correction, une décision, ou une question écrite.

**Ce que cette trame ne contient pas** : aucun exemple rempli, aucun PV type, aucun registre modèle. Ce que
vous écrivez ici est votre revue, pas une revue qu'on aurait déjà tenue.
