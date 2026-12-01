# DIGICHEESE — données de référence

**Cas fictif.** Entreprise, personnes, chiffres et incidents sont inventés pour les besoins
pédagogiques de deux cours de la série Gestion de projet (P1 « Processus métier côté métier »,
P2 « Conception applicative et maquettes »). Aucune personne réelle, aucun client réel.

**Pièce 2/6 du socle du cas.** Index et statut des pièces : `README.md`.

---

## Règle d'emploi — à lire avant de citer un chiffre

**Ce fichier est le seul endroit où vivent les chiffres du cas.** Les autres pièces du dossier
(`01` à `04`) les **citent à l'identique** ou **renvoient au §** ; aucune n'en invente un.
En cas d'écart entre deux pièces, c'est celle-ci qui fait foi, et l'écart se corrige ailleurs.

Trois marquages, et rien d'autre :

| Marquage | Sens |
|---|---|
| `[fait établi]` | imposé par le corpus du Dossier Professionnel (RNCP 40573). Non modifiable sans contredire le DP. |
| `[hypothèse de cas]` | inventé pour rendre le cas jouable. **Ajustable librement** — c'est ici, et seulement ici, qu'on l'ajuste. |
| `[arbitrage rendu]` | valeur autrefois contestée dans le dossier, **tranchée par le commanditaire** ; la décision et sa date sont notées ici, et les pièces s'y conforment. |

Une même ligne peut porter **deux** marquages à la fois : le marquage est alors **composite**, et la
parenthèse qui l'accompagne dit ce qui relève de quoi — `[fait établi]` (l'existant) / `[hypothèse de
cas]` (la date) pour une ligne qui se découpe, ou `[fait établi]` + `[hypothèse de cas]` pour une ligne
dont les deux natures ne se séparent pas. Rien d'autre n'est admis.

---

## 1. L'entreprise

### 1.1 Identité

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Activité | fromagerie artisanale : achat de fromages fermiers, affinage léger, reconditionnement, vente aux professionnels | `[fait établi]` | cadrer le périmètre métier et le vocabulaire (commande, colis, colisage) |
| Forme | SAS, 20 000 € de capital | `[hypothèse de cas]` | situer la taille de la structure, donc le niveau d'exigence technique |
| Création / reprise | affaire familiale créée en 1998, reprise en 2013 par le gérant actuel | `[hypothèse de cas]` | expliquer l'ancienneté du SI et l'attachement aux habitudes |
| Effectif | **9 salariés** + le gérant | `[hypothèse de cas]` | dimensionner les droits, les comptes, le volume de formation à la bascule |
| Implantation | un seul site : atelier, cave d'affinage et quai d'expédition dans le même bâtiment, en Aveyron | `[hypothèse de cas]` | justifier le « mono-site », le réseau local et l'absence de multi-site |
| Canaux de vente | livraison par tournée (2/jour), expédition par transporteur, retrait au quai | `[hypothèse de cas]` | les trois canaux sont trois variantes du même processus de commande |
| Clientèle | **professionnels uniquement** — aucune vente au particulier | `[hypothèse de cas]` | simplifie le RGPD (pas de consommateur final) et le modèle client |
| Chiffre d'affaires | **1,55 M€ HT** par an | `[hypothèse de cas]` | donner un ordre de grandeur au budget projet (règle du « moins de 2 % du CA ») |

### 1.2 Effectif et rôles tenus

| Personne (fictive) | Âge | Fonction | Ancienneté | Rôle dans l'application | Compte dans la cible |
|---|---|---|---|---|---|
| Jean-Paul Séguy | 58 | président (PDG) | 13 ans | aucun rôle opérationnel ; consulte les chiffres | non (consulte par Sylvie) |
| Sylvie Marot | 51 | assistante administrative et comptable | 12 ans | **Administratrice** | oui |
| Karim Belhadj | 38 | responsable atelier et expédition | 6 ans | **Opérateur Colis** | oui |
| Nadège Fabre | 45 | responsable cave et stocks | 9 ans | **Opérateur Stock** | oui |
| Élodie Ranc | 34 | chargée du développement commercial (80 %) | 3 ans | aucun rôle (consulte les commandes par Sylvie) | non |
| 2 affineurs-conditionneurs | 28 et 47 | atelier | 4 et 11 ans | aucun | non |
| 1 livreur | 52 | tournées | 8 ans | aucun (reçoit le papier) | non |
| 1 préparateur-vendeur | 41 | préparation et marchés du samedi | 2 ans | aucun | non |
| 1 apprentie | 19 | alternance, atelier | 1 an | aucun | non |

