# Grille de revue de validation

**Cours P2 « Conception applicative et maquettes » · Module M06 — Revue de validation (atelier A7)**

**Support de la revue — formatif. Cette grille outille le commanditaire : elle ne note pas.**

Elle sert pendant la revue, posée à côté du registre de décisions (trame A7). Elle répond à trois questions :
quelles décisions sont possibles et qu'engagent-elles, ce que le commanditaire peut décider et ce qu'il ne
décide pas, et comment distinguer un commanditaire qui n'a pas compris d'un commanditaire qui veut autre
chose.

---

## 1. Les trois décisions possibles

Une revue qui se termine sans décision n'a pas eu lieu. Trois issues, pas une de plus — et chacune engage
quelque chose de précis.

| Décision | Ce qu'elle dit | Ce qu'elle engage du côté du commanditaire | Ce qu'elle engage du côté du sous-groupe | Ce qu'elle ne dit pas |
|---|---|---|---|---|
| **Validé** | l'écran répond au besoin tel qu'il est écrit dans le dossier | il assume le besoin tel qu'il est formulé, et le périmètre qui va avec | l'écran passe à l'implémentation en l'état | que l'écran est le meilleur possible, ni que les autres écrans sont validés du même geste |
| **Validé sous réserve** | le principe est accepté, une condition reste à lever | il nomme la réserve, et ce qui la lèvera | il poursuit, mais la réserve est écrite et suivie | qu'on peut implémenter en oubliant la réserve |
| **Refusé** | le besoin tel qu'il est maquetté n'est pas accepté | il donne un motif de métier ou de périmètre | l'écran retourne en conception, avec son motif | que l'écran doit disparaître — sauf si le motif le dit |

**Trois règles de tenue, valables pour les trois.**

1. **Une décision porte sur un écran identifié**, pas sur « le dossier » en général. Le dossier entier ne se
   valide pas d'un mot à la fin : il se valide écran par écran, c'est ce qui rend la validation utilisable
   ensuite.
2. **Une décision a un auteur et une date.** Sans auteur, elle n'engage personne ; sans date, elle ne se
   situe pas par rapport aux corrections qui ont suivi.
3. **Une réserve non écrite n'existe pas.** « Validé sous réserve » sans réserve nommée vaut « validé » — ce
   qui n'est pas la même chose, et se paie plus tard.

**Et l'absence de décision.** Une case laissée vide n'est pas un accord : c'est une revue qui n'a pas
abouti sur cet écran. On l'écrit ainsi — « non tranché », « non présenté » — plutôt que de laisser le doute.

---

## 2. La fiche de rôle du commanditaire

Le commanditaire décide de son métier. Il ne décide pas de la conception — non par défiance, mais parce que
ce n'est pas son terrain : ce qu'il sait, c'est ce que l'entreprise doit pouvoir faire ; ce qu'il ne sait
pas, c'est comment on l'obtient. Une revue où le commanditaire choisit la conception produit un dossier que
personne ne défend devant un développeur ; une revue où il ne décide de rien produit un dossier que personne
n'utilisera.

### 2.1 Ce que le commanditaire décide — le périmètre fonctionnel

| Il décide de… | La question qu'il tranche, en pratique |
|---|---|
| **ce que l'application doit permettre** | ce besoin entre-t-il dans le périmètre, oui ou non ? |
| **qui peut faire quoi** | tel rôle doit-il pouvoir agir ici, ou en être empêché ? |
| **les règles de gestion qui lui appartiennent** | dans quel cas telle action est-elle autorisée, refusée, à confirmer ? |
| **ce qu'il accepte comme usage quotidien** | cette façon de travailler est-elle tenable dans l'entreprise ? |
| **ce qui change par rapport à l'existant** | que garde-t-on de l'application en place, que change-t-on dans les gestes ? |
| **l'ordre et l'urgence** | si tout ne peut pas être fait, qu'est-ce qui passe devant ? |
| **ce qui reste à décider plus tard** | ce point est-il tranché aujourd'hui, ou renvoyé, et à quelle condition ? |

### 2.2 Ce que le commanditaire ne décide pas — la conception

| Il ne décide pas de… | Parce que… | Ce qu'il peut néanmoins exiger |
|---|---|---|
| le découpage en couches, les composants, les ressources | c'est ce qui rend le besoin réalisable ; cela se justifie par une contrainte, pas par un vote | qu'on lui explique **pourquoi** ce découpage sert son besoin |
| les états d'écran et leur forme | ce sont les réponses aux cas d'erreur ; ils se déduisent des critères d'acceptation | **qu'un état existe** quand le cas se présentera — sans choisir comment il s'affiche |
| les annotations, la façon de dessiner, le niveau de fidélité | ce sont des moyens de démonstration, pas des décisions de métier | que la maquette soit lisible et démontrable **pour lui** |
| l'outil employé | il ne change rien à ce que l'application promet | rien — ce n'est pas un sujet de revue |
| les choix techniques d'implémentation | ils sortent du périmètre de ce cours et de la responsabilité du commanditaire | que la solution tienne dans ses contraintes réelles |

### 2.3 Les cas qui ressemblent à l'un et qui sont l'autre

C'est là que les revues se perdent. La règle de partage tient en une phrase : **un retour qui change ce que
l'utilisateur peut faire est une décision de périmètre ; un retour qui ne change que la façon de le montrer
est une question de conception.**

