# Fiche mémo — Sécurité et accessibilité à l'écran

**Cours P2 « Conception applicative et maquettes » · à garder sous la main pendant la passe transverse A5 du
module M05, et pendant l'assemblage du dossier de conception.**

Cette fiche ne remplace pas le module : elle en isole ce qui doit rester accessible quand on annote les
écrans, c'est-à-dire quand on a les deux mains dans les maquettes. Elle porte sur deux choses — **ce qu'une
exigence transverse donne à voir sur un écran**, et **les seuils exacts contre lesquels une annotation se
vérifie**. Elle ne contient aucune réponse d'atelier : aucun écran du cas n'y est audité, aucune case de la
grille n'y est remplie.

| Sigle | Développé |
|---|---|
| DICT | Disponibilité, Intégrité, Confidentialité, Traçabilité — les quatre piliers, dans cet ordre d'acronyme |
| PSH | personne en situation de handicap |
| RGAA | Référentiel général d'amélioration de l'accessibilité |
| RGESN | Référentiel général d'écoconception de services numériques |
| RGPD | Règlement général sur la protection des données |
| WCAG | *Web Content Accessibility Guidelines* — directives pour l'accessibilité des contenus web |

---

## 1. Un seul vocabulaire : quatre questions, quatre piliers

Les quatre questions se posent devant **chaque** écran, dans cet ordre. L'acronyme **DICT**
(*Disponibilité, Intégrité, Confidentialité, Traçabilité*) les range simplement dans un autre ordre ; il
n'introduit ni cinquième pilier, ni seconde liste.

| La question, posée devant l'écran | Pilier | Ce qu'elle donne à voir sur une maquette |
|---|---|---|
| **Qui a le droit de voir cet écran et cette donnée ?** | confidentialité | un écran par rôle, des champs masqués, une mention d'accès restreint, un badge de rôle |
| **Ce que l'écran affiche est-il exact, et le geste est-il réversible ?** | intégrité | valeur avant et valeur après, confirmation avant l'irréversible, motif obligatoire |
| **Que se passe-t-il si le réseau tombe ou si la session s'interrompt ?** | disponibilité | saisie conservée, état « en attente », indicateur de session, aucune perte au retour |
| **Peut-on retrouver qui a fait quoi, quand, et ce qu'il y avait avant ?** | traçabilité | journal horodaté, auteur affiché, historique de la ligne modifiée |

**On écrit le pilier, pas une notion voisine.** « Authentification », « droits d'accès » ou « sécurité des
données » ne sont pas des piliers : ce sont des morceaux de réponse. Une annotation nomme l'un des quatre — ou
l'une des quatre exigences transverses qui ne s'y rangent pas : minimisation, masquage, accessibilité
**PSH** (*personne en situation de handicap*), sobriété (voir § 3 et § 4).

---

## 2. L'exigence se voit dans l'écran — neuf représentations

Une exigence transverse qui n'a pas d'endroit où se voir n'est pas une décision de conception. Deux d'entre
elles se rangent sous deux mots seulement — **minimiser**, **masquer** — et ce sont les deux gestes du **RGPD**
(*Règlement général sur la protection des données*) à l'écran. Les neuf représentations ci-dessous sont celles
qu'on retrouve sur à peu près toute maquette d'application de gestion ; chacune se juge sur ce qu'elle
**montre**, jamais sur ce qu'elle laisse deviner.

| Représentation | Exigence | Ce que la maquette doit montrer | Ce qui la disqualifie |
|---|---|---|---|
| **Page de connexion** | confidentialité | un écran d'entrée distinct de l'application, et l'identité sous laquelle on entre — un compte par personne, pas un compte partagé | un écran qui ne dit pas sous quel nom on travaille ; un compte commun à plusieurs personnes |
| **Données masquées** | confidentialité, masquage | la valeur remplacée par des caractères de masquage, et un geste explicite pour la révéler | une donnée personnelle en clair « parce qu'elle est interne » ; une révélation possible sans geste |
| **Indicateur de session** | disponibilité, confidentialité | en permanence : sous quel nom et sous quel rôle on travaille, et ce que l'écran montre quand la session s'interrompt | un écran qui continue d'afficher des données après une coupure, sans le dire |
| **Badge de rôle** | confidentialité | le rôle écrit en clair, à côté du nom de la personne | un rôle signalé par une couleur de bandeau, sans mot — la couleur seule ne se lit pas |
| **Modale de confirmation** | intégrité | l'action qui ne se défait pas, ce qu'elle défait, et ce qui reste possible après | une confirmation qui ne dit pas ce qui sera perdu ; une action irréversible sans confirmation |
| **Mention d'accès restreint** | confidentialité | la mention explicite qu'un contenu est réservé à un rôle, et à qui s'adresser | un écran vide sans explication, une redirection muette vers l'accueil |
| **Message d'erreur générique** | confidentialité | ce qui n'a pas marché, sans révéler l'existence d'un enregistrement, d'un compte ou d'une donnée à qui n'a pas le droit de le savoir | un message qui confirme l'existence d'une donnée, ou qui distingue deux causes dont l'une est confidentielle |
| **Journal horodaté** | traçabilité | auteur, date et heure, action, objet — et un moyen de filtrer | un journal déroulé qu'on ne peut pas filtrer ; un horodatage absent ou à la seule heure |
| **Motif conservé** | traçabilité, intégrité | un champ de motif sur toute action qui ne se défait pas, et le motif relu avec la ligne qu'il concerne | un motif libre jamais relu ; une action irréversible sans motif |