**Conséquence structurante** : la cible ne prévoit que **3 comptes** pour **10 personnes** (les sept
autres travaillent sur papier). Aujourd'hui, l'application Access n'en a qu'**un seul, partagé**
(§ 3.1) : les trois lignes ci-dessus décrivent donc les comptes nominatifs **à créer**, pas des
comptes existants. C'est l'origine de la moitié des vulnérabilités du dossier.

### 1.3 Partenaires

| Partenaire | Nombre | Marquage | Sert à |
|---|---|---|---|
| Producteurs fermiers | **11** (4 chèvres, 3 brebis, 4 vaches) | `[hypothèse de cas]` | dépendance externe du processus de réception ; vivier de réassort |
| Transporteur frigorifique | 1 (prestation, enlèvement 15h30) | `[hypothèse de cas]` | dépendance externe du processus d'expédition |
| Fournisseur d'emballages | 1 (cartons et isothermes, livraison mensuelle) | `[hypothèse de cas]` | rupture d'emballage = rupture de colisage en pleine saison |
| Cabinet informatique | 1 (2 personnes) — joue le rôle de **DSI** et de maître d'œuvre de la refonte | `[hypothèse de cas]` | incarne la partie prenante « DSI » du dossier professionnel pour une TPE |
| Cabinet comptable | 1 (export mensuel des ventes) | `[hypothèse de cas]` | dépendance externe du processus de facturation |

> Le **DSI** du dossier professionnel n'est pas un service interne : c'est ce cabinet, prestataire historique de
> l'application Access depuis 2014. À dire explicitement aux apprenants, sinon ils cherchent un
> service informatique qui n'existe pas.

### 1.4 Chronologie du cas

| Date | Événement | Marquage |
|---|---|---|
| 2013 | reprise de l'entreprise par le gérant actuel | `[hypothèse de cas]` |
| 2014 | mise en service de l'application Access/VBA par le cabinet | `[fait établi]` (l'existant) / `[hypothèse de cas]` (la date) |
| 2019 | changement de version d'Access, reprise des données, aucun test de restauration depuis | `[hypothèse de cas]` |
| 23 décembre 2025 | incident déclencheur : plantage en pleine journée de pointe, sauvegarde de six jours, deux tournées préparées sur des données fausses | `[hypothèse de cas]` |
| février 2026 | décision de refonte arrêtée par le PDG, enveloppe fixée | `[hypothèse de cas]` |
| septembre 2026 | démarrage du projet avec le cabinet | `[hypothèse de cas]` |
| novembre 2026 | rédaction du cahier des charges fonctionnel (la situation du cas) | `[hypothèse de cas]` |

### 1.5 Parties prenantes du projet (dossier professionnel)

| Partie prenante | Qui | Attente dominante | Marquage |
|---|---|---|---|
| PDG | Jean-Paul Séguy | que ça ne s'arrête plus, sans changer les habitudes de l'atelier | `[fait établi]` (les 4 parties prenantes) |
| DSI | cabinet informatique (2 personnes) | une cible maintenable par deux personnes, sans astreinte | `[fait établi]` + `[hypothèse de cas]` |
| Responsable marketing | Élodie Ranc | visibilité, argumentaires, et à terme la commande en ligne | `[fait établi]` + `[hypothèse de cas]` |
| Utilisateurs | Sylvie, Karim, Nadège | ne pas réapprendre leur métier | `[fait établi]` |

