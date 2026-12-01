# Fiche mémo — Architecture applicative en une page

**Cours P2 « Conception applicative et maquettes » · lecture en trois minutes · à garder sous la main
pendant l'atelier A2 (1 heure 15) et pendant la constitution du dossier de conception.**

Cette fiche ne remplace pas le module : elle en isole ce qui doit rester accessible quand on a les mains
dans le schéma. Elle porte sur une seule chose — **ce qu'une architecture applicative décide, à quel niveau
on la dessine, et ce qu'elle impose ensuite aux écrans**. Elle ne contient aucune réponse d'atelier : ni
composant, ni ressource, ni choix propre au cas.

| Sigle | Développé |
|---|---|
| API | *Application Programming Interface*, interface de programmation applicative : ce par quoi un logiciel en appelle un autre |
| C4 | *Context, Containers, Components, Code* — les quatre niveaux d'abstraction d'un modèle d'architecture |
| HTTP | *HyperText Transfer Protocol*, protocole de transfert hypertexte : le vocabulaire des échanges entre une interface et un service |
| REST | *Representational State Transfer*, style d'architecture d'interface fondé sur des ressources et des verbes standard |

---

## 1. Les trois couches, et ce que chacune décide

| Couche | Ce qu'elle décide | Ce qu'elle ne décide pas |
|---|---|---|
| **Présentation** | ce que l'utilisateur voit, ce qu'il peut déclencher, et comment l'état lui est rendu : chargement, vide, erreur, refus | aucune règle métier : elle ne dit pas si une commande est acceptable, elle relaie la réponse |
| **Domaine** | les règles qui tiennent même sans écran : ce qui est permis, ce qui est calculé, ce qui est refusé, et dans quel ordre | ni la forme des écrans, ni la façon dont les données sont rangées |
| **Accès aux données** | comment on lit et écrit ce qui est conservé, et ce que le reste du code a le droit de lui demander | aucune décision métier : il transporte et il traduit, il ne tranche pas |

**Le test qui fait la différence, en une question** : *si demain un second écran doit appliquer la même
règle, où ira-t-on la chercher ?* Si la réponse est « dans le premier écran », la règle est au mauvais
endroit — et c'est exactement l'état de l'application en place, où la règle et le formulaire ne font qu'un.
Ce découpage n'est donc pas une préférence de développeur : il répond à un défaut nommé du cas.

*Source : Martin Fowler, « Presentation Domain Data Layering » (26 août 2015).*

---

## 2. Les niveaux du modèle C4, et l'arrêt au niveau composant

| Niveau | Ce qu'il montre | Ce qu'on y décide | Attendu ici |
|---|---|---|---|
| **Contexte** | le système et ce qui parle avec lui : qui l'utilise, ce qu'il appelle au-dehors | la frontière du périmètre | le bandeau du canevas |
| **Conteneurs** | les applications, les services et les bases qui composent le système, et comment ils se parlent | le découpage en unités distinctes et l'interface entre elles | oui |
| **Composants** | les unités à l'intérieur d'un conteneur, leur responsabilité et leurs dépendances | le découpage qui rend chaque règle métier assignable à quelqu'un | **oui — c'est le niveau du livrable** |
| **Code** | les classes, les fonctions, les fichiers | l'implémentation | non : cela s'écrit quand le code existe |

**On s'arrête au composant, et on s'y arrête volontairement.** Le niveau code n'est pas un livrable de
conception : il vieillit au premier commit, et il ne se discute pas avec un commanditaire. **Une page
lisible, pas quatre** : produire les quatre diagrammes ne montre pas davantage, cela montre quatre fois la
même chose à quatre distances.

*Source : le modèle C4 — https://c4model.com*

---

## 3. Ressources, verbes, et le niveau de maturité à viser

**Une API** (*Application Programming Interface*, interface de programmation applicative) dite **REST**
(*Representational State Transfer*) nomme des ressources et les fait agir par les verbes du protocole
**HTTP** (*HyperText Transfer Protocol*, protocole de transfert hypertexte). Deux règles suffisent à la
lire : **une ressource est un nom** — ce que le service rend, désigné par un mot stable ; **un verbe dit ce
qu'on demande à cette ressource**, pas ce qu'elle est. Un écran n'est jamais une ressource ; un calcul isolé
non plus.

| Niveau | Ce que fait l'API | Ce que cela apporte dans ce cas |
|---|---|---|
| **0** | une seule adresse, un seul verbe, tout passe dans le corps de la demande | rien : on réinvente un protocole par-dessus le protocole |
| **1** | une adresse par ressource | les ressources sont nommées — c'est le minimum pour pouvoir en discuter |
| **2** | les verbes du protocole disent ce qu'on fait de la ressource, et le statut de la réponse dit ce qui s'est passé | **le niveau utile ici** : un écran peut distinguer un refus, une absence et une panne, et ce qui s'est passé se lit dans les journaux |
| **3** | la réponse porte les liens des actions suivantes | le service déciderait du parcours à la place des écrans, et il faudrait maintenir ce contrat à chaque évolution d'écran |