**Deux messages d'erreur, deux exigences — et ils ne se contredisent pas.** Le message **générique** protège
ce qu'il ne faut pas révéler (existence d'un enregistrement, cause exacte d'un refus) ; le message d'erreur
**nommant le champ** aide la personne qui vient de se tromper dans une saisie (§ 3, cinquième contrôle). Le
premier est muet sur le contenu des données, le second est précis sur le champ que la personne a rempli : on
écrit les deux, et on ne les confond pas.

Un même écran porte souvent plusieurs de ces représentations. Ce qui compte, c'est que chacune soit
**identifiable** sur la maquette et **annotée** avec le critère qu'elle vise.

---

## 3. Accessibilité : cinq contrôles, et leurs seuils exacts

Cinq points, pas un programme. Chacun porte son seuil et son numéro de critère ; une annotation qui ne les
nomme pas n'en est pas une. Trois référentiels sont cités dans cette fiche, et ce sont les seuls : les
**WCAG** (*Web Content Accessibility Guidelines*) 2.2, le **RGAA** (*Référentiel général d'amélioration de
l'accessibilité*) 4.1.2 et le **RGESN** (*Référentiel général d'écoconception de services numériques*) 2024.
Le contexte du cas décide de l'exigence réelle : la responsable de la cave porte des verres progressifs et
travaille sous un éclairage faible — ce n'est pas un détail de confort.

| Contrôle | Seuil exact, et d'où il vient | Ce qui se vérifie sur la maquette |
|---|---|---|
| **1. Contraste** | texte courant : **au moins 4,5:1** ; grand texte : **au moins 3:1** — WCAG 2.2, critère 1.4.3, niveau AA ; RGAA 4.1.2, critère 3.2. Composants d'interface et éléments graphiques porteurs d'information : **au moins 3:1** — RGAA 4.1.2, critère 3.3 ; WCAG 2.2, critère 1.4.11, niveau AA | les deux couleurs réellement posées l'une sur l'autre, mesurées à l'outil : texte sur fond, bordure de champ sur fond contigu, icône d'état, indicateur de sélection, indicateur de focus |
| **2. Navigation au clavier et ordre de focus** | parcours complet au clavier, sans souris — WCAG 2.2, critère 2.1.1, niveau A ; ordre de tabulation cohérent — WCAG 2.2, critère 2.4.3, niveau A ; RGAA 4.1.2, critère 12.8 ; prise de focus visible — WCAG 2.2, critère 2.4.7, niveau AA ; RGAA 4.1.2, critère 10.7 ; focus non masqué par un bandeau ou une modale — WCAG 2.2, critère 2.4.11, niveau AA | l'ordre dans lequel on traverse l'écran, ce qui reçoit le focus dans une modale, et où le focus revient à sa fermeture |
| **3. Libellés visibles et persistants** | chaque champ porte une étiquette — WCAG 2.2, critère 3.3.2, niveau A ; RGAA 4.1.2, critère 11.1 | le libellé reste affiché **après** la saisie : une invite qui s'efface à la première frappe n'est pas un libellé |
| **4. Information jamais portée par la couleur seule** | WCAG 2.2, critère 1.4.1, niveau A ; RGAA 4.1.2, critère 3.1 | un statut, une alerte ou un champ en erreur porte aussi son libellé ou son symbole — pas seulement sa couleur |
| **5. Messages d'erreur nommant le champ** | le message identifie nommément le champ fautif — WCAG 2.2, critère 3.3.1, niveau A ; RGAA 4.1.2, critère 11.10 ; il suggère la correction — WCAG 2.2, critère 3.3.3, niveau AA ; RGAA 4.1.2, critère 11.11 | le message dit **quel** champ et **quoi écrire**, sans faire reprendre tout le formulaire |

### 3.1 Deux précisions qui décident d'une mesure

