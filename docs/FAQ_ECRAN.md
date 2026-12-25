# Moniteur Énergie — questions fréquentes

**Pour commencer :** [Fiche rapide Wi-Fi + logger](DEMARRAGE_RAPIDE.md) · [Une page à imprimer](pdf/DEMARRAGE_RAPIDE.pdf).

**Édition du 26 décembre 2026, version 6.1.21 (écran 16 Mo) et version 4.10.4 (écran 4 Mo).** Réponses actualisées à partir des échanges d’assistance. Les fonctions et menus dépendent de la version installée. [Guide pas à pas](MISE_A_JOUR_ECRAN_GITHUB.md) · [Mémo de démarrage](RECAP_UTILISATEURS_V3.md) · [Nouveautés](NOUVEAUTES.md).

Les réponses distinguent les fonctions disponibles, les retours de fonctionnement et les matériels qui restent à tester. Un essai réussi sur un modèle ne valide pas toutes ses révisions ni toutes les fonctions.

**Besoin de voir les boutons ?** Le [guide illustré](MISE_A_JOUR_ECRAN_GITHUB.md#commencer-en-images) accompagne les manipulations avec des captures. Le [mémo illustré](RECAP_UTILISATEURS_V3.md) reprend le parcours de démarrage.

## Trouver une réponse

| Question | Réponse |
| --- | --- |
| Faut-il Home Assistant ou un abonnement ? | [Principe](#principe) |
| Mon onduleur ou mon logger est-il compatible ? | [Compatibilité](#compatibilite) |
| Comment démarrer à réception ? | [Démarrage](#demarrage) |
| USB, batterie, powerbank ou 230 V ? | [Alimentation](#alimentation) |
| Peut-on encastrer l’écran ? | [Fixation et boîtier](#encastrement) |
| Quelle IP faut-il renseigner ? | [Les deux adresses](#adresses-ip) |
| Peut-il fonctionner sans box/Internet ? | [Liaison directe](#sans-box) |
| Que faire si « DEYE INJOIGNABLE » apparaît ? | [Diagnostic local](#deye-injoignable) |
| Pourquoi la liaison coupe ou le cloud perd des données ? | [Stabilité et fréquence](#liaison-instable) |
| Pourquoi une valeur ou un total est faux ? | [Mesures et GEN](#mesures-et-production) |
| Comment activer les courbes solaires et l’alternance ? | [Prévision solaire](#prevision-solaire) |
| Comment afficher ses économies en euros ? | [Économies](#economies) |
| Comment mettre à jour ou récupérer un écran ? | [OTA et USB](#mise-a-jour) |
| Mon écran est-il en version 4 ou 6 ? Comment passer en version 6 ? | [Version 4 et version 6](#serie) |
| Que répondre après une mise à jour ? | [Garder ou annuler](#question-maj) |
| Comment effacer tous les réglages ? | [Remise à zéro](#remise-a-zero) |
| Qu’envoyer pour demander de l’aide ? | [Informations utiles](#demande-aide) |

## Les blocages les plus fréquents au démarrage

- **Le QR code du logger ne fonctionne pas :** rejoindre son réseau depuis les réglages Wi-Fi du téléphone ; le QR code ne remplace pas cette étape. [Procédure](DEMARRAGE_SIMPLE.md#2-ouvrir-le-logger-depuis-son-téléphone).
- **Quels identifiants utiliser ?** Le mot de passe du Wi-Fi du logger, ses identifiants Web locaux et le compte cloud sont distincts. Créer les identifiants Web uniquement si la page le demande à la première connexion ; sinon retrouver ceux déjà configurés.
- **L’écran ne trouve pas le Deye :** remplacer **12345678**, s’il apparaît, par le vrai numéro du logger. Vérifier ensuite IP, type et port, puis sauvegarder. [Premières mesures](DEMARRAGE_SIMPLE.md#1-faire-apparaître-les-premières-mesures).
- **Mise à jour sans box :** télécharger le fichier OTA avec Internet, puis rejoindre le Wi-Fi du logger et envoyer ce fichier sur la page locale de l’écran. [Avec ou sans box](DEMARRAGE_SIMPLE.md#4-mettre-à-jour-avec-ou-sans-box).
- **Prévision non enregistrée :** latitude puis longitude en degrés décimaux, chacune dans son champ ; **8 000 Wc = 8 kWc**. Lire la confirmation et vérifier les valeurs après redémarrage. [Exemple illustré](DEMARRAGE_SIMPLE.md#5-enregistrer-la-prévision-solaire).
- **Production PV dix fois trop grande :** comparer la même mesure et ses unités. **Load power** corrige la consommation, pas la production PV. Le coefficient adapté et sa disponibilité dépendent de la version et du profil. [Vérifications](DEMARRAGE_SIMPLE.md#6-une-mesure-paraît-dix-fois-trop-grande).
- **PV5 configuré par erreur :** avec la 4.8.12, décocher **Activer cette source PV** dans sa page Web et attendre la confirmation ; l’arrêt est immédiat. Sur une ancienne version, les commandes diffèrent. Si cela reste bloqué, relever version et message. Éviter une remise à zéro complète. [Procédure](DEMARRAGE_SIMPLE.md#7-annuler-une-source-pv5-commencée-par-erreur).

### L’écran peut-il se connecter en même temps au Wi-Fi isolé du logger et à celui de la box ?

Non. L’écran peut mémoriser jusqu’à cinq réseaux, mais il en utilise un seul à la fois. Pour avoir les mesures et la prévision, relier le logger et l’écran au réseau de la maison lorsqu’ils le permettent. En connexion directe à un logger sans Internet, les mesures locales restent possibles ; le téléchargement GitHub et la prévision demandent un accès Internet.

<a id="principe"></a>
## Principe

### Faut-il Home Assistant, Jeedom ou un ordinateur allumé ?

Non. L’écran interroge localement le logger de l’onduleur et affiche ses mesures. Un téléphone/PC est utile pour la page Web, les sauvegardes et le dépannage, mais il n’a pas à rester allumé. Aucun identifiant de compte DeyeCloud/Solarman n’est à saisir dans l’écran pour cette lecture locale.

### Est-ce du temps réel ?

Les données s’actualisent périodiquement. À partir de la 6.1.19, l’écran relit les puissances toutes les 5 secondes environ et renvoie sa demande après 1,5 seconde si le logger ne répond pas ; les compteurs du jour suivent toutes les 15 secondes environ. Sur les versions précédentes, un rythme d’environ **3 à 5 secondes** a été constaté sur une liaison Ethernet testée ; ce n’est pas une cadence garantie pour tous les loggers et toutes les mesures. Le délai varie avec la qualité réseau, les blocs lus et les réglages. Le cloud a sa propre fréquence et peut afficher un instant différent.

### L’écran remplace-t-il l’application Deye ou commande-t-il tout l’onduleur ?

L’application reste utilisable avec un logger correctement configuré. Le suivi courant lit les mesures. Choisir un modèle ou le mode d’affichage GEN dans l’écran ne reprogramme pas le mode de l’onduleur. Des commandes optionnelles existent pour certains équipements de recharge et pour le relais de l’écran ; elles ne sont pas des commandes universelles de l’installation.

<a id="compatibilite"></a>
## Compatibilité et fonctions

### Suffit-il de connaître la puissance, par exemple « DEYE 8 kW » ?

Non. Relever la référence complète sur la plaque et ses suffixes, par exemple LP1/LP3, AM2/AM3, SM2/BM3 et -P. Il faut aussi identifier le logger. Ne pas choisir un triphasé à la place d’un monophasé ou un modèle haute tension sur sa seule puissance.

### LSW3, LSW5 et LSE3 : quel choix dans le menu ?

LSW3/LSW5 utilisent le choix **LSW — Solarman V5**. Pour un LSE compatible, choisir **LSE — Ethernet Modbus TCP**. Des retours existent avec les familles LSW et un LSE3 a été testé. En Ethernet, le logger peut être câblé à la box et l’écran rester en Wi-Fi : l’essentiel est qu’ils se joignent sur le réseau local.

### Le DL1000B-WIFI USB est-il compatible ?

**Oui : le fonctionnement avec notre écran a été confirmé par un retour utilisateur le 29 octobre 2026.** Pour le DL1000B-WIFI, demander un firmware du logger **1.7.2 minimum**, puis ouvrir **Advanced Settings**, choisir le lien adapté (**Link1 ou Link2**), cocher **Enable**, choisir **Modbus Tcp** et **Default**, puis **Confirm**. Après le redémarrage, configurer Moniteur Énergie sur **DL1000B**, l’IP locale du logger et le port **502**, avec le bon modèle d’onduleur et la bonne unité.

Le [petit mode opératoire avec captures](GUIDE_DL1000B_MODBUS_TCP.md) explique chaque action et fournit une demande de mise à jour à **service@deye.com.cn** si le firmware est ancien ou l’option absente. Un fonctionnement sur **Link1** est rapporté par un utilisateur : s’il fonctionne déjà, le conserver. **Link2** est l’exemple de la capture, pas une obligation ; un autre retour utilise Link2 pour Modbus TCP en conservant le cloud sur Link1. Préserver les réglages du lien cloud utilisé. La mise à jour du logger est distincte de celle de l’écran. Ce retour ne valide pas automatiquement toutes les variantes DL1000B ni toutes les commandes.

### Et les micro-onduleurs seuls, APsystems, Shelly, Marstek, Izipower, WKS ou Victron ?

Ils ne sont pas automatiquement pris en charge. Le projet lit les données des **hybrides DEYE et loggers prévus**. Des micro-onduleurs branchés sur GEN du DEYE sont un autre cas : le DEYE peut en fournir les mesures. Des sources externes ou batteries autonomes ne deviennent pas lisibles simplement parce qu’elles figurent dans une application. Une intégration envisageable n’est pas une fonction déjà disponible ni un développement promis.

### Quelles bornes de recharge l’écran prend-il en charge ?

| Borne | Ce que fait l’écran |
| --- | --- |
| VE-Tronic WB-01 avec sa passerelle ESP32 | Mesures et pilotage. |
| V2C Trydan / Pro | Mesures et pilotage local. [Notice](GUIDE_V2C_TRYDAN_BETA.md) |
| Deye SUN-EVSE en LoRa + Wi-Fi (version 6) | Pilotage par l’onduleur, mesures par le Wi-Fi de la borne. |
| Deye SUN-EVSE en Wi-Fi seul | Mesures et pilotage, en bêta, sans mode Solaire. |
| Tesla Gen 3 Wi-Fi | Suivi seulement. [Notice](GUIDE_TESLA_GEN3_WIFI.md) |

Une autre borne peut apparaître dans la consommation globale mesurée par l’onduleur, selon le câblage, sans détail propre à la borne.

### Mon modèle exact manque dans la liste, puis-je prendre un modèle voisin ?

Vérifier d’abord la version de l’écran et le catalogue de la dernière mise à jour. Les anciens conseils de dépannage sur un profil voisin ne sont pas une règle générale. Faire confirmer le profil adapté ; une puissance proche ne suffit pas à établir la correspondance des registres. Les profils expérimentaux et fonctions marqués « à confirmer » doivent être comparés au LCD de l’onduleur.

<a id="demarrage"></a>
## Démarrage

### Que faire quand je reçois un écran déjà préparé ?

1. L’alimenter avec la solution prévue pour son matériel.
2. Dans **RÉSEAU / HEURE > WIFI / RÉSEAU**, scanner, choisir le Wi-Fi 2,4 GHz et sauvegarder son mot de passe.
3. Dans **INSTALLATION > MON ONDULEUR** (ancien menu **DEYE / SOLARMAN**), choisir la puissance puis la référence exacte ; appliquer et laisser redémarrer.
4. Dans **CONNEXION / LOGGER**, sélectionner le type, entrer le vrai numéro du logger, rechercher son IP puis sauvegarder le bon résultat.
5. Attendre les lectures et comparer les valeurs au LCD du DEYE. Vérifier la date et l’heure.

Un écran déjà préparé ne nécessite pas une première compilation ni une réinstallation USB systématique. [Étapes détaillées](MISE_A_JOUR_ECRAN_GITHUB.md#première-utilisation--connecter-lécran).

### Le clavier est petit : puis-je utiliser mon téléphone ?

Oui. Une fois l’écran connecté au réseau, relever **son IP** dans le menu Wi-Fi puis l’ouvrir dans le navigateur d’un téléphone/PC du même réseau. La page Web permet de saisir les réglages plus confortablement. Chaque formulaire doit être sauvegardé ; laisser finir le redémarrage annoncé.

<a id="alimentation"></a>
## Alimentation

### Y a-t-il une batterie ? Combien de temps tient une powerbank ?

Il n’y a pas de batterie intégrée. Une alimentation USB **5 V** ou une powerbank compatible peut convenir. Aucune durée d’autonomie mesurée n’est annoncée. La capacité de la powerbank, son comportement à faible charge, le câble, la luminosité et le Wi-Fi influent sur le résultat. L’écran continue à fonctionner quand le rétroéclairage est éteint.

### Toutes les versions prennent-elles le 230 V ?

Non. Seule une variante dotée de l’alimentation secteur prévue par le fabricant peut recevoir le 230 V à son entrée dédiée. La version uniquement USB ne le peut pas. Vérifier la variante et son marquage. Sur les modèles concernés, l’alimentation intégrée évite un transformateur externe, mais les borniers arrière doivent être protégés. Faire réaliser le raccordement par une personne compétente.

### À quoi sert L1 ? Est-ce le SmartLoad du DEYE ?

Sur la variante à un relais discutée dans le projet, la borne **L1** est liée au relais de l’écran. Ce n’est pas une entrée d’alimentation à deviner ni le relais SmartLoad de l’onduleur. Le logiciel du relais intégré vise la variante prévue à un relais ; il ne pilote pas automatiquement trois relais parce qu’un autre écran en comporte trois. Pour tout raccordement, suivre le schéma exact du fabricant plutôt qu’une photo d’une autre version.

<a id="encastrement"></a>
## Fixation et boîtier

### Une boîte ronde standard convient-elle ? Avez-vous un support universel ?

Les boîtes rondes courantes ne conviennent pas nécessairement au dos de ces écrans. Vérifier les cotes de **la variante exacte**, la profondeur, le passage des fils, les fixations et la protection des bornes. Une boîte carrée adaptée ou un support peut être nécessaire. Aucune dimension universelle ni modèle d’impression 3D validé n’est annoncé ici. Le capot peut avoir des clips fragiles : ne pas forcer, appareil débranché.

### Puis-je le mettre dans une boîte étanche ?

Le comportement thermique de ce montage n’a pas été caractérisé. Ne pas considérer une boîte fermée/étanche comme validée parce que l’écran fonctionne à l’air libre. Vérifier les prescriptions du fabricant, le volume disponible et la dissipation avant installation ; demander un avis pour le montage concerné. Il n’existe pas ici de température de fonctionnement mesurée permettant de garantir ce montage.

<a id="adresses-ip"></a>
## Les deux adresses IP

![IP du logger pour les mesures, IP de l’écran pour la page Web ; exemples fictifs.](images/demarrage/reseau-maison.svg)

Utiliser les vraies adresses de votre installation. **IP du logger dans les réglages ; IP de l’écran dans le navigateur.**

### Faut-il entrer l’IP de l’écran ou celle du logger ?

Dans **CONNEXION / LOGGER**, entrer **l’IP du logger**. Dans le navigateur du téléphone/PC, ouvrir **l’IP de l’écran** pour son Web, son diagnostic ou son OTA. Le numéro de série demandé dans la connexion est celui du **logger**, pas celui de l’onduleur.

### Puis-je toujours utiliser 10.10.100.254 ?

Non. C’est l’adresse AP habituelle de certains loggers LSW. Elle sert dans leur réseau Wi-Fi direct. Quand écran et logger sont reliés à la box, utiliser l’IP **STA/LAN** du logger sur ce réseau. Ne pas copier l’adresse d’exemple d’un autre utilisateur. Les autres familles de logger peuvent avoir une autre procédure.

<a id="sans-box"></a>
## Sans box et sans Internet

![L’écran et le téléphone rejoignent le Wi-Fi AP d’un logger LSW compatible.](images/demarrage/reseau-sans-box.svg)

Le téléphone et l’écran rejoignent le même AP. Pour ouvrir l’écran, relever son IP : ce n’est pas automatiquement 10.10.100.254.

### Puis-je connecter l’écran directement au Wi-Fi AP du logger ?

Oui, ce mode a été utilisé avec des LSW compatibles. Vérifier d’abord depuis un téléphone l’accès au réseau AP et son mot de passe, puis configurer l’écran sur ce réseau, en mode LSW, avec l’adresse AP vérifiée du logger. Le téléphone peut signaler « sans Internet » tout en permettant les échanges locaux.

Régler l’heure manuellement sans NTP. Pour ouvrir le Web de l’écran, connecter le téléphone au même AP et utiliser l’IP propre à l’écran. NTP, Tempo, prévision solaire et téléchargement GitHub demandent Internet. Un fichier OTA téléchargé auparavant peut être envoyé sur le réseau local si l’écran reste joignable. [Procédure directe complète](MISE_A_JOUR_ECRAN_GITHUB.md#connexion-directe-au-logger-sans-box).

### Faut-il un autre firmware si je passe plus tard par ma box ?

Non : c’est le même firmware. Changer la connexion Wi-Fi, s’assurer que le logger est lui aussi joignable sur le réseau choisi et vérifier son IP. Les données locales ne dépendent pas de l’ouverture d’un compte cloud.

<a id="deye-injoignable"></a>
## « DEYE INJOIGNABLE »

### Pourquoi « Terminer » reste grisé au premier démarrage ?

Dans le démarrage rapide, enregistrer le Wi-Fi et le logger ne suffit pas. Il faut une connexion Wi-Fi active, un vrai numéro de logger et des lectures DEYE récentes. Choisir le modèle exact, comparer PV, batterie, maison et réseau au LCD du DEYE puis cocher la confirmation. **VOIR MESURES** sert à comparer ; revenir par **Installation > Démarrage rapide**. Un simple résultat de recherche ou un envoi de réglages n’est pas une validation. **PLUS TARD** reporte le parcours, sans effacer les réglages.


### Le Wi-Fi de l’écran est connecté, pourquoi n’y a-t-il aucune mesure ?

Être connecté au Wi-Fi ne prouve pas que le logger répond. Vérifier dans cet ordre :

1. Bon réseau local pour l’écran et le logger, sans isolation invité ni second réseau derrière un routeur/répéteur.
2. Bon choix **LSW / LSE / DL1000B**, vrai numéro du logger, IP et unité de communication.
3. Bon port : valeurs proposées **8899 / 8899 / 502**, à adapter à la configuration réelle, sans les permuter au hasard.
4. Modèle exact du DEYE ; lectures/diagnostic pour distinguer aucune réponse d’une lecture partielle.
5. Qualité du Wi-Fi et éventuels autres logiciels qui interrogent le même logger.

Sur un DL1000B, vérifier aussi l’accès Modbus TCP local. Le cloud peut fonctionner sans que cet accès soit actif.

### Le scan trouve une IP « numéro non vérifié ». Puis-je l’enregistrer ?

Une réponse Modbus ne prouve pas l’identité du logger. Dans **RESULTATS**, identifier explicitement le bon équipement avant sauvegarde. Une recherche peut prendre plusieurs minutes et suspendre les mesures ; attendre sa fin. Ne pas choisir la première adresse simplement parce qu’elle répond.

### Après une coupure, l’IP du logger a changé. Est-ce normal ?

Le DHCP de la box peut attribuer une autre adresse. Préférer une réservation DHCP pour la stabiliser. Avec **LSW/V5**, le vrai numéro du logger doit être enregistré pour permettre sa récupération automatique après perte durable de liaison. À partir de la 6.1.21, l’écran réessaie d’abord l’adresse connue, puis toutes les 15 secondes pendant la recherche : si le logger est revenu à la même adresse, les mesures reprennent sans attendre la fin. Cette récupération d’IP est distincte de la reconnexion Wi-Fi et ne s’applique pas automatiquement aux modes LSE/DL1000B TCP. Pour ces derniers, vérifier IP et port.

<a id="liaison-instable"></a>
## Liaison instable et application cloud

### Faut-il le même nom Wi-Fi et le même mot de passe partout ?

Pas obligatoirement. Un point d’accès avec un autre nom/mot de passe peut convenir s’il dessert **le même réseau local joignable**. En revanche, un routeur secondaire, le NAT ou l’isolation des clients peut bloquer les lectures. Faire le premier essai avec écran et logger proches du même point d’accès, puis vérifier la configuration du répéteur/mesh.

### Ça marche près de l’onduleur, mais pas à l’étage. Que faire ?

Tester d’abord la portée à l’endroit voulu. Une réception faible peut donner des valeurs puis des coupures. Déplacer le point d’accès, réduire les obstacles ou utiliser une liaison réseau adaptée. Ne pas déclarer le firmware défaillant à partir de la seule portée. Si une antenne déportée est envisagée, vérifier le connecteur exact : sur le logger examiné, c’était **SMA, pas RP-SMA** ; cela ne s’applique pas à tous les modèles.

### Le mode direct au logger coupe après un moment. Quelle version utiliser ?

La **4.7.2** renforce la récupération Wi-Fi et la détection d’un état « connecté » périmé, sans demander Internet pour se reconnecter. Des retours signalent plusieurs heures de fonctionnement sans problème après installation. Cela ne remplace pas un essai de coupure et de retour de l’AP sur chaque installation. Vérifier aussi la portée et le comportement propre du logger. Le réseau de la maison reste préférable quand sa couverture permet de joindre les deux appareils.

### L’application Deye perd certaines données quand l’écran est actif. Est-ce lié ?

Cela peut être lié à la fréquence des interrogations ou aux autres lecteurs du logger, sans être une cause universelle. Un cas a conduit à essayer un **Block interval** plus long dans les registres personnalisés : de 3 000 ms vers **5 000 ou 7 000 ms**, puis à attendre **5 à 10 minutes** pour observer le cloud. Noter le réglage initial et ne changer que ce délai pour le test. L’actualisation de l’écran devient plus lente. Vérifier aussi signal et autres clients ; ce réglage n’est pas une solution garantie à toute perte de données cloud.

<a id="mesures-et-production"></a>
## Mesures et production

### Une valeur est dix fois trop grande ou trop petite : quel coefficient mettre ?

Identifier précisément **PV**, **réseau**, **maison / Load power** ou **batterie**. Un réglage de consommation ne corrige pas une erreur de production PV. La préparation du firmware propose des coefficients PV séparés ; leur présence dépend de la version installée. Ne changer qu’une mesure identifiée, conserver sa valeur initiale, puis comparer les deux afficheurs. Une correction conseillée à une autre installation n’est pas une valeur par défaut universelle.


Vérifier d’abord référence du modèle, version et unité (**W/kW**, **Wh/kWh**). Comparer la même mesure au LCD du DEYE au même instant. Selon la cartographie et le firmware du logger, une calibration peut être nécessaire ; il n’existe pas un coefficient unique pour tous les modèles. Exporter les réglages, modifier une seule valeur à la fois, sauvegarder et comparer. Ne pas recopier les registres d’un LP1 sur un LP3/HP3.

### Pourquoi la batterie est-elle positive ou négative ?

L’interface utilise **charge positive, décharge négative**. Vérifier l’état réel et le signe configuré avant de changer un coefficient. Une inversion de signe ne doit pas servir à cacher un mauvais profil ou une mesure ancienne.

### Les micro-onduleurs sur GEN peuvent-ils être ajoutés à PV ?

Oui, si le DEYE remonte ces données et que le profil le permet. Choisir **Production solaire supplémentaire** (ancien libellé **GEN MO**) dans **PRODUCTION SOLAIRE / GEN**, puis activer le cumul GEN + PV et sauvegarder. Le mode **Groupe électrogène** ne doit pas être ajouté au solaire. Ne pas utiliser une ligne PV libre comme contournement quand l’option GEN prévue existe.

### Pourquoi le total instantané est-il bon, mais pas les kWh du jour ?

La puissance instantanée et l’énergie journalière sont distinctes. Vérifier le compteur GEN pris en charge, sa conversion et l’heure. Le cumul peut doubler GEN si le compteur PV Daily du DEYE l’inclut déjà. **~** signale une estimation de l’écran ; **--** une donnée indisponible, pas nécessairement zéro. Activer les kWh GEN dans le bandeau et cumuler GEN dans le total sont deux options différentes.

### Les paramètres GEN affichent-ils ou commandent-ils le SmartLoad ?

Le choix du mode dans l’écran adapte l’affichage à l’usage du port. Il ne configure pas le port du DEYE à votre place. Le statut ON/OFF, la puissance GEN et le relais propre à l’écran sont trois informations différentes. Un état absent ou marqué « à confirmer » n’est pas un OFF certain. Ne pas écrire dans des registres inconnus pour essayer une fonction, notamment en changeant de famille LP/HP.

<a id="mise-a-jour"></a>
## Mises à jour et récupération

<a id="serie"></a>
### Mon écran est-il en version 4 ou en version 6 ?

Ouvrir **Réglages > Système > Mise à jour** et lire la version : **4.x** pour un écran 4 Mo, **6.x** pour un écran 16 Mo. Les fichiers ne sont pas interchangeables. [Comparer les versions](NOUVEAUTES.md#ce-que-contient-chaque-série).

### La version 4 reçoit-elle encore des nouveautés ?

Non. La **4.10.4** est la dernière version ; seule une correction peut encore être publiée si un problème l’exige. Les nouvelles fonctions arrivent en version 6.

### Comment passer de la version 4 à la version 6 ? Mes réglages sont-ils repris ?

Le passage est un nouveau partitionnement de la mémoire. Il augmente les capacités de l’écran et permet d’ajouter plus de fonctions. Il se fait une seule fois, par USB, avec l’assistance. Les réglages sont à refaire : la version 6 démarre avec une configuration neuve pour éviter les conflits. Noter ses réglages avant et ne pas importer l’ancienne sauvegarde. [Étapes](MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6).

### Où est le fichier à installer ? Faut-il payer ou avoir un compte GitHub ?

Le plus simple est d’utiliser **Réglages > Système > Mise à jour** : l’écran télécharge le bon fichier. Pour un écran 4 Mo, la [dernière version publiée](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest) propose aussi le fichier **_OTA.bin** et son empreinte. Aucun compte GitHub n’est nécessaire pour utiliser le menu de mise à jour. Les archives **Source code** ne sont pas le firmware à installer. Ne pas confondre ce fichier avec celui d’une passerelle WB01 ou d’un logger.

### Quelle est la différence entre OTA et USB ?

**OTA** : envoyer le fichier applicatif .bin depuis le menu de l’écran ou sa page Web, sur un écran déjà installé et compatible. **USB** : première installation ou récupération avec le pack complet adapté. Une image USB, un ZIP ou des fichiers de partitions ne doivent pas être envoyés dans le formulaire OTA. [Procédures détaillées](MISE_A_JOUR_ECRAN_GITHUB.md#mettre-lécran-à-jour).

### Je ne trouve pas la page Web. Quelle adresse ouvrir ?

Relever **l’IP de l’écran**, la saisir en **http://** dans la barre d’adresse du navigateur, depuis le même réseau. Ce n’est ni l’IP du logger ni le site DeyeCloud. En direct AP, rejoindre le réseau du logger avec le téléphone. Une page locale peut rester accessible sans Internet.

### La mise à jour efface-t-elle les réglages ? L’écran scintille, est-ce normal ?

Non, une mise à jour compatible conserve les réglages. Exporter quand même le JSON avant. Depuis les versions 4.10.4 et 6.0.9, le cumul du jour est aussi conservé. Le scintillement pendant l’installation est normal : garder l’alimentation jusqu’au redémarrage. Une installation USB complète peut, elle, remplacer les réglages.

<a id="question-maj"></a>
### L’écran demande s’il fonctionne correctement. Que répondre ?

Cette question existe à partir de la version 6.1.10.

![Question posée après une mise à jour.](images/menus/question-mise-a-jour-sombre.png)

Regarder si les mesures arrivent et si le tactile répond, puis toucher **OK, GARDER CETTE VERSION**. En cas de problème, **REVENIR A L'ANCIENNE VERSION** remet la version précédente sans perdre les réglages. Sans réponse, la version est gardée après 90 secondes. Ne pas couper le courant avant : la mise à jour serait annulée.

### L’écran est revenu tout seul à l’ancienne version. Pourquoi ?

La nouvelle version a planté avant d’être confirmée, ou le courant a été coupé trop tôt. La page **Mise à jour** l’indique. Réessayer une fois avec une alimentation stable. Si cela recommence, envoyer le rapport SAV à l’assistance.

### L’écran redémarre en boucle depuis la 4.10.5. Que faire ?

La 4.10.5 a été retirée pour cette raison. Un écran bloqué ne peut plus recevoir de mise à jour par Wi-Fi : demander à l’assistance le pack de dépannage USB.

<a id="remise-a-zero"></a>
### Comment effacer tous les réglages ?

À partir de la version 6.1.10, ouvrir **Réglages > Système > Remise à zéro** et maintenir le bouton rouge 3 secondes. Sans accès aux menus, couper et remettre le courant 3 fois de suite, avec moins de 10 secondes allumé à chaque fois : l’écran demande confirmation. La version installée, la carte microSD et les réglages de l’onduleur sont conservés. [Détails](MISE_A_JOUR_ECRAN_GITHUB.md#remettre-les-réglages-à-zéro).

Pour un problème de Wi-Fi ou de logger, corriger seulement ce réglage : une remise à zéro oblige à tout reconfigurer.

### Pourquoi le QR code ne lance-t-il pas la mise à jour ?

Le QR **DOC / GITHUB** ouvre la documentation sur le téléphone. Il ne déclenche pas une installation. Utiliser la vérification puis **INSTALLER** sur l’écran, ou le formulaire OTA d’un écran 4 Mo.

<a id="economies"></a>
### Comment afficher ses économies en euros ?

À partir de la version 6.1.19, sur un écran 16 Mo : vérifier le contrat dans **Réglages > Pilotage > Tarifs / Tempo**, puis ouvrir **Réglages > Énergie > Économies en euros**, activer l’affichage et saisir ses prix du kWh. [Étapes en images](GUIDE_UTILISATEUR_V3.md#44-suivre-ses-économies-en-euros).

### Pourquoi le montant diffère-t-il de ma facture ?

C’est une estimation, faite avec les compteurs de l’onduleur et les prix saisis. L’abonnement n’est pas compté. Avant l’activation de l’option, l’écran ne connaît pas l’heure de chaque kWh : cette partie est comptée à un prix moyen. Si l’écart est important, vérifier les prix, le contrat et les couleurs Tempo.

<a id="prevision-solaire"></a>
## Prévision solaire

### Comment activer les courbes d’aujourd’hui et de demain ?

Ouvrir **Réglages > Énergie > Prévision solaire**. Renseigner la position, la puissance des panneaux en kWc, leur inclinaison et leur orientation ; activer et sauvegarder. Toucher ensuite **PV auj. / PV dem.** dans le bandeau pour voir les deux courbes. [Guide illustré](GUIDE_PREVISION_SOLAIRE.md).

### Faut-il un compte, une clé API ou Internet ?

Aucun compte ni clé API n’est demandé pour l’API publique Forecast.Solar utilisée par l’écran. Internet et une date correcte sont nécessaires. L’activation envoie au service la position et les caractéristiques des panneaux. Les mesures locales du DEYE continuent à fonctionner sans cette prévision.

### Comment alterner le bandeau et changer les 5 secondes ?

Sous les deux courbes, toucher **Alternance**. Pour une valeur fixe, choisir **Aujourd’hui** ou **Demain**. Dans **Réglages > Bandeau principal**, choisir Alternance puis régler **Alternance (s)**, de **1 à 300 secondes**. La valeur initiale est **5 secondes**. Le choix et la durée sont mémorisés ; les deux courbes restent visibles. La page Web propose les mêmes options.

### Les kWh indiquent-ils ce qu’il reste à produire ?

Non : ils représentent la prévision de **la journée entière**. La courbe indique la puissance prévue en kW à chaque heure. Les ombres, l’orientation, l’inclinaison et la météo réelle peuvent expliquer un écart avec la production mesurée. Pour un toit à plusieurs orientations, répartir les panneaux entre les huit expositions disponibles.

### Pourquoi la courbe est-elle indisponible alors que les mesures fonctionnent ?

Vérifier d’abord Internet, la date, l’activation et les paramètres solaires. Un écran connecté à un AP de logger isolé peut lire le DEYE sans joindre Forecast.Solar. Le service est consulté une fois par heure ; les données trop anciennes sont retirées. `--` ou **Courbe indisponible** ne signifie pas une production prévue nulle.

### Existe-t-il un écran plus grand ?

Oui, le même logiciel existe pour un écran Guition de **10,1 pouces** (1280 × 800), avec un affichage redessiné. Il n’a pas de relais et se met à jour par USB, avec l’assistance. Les autres formats ne sont pas pris en charge. L’écran affiche une prévision de production solaire, pas une météo générale.

## Affichage et heure

### L’écran devient noir ou se rallume tout seul : panne ou veille ?

Vérifier la veille horaire, la durée de réveil, l’heure et le fuseau. Le premier toucher réveille sans appuyer sur le bouton situé dessous. La veille coupe le rétroéclairage, pas les lectures ni le Web. Un ancien problème de réveils/appuis fantômes a reçu un correctif : relever la version et mettre à jour avec la bonne procédure avant de conclure à une panne matérielle.

### Comment baisser la luminosité ?

Ouvrir la page Web de l’écran, puis le lien **Luminosité avancée**. Essayer un niveau pendant 30 secondes et le confirmer s’il reste lisible. Sans ce réglage, l’écran reste à pleine luminosité.

### Peut-il fonctionner sans mise à l’heure Internet ?

Les mesures locales restent possibles. Utiliser le réglage manuel de date/heure ; après une coupure d’alimentation, le refaire si NTP est absent. Une heure fausse peut perturber veille, tarifs et énergies journalières estimées. Pour la France métropolitaine, vérifier **Europe/Paris**.

<a id="demande-aide"></a>
## Demander de l’aide

Envoyer en une fois : modèle complet DEYE, modèle/firmware logger, version Moniteur Énergie, mode réseau (box/AP/Ethernet/mesh), message exact, changement récent et photos comparées écran/LCD. À partir de la version 6.1.10, joindre le **rapport SAV** de la page **Diagnostic** : il ne contient ni mot de passe, ni nom de réseau, ni numéro de série. N’envoyer l’export JSON que si l’assistance le demande. Ne pas publier mots de passe, QR codes d’accès, numéros d’appareil ou coordonnées privées. [Liste détaillée](MISE_A_JOUR_ECRAN_GITHUB.md#demander-de-laide-sans-multiplier-les-échanges).

Les cas de compatibilité inconnue, de données incohérentes persistantes et de raccordement secteur doivent être examinés pour le matériel concerné. Une lecture trouvée dans un menu ne suffit pas à valider toute l’installation.

## Où retrouver les fonctions demandées en assistance ?

**Tempo** affiche les couleurs et tarifs ; les règles se trouvent dans **Pilotage**. Pour une recharge de nuit, vérifier le matériel piloté, les conditions horaires, la cible et la fin de règle avant activation. La prévision solaire attend une **inclinaison en degrés**, pas une pente en pourcentage : **33 % ≈ 18,3°**, tandis que **33° ≈ 65 %**.

Pour un accès distant, deux onduleurs ou une passerelle supplémentaire, demander une validation pour les références exactes. La présence d’une marque dans un menu ne confirme pas les lectures de toutes ses variantes.
