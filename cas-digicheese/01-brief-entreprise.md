# DIGICHEESE — brief d'entreprise

**Cas fictif.** Toute ressemblance avec une entreprise existante serait fortuite ; les personnes
nommées sont inventées.

**Pièce 3/6 du socle du cas.** Les chiffres cités ici viennent tous de
`00-donnees-de-reference.md` (renvoi en fin de paragraphe quand il y en a un). Index : `README.md`.

*Document destiné aux apprenants. Il décrit l'entreprise du point de vue de son dirigeant : ce
qu'elle fait, avec quoi, et ce qui ne va plus.*

---

## 1. L'activité

DigiCheese est une **fromagerie artisanale** installée en Aveyron. L'entreprise n'élève pas : elle
**achète** des fromages fermiers à onze producteurs — chèvres, brebis, vaches —, les **affine**
quelques semaines en cave, les **reconditionne** (découpe, emballage, mise en colis) et les
**vend à des professionnels** : épiceries fines, restaurants, revendeurs de marché, quelques
collectivités.

Trois façons de livrer, et c'est structurant pour toute l'organisation :

- **la tournée** — deux départs par jour, un livreur, trois secteurs. Les fromages partent en
  caisses bois, que les clients rendent ;
- **l'expédition** — le transporteur frigorifique passe à 15h30. Les fromages partent en colis
  isothermes de 4 ou 8 kg ;
- **le retrait au quai** — quelques clients viennent chercher leur commande en fin de matinée.

L'activité est **très saisonnière** : la seconde quinzaine de décembre représente à elle seule
près d'un dixième de l'année ; août est creux ; Pâques remonte. L'entreprise ferme trois semaines
en août. (Voir `00` § 2.1.)

Il n'y a **pas de vente au particulier** : aucun consommateur final, aucune boutique. DigiCheese
vend à des professionnels qui revendent.

## 2. L'organisation

Neuf salariés et le gérant, sur un seul site : atelier, cave d'affinage et quai dans le même
bâtiment.

- **Jean-Paul Séguy**, le gérant, a repris l'affaire familiale en 2013. Il est le donneur d'ordre
  du projet. Il ne saisit rien lui-même : il demande, il arbitre, il conteste les chiffres.
- **Sylvie Marot** tient le bureau : commandes, factures, relances, comptes. Elle est la seule à
  vraiment connaître l'application actuelle, et la seule à s'en servir toute la journée.
- **Karim Belhadj** commande l'atelier : préparation, colisage, chargement, relation avec le
  transporteur.
- **Nadège Fabre** tient la cave : réception des producteurs, affinage, stocks, réassort.
- **Élodie Ranc** s'occupe du développement commercial, à 80 % : argumentaires, salons,
  communication. Elle pousse pour une présence en ligne.
- Les autres — deux affineurs, un livreur, un préparateur-vendeur, une apprentie — **ne touchent
  pas l'application**. Ils travaillent sur papier, et c'est justement le problème.

Le rôle de **DSI** n'existe pas en interne : il est tenu par un cabinet informatique de deux
personnes, basé à dix kilomètres, qui a installé l'application en 2014 et la maintient depuis. Ce
cabinet sera le maître d'œuvre de la refonte.

## 3. Le parc de matériel

Quatre postes fixes (bureau, atelier, cave, quai), dont deux machines de 2016 avec 4 Go de
mémoire. Un portable pour le gérant. Deux imprimantes : une A4 au bureau, une à étiquettes à
l'atelier. Un lecteur de codes-barres acheté en 2021 et jamais sorti de sa boîte.

Le réseau est le point faible : **ADSL, 8 Mbit/s descendant et 0,8 montant**, pas de fibre avant
longtemps, un seul point d'accès Wi-Fi, et **une à trois coupures par mois**, de dix minutes à deux
heures. Un disque externe assure la sauvegarde — le vendredi à 17h00, quand on y pense. Sur le
même site. Une seule copie. (Voir `00` § 3.4 à § 3.6.)

## 4. L'application en place, et pourquoi elle ne tient plus

L'outil de gestion est une **base Microsoft Access avec des formulaires en VBA**, installée en
2014, jamais réécrite depuis. Elle gère les clients, le catalogue, les commandes, les
conditionnements et les factures. Elle pèse **50 à 60 Mo** et porte onze ans d'historique.

Elle n'a pas été pensée pour l'entreprise d'aujourd'hui, et cela se voit de quatre façons :

1. **Elle ne tourne que sur un seul poste.** Les autres ne peuvent pas saisir : ils écrivent sur
   du papier, et quelqu'un ressaisit. Tout ce que fait l'atelier entre 6h30 et 15h00 n'existe
   informatiquement qu'une fois recopié, souvent le lendemain.
2. **Elle plante.** Trois à cinq incidents par mois : plantage à l'impression, verrouillage du
   fichier, lenteur dès qu'une liste dépasse quelques dizaines de milliers de lignes.
3. **Elle ne sait pas grand-chose.** Pas de stock, pas de lots, pas de mouvements, pas de statut de
   livraison, aucune trace de qui a modifié quoi. Le stock vit sur un cahier dans la cave et un
   tableau blanc.
4. **Elle ne se sécurise pas.** Un seul compte pour tout le monde, un mot de passe noté dans le
   tiroir du bureau, aucune distinction de droits réelle, une sauvegarde sur site et jamais
   testée.