**Les deux référentiels disent la même chose dans deux unités.** WCAG exprime la taille en points : grand
texte à partir de **18 points**, ou de **14 points en gras**. RGAA l'exprime en pixels restitués : seuil de
4,5:1 en dessous de **24 px** (ou de **18,5 px en gras**), seuil de 3:1 à partir de **24 px** (ou de
**18,5 px en gras**). Une maquette doit donc porter la **taille du texte** pour que le critère soit mesurable :
sans elle, on ne sait pas lequel des deux seuils s'applique.

**Aucun arrondi.** Les rapports de contraste sont des valeurs seuils : WCAG le dit explicitement pour 4,5:1
comme pour 3:1 — **4,499:1 n'atteint pas 4,5:1**, et **2,999:1 n'atteint pas 3:1**. Un contraste « presque
bon » est un contraste non conforme, et il s'écrit comme tel dans le dossier.

---

## 4. Sobriété : trois décisions, pas un discours

La sobriété se décide à l'écran. Trois endroits, et un même réflexe : ce qui ne sert aucune décision se
retire.

**Ce que l'écran charge sans l'afficher.** Une image décorative, une capture d'écran là où du texte suffirait,
un visuel lourd en en-tête : chacun coûte à l'affichage et n'aide aucune décision. Le cas rend ce coût
concret — l'accès se fait par une ligne à **8 Mbit/s descendant / 0,8 Mbit/s montant**, avec **1 à 3 coupures
par mois, de 10 minutes à 2 heures** (`00` § 3.5) : ce qui est lourd se paie à chaque ouverture, et se paie
plus cher quand le débit est faible.

**Les images décoratives.** Une image qui ne sert aucun geste se retire — et elle se retire **aussi** parce
qu'elle coûte. Si elle reste, c'est pour une raison qui se dit : un repère métier que les utilisateurs
reconnaissent, une continuité avec l'écran qu'ils quittent. Cette raison s'écrit, et son coût est assumé.

**La sobriété graphique est une double décision.** À chaque élément visuel, deux questions, et les deux
comptent : **à quoi cela sert-il à celui qui décide ?** (usage) et **que coûte-t-il à charger, à afficher, à
imprimer ?** (impact). Une décision de sobriété qui ne tient que d'un côté ne se défend pas : retirer un
élément utile n'est pas de la sobriété, c'est de l'appauvrissement ; garder un décor inutile n'en est pas
davantage.

Le cadre de référence de ce chapitre est le **RGESN 2024** (version 2, mise à jour du 28 mai 2024). Une
décision de sobriété se cite avec **le numéro et l'intitulé du critère du référentiel**, tels qu'il les écrit —
les critères qui concernent l'écran se lisent dans ses groupes *UX/UI*, *Contenus* et *Frontend*. Cette fiche
ne les paraphrase pas : elle renvoie au référentiel, qui seul fait foi.

---

## 5. Ce que cette fiche ne dit pas

- **rien sur la sécurité qui ne se voie pas à l'écran** : ni chiffrement, ni gestion des identités, ni règle de
  composition des mots de passe — ce sont des sujets d'infrastructure et de politique, pas de maquette ;
- **aucun cours d'accessibilité** : cinq contrôles, leurs seuils, et rien de plus ; ni méthode d'audit complet,
  ni catalogue de techniques, ni outil prescrit — la mesure se fait avec l'outil du poste ;
- **aucun design system** : ni palette, ni typographie, ni composant, ni charte ; cette fiche ne fixe que ce
  qui se mesure ;
- **aucune réponse d'atelier** : aucun écran n'est audité ici, et la grille A5 se remplit de vos écrans, pas
  des nôtres ;
- **aucun seuil inventé** : ceux qui figurent ici sont ceux des référentiels cités au § 6, et il n'y en a pas
  d'autre dans ce cours. Un seuil dont vous n'êtes pas sûr ne s'approxime pas : il se vérifie avant d'être
  écrit.

---

## 6. Sources

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*, Recommendation du 12 décembre 2024 —
  <https://www.w3.org/TR/WCAG22/> — seuils de contraste (1.4.3, 1.4.11), couleur (1.4.1), clavier et focus
  (2.1.1, 2.4.3, 2.4.7, 2.4.11), étiquettes et erreurs (3.3.1, 3.3.2, 3.3.3).
- *RGAA 4.1.2* — <https://accessibilite.numerique.gouv.fr/> — critères 3.1, 3.2, 3.3, 10.7, 11.1, 11.10,
  11.11, 11.12 et 12.8. La version 4.1.2 est celle en vigueur ; une version 5 est annoncée pour la fin de
  l'année 2026.
- *Référentiel général d'écoconception de services numériques (RGESN) 2024* — version 2, mise à jour du
  28 mai 2024 — <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/> —
  critères de sobriété citables à l'écran.

Les données chiffrées citées dans cette fiche viennent du dossier du cas, pièce `00-donnees-de-reference.md`,
au § indiqué. Le dossier DIGICHEESE est fictif.
