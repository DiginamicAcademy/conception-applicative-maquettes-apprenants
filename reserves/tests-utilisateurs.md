# Le test d'utilisabilité, et ce qui le distingue d'une validation

**Cours P2 « Conception applicative et maquettes » · Lecture hors séance**

**Ce contenu n'est pas travaillé en formation et ne fait l'objet d'aucune question d'évaluation.**
Il est distribué pour la lecture personnelle. Il décrit une pratique et la situe par rapport à l'acte
de validation que le cours, lui, fait vivre en séance.

---

## 1. Ce que le test d'utilisabilité est

On confie à une personne représentative des usagers une **tâche précise** à accomplir sur une
maquette ou un écran — « trouvez le bon de livraison de la commande d'hier et modifiez son
conditionnement » — et on observe ce qui se passe, sans l'aider.

Ce qu'on observe n'est pas une opinion : c'est un **chemin**. Où la personne commence, ce qu'elle
regarde, ce qu'elle clique, où elle hésite, ce qu'elle croit comprendre, quand elle déclare avoir
fini — et si c'est juste.

Trois distinctions utiles : avec un **entretien**, qui recueille ce que les gens disent de leur
travail quand le test observe ce qu'ils font ; avec une **démonstration**, qui montre le chemin prévu
quand le test découvre celui que les gens prennent ; avec une **revue de validation**, qui décide au
lieu d'observer (§ 6).

## 2. Penser à voix haute

La technique consiste à demander à la personne de dire ce qu'elle cherche, ce qu'elle comprend et ce
qui la surprend, pendant qu'elle accomplit la tâche. Elle donne accès à ce que l'écran fait
comprendre, et non seulement à ce que la personne finit par faire.

**La consigne**, formulée avant de commencer, sans exemple : « dites à voix haute ce que vous
cherchez, ce que vous comprenez, et ce qui vous surprend. Je ne vous aiderai pas : si vous ne trouvez
pas, dites-le, c'est une information. »

**Ce qu'elle donne** : l'écart entre l'intention du concepteur et la lecture de la personne — un titre
lu comme une action, une icône comprise à l'envers, un bouton pris pour un libellé. **Ce qu'elle
coûte** : parler fatigue et ralentit (certaines gênes disparaissent parce qu'elles sont verbalisées),
la rationalisation après coup, la politesse qui tait une difficulté pour ne pas froisser l'auteur de
l'écran, le silence qui n'est pas de l'aisance.

Deux variantes compensent partiellement : faire décrire le parcours **après** la tâche, et relancer
par des questions neutres — « qu'avez-vous vu à cet endroit ? ». « Aimez-vous cet écran ? » ne produit
rien d'exploitable ; « qu'attendiez-vous en cliquant ici ? » produit une observation.

## 3. La grille de sévérité

Un test rend une liste de difficultés, pas un verdict. Pour décider quoi corriger, on les ordonne
selon trois dimensions : **la fréquence** (combien de participants ont buté sur ce point), **l'impact**
(la tâche échoue, ou elle aboutit avec du temps perdu, ou avec un simple agacement), **la persistance**
(la personne se rattrape seule et vite, ou reste bloquée jusqu'à ce qu'on intervienne).

| Palier | Ce qu'il désigne | Ce qu'il déclenche |
|---|---|---|
| **Bloquant** | la tâche ne peut pas être accomplie, ou elle l'est de travers sans que la personne s'en aperçoive | correction avant toute autre chose |
| **Majeur** | la tâche aboutit, au prix d'un détour, d'une aide ou d'un long tâtonnement | correction dans le même cycle |
| **Mineur** | la personne perd du temps ou manifeste une gêne, sans conséquence sur le résultat | correction si le coût est faible, sinon consignation |
| **Cosmétique** | rien n'empêche ni ne retarde ; c'est une impression | consignation, sans engagement |

Une grille de sévérité sert à **ordonner des corrections**, jamais à noter des personnes. Chaque ligne
du relevé porte quatre éléments : l'écran, l'étape de la tâche, la citation de la personne, le palier.
Sans la citation, le palier est une impression du concepteur.

## 4. Combien de participants

La réponse d'usage est plus modeste que l'intuition : **les premières personnes révèlent l'essentiel
des problèmes**, les suivantes redisent surtout ce qui est connu. D'où deux principes plutôt qu'un
chiffre : **plusieurs tournées courtes valent mieux qu'une grande** (on observe, on corrige, on
réobserve) ; et **ce qui compte est la représentativité par la tâche**, pas par le profil — une
personne qui tient réellement le rôle concerné vaut mieux qu'un panel varié qui ne fait jamais ce
travail.