Elle n'est pas cassée au point qu'on arrête de travailler : c'est précisément ce qui la rend
difficile à remplacer. Les opérateurs connaissent leurs écrans par cœur, et plusieurs « procédures »
de l'entreprise sont en réalité des contournements de ses défauts.

## 5. Le déclencheur

**Le 23 décembre 2025**, en pleine journée de pointe, l'application s'est figée à 9h10. Redémarrage,
réparation du fichier, deux heures d'arrêt. La sauvegarde disponible datait du vendredi précédent :
**six jours de commandes et de factures** ont dû être reconstitués à partir des bons papier. Deux
tournées ont été préparées sur des listes fausses ; un client a reçu 40 tomes au lieu de 4 et un
autre n'a jamais été livré. Le gérant a passé la journée au téléphone.

Le chiffrage est vite fait : une journée d'indisponibilité coûte environ **900 € de chiffre
d'affaires** non facturé et deux heures de saisie de retard ; le cabinet est déjà intervenu
**14 fois en 2025** pour 3 100 €. En février 2026, le gérant a tranché : on refait l'outil, avec une
enveloppe de **25 000 € TTC** reprise des données comprise, et une livraison visée neuf mois plus
tard.

## 6. Ce que le gérant veut — et ce qu'il ne veut pas

**Il veut :**

- que « ça ne s'arrête plus », et qu'on ne perde plus une commande ;
- que Karim et Nadège puissent travailler **en même temps** que Sylvie, chacun sur son poste ;
- pouvoir dire, quand un client conteste, **qui a modifié quoi et quand** ;
- savoir ce qu'il reste en cave **sans descendre** ;
- **retrouver ses écrans** : « mes gars ne sont pas informaticiens, ils connaissent leurs cases par
  cœur, on ne va pas tout leur changer ». Interface sobre, mêmes mots, mêmes enchaînements.

**Il ne veut pas :**

- d'un site de vente en ligne — « mes clients commandent par téléphone, c'est aussi comme ça qu'on
  tient la relation » ;
- d'une application sur téléphone pour les opérateurs — « ils ont les mains dans le fromage » ;
- d'une planification d'affinage automatisée — il la garde dans sa tête et il y tient ;
- d'un abonnement qui ne s'arrête jamais — « je préfère payer une fois » ;
- qu'on touche à ses fournisseurs d'emballage ni à ses tournées.

Ces refus sont des informations de cadrage autant que ses demandes : ils disent où s'arrête le
périmètre. À charge de les discuter, pas de les prendre pour des exigences.

## 7. Le vocabulaire de la maison

Les mots ci-dessous sont ceux que l'entreprise emploie réellement. Ils ne recouvrent pas toujours
ce qu'un informaticien mettrait derrière.

| Mot | Ce que ça veut dire ici |
|---|---|
| **Commande** | une demande d'un client, sur un canal donné (tournée, expédition, retrait), avec une date de livraison souhaitée. Une commande porte plusieurs lignes. |
| **Ligne de commande** | un objet, une quantité, et le conditionnement dans lequel il partira. C'est la ligne qui porte l'essentiel du volume — une commande en compte cinq ou six en moyenne. |
| **Objet** | un fromage du catalogue, tel qu'il se vend : un code, un libellé, une famille, un poids unitaire, un prix au kilo. Une tome, un comté 18 mois, un crottin sont des objets. |
| **Conditionnement** | l'emballage dans lequel un objet peut partir : isotherme 4 kg, isotherme 8 kg, caisse bois 15 kg, carton, palette… Il en existe quatorze. Un objet n'est pas compatible avec n'importe lequel : c'est le lien entre les deux qui dit ce qui est possible. *Un conditionnement ne sort du référentiel que s'il n'est rattaché à aucune ligne de commande* — c'est la règle appliquée depuis la reprise des données de 2019, et elle n'a jamais été écrite ailleurs que dans la tête de ceux qui l'appliquent. |
| **Colis** | ce qui part chez le transporteur : un emballage fermé, étiqueté, avec ses pains de glace. Un colis ne dépasse pas 8 kg. |
| **Colisage** | l'opération qui consiste à décider **combien de colis, et de quel type**, pour une commande donnée — sachant qu'une tome ne se coupe pas pour remplir un carton. C'est aujourd'hui fait de tête, à l'atelier, à 6h30. |
| **Dépôt** | l'endroit où le fromage est physiquement rangé : la cave pour l'affinage, la chambre froide pour l'expédition. On dit « c'est au dépôt » pour dire « c'est en stock ». |
| **Tournée** | le circuit du livreur, avec son ordre de passage et ses clients. Deux par jour. |
| **Retour** | un colis ou une caisse qui revient (client absent, refus, erreur). Deux à quatre par semaine, jamais saisis nulle part. |

### Les tables de l'application actuelle

Le cabinet a listé au gérant les tables de la base existante. Cette liste est reprise telle
quelle ; **les noms sont ceux d'Access et personne ne se souvient plus de ce que certaines
abréviations voulaient dire**.

`Client` · `Objet` · `Entcde` · `Dltcode` · `Conditionnement` · `Rel_cond`

Six tables. C'est tout ce que l'application sait modéliser — et c'est le point de départ obligé de
la refonte : on ne réinvente pas un modèle métier qui a onze ans de données derrière lui, on le
comprend d'abord.