---

## 2. Activité et horaires

### 2.1 Rythme

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Jours d'ouverture | mardi au samedi, **250 jours/an** | `[hypothèse de cas]` | base de tout calcul de volumétrie annuelle |
| Saisonnalité | pointe du 10 au 24 décembre (**×2** sur les commandes), creux en août (**÷3**), pic secondaire à Pâques (+40 %) | `[hypothèse de cas]` | contrainte de charge, fenêtre d'interdiction de bascule, dimensionnement |
| Fermeture annuelle | 3 semaines en août | `[hypothèse de cas]` | deuxième fenêtre possible de bascule, sous réserve du creux d'activité |

### 2.2 Volumétrie commerciale

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Clients actifs (facturés au moins une fois sur 12 mois) | **180** | `[hypothèse de cas]` | volumétrie des écrans de recherche, pagination, droits |
| Segments clients | 95 épiceries fines, 48 restaurants, 22 revendeurs de marché, 15 collectivités | `[hypothèse de cas]` | justifier des besoins différents selon le client, sans multiplier les rôles |
| Clients livrés chaque semaine | **62** | `[hypothèse de cas]` | charge récurrente de préparation et de tournée |
| Commandes par jour ouvré (moyenne annuelle) | **45** | `[hypothèse de cas]` | **chiffre pivot n° 1** : volumétrie, performance, colisage, charge de saisie |
| Commandes par jour en pointe (10–24 décembre) | **90** | `[hypothèse de cas]` | dimensionnement et test de charge ; argument de la fenêtre de bascule |
| Commandes par jour en creux (août) | **15** | `[hypothèse de cas]` | borne basse, utile au dimensionnement sobre |
| Commandes par an | **11 250** | calcul (45 × 250) | ordre de grandeur de l'historique et de la migration |
| Lignes par commande | **5,5** en moyenne (min 1, max 14) | `[hypothèse de cas]` | **chiffre pivot n° 1 bis** : c'est la ligne (`Dltcode`), pas l'entête, qui porte le volume |
| Lignes saisies par jour | **≈ 250** (45 × 5,5) | calcul | débit de saisie à tenir sur un écran, seuil de pagination |
| Références actives au catalogue | **120** objets, dont **38 saisonniers** | `[hypothèse de cas]` | **chiffre pivot n° 2** : taille du référentiel produit |
| Références historiques inactives | 260 | `[hypothèse de cas]` | reprise de données : faut-il tout reprendre ? (non, mais il faut le décider) |
| Conditionnements actifs | **14** | `[hypothèse de cas]` | **chiffre pivot n° 2 bis** : combinatoire du colisage |
| Liens objet ↔ conditionnement (`Rel_cond`) | **210** | `[hypothèse de cas]` | volumétrie du référentiel de colisage et de l'écran d'administration |
| Panier moyen | **138 €** HT | `[hypothèse de cas]` | cohérence économique du cas (11 250 × 138 ≈ 1,55 M€) |
| Poids moyen d'une commande | **11 kg** | `[hypothèse de cas]` | entre dans le calcul de colisage |
| Prix de vente moyen pondéré | **12,80 €/kg** | `[hypothèse de cas]` | cohérence (11 kg × 12,80 ≈ 140 €) |
| Prix d'achat producteur moyen | **8,20 €/kg** | `[hypothèse de cas]` | marge ; sert la lecture économique du PDG, pas les écrans |
| Commandes expédiées par transporteur | **18/jour**, soit 23 colis | `[hypothèse de cas]` | **chiffre pivot n° 3** : c'est là que le colisage se calcule |
| Colis par jour en pointe | **55** | `[hypothèse de cas]` | dimensionnement de l'écran de colisage et de l'impression d'étiquettes |
| Poids moyen réel d'un colis | **6,2 kg** | `[hypothèse de cas]` | vérification du calcul de colisage |

### 2.3 Journée type (heures de référence du dossier)