Le repère souvent cité de « cinq participants par tournée » n'est pas vérifié dans la passe de
références du cours : il est mentionné comme repère de pratique, à contrôler avant citation.

## 5. Ce qu'on fait du résultat

Regrouper les observations par écran et par étape de la tâche, pour voir les récurrences ; classer par
sévérité, avec la citation qui justifie le palier ; corriger les bloquants d'abord, puis les majeurs ;
réobserver sur une tournée courte, limitée aux points corrigés ; garder la trace — une fiche par
problème, avec l'écran, la citation et la décision prise.

Ce qu'on ne fait pas : calculer une moyenne de satisfaction ; traiter une demande d'ajout de
fonctionnalité comme un problème d'utilisabilité — ce sont deux objets différents, et le second
appartient au périmètre ; débattre d'un problème qu'on pourrait corriger ou requalifier en une heure.

## 6. La revue de validation n'est pas un test

C'est la distinction que le cours fait vivre, et elle vaut d'être posée nettement.

| | Test d'utilisabilité | Revue de validation |
|---|---|---|
| **Qui participe** | des personnes représentatives des usagers | le commanditaire, ou son représentant |
| **Ce qu'on demande** | accomplir une tâche | décider |
| **Ce qu'on obtient** | un chemin, des hésitations, des incompréhensions | une décision écran par écran, avec son motif |
| **Forme du résultat** | un relevé de problèmes classés | un registre de décisions et un procès-verbal |
| **Ce que cela engage** | la qualité d'usage : on corrige | le périmètre : on accepte, on conditionne ou on refuse |
| **Statut de la parole** | l'usager décrit son usage ; il ne décide pas | le commanditaire décide ; il n'est pas un usager représentatif |

Une revue de validation est un **acte de décision**, pas une mesure. Elle se conclut par l'une de trois
issues — validé, validé sous réserve, refusé — avec son motif et le nom de qui décide ; une réserve
qui ne nomme pas le point qui la lève est un refus qu'on n'a pas écrit.

Les deux moments ne se substituent pas : une maquette peut être utilisable et refusée parce qu'elle
sort du périmètre, ou acceptée et peu utilisable parce que le commanditaire n'a pas regardé ce
point-là. Deux questions différentes — « cet écran fonctionne-t-il pour celui qui l'utilise ? » et
« cette conception est-elle acceptée par celui qui la paie ? » — qu'un dossier ne confond pas.

## 7. Ce que le cours en retient, et ce qu'il n'en fait pas

Le cours ne pratique pas de test d'utilisabilité : pas d'usagers réels disponibles en distanciel,
temps borné, et la compétence visée porte sur les maquettes représentatives et leur validation, pas
sur l'évaluation ergonomique. Ce qui en est conservé est la discipline d'observation : nommer un
problème par son **écran** et par son **étape**, le distinguer de ce qui gêne sans bloquer, citer ce
qui a été vu plutôt qu'affirmer un ressenti. C'est ce que demande la revue jouée en fin de cours
quand elle exige, pour chaque décision, un motif et une trace.

## 8. Repères à vérifier

- **Le nombre de participants par tournée** (repère de « cinq ») et **l'origine de l'échelle de
  sévérité** en quatre paliers : ni l'un ni l'autre n'est vérifié dans la passe de références du
  cours. À contrôler avant toute citation en formation.

## 9. Référence employée

Jakob Nielsen, *10 Usability Heuristics for User Interface Design* (1994, relu 2024) —
https://www.nngroup.com/articles/ten-usability-heuristics/ — référence vérifiée à l'ouverture : elle
fonde la distinction entre l'**inspection** d'une interface par des critères (évaluation heuristique,
sans participant) et l'**observation** de personnes en tâche, qui est l'objet de cette fiche.