**Pourquoi le niveau 2 suffit.** L'interface est écrite par la même équipe que le service, pour un usage
interne, par un nombre d'utilisateurs petit et connu : **3 comptes pour 10 personnes** dans la cible
(`00` § 1.2). Personne n'a besoin de découvrir l'API en la parcourant : le niveau 3 coûterait un contrat à
tenir à jour sans rien apporter à cette entreprise. Ce n'est pas une limite technique, c'est un arbitrage de
périmètre — et il se défend comme les autres.

*Source : Martin Fowler, « Richardson Maturity Model » (18 mars 2010).*

---

## 4. Ce que l'architecture impose à la maquette

Une maquette qui ne montre pas ces cinq choses promet un écran que le service ne pourra pas servir. Ce
tableau est le pont entre l'architecture et les écrans : il se relit avant de dessiner, pas après.

| Ce que l'architecture impose | Ce que l'écran doit alors montrer | Ce qui doit se voir dans la maquette |
|---|---|---|
| **Des états de chargement et d'erreur** — toute lecture passe par un appel qui peut être lent, ou échouer | que l'écran attend, et ce qui s'est passé quand il n'a rien pu obtenir | une zone en attente distincte d'une zone vide ; un message qui nomme l'action et propose de réessayer — jamais un écran blanc sans explication |
| **La pagination des listes longues** — une liste ne se charge pas en entier : **180 clients actifs** (`00` § 2.2), **≈ 250 lignes saisies par jour** (`00` § 2.2), **≈ 123 000 commandes historisées** (`00` § 3.3) | comment on parcourt, où l'on est, et ce qui distingue « aucun résultat » de « pas encore chargé » | un moyen de parcourir et un repère de position ; un état « aucun résultat » écrit comme tel |
| **L'autorisation est vérifiée côté service**, jamais seulement cachée à l'écran — un utilisateur légitime peut demander légitimement ce qu'il n'a pas le droit d'obtenir | sous quel rôle on travaille, que l'écran ne protège rien par lui-même, et que l'accès est refusé — à quoi, et à qui s'adresser | un indicateur de rôle visible ; une action non autorisée reste refusée même si le bouton est atteignable, et le refus se dit par un message explicite et une porte de sortie — jamais une redirection muette vers l'accueil ni une page d'erreur technique ; l'existant, avec **un seul compte partagé** (`00` § 3.1), ne permet aujourd'hui aucune distinction |
| **Un coût de transport** — ce que l'écran envoie compte autant que ce qu'il affiche : l'accès est un ADSL à **0,8 Mbit/s montant** (`00` § 3.5) | ce que l'écran demande au service, et sous quelle forme il le renvoie | ne pas faire transiter une liste entière pour en afficher dix ; un formulaire qui n'envoie que ce qu'il a changé |
| **Un masquage décidé en amont** — les coordonnées bancaires du client s'affichent masquées par défaut et ne se dévoilent qu'à la demande, avec une trace (`00` § 7 ; catalogue `07`) | que l'écran ne peut pas promettre ce que le service ne sait pas distinguer | un affichage masqué par défaut ; un dévoilement explicite ; la preuve que le dévoilement laisse une trace |

**La règle qui tient les cinq ensemble** : ce qui n'existe pas pour un rôle ne s'affiche pas ; ce qui est
désactivé est **explicitement** grisé et annoté, jamais simplement absent — l'absence et l'interdiction ne se
lisent pas pareil.

---

## 5. Ce que cette fiche ne dit pas

- **rien sur l'infrastructure** : matériel, réseau, stockage restent hors du cours ; ce que l'environnement
  impose entre comme contrainte du besoin, jamais comme sujet ;
- **aucune comparaison d'architectures** : on justifie une cible, on ne départage pas deux candidates ;
- **aucun code** : pas d'adresse d'interface, pas de requête, pas de fichier de configuration ;
- **aucun choix d'hébergeur, de langage ou de base** : la cible annoncée est citée, pas prescrite ;
- **aucun catalogue de patrons** : un patron ne vaut que par le problème nommé auquel il répond ;
- **aucune réponse d'atelier** : les composants, les ressources et les choix du cas sont à produire, pas à
  recopier.

---

## 6. Sources

- Martin Fowler, *Presentation Domain Data Layering* (26 août 2015) —
  https://martinfowler.com/bliki/PresentationDomainDataLayering.html
- *C4 model* — https://c4model.com
- Martin Fowler, *Richardson Maturity Model* (18 mars 2010) —
  https://martinfowler.com/articles/richardsonMaturityModel.html

Les données chiffrées citées dans cette fiche proviennent du dossier du cas, pièce
`00-donnees-de-reference.md`, aux § indiqués.