| Heure | Ce qui se passe | Qui | Marquage |
|---|---|---|---|
| 5h30 | chargement de la tournée du matin | Opérateur Colis + livreur | `[hypothèse de cas]` |
| 6h00 | **départ tournée 1** | livreur | `[hypothèse de cas]` |
| 6h30 | début de la préparation atelier (colis et commandes du jour) | Opérateur Colis | `[hypothèse de cas]` |
| 7h00 | ouverture de la cave, contrôle du froid | Opérateur Stock | `[hypothèse de cas]` |
| 7h30–9h00 | réception des producteurs (mardi et jeudi) | Opérateur Stock | `[hypothèse de cas]` |
| 7h30 | premiers appels clients de la journée | Administratrice | `[hypothèse de cas]` |
| 8h00–16h30 | présence au bureau (saisie, facturation, relances) | Administratrice | `[hypothèse de cas]` |
| 8h30 | heure jusqu'à laquelle l'**application en place accepte encore** une commande pour la tournée de l'après-midi — écart constaté avec la fiche procédure (voir la ligne 16h00 ci-dessous) | Administratrice / Opérateur Colis | `[hypothèse de cas]` |
| 13h30 | **départ tournée 2** | livreur | `[hypothèse de cas]` |
| 15h00 | fin de l'atelier | Opérateur Colis | `[hypothèse de cas]` |
| 15h30 | enlèvement par le transporteur frigorifique | Opérateur Colis | `[hypothèse de cas]` |
| 15h30 | fin de la cave | Opérateur Stock | `[hypothèse de cas]` |
| **16h00** | dernière heure de prise de commande annoncée par la fiche procédure affichée au comptoir, pour une livraison du lendemain | Administratrice | `[hypothèse de cas]` |
| 17h00 | fermeture ; sauvegarde du vendredi | Administratrice | `[hypothèse de cas]` |

### 2.4 Détails d'organisation cités par les autres pièces

Les valeurs ci-dessous ne servent aucun calcul. Elles sont citées soit dans les pièces que vous
recevez (`01`, `02`), soit dans des références tenues par l'équipe projet — les **fiches de
processus** et le **cahier des charges** — qui ne font pas partie de votre dossier : quand une ligne
renvoie à une fiche `Pxx` ou à une exigence `ENF-xx`, c'est une référence interne, que vous n'avez
pas à aller chercher.

| Donnée | Valeur | Marquage | Citée dans |
|---|---|---|---|
| Éloignement du cabinet informatique | 10 km | `[hypothèse de cas]` | `01` § 2 |
| Délai de ressaisie d'une commande (papier → écran) | 2 à 4 heures | `[hypothèse de cas]` | fiche `P01` (interne) |
| Références critiques affichées au tableau blanc de l'atelier | 4 à 5 | `[hypothèse de cas]` | `02` § 3 ; fiche `P06` (interne) |
| Bons de préparation imprimés par matinée | 20 à 30 | `[hypothèse de cas]` | `ENF-03` du CDC (interne) |
| Écarts de commande constatés | 3 à 6 par semaine, dont 2 à 4 signalés par le client | `[hypothèse de cas]` | fiche `P02` (interne) |
| Poids maximal constaté d'un colis fermé malgré la règle des 8 kg | 9,5 kg | `[hypothèse de cas]` | fiche `P03` (interne) |
| Délai avant relance d'un impayé | 30 jours | `[hypothèse de cas]` | fiche `P07` (interne) ; `F30` du CDC (interne) |
| Temps perdu à remonter au bureau pour une saisie | ≈ 10 minutes | `[hypothèse de cas]` | `02` § 2 |
| Délai d'intervention du cabinet en cas de panne | 24 à 72 heures | `[hypothèse de cas]` | fiche `P08` (interne) |
| Incident du 23/12/2025 | plantage à 9h10, 2 heures d'arrêt, un client livré à 40 tomes au lieu de 4 | `[hypothèse de cas]` | `01` § 5 |

---

## 3. Le système d'information existant