| Ce que dit le commanditaire | Ce que c'est | Ce qu'on en fait |
|---|---|---|
| « l'opérateur ne doit pas voir ce montant » | périmètre : un droit d'accès change | décision, inscrite au registre avec son motif |
| « il faudrait aussi gérer les retours » | périmètre : un besoin entre | décision, ou renvoi explicite à une décision ultérieure |
| « dans ce cas-là, on doit pouvoir corriger et c'est tracé » | périmètre : une règle de gestion | décision, avec la règle écrite |
| « ce bouton serait mieux à droite » | conception : la présentation ne change pas ce qu'on peut faire | correction, au procès-verbal |
| « pourquoi ce bouton est là ? » | ni l'un ni l'autre : une question | on répond par la ligne de traçabilité, pas par un avis |
| « je veux que ce soit plus joli » | hors sujet de la revue : c'est de l'apparence | on le dit, et on revient à la décision |
| une couleur qui signifie un état (validé, refusé, en attente) | périmètre si le sens change, conception sinon | on tranche sur le **sens**, on ne tranche pas sur la teinte |

---

## 3. « Il n'a pas compris » ou « il veut autre chose » ?

Deux natures de retour, deux traitements. Les confondre coûte cher dans les deux sens.

| Signe observable | Ce que c'est | Ce que le commanditaire fait | Ce que le sous-groupe en fait |
|---|---|---|---|
| il repose une question à laquelle une annotation répond déjà | **il n'a pas compris** : l'écran ou son annotation ne se lit pas | il le dit simplement : « je ne comprends pas ce point » | il corrige l'écran ou l'annotation — ce n'est pas le besoin qui a changé |
| sa description de ce qu'il voit ne correspond pas à l'écran | **il n'a pas compris** : la maquette ne dit pas ce qu'elle prétend dire | il décrit ce qu'il voit, sans se corriger | il corrige la maquette, et note le défaut de lisibilité |
| il nomme un autre processus, un autre rôle, une autre donnée, un « et si on ajoutait… » | **il veut autre chose** : le périmètre bouge | il formule la demande comme une décision à prendre | il l'inscrit au registre des décisions, avec son motif |
| il refuse sans dire ce qui manque | **ni l'un ni l'autre** : la décision est incomplète | il reformule le motif, ou reconnaît qu'il n'en a pas encore | il repose la question ; il n'inscrit pas un refus sans motif |

**Les deux erreurs symétriques, à éviter dans les deux camps.**

- Traiter une incompréhension comme une décision de périmètre **fait changer un écran qui était juste** — et
  le besoin s'use à chaque revue.
- Traiter une demande de périmètre comme une incompréhension **fait entrer du travail que personne n'a
  décidé** — et le dossier grossit sans que personne ne l'ait voulu.

**La question de contrôle**, quand le doute persiste : *« si je corrige la façon dont c'est montré, est-ce que
votre demande est satisfaite ? »* Si oui, c'était une incompréhension. Si non, c'est une décision de
périmètre — et elle se trace.

---

## 4. Le déroulé de la revue, et ce que le commanditaire y fait

Cinq temps, dans cet ordre. Le commanditaire les suit ; le sous-groupe les remplit au procès-verbal.

| Temps | Le sous-groupe | Le commanditaire |
|---|---|---|
| **1. Contexte** | situe le dossier, dit ce qui est présenté et ce qui ne l'est pas | écoute, et demande ce qui lui manque pour décider |
| **2. Parcours** | déroule les écrans dans l'ordre du parcours de l'utilisateur | suit le parcours, pas la maquette |
| **3. Choix et leurs raisons** | expose chaque choix structurant avec la contrainte qui l'a dicté | conteste la contrainte si elle est fausse — pas le choix s'il en découle |
| **4. Demande de décision** | demande la décision, écran par écran | **décide** : validé, validé sous réserve, ou refusé, avec son motif |
| **5. Retours** | note ce qui n'est pas encore une décision | formule ce qu'il veut voir corrigé ou ajouté |

**Le temps 4 est le seul qui produise une trace.** Les quatre autres servent à ce qu'il soit possible.

---

## 5. Ce que cette revue ne juge pas

- **Elle ne note pas.** La revue est **formative** : elle se joue pour être vécue, elle n'entre pas dans la
  note du dossier et n'est pas un critère de la grille d'évaluation. Ce qui est noté, c'est le dossier
  assemblé avant la revue.
- **Elle ne juge pas la présentation orale.** On ne mesure ni l'aisance, ni le débit, ni la qualité des
  supports : on regarde si une décision a été obtenue et tracée.
- **Elle ne juge pas la qualité graphique** des écrans, ni le nombre d'écrans présentés, ni l'outil employé.
- **Elle ne valide pas le dossier entier.** Elle valide des écrans, un par un, chacun avec son motif.

**Ce qu'elle laisse au dossier** : un registre de décisions et un procès-verbal, qui sont des pièces du
dossier de conception. On ne note ni leur rédaction, ni le fait que la revue ait eu lieu : ils
**attestent** que le dossier a rencontré son commanditaire — et c'est cette rencontre qui fait la
différence entre une maquette et une maquette validée. **Tenir la revue n'est pas un critère de la
note** ; c'est une étape du travail, et le dossier se juge sur ce qu'il contient.