### 3.1 L'application en place

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Technologie | Microsoft Access + VBA, formulaires et états | `[fait établi]` | contrainte de conception : ce que l'existant impose et interdit |
| Mise en service | 2014 | `[hypothèse de cas]` | ancienneté = dette technique, habitudes installées |
| Taille de la base | **50 à 60 Mo** | `[fait établi]` | **chiffre pivot n° 4** : ordre de grandeur de la reprise et de la migration |
| Historique couvert | **11 ans** (depuis 2014) | `[hypothèse de cas]` | décider quoi reprendre : tout, 3 ans, ou rien |
| Nombre de postes portant l'application | **1** (le poste « bureau ») | `[fait établi]` (mono-poste) | **chiffre pivot n° 4 bis** : tout le monde passe par un seul poste, d'où le papier |
| Bugs connus | 3 à 5 incidents par mois (plantage à l'impression, verrouillage du fichier, lenteur au-delà de 40 000 lignes) | `[hypothèse de cas]` | matérialise « bugs réguliers » du DP |
| Multi-utilisateur | non (pas d'accès concurrent fiable, pas de droits fins, pas d'accès distant) | `[fait établi]` | ce que l'existant **interdit** — argument d'architecture |
| Comptes réels | **1 seul compte partagé**, mot de passe noté dans le tiroir du bureau | `[hypothèse de cas]` | vulnérabilité de traçabilité ; à rapprocher du tableau des droits du `02` |
| Sauvegarde | disque externe, **vendredi 17h00**, quand Sylvie y pense ; copie unique, sur site | `[hypothèse de cas]` | perte possible de 6 jours de saisie ; argument de disponibilité |
| Test de restauration | aucun depuis 2019 | `[hypothèse de cas]` | vulnérabilité de continuité |

### 3.3 Volumétrie de la base

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Commandes historisées | ≈ 123 000 | calcul (11 250 × 11 ans) | décider du périmètre de reprise |
| Lignes historisées | ≈ 680 000 | calcul (123 000 × 5,5) | volumétrie des exports et des recherches |
| Croissance annuelle | ≈ 6 Mo/an | `[hypothèse de cas]` | projeter la taille de la base cible à 5 ans (≈ 400 Mo après reprise) |

### 3.4 Parc matériel

| Élément | État | Marquage | Sert à |
|---|---|---|---|
| Postes fixes | **4** (bureau, atelier, cave, quai), Windows 10, dont 2 de 2016 avec 4 Go de RAM | `[hypothèse de cas]` | contrainte de conception : rien de lourd côté navigateur |
| Postes portant l'application | **1** (bureau) | `[fait établi]` | mono-poste |
| Poste portable du gérant | 1, Windows 11, utilisé pour les mails | `[hypothèse de cas]` | explique la demande « voir le stock depuis mon téléphone » |
| Imprimantes | 2 (A4 au bureau, étiquettes à l'atelier) | `[hypothèse de cas]` | le papier est un consommable et une dépendance |
| Lecteur de codes-barres | 1, acheté en 2021, jamais utilisé | `[hypothèse de cas]` | occasion de dire ce qu'on ne fait pas (et pourquoi) |
| Sauvegarde | 1 disque externe de 1 To | `[hypothèse de cas]` | continuité |

### 3.5 Réseau

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Accès | ADSL, **8 Mbit/s descendant / 0,8 Mbit/s montant** | `[hypothèse de cas]` | **chiffre pivot n° 5** : toute exigence de performance se juge sur ce débit |
| Fibre | annoncée par l'opérateur, non planifiée | `[hypothèse de cas]` | interdit de concevoir « en attendant la fibre » |
| Coupures | **1 à 3 par mois**, de 10 minutes à 2 heures | `[hypothèse de cas]` | exigence de disponibilité et de reprise après coupure |
| Réseau local | 1 point d'accès Wi-Fi, pas de VLAN, pas de sauvegarde réseau | `[hypothèse de cas]` | sécurité : un seul niveau d'accès au réseau |
| Accès distant | aucun aujourd'hui (le gérant demande un accès en consultation) | `[hypothèse de cas]` | périmètre de la cible : hébergement VPS, donc accès externe à sécuriser |

### 3.6 Contraintes d'hébergement

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Cible annoncée | API REST en couches — Python/FastAPI, React/TypeScript, MySQL (base `fromagerie`), hébergement VPS | `[fait établi]` | point de départ de l'argumentation d'architecture (à justifier ou corriger) |
| Sécurité annoncée | OAuth2, hachage bcrypt des mots de passe | `[fait établi]` | exigences de sécurité de la cible |
| Budget d'hébergement | 25 à 40 €/mois | `[hypothèse de cas]` | arbitrage « payer une fois » du PDG contre l'abonnement |

---

## 4. Colisage et logistique

### 4.1 Les conditionnements (14 actifs)

| Famille | Types | Capacité | Usage | Marquage |
|---|---|---|---|---|
| Isotherme carton | 2 (4 kg et 8 kg) | 4 kg / 8 kg | expédition par transporteur | `[hypothèse de cas]` |
| Caisse bois | 3 (10 kg, 15 kg, 20 kg) | 10 / 15 / 20 kg | tournée, retour consigné | `[hypothèse de cas]` |
| Carton standard | 4 | 5 à 12 kg | expédition hors chaîne du froid (pâtes dures) | `[hypothèse de cas]` |
| Palette | 2 | 150 et 300 kg | collectivités | `[hypothèse de cas]` |
| Sachet / barquette | 2 | 0,5 et 1 kg | vente à la pièce, échantillons | `[hypothèse de cas]` |
| Coffret cadeau | 1 | 2,5 kg | pic de décembre uniquement | `[hypothèse de cas]` |

### 4.2 Règles de colisage (à faire appliquer par l'application cible)

| Règle | Valeur | Marquage | Sert à |
|---|---|---|---|
| Poids maximum par colis isotherme | **8 kg** | `[hypothèse de cas]` | **règle centrale du scénario « calcul colisage »** |
| Poids maximum par caisse bois | 20 kg | `[hypothèse de cas]` | borne du même calcul sur la tournée |
| Fractionnement d'un objet | **interdit** : une pièce entière (une tome de 2,8 kg) ne se coupe pas pour remplir un colis | `[hypothèse de cas]` | rend le calcul non trivial : c'est un bin-packing, pas une division |
| Pain de glace | **1 par colis** de mai à septembre, **2** pour un 8 kg en juillet-août | `[hypothèse de cas]` | règle saisonnière, donc dépendante d'une date |
| Au-delà de 3 colis | bascule en palette ou en tournée, à décider par l'opérateur | `[hypothèse de cas]` | introduit une décision humaine dans un calcul automatique |
| Arrondi de poids | poids facturé au transporteur arrondi au kg supérieur | `[hypothèse de cas]` | explique l'écart entre poids réel et poids facturé |

**Poids unitaires des objets cités dans les pièces d'exercice** (les seuls qui peuvent apparaître
dans un croquis ou un énoncé ; le catalogue complet fait 120 références actives) :

| Objet | Poids d'une pièce | Marquage | Sert à |
|---|---|---|---|
| Tome de brebis 2,8 | **2,8 kg** | `[hypothèse de cas]` | pièce non fractionnable : l'objet qui rend le colisage non trivial (`05`, `06`) |
| Comté 18 mois | **4,100 kg** | `[hypothèse de cas]` | deuxième pièce lourde du croquis de saisie (`06` § 5) |
| Crottin de chèvre | **0,720 kg** | `[hypothèse de cas]` | pièce légère, utile au remplissage d'un colis |

### 4.3 Tournées et transporteur

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Tournées | 2/jour, **3 secteurs** (ville, nord, sud) | `[hypothèse de cas]` | notion de feuille de tournée, de regroupement, de statut de livraison |
| Véhicules | 2, dont 1 frigorifique de 2013 | `[hypothèse de cas]` | dépendance matérielle du processus de livraison |
| Enlèvement transporteur | 15h30, du lundi au vendredi | `[hypothèse de cas]` | heure limite dure pour les colis expédiés |
| Retours | 2 à 4 colis refusés par semaine | `[hypothèse de cas]` | état « retournée » d'une commande, non géré aujourd'hui |

---

## 5. Stock et conservation

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Seuil d'alerte | **3 jours** de vente moyenne par objet | `[hypothèse de cas]` | **règle de gestion de l'alerte** ; dépend de la moyenne calculée, donc du paramétrage |
| Seuil de réapprovisionnement | **5 jours** de vente moyenne | `[hypothèse de cas]` | déclenche la commande au producteur |
| Délai producteur | **2 jours** | `[hypothèse de cas]` | justifie l'écart entre les deux seuils |
| Inventaire | partiel chaque mercredi matin, complet le 1er lundi du mois | `[hypothèse de cas]` | rythme du processus « tenue des stocks » |
| DLC — fromages frais | 21 jours | `[hypothèse de cas]` | alerte de péremption, démarque |
| DLC — pâtes molles | 30 jours | `[hypothèse de cas]` | idem |
| DLC — pâtes pressées | 90 jours | `[hypothèse de cas]` | idem |
| Conservation en cave | 8 à 12 °C, 90 à 95 % d'hygrométrie | `[hypothèse de cas]` | condition d'ambiance des postes de travail (éclairage faible, mains occupées) |

---

## 6. Coûts

| Donnée | Valeur | Marquage | Sert à |
|---|---|---|---|
| Maintenance de l'Access | **1 200 €/an** + interventions à 90 €/h | `[hypothèse de cas]` | coût de l'immobilisme, argument de la note de cadrage |
| Interventions du cabinet en 2025 | 14 interventions, 3 100 € | `[hypothèse de cas]` | matérialise la dégradation |
| Enveloppe du projet fixée par le PDG | **25 000 € TTC**, reprise des données incluse | `[hypothèse de cas]` | contrainte budgétaire du cas ; cadre les arbitrages de périmètre |
| Délai visé | **9 mois** (livraison visée : juillet 2027) | `[hypothèse de cas]` | contrainte de calendrier, fenêtre de bascule |
| Coût d'une journée d'indisponibilité | ≈ **900 €** de CA non facturé + 2 h de saisie de retard | `[hypothèse de cas]` | quantifie la disponibilité, alimente la matrice des risques |
| Coût du papier et des impressions | ≈ 180 €/mois | `[hypothèse de cas]` | sobriété : ce qu'on imprime a un coût |

---

## 7. Données personnelles en jeu

| Donnée | Où elle circule | Nécessaire ? | Marquage |
|---|---|---|---|
| Nom et fonction du contact chez le client | commande, facture, bon de livraison | oui | `[hypothèse de cas]` |
| Téléphone et courriel du contact | commande, relances | oui | `[hypothèse de cas]` |
| Adresse de livraison (et nom du destinataire sur l'étiquette) | commande, expédition | oui | `[hypothèse de cas]` |
| Coordonnées bancaires du client (RIB) | facturation, relances | oui, mais **masquées à l'écran** | `[hypothèse de cas]` |
| Coordonnées des producteurs (personnes physiques) | réception, réassort | oui | `[hypothèse de cas]` |
| Historique des commandes par client | tout le SI | oui | `[hypothèse de cas]` |

**Ce que le cas ne collecte pas, et qui doit le rester** : aucune donnée de santé, aucun numéro
d'identification (NIR), aucune date de naissance, aucune donnée de paiement par carte (les
règlements se font par virement, chèque ou espèces au quai). Aucune donnée de consommateur final —
les clients sont des professionnels, mais leurs contacts sont des personnes physiques et relèvent
donc du RGPD.

**Durées de conservation** : les pièces comptables doivent être conservées plusieurs années ; la
durée exacte relève de la réglementation applicable et **doit être confirmée auprès du cabinet
comptable** avant d'être écrite dans un cahier des charges. Le dossier ne l'invente pas.
