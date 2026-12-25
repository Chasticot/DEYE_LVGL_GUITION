# Guide utilisateur — Moniteur Énergie

**Pour commencer :** [Fiche rapide Wi-Fi + logger](DEMARRAGE_RAPIDE.md) · [Une page à imprimer](pdf/DEMARRAGE_RAPIDE.pdf).

**Première utilisation ou blocage ?** [Commencer par le parcours débutant illustré](DEMARRAGE_SIMPLE.md) · [PDF pas à pas](pdf/DEMARRAGE_SIMPLE.pdf).

**Documentation mise à jour le 26 décembre 2026 pour la version 6.1.21. Dernière version des écrans 4 Mo : 4.10.4.** [Nouveautés depuis la 4.9.2](NOUVEAUTES.md) · [Guide complet des menus](GUIDE_UTILISATEUR_V3.md) · [Mémo de démarrage](RECAP_UTILISATEURS_V3.md) · [Guide en PDF](pdf/GUIDE_UTILISATEUR_V3.pdf).

Le guide suit les six rubriques des menus : Installation, Énergie, Pilotage, Réseau / Heure, Écran et Système. Les captures sont rendues par le logiciel de l’écran avec des données d’exemple.

Ce guide explique comment mettre en route et utiliser l’écran Moniteur Énergie, appelé Moniteur Énergie dans les anciennes notices, au quotidien. Il concerne l’écran tactile, sa page accessible depuis un téléphone ou un ordinateur et les fonctions optionnelles de recharge.

**Si votre écran affiche déjà les bonnes mesures, vous pouvez l’utiliser directement. Il n’est pas nécessaire de le réinstaller.**

[Questions fréquentes et dépannage par symptôme](FAQ_ECRAN.md) · [Mémo de démarrage](RECAP_UTILISATEURS_V3.md).

## Commencer en images

![Les cinq étapes : alimentation, Wi-Fi, modèle DEYE, logger, vérification.](images/demarrage/parcours-demarrage.svg)

Suivre les étapes dans l’ordre. Chaque étape est détaillée ci-dessous ; les options de borne et de relais peuvent attendre.

**Comment lire les images :** les captures proviennent des aperçus créés pendant le développement. Leur thème, leurs libellés et leur version peuvent varier selon votre écran. Les IP, numéros, dates et mesures affichés sont des **exemples de démonstration à ne pas recopier**. Les schémas expliquent le principe et ne représentent pas les branchements électriques. Cliquer sur une image pour l’agrandir.

## Trouver rapidement une réponse

- [Vérifier la compatibilité](#vérifier-la-compatibilité-avant-de-commencer).
- [DL1000B : activer Modbus TCP et demander le firmware 1.7.2 minimum](GUIDE_DL1000B_MODBUS_TCP.md).
- [Alimentation et installation physique](#alimenter-et-installer-lécran).
- [Première utilisation : connecter l’écran](#première-utilisation--connecter-lécran).
- [Connexion directe au logger, sans box](#connexion-directe-au-logger-sans-box).
- [Faire apparaître les mesures de l’onduleur](#faire-apparaître-les-mesures-de-londuleur).
- [Comprendre le tableau de bord](#comprendre-le-tableau-de-bord).
- [Prévision solaire et alternance du bandeau](#prévision-solaire).
- [Se repérer dans les menus](#se-repérer-dans-les-menus).
- [Configurer une borne de recharge](#configurer-une-borne-de-recharge).
- [Régler l’affichage et l’heure](#régler-laffichage-et-lheure).
- [Ouvrir l’écran sur un téléphone et sauvegarder ses réglages](#ouvrir-lécran-sur-un-téléphone-ou-un-ordinateur).
- [Mettre l’écran à jour](#mettre-lécran-à-jour).
- [Passer de la version 4 à la version 6](#passer-de-la-version-4-à-la-version-6).
- [Revenir à l’ancienne version](#après-linstallation--garder-ou-annuler-la-nouvelle-version).
- [Remettre les réglages à zéro](#remettre-les-réglages-à-zéro).
- [Résoudre les problèmes courants](#résoudre-les-problèmes-courants).

## Vérifier la compatibilité avant de commencer

Préparer la **référence complète de l’onduleur**, la **référence du logger**, sa version si disponible et la version du logiciel de l’écran. Une photo de la plaque DEYE et du logger permet de lever les doutes. L’apparence d’une antenne ou d’une prise USB ne suffit pas à identifier toutes les variantes.

| Logger | Choix dans l’écran | État et points à vérifier |
| --- | --- | --- |
| LSW3 / LSW5 | LSW — Solarman V5 | Retours de fonctionnement avec ces familles. Vérifier le numéro du logger et l’accès local. |
| LSE, notamment LSE3 Ethernet | LSE — Ethernet Modbus TCP | Fonctionnement testé sur LSE3. Le logger peut être câblé à la box tandis que l’écran utilise le Wi-Fi du même réseau local. |
| DL1000B / DL1000B-WIFI, notamment les nouveaux modules USB | DL1000B — Modbus TCP | **Fonctionnement confirmé avec notre écran par un retour utilisateur.** Préparer le DL1000B-WIFI avec firmware **1.7.2 minimum**, Modbus TCP local activé et port **502**. [Activation pas à pas avec captures](GUIDE_DL1000B_MODBUS_TCP.md). |

La présence de données dans DeyeCloud ou Solarman ne prouve pas que le logger autorise la lecture locale. Pour le **DL1000B-WIFI**, ouvrir **Advanced Settings**, choisir le lien adapté (**Link1 ou Link2**), puis **Enable > Protocol : Modbus Tcp > Mode : Default > Confirm**, laisser le logger redémarrer, puis configurer l’écran sur **502**. Un fonctionnement est rapporté sur **Link1** : conserver ce choix si les mesures arrivent. La capture Link2 illustre une autre configuration ; conserver les réglages du lien cloud s’il est utilisé. Si le firmware est ancien ou si l’option manque, demander à Deye une mise à jour **1.7.2 minimum**. Le [mode opératoire illustré](GUIDE_DL1000B_MODBUS_TCP.md) contient les captures, les vérifications et le message à envoyer. La confirmation reçue le 29 octobre 2026 ne vaut pas validation de toutes les variantes et commandes ; le modèle d’onduleur reste à vérifier.

Le catalogue couvre des familles DEYE, avec des fonctions et des états de validation différents. Relever tous les suffixes de la plaque : AM2, AM3, SM2, BM3, -P… Un profil disponible ne prouve pas que chaque fonction et chaque firmware d’onduleur ont été testés.

L’écran concerne le suivi d’un **onduleur hybride DEYE pris en charge**. Une installation constituée uniquement de micro-onduleurs, une batterie autonome ou une autre marque ne devient pas compatible parce qu’elle utilise aussi une application Solarman. Les sources APsystems/Shelly hors DEYE et les batteries externes non intégrées ne sont pas automatiquement récupérées. [Détails et limites](FAQ_ECRAN.md#compatibilité-et-fonctions).

## Alimenter et installer l’écran

![Alimentation : USB 5 V si prévu ; 230 V uniquement sur la variante équipée et avec bornes protégées.](images/demarrage/alimentation.svg)

**Avant de brancher :** regarder le dos de votre écran et son marquage. Une façade identique ne garantit pas les mêmes entrées. Le schéma ne montre pas le câblage des bornes. Et la boîte doit être adaptée au dos de votre variante.

| Variante matérielle | Alimentation |
| --- | --- |
| Écran USB sans module secteur | Alimentation USB **5 V** adaptée, par exemple un chargeur de téléphone et un câble compatibles. |
| Variante équipée d’une alimentation secteur intégrée | USB-C **ou** entrée 230 V prévue par le fabricant, selon la version. Vérifier le matériel et son marquage avant raccordement. |

L’écran n’a pas de batterie intégrée. Une powerbank peut l’alimenter en USB 5 V, mais aucune autonomie chiffrée n’est garantie : elle dépend de la batterie, du Wi-Fi, de la luminosité et du câble. Le fonctionnement reste alimenté même quand le rétroéclairage est en veille.

Sur une version 230 V, les borniers arrière peuvent rester accessibles. Ils doivent être protégés dans un montage adapté ; l’écran ne doit pas être posé avec des bornes secteur accessibles. Faire réaliser le raccordement secteur par une personne compétente. Ne jamais appliquer 230 V à une entrée USB ou à une variante uniquement USB.

Pour l’encastrement, les boîtes rondes courantes ne conviennent pas nécessairement. Vérifier **largeur, hauteur, profondeur, fixation, place des fils et protection des bornes** sur la variante exacte avant d’acheter une boîte carrée ou un support. Les versions USB, un relais et trois relais n’ont pas forcément le même dos. Aucune cote universelle ni support imprimé 3D n’est validé ici. Ne pas forcer les clips du capot ; toute manipulation se fait appareil débranché. Le comportement thermique dans une boîte étanche n’a pas été caractérisé : ne pas présenter ce montage comme validé.

## Première utilisation : connecter l’écran

1. Allumer l’écran et ouvrir les paramètres avec le bouton de configuration.
2. Choisir **RÉSEAU / HEURE**, puis **WIFI / RÉSEAU**.
3. Toucher **SCAN**, choisir le réseau Wi-Fi de la maison et saisir son mot de passe.
4. Sauvegarder, puis laisser l’écran redémarrer si demandé.
5. Revenir dans la page Wi-Fi pour vérifier qu’une adresse IP est affichée. Cette adresse permet aussi d’ouvrir l’écran dans le navigateur d’un téléphone ou d’un ordinateur.

Utiliser un Wi-Fi **2,4 GHz**. Depuis les versions 4.10.3 et 6.0.10, l’écran mémorise jusqu’à **cinq réseaux** : **+ AJOUTER** en ajoute un, la flèche change l’ordre et la croix en oublie un. Si le Wi-Fi est perdu, l’écran les essaie dans l’ordre. Sur une version antérieure, refaire **SCAN**, choisir le nouveau nom, saisir son mot de passe puis **SAUVEGARDER**.

L’écran et le module de communication de l’onduleur doivent pouvoir communiquer sur le **même réseau local**. Ils peuvent être sur des points d’accès différents, ou le logger en Ethernet, à condition que ce réseau permette les échanges entre eux. Un répéteur en mode routeur, un réseau invité ou l’isolation des clients peut empêcher la liaison, même si les deux appareils ont accès à Internet. Pour le premier essai, rapprocher l’écran du point d’accès et simplifier le réseau.

L’accès à Internet sert notamment à consulter les mises à jour, à synchroniser l’heure et à recevoir les informations Tempo et les prévisions solaires. Les mesures de l’onduleur passent par le réseau local.

### Deux IP et deux numéros à ne pas confondre

![Le logger et l’écran ont chacun leur IP sur le réseau de la maison. Le téléphone ouvre l’IP de l’écran.](images/demarrage/reseau-maison.svg)

**À retenir :** dans CONNEXION / LOGGER, on renseigne l’adresse du logger. Dans le navigateur du téléphone, on ouvre l’adresse de l’écran. Les adresses dessinées sont fictives ; relever les vôtres.

| Information | Utilisation |
| --- | --- |
| Référence DEYE | Choix du modèle dans **MON ONDULEUR**. Ce n’est pas un numéro de série. |
| Numéro de série du logger | Identification du module dans **CONNEXION / LOGGER**. Ne pas utiliser le numéro de l’onduleur à sa place. |
| IP du logger | Adresse où l’écran lit les mesures. |
| IP de l’écran | Adresse à ouvrir sur le téléphone/PC pour la page Web, la sauvegarde et l’OTA. |

Les IP données dans cette notice sont des exemples. Sur le réseau de la maison, relever l’adresse **STA/LAN du logger** dans la box ou dans sa page locale, et non son adresse AP de configuration. Une réservation DHCP dans la box aide à garder une adresse stable.

## Connexion directe au logger, sans box

![Sans box : le logger LSW crée le Wi-Fi AP que rejoignent l’écran et le téléphone.](images/demarrage/reseau-sans-box.svg)

**AP** signifie ici que le logger crée son propre Wi-Fi. L’écran se connecte à ce Wi-Fi pour lire les mesures ; le téléphone le rejoint pour ouvrir la page de l’écran.

Ce mode a été utilisé avec un logger **LSW disposant de son propre point d’accès Wi-Fi**. Il ne constitue pas une validation de tous les LSE/DL1000B ou de toutes les variantes AP.

1. Près du logger, vérifier d’abord avec un téléphone qu’il est possible de rejoindre son réseau **AP…**, avec le mot de passe de son étiquette ou de sa notice.
2. Sur l’écran, ouvrir **RÉSEAU / HEURE > WIFI / RÉSEAU**, scanner, choisir ce même réseau AP et sauvegarder le mot de passe.
3. Choisir le modèle DEYE et le mode **LSW**. Renseigner le vrai numéro du logger.
4. Utiliser l’IP AP de ce logger. Sur les LSW concernés, l’adresse habituelle est **10.10.100.254** ; la vérifier dans sa notice ou sa page de configuration. Ne pas la recopier pour un autre matériel.
5. Vérifier la réception des mesures et régler manuellement la date et l’heure si Internet est absent.

Le réseau AP peut signaler « pas d’accès Internet » : cela n’empêche pas les mesures locales. Pour ouvrir la page Web de l’écran, le téléphone doit rejoindre ce même réseau AP et utiliser **l’IP de l’écran**, pas 10.10.100.254. Les mises à jour GitHub, NTP, Tempo et la prévision solaire nécessitent Internet. Pour mettre à jour, utiliser temporairement le réseau de la maison ou envoyer depuis un PC/téléphone le fichier OTA téléchargé auparavant, si la page Web locale reste joignable.

Il s’agit du même firmware que pour le réseau de la maison : aucun programme spécial « sans box » n’est nécessaire. Pour revenir à la box, reconnecter l’écran et le logger au réseau local voulu, puis vérifier de nouveau l’IP du logger. Pour une installation stable, privilégier le réseau de la maison quand sa couverture permet de joindre les deux appareils.

## Reconnexion automatique du Wi-Fi

Depuis la 4.6.3, après une perte du Wi-Fi, l'écran laisse cinq secondes à la reconnexion du pilote, puis relance une connexion avec les identifiants enregistrés. Si le routeur reste indisponible, il recommence toutes les 30 secondes, sans limite de durée. Au démarrage et après un scan manuel, la première tentative dispose de 30 secondes.

La **4.7.2** renforce la récupération après plusieurs tentatives infructueuses et détecte une liaison perdue malgré un ancien état « connecté ». Cette récupération ne demande pas Internet. Des retours de fonctionnement en direct au logger existent ; ils ne garantissent pas tous les scénarios de coupure, de reprise et toutes les variantes de logger.

Les paramètres DHCP ou IP fixe sont conservés et l'interface reste utilisable pendant l'attente. Un scan manuel suspend les relances, puis la connexion reprend à sa fin. Les lectures réseau reprennent par leurs tâches habituelles dès que le Wi-Fi revient. La récupération automatique d'une nouvelle adresse du logger reste limitée au mode LSW/V5.

## Faire apparaître les mesures de l’onduleur

### 1. Ouvrir le bon menu

![Menu DEYE / SOLARMAN avec MON ONDULEUR puis CONNEXION / LOGGER.](images/demarrage/menu-deye.png)

Toucher d’abord **MON ONDULEUR**, puis revenir ici pour **CONNEXION / LOGGER**. **PRODUCTION SOLAIRE / GEN** sert ensuite aux sources supplémentaires. Les registres avancés ne sont pas nécessaires pour démarrer.

### 2. Choisir la puissance et la référence

![Page MON ONDULEUR : puissance, référence sur l’étiquette et bouton APPLIQUER / REDÉMARRER.](images/demarrage/mon-onduleur.png)

Lire la plaque de l’onduleur : choisir la **puissance** en haut, puis la **référence et ses suffixes**. Vérifier le récapitulatif avant d’appliquer. Le 12 kW illustré est un exemple, pas le choix à faire pour tous les écrans. Le bouton peut être grisé si le modèle choisi est déjà actif.

### 3. Renseigner la connexion au logger

![Page de connexion LSW : type de logger, IP, port, unité, numéro, recherche et sauvegarde.](images/demarrage/connexion-lsw.png)

**Capture de démonstration : ne recopier ni l’IP 192.168.255.254 ni le numéro 4294967295.** Ils proviennent du simulateur ; le message « numéro vérifié » concerne cet exemple. Utiliser les informations de votre propre logger.

Sur cette page, lire de haut en bas :

1. **Type de logger** : choisir la famille du module réellement installé.
2. **Adresse IP du logger** : son adresse sur le réseau que vous utilisez.
3. **Port / unité** : conserver les valeurs adaptées à votre installation.
4. **Numéro de série du logger** : celui du module, pas celui du DEYE.
5. **RECHERCHER**, vérifier la réponse, puis **SAUVEGARDER**.

### Procédure complète

Le **logger** est le module de communication branché sur l’onduleur. Son numéro de série est celui à renseigner dans les réglages de connexion ; il peut être différent du numéro de série de l’onduleur lui-même.

1. Dans **Installation > Mon onduleur**, choisir la puissance et la référence exacte, puis **APPLIQUER / REDÉMARRER** et confirmer.
2. Ouvrir **Installation > Connexion / logger**.
3. Choisir le type de module : **LSW**, **LSE** ou **DL1000B**, selon l’équipement installé. Pour un DL1000B-WIFI, activer d’abord le Modbus TCP du logger selon le [pas-à-pas illustré](GUIDE_DL1000B_MODBUS_TCP.md).
4. Renseigner le vrai numéro du logger. Les lettres sont acceptées pour le DL1000B.
5. Toucher **RECHERCHER**. La recherche peut prendre plusieurs minutes ; les mesures peuvent être momentanément suspendues.
6. Vérifier l’adresse trouvée, puis sauvegarder.

Si le résultat indique **numéro non vérifié**, ouvrir **RESULTATS** et choisir explicitement le bon module avant de sauvegarder. Une réponse sur le réseau ne suffit pas toujours à identifier son numéro.

![Résultats de recherche : avertissement numéro non vérifié, liste d’IP et bouton CHOISIR CETTE IP.](images/demarrage/resultats-recherche.png)

**Cas particulier illustré : une réponse Modbus TCP ne vérifie pas le numéro.** Identifier l’équipement avant de toucher **CHOISIR CETTE IP**, revenir à la page précédente et sauvegarder. Cet aperçu ne prouve pas la compatibilité d’un DL1000B réel.

Si vous connaissez déjà l’adresse IP du logger, vous pouvez la saisir directement. Les ports proposés sont **8899 pour LSW**, **8899 pour LSE** et **502 pour DL1000B** ; conserver un port différent si votre équipement a été configuré ainsi. L’unité doit correspondre à l’adresse de communication configurée sur l’onduleur. Si ces informations ne sont pas connues, les demander à l’installateur.

Après redémarrage, attendre l’arrivée des mesures et les comparer à celles de l’afficheur de l’onduleur. Une erreur de modèle ou de connexion doit être corrigée avant d’interpréter les valeurs.

Avec un logger **LSW / Solarman V5** dont le vrai numéro est enregistré, l’écran peut retrouver automatiquement son adresse IP après une perte durable de connexion. Pour une connexion TCP, vérifier l’adresse et les paramètres dans ce menu si la liaison est perdue.

## Choisir le modèle et les sources de production

Choisir **Installation > Mon onduleur**, puis la **puissance** et la **référence exacte** de l’étiquette, suffixes compris. Vérifier le récapitulatif, toucher **APPLIQUER / REDÉMARRER** et confirmer. Le Web propose aussi une recherche par fragments.

Le catalogue et les références sélectionnables dépendent de la version installée. Les profils expérimentaux sont signalés à confirmer et certaines anciennes références peuvent n’être conservées que pour reprendre leurs sauvegardes. Les voies PV, le nombre de MPPT et les fonctions proposées suivent le modèle choisi. Les réglages existants par référence sont conservés. Les SG06 expérimentaux et les fonctions non vérifiées restent signalés à confirmer. Comparer les mesures au LCD de l’onduleur.

Dans **DEYE / SOLARMAN > PRODUCTION SOLAIRE / GEN**, choisir **Automatique**, **Port non utilisé**, **Appareils pilotés (SmartLoad)**, **Production solaire supplémentaire** ou **Groupe électrogène**. Le mode automatique lit le réglage de l’onduleur ; une réponse absente ou périmée reste « à préciser ». Ces choix adaptent l’écran sans changer le mode de l’onduleur.

La production solaire supplémentaire peut être cumulée avec PV si son énergie n’est pas déjà incluse dans PV Daily. Le groupe électrogène n’est jamais ajouté au solaire. Les fonctions et voies absentes sont masquées. Le choix de borne reste explicite.

Si la référence exacte manque, vérifier la version de l’écran et la dernière mise à jour. Ne pas choisir au hasard un modèle de même puissance : monophasé, triphasé et haute tension n’ont pas forcément les mêmes registres. Faire confirmer un profil de remplacement avant de modifier des coefficients ou d’activer une commande.

Pour des micro-onduleurs **raccordés au port GEN du DEYE**, sélectionner **Production solaire supplémentaire** (ou **GEN MO** sur une ancienne version), puis l’option de cumul GEN + PV si souhaitée. **Sauvegarder** et vérifier après redémarrage. Cela adapte l’affichage, sans reconfigurer physiquement le port de l’onduleur. Une production raccordée ailleurs n’est pas automatiquement une mesure GEN. Ne pas détourner une ligne PV pour afficher GEN quand l’option prévue est disponible.

![Menu GEN : Production solaire supplémentaire, voies PV et option Ajouter GEN au solaire.](images/demarrage/production-gen.png)

Pour des micro-onduleurs **déjà raccordés au port GEN du DEYE**, choisir **Production solaire supplémentaire**. Activer **Ajouter GEN au solaire** seulement si le cumul est souhaité, puis **ENREGISTRER**. Dans cette capture, le cumul est désactivé. Ne pas l’activer pour un groupe électrogène.

Le total instantané en W et le total journalier en kWh sont deux réglages/mesures distincts. Éviter de compter GEN deux fois si le compteur solaire du DEYE l’inclut déjà. Un préfixe **~** signale une énergie estimée par l’écran. L’absence d’un compteur GEN valide ne signifie pas une production nulle.

[Notes historiques 4.7.0](GUIDE_UNIFIE_4.7.0.md) · [FAQ GEN, coefficients et valeurs incohérentes](FAQ_ECRAN.md#mesures-et-production).

## Comprendre le tableau de bord

![Repères du tableau de bord : PV, batterie, réseau, maison ; différence entre W et kWh.](images/demarrage/lire-mesures.svg)

**Exemple simple :** 1 000 W pendant une heure correspondent à 1 kWh. Une puissance instantanée et un cumul du jour ne se comparent donc pas directement. La disposition réelle et les rubriques visibles dépendent du modèle.

| Indication | Ce qu’elle signifie |
| --- | --- |
| **PV / solaire** | Production des panneaux solaires. |
| **PV auj. / PV dem.** | Prévision de l’énergie totale d’aujourd’hui ou de demain, si l’option solaire est activée. Toucher pour ouvrir les courbes. |
| **Batterie / SOC** | Niveau de charge de la batterie en pourcentage, avec sa tension, son courant en ampères et sa puissance. |
| **Réseau** | Échanges d’électricité avec le réseau public, avec les kWh injectés et soutirés du jour. |
| **Maison / consommation** | Électricité utilisée par l’installation. |
| **W ou kW** | Puissance à cet instant. 1 kW correspond à 1 000 W. |
| **kWh / JOUR** | Quantité d’énergie cumulée sur la journée. |
| **GEN / SMARTLOAD** | Entrée ou sortie supplémentaire selon le modèle et les réglages de l’installation. |
| **Voiture** | État de la recharge lorsque cette fonction a été configurée. |

Un tiret ou une indication indisponible signifie que l’écran ne dispose pas d’une mesure exploitable. Cela ne signifie pas forcément zéro.

Certaines informations dépendent du modèle d’onduleur, des équipements présents et de leur communication. Les compteurs journaliers dépendent aussi d’une heure correcte.

## Prévision solaire

Ouvrir **Réglages > Énergie > Prévision solaire**. Sur les premières versions, utiliser **CONFIGURATION > PRÉVISION SOLAIRE**. Renseigner la latitude et la longitude communes, puis jusqu'à **huit expositions**, chacune avec sa puissance en kWc, son inclinaison et son orientation. Laisser les groupes inutilisés à **0 kWc**. Les prévisions sont additionnées. Activer et sauvegarder. Le téléphone peut aussi ouvrir **Prévision solaire** depuis la page Web de l’écran.

![Deux courbes de prévision et choix Aujourd’hui, Demain ou Alternance pour le bandeau.](images/solaire/courbes-alternance.png)

**Aperçu de démonstration :** les valeurs affichées ne sont pas celles de votre installation. La courbe montre la puissance prévue en **kW** selon l’heure ; le nombre en **kWh** correspond à la journée complète, pas à l’énergie restante.

Toucher **PV auj. / PV dem.**, entre l’heure et les paramètres, ouvre les courbes d’aujourd’hui et de demain. Les boutons **Aujourd’hui**, **Demain** et **Alternance** choisissent ce qui apparaît dans le bandeau. Les deux courbes restent visibles et le choix est mémorisé.

En mode Alternance, le bandeau change toutes les **5 secondes par défaut**. Dans **Réglages > Bandeau principal**, la durée **Alternance (s)** se règle de **1 à 300 secondes**. La page Web propose le même réglage, appliqué sans redémarrage.

Le service Forecast.Solar ne demande **ni compte ni clé API**. L’écran doit avoir Internet et une date correcte ; un AP de logger isolé ne suffit pas. L’activation transmet au service la position et les caractéristiques saisies. Les ombres locales peuvent rendre l’estimation différente de la production réelle. Une courbe indisponible n’est pas une production nulle.

Depuis la 4.10.4 et la 6.0.6, la production mesurée du jour s’affiche sur la même courbe que la prévision. Une carte microSD permet de la retrouver après un redémarrage.

[Configurer les panneaux et lire les courbes pas à pas](GUIDE_PREVISION_SOLAIRE.md).

## Se repérer dans les menus

Ouvrir **RÉGLAGES** puis choisir la rubrique :

| Menu | Utilisation |
| --- | --- |
| **INSTALLATION** | Onduleur, logger, sources PV1 à PV8 et passerelles. |
| **ÉNERGIE** | Production par source, prévision solaire, historique et microSD ; économies en euros à partir de la 6.1.19. |
| **PILOTAGE** | Borne de recharge, tarifs, Time of Use, anticipation batterie et relais. |
| **RÉSEAU / HEURE** | Wi-Fi, réseau local, date, heure et fuseau. |
| **ÉCRAN** | Thème et horaires, veille et réveil tactile, luminosité si elle est activée, vues de l’accueil en version 6. |
| **SYSTÈME** | Mise à jour, sauvegarde des réglages, diagnostic, réglages avancés ; remise à zéro et mode démo à partir de la 6.1.10. |

Sur les anciennes versions, ces fonctions peuvent être regroupées sous **CONFIGURATION** avec les libellés DEYE / SOLARMAN, VÉHICULE ÉLECTRIQUE ou AFFICHAGE.

**RETOUR** quitte la page. **SAUVEGARDER**, **ENREGISTRER** ou **APPLIQUER** valide les modifications selon la page. Laisser le redémarrage se terminer lorsqu’il est annoncé.

Les menus de registres et de coefficients servent à adapter les mesures à un matériel particulier. Pour une utilisation courante, conserver les valeurs prévues pour le modèle choisi ; les modifier avec les informations de l’installateur si nécessaire.

## Configurer une borne de recharge

Si vous n’utilisez pas la fonction de recharge de l’écran, choisir **Aucune**.

Ouvrir **Réglages > Pilotage > Borne de recharge**, choisir le système puis appliquer et laisser redémarrer. Sur les anciennes versions, utiliser **VÉHICULE ÉLECTRIQUE > ACTIVATION / TARIFS** :

| Choix | Équipement concerné |
| --- | --- |
| **Aucune** | Utilisation du suivi Deye sans pilotage d’une borne par l’écran. |
| **LoRa compatible Deye** (version 4) | Borne pilotée par l’onduleur, sur un profil pris en charge, après validation de la liaison et déverrouillage des écritures. Ne pas changer de modèle au hasard pour activer cette fonction. |
| **Deye LoRa + Wi-Fi** (version 6) | L’onduleur pilote la borne en LoRa et l’écran lit ses mesures par son logger Wi-Fi. |
| **Borne Deye Wi-Fi** (bêta) | Borne SUN-EVSE lue et commandée par son logger Wi-Fi, sans mode Solaire. Surveiller la borne lors des premiers essais. |
| **Vetronic WB01** | Borne WB01 accompagnée de la passerelle ESP32 compatible avec ce projet. |
| **V2C Trydan / Pro** | Pilotage local selon les fonctions exposées par la borne. [Notice V2C](GUIDE_V2C_TRYDAN_BETA.md). |
| **Tesla Gen 3 Wi-Fi** | Suivi uniquement ; les commandes et tarifs restent dans l’application Tesla. [Notice Tesla](GUIDE_TESLA_GEN3_WIFI.md). |

Après le redémarrage, ouvrir la page de la borne. Pour une WB01, renseigner l’adresse IP de sa passerelle. La configuration de cette passerelle reste distincte de celle de l’écran.

Les modes disponibles dépendent du système choisi. Ils permettent notamment d’arrêter la charge, de demander une charge immédiate ou d’utiliser le solaire. Avec WB01, **Rendre la main à la borne** permet de la laisser fonctionner de façon autonome.

Changer le choix de borne ou désactiver son utilisation dans l’écran n’arrête pas une charge déjà en cours. Pour arrêter une charge, utiliser d’abord sa commande d’arrêt.

Les horaires et tarifs doivent être vérifiés dans les réglages. Ils ne prennent pas automatiquement le contrôle de toutes les charges lancées depuis un autre appareil.

## Régler l’affichage et l’heure

**Menus récents : Réglages > Écran** pour le thème et la veille ; **Réseau / Heure > Date / Heure / Fuseau UTC** pour l’horloge. Les anciens chemins ci-dessous permettent de retrouver ces réglages sur les versions précédentes.

Dans **Réglages > Écran > THÈME / HORAIRES**, choisir le thème clair ou sombre et l'alternance horaire souhaitée.

**Luminosité :** ouvrir la page Web de l’écran, puis le lien **Luminosité avancée**. Essayer un niveau pendant 30 secondes et le confirmer s’il reste lisible. Une case ajoute le réglage dans **Réglages > Écran > Luminosité**. Sans ce réglage, l’écran reste à pleine luminosité.

Dans **Réglages > Écran > VEILLE HORAIRE**, activer la veille et régler un créneau, puis activer le second uniquement si nécessaire. Les deux peuvent traverser minuit. Le LCD et le rétroéclairage s'éteignent ; le tactile reste actif et un toucher confirmé les réveille temporairement selon le délai configuré. Le premier toucher ne commande aucun bouton. Voir le [guide complet de veille](GUIDE_VEILLE_HORAIRE.md).

![Veille : deux créneaux configurés ; leurs horaires sont des exemples.](images/demarrage/veille-horaire.png)

**Écran noir à heure fixe ?** Vérifier cette page. L’interrupteur en haut active la veille ; choisir les horaires et la durée du réveil au toucher, puis **ENREGISTRER**. La veille coupe l'affichage et le rétroéclairage, pas les lectures ni la page Web. Sans heure valide, l'écran reste allumé. Les horaires montrés sont des exemples.

Dans **RÉSEAU / HEURE > HEURE / NTP**, vérifier le fuseau et la synchronisation. Pour la France métropolitaine, utiliser **Europe/Paris**.

Sans synchronisation Internet, choisir **RÉGLER L’HEURE MANUELLEMENT**, saisir la date et l’heure locales, puis appliquer. Après une coupure d’alimentation, régler de nouveau l’heure si elle ne peut pas se synchroniser automatiquement.

![Heure sans Internet : saisir la date au format AAAA-MM-JJ, l’heure HH:MM puis APPLIQUER.](images/demarrage/heure-manuelle.png)

**Sans Internet :** entrer la date du jour et l’heure locale dans les deux cases, puis **APPLIQUER**. La date et l’heure de la capture sont fictives. Après une coupure, vérifier de nouveau si la synchronisation reste indisponible.

## Ouvrir l’écran sur un téléphone ou un ordinateur

1. Connecter le téléphone ou l’ordinateur au réseau de la maison.
2. Relever l’adresse IP de l’écran dans sa page Wi-Fi.
3. Saisir cette adresse dans la barre d’adresse du navigateur, par exemple `http://192.168.1.50` en remplaçant l’exemple par l’adresse réelle.
4. Si une identification est demandée, utiliser le compte configuré pour l’écran.

La page Web propose les mêmes six rubriques et donne accès à la configuration, au tableau de bord et aux outils de diagnostic.

Pour conserver une copie des réglages, utiliser l’**export de configuration JSON** avant une mise à jour ou un changement important. Depuis la 4.9.2, il inclut aussi les quatre passerelles PV5-PV8, leurs clés et jetons, ainsi que la famille Sofar et les inversions de signe. **Garder ce fichier privé.** Il ne contient ni le mot de passe Wi-Fi ni les identifiants Web, ni les archives CSV de la carte SD. Les anciens exports restent acceptés et ne remplacent pas les nouveaux réglages lorsqu’ils sont absents du fichier. Importer un fichier correspondant au modèle d’onduleur choisi.

## Mettre l’écran à jour

La version actuelle est la **6.1.21** (écran 16 Mo). La **4.10.4** est la dernière version des écrans 4 Mo : elle ne reçoit plus de nouvelles fonctions, seulement une correction si un problème l’exige. Le numéro affiché dans **Réglages > Système > Mise à jour** commence par **4** ou par **6**. Un écran en version 4 [passe en version 6 par USB](#passer-de-la-version-4-à-la-version-6). L’écran 10,1 pouces se met à jour par USB, avec l’assistance.

[Nouveautés](NOUVEAUTES.md) · [Parcours illustré](GUIDE_UTILISATEUR_V3.md#33-mettre-à-jour-le-logiciel-de-lécran) · [Fichiers 4 Mo](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest) · [Fichiers 16 Mo](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo/releases/latest)

Une mise à jour du logiciel **de l’écran** ne met à jour ni l’onduleur ni le logger. **OTA** signifie ici une mise à jour par le réseau.

![Trois méthodes : menu GitHub, fichier OTA sur la page Web, puis récupération USB si nécessaire.](images/demarrage/choisir-mise-a-jour.svg)

Utiliser la première méthode disponible. Un écran qui fonctionne ne demande pas une réinstallation USB.

### Depuis le menu tactile

1. Exporter les réglages depuis la page Web de l’écran.
2. Vérifier que le Wi-Fi et l’heure sont corrects, puis ouvrir **Réglages > Système > Mise à jour**. Sur une ancienne version : **CONFIGURATION > MISE À JOUR**.
3. Toucher **VÉRIFIER SUR GITHUB** (écran 4 Mo) ou **VÉRIFIER LA MISE À JOUR** (écran 16 Mo).
4. Si une nouvelle version est proposée, toucher **INSTALLER**, puis confirmer.
5. Attendre le redémarrage. À partir de la 6.1.10, répondre à la question décrite ci-dessous.

**L’écran va scintiller pendant l’installation. C’est normal. Ne pas couper l’alimentation.**

Une mise à jour compatible conserve les réglages. Un écran 16 Mo garde aussi son activation. Si une erreur apparaît, lire le message, corriger la connexion ou l’heure, puis réessayer.

### Après l’installation : garder ou annuler la nouvelle version

![Question affichée après une mise à jour : garder cette version ou revenir à l’ancienne.](images/menus/question-mise-a-jour-sombre.png)

À partir de la version 6.1.10, l’écran redémarre et demande s’il fonctionne correctement. La question apparaît dès l’installation de cette version.

| Réponse | Résultat |
| --- | --- |
| **OK, GARDER CETTE VERSION** | La nouvelle version est gardée tout de suite. |
| **REVENIR A L'ANCIENNE VERSION** | Après confirmation, l’écran redémarre sur la version précédente. Les réglages sont conservés. |
| Aucune réponse | La version est gardée après 90 secondes de fonctionnement. |
| L’écran plante avant | Il revient seul à la version précédente et l’indique sur la page **Mise à jour**. |

**Ne pas couper le courant avant d’avoir répondu** : la coupure annule la mise à jour.

### Depuis un téléphone ou un ordinateur (écran 4 Mo)

Cette méthode installe la dernière version 4. Elle ne permet pas de passer en version 6.

1. Télécharger le fichier **DEYE_V3_…_OTA.bin** de la [dernière version 4 Mo](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest).
2. Relever l’IP **de l’écran** dans sa page Wi-Fi et ouvrir cette IP en **http://** depuis le même réseau.
3. Dans le formulaire **Mise à jour OTA**, choisir le fichier .bin, puis lancer l’installation.
4. Attendre le redémarrage, puis vérifier la version et les mesures.

Ne pas envoyer un ZIP, les archives GitHub **Source code**, un bootloader, un fichier de partitions ou une image USB fusionnée. L’empreinte de chaque fichier est dans le **SHA256SUMS** de la même version.

Un écran **16 Mo** n’accepte pas de fichier par sa page Web : il télécharge lui-même un paquet signé. **Ne pas installer un fichier 4 Mo sur un écran 16 Mo, ni l’inverse.**

### Passer de la version 4 à la version 6

Ce passage est un nouveau partitionnement de la mémoire. Il augmente les capacités de l’écran et permet d’ajouter plus de fonctions. Il se fait une seule fois, par USB, avec l’assistant fourni par l’assistance. Les mises à jour suivantes se font par Wi-Fi. [Comparer les deux versions](NOUVEAUTES.md#ce-que-contient-chaque-série).

**La version 6 démarre avec une configuration neuve.** Les réglages de la version 4 ne sont pas repris : ils peuvent provoquer des conflits et des erreurs.

1. **Avant**, noter ou photographier les réglages : réseau Wi-Fi, modèle d’onduleur, type, adresse IP et numéro du logger, borne de recharge, tarifs, prévision solaire et relais.
2. Vérifier qu’aucune recharge anticipée de la batterie n’est en cours.
3. Demander l’assistant USB à l’assistance et suivre ses étapes. Garder le câble branché jusqu’à la fin.
4. Si l’écran retrouve ses anciens réglages après l’installation, ouvrir **Réglages > Système > Remise à zéro** et maintenir le bouton rouge 3 secondes.
5. Suivre l’assistant de mise en service affiché sur l’écran, puis comparer les premières mesures à celles de l’onduleur.

**Ne pas importer dans la version 6 une sauvegarde JSON faite en version 4.** Les réglages de l’onduleur et l’historique de la carte microSD ne sont pas effacés.

### Remettre les réglages à zéro

![Page de remise à zéro : ce qui est effacé et ce qui est conservé.](images/menus/remise-a-zero-page-sombre.png)

Cette fonction existe à partir de la version 6.1.10. À utiliser après le passage en version 6, ou pour un déménagement, un changement d’installation ou une configuration devenue inutilisable. **Pour un problème de Wi-Fi ou de logger, corriger seulement ce réglage.** Exporter les réglages avant.

1. **Depuis l’écran** : **Réglages > Système > Remise à zéro**, puis maintenir le bouton rouge 3 secondes.
2. **Depuis la page Web** : **Système > Sauvegarde**, puis taper **EFFACER**.
3. **Sans accès aux menus** : couper et remettre le courant 3 fois de suite, avec moins de 10 secondes allumé à chaque fois. L’écran demande confirmation. Sans réponse, il démarre normalement après 60 secondes.

La version installée, l’historique de la carte microSD et les réglages de l’onduleur sont conservés, ainsi que l’activation. L’installateur peut réserver cette fonction à son code.

### Si l’écran n’est plus joignable : récupération USB

Si le Wi-Fi fonctionne encore sur le réseau AP du logger, la page Web locale peut permettre une mise à jour même sans Internet. Si aucune page locale n’est accessible, une réinstallation USB peut être nécessaire.

Demander le **pack Windows adapté à la version et au matériel**, utiliser un câble USB de données et suivre sa notice. Lorsque ce pack contient **INSTALLER.bat**, décompresser **tout le ZIP** avant de lancer ce fichier avec l’écran raccordé. Ne pas exécuter l’installateur depuis l’archive compressée.

L’option **nouvel écran / installation complète** peut remplacer des réglages : ne pas la choisir systématiquement pour résoudre un problème Wi-Fi. Elle a été utilisée dans un dépannage précis, pas comme procédure générale. Sauvegarder avant si possible et suivre les consignes d’assistance pour l’écran concerné. Le dépôt public ne distribue pas de code source à compiler et ses archives automatiques ne sont pas ce pack USB.

## Résoudre les problèmes courants

| Problème | Vérification à faire |
| --- | --- |
| L’écran ne se connecte pas au Wi-Fi | Vérifier le réseau choisi, le mot de passe et la portée du Wi-Fi. |
| Le Wi-Fi fonctionne, mais les mesures ne s’affichent pas | Vérifier le type de logger, son adresse IP, son numéro, son port et le modèle d’onduleur. |
| La recherche ne trouve pas le logger | Vérifier qu’il est allumé et joignable sur le même réseau ; saisir son IP connue si nécessaire. |
| Plusieurs adresses sont proposées | Choisir le bon équipement dans **RESULTATS** avant de sauvegarder. |
| Une mesure affiche un tiret | Vérifier la liaison et la présence de cette mesure sur le modèle utilisé. |
| Le solaire affiche zéro la nuit | C’est normal en l’absence de production des panneaux. |
| La prévision solaire manque ou affiche `--` | Vérifier l’activation, Internet, la date et les panneaux dans PRÉVISION SOLAIRE. |
| L’heure ou les compteurs du jour sont incohérents | Vérifier le fuseau, la date et l’heure. |
| L’écran est noir à certaines heures | Vérifier la veille horaire et toucher l’écran pour le réveiller. |
| La page web ne s’ouvre pas | Vérifier l’IP actuelle de l’écran et la connexion du téléphone au réseau de la maison. |
| La mise à jour échoue | Vérifier l’accès Internet et l’heure, puis réessayer avec une alimentation stable. |
| L’écran est revenu à l’ancienne version | Le courant a été coupé avant la réponse, ou la nouvelle version a planté. Lire la page **Mise à jour**, puis réessayer. |
| L’écran redémarre en boucle | Contacter l’assistance pour une réinstallation USB. Ne pas multiplier les coupures de courant. |
| La borne n’apparaît pas ou ne répond pas | Vérifier son choix dans **ACTIVATION / TARIFS** et, pour WB01, l’IP de sa passerelle. |

Si le problème persiste, noter le modèle d’onduleur, le type de logger, la version du firmware, le message affiché et les réglages de connexion. Ces informations aideront la personne qui accompagne votre installation.

## Demander de l’aide sans multiplier les échanges

Envoyer, en une fois et de préférence en privé :

- la référence complète de l’onduleur et une photo lisible de sa plaque ;
- le modèle exact du logger, son firmware si disponible et une photo de son étiquette ;
- la version de Moniteur Énergie et le type de logger choisi dans l’écran ;
- le mode de connexion : réseau de la maison, Ethernet, répéteur/mesh ou AP du logger ;
- le symptôme précis, le message affiché, depuis quand il apparaît et ce qui a changé ;
- pour une mesure fausse, une photo de l’écran et du LCD DEYE prises au même moment ;
- le **rapport SAV** : page Web de l’écran, **Diagnostic**, **Télécharger le rapport SAV** (à partir de la version 6.1.10). Il ne contient ni mot de passe, ni nom de réseau, ni numéro de série ;
- si demandé, les résultats de **Vérifier les lectures** et l’export JSON.

Masquer les mots de passe Wi-Fi/logger, QR codes d’accès, identifiants privés et numéros d’appareil avant une publication publique. Ne pas joindre une adresse d’expédition ou une preuve de paiement à une question technique publique. Un test sur simulateur, une connexion ponctuelle et un retour de plusieurs heures ne valident pas toutes les fonctions d’un matériel.

## Liens utiles

- [Dernière version 4 Mo](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest) et [dernière version 16 Mo](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo/releases/latest).
- [Nouveautés depuis la 4.9.2](NOUVEAUTES.md).
- Mise à jour depuis le menu de l’écran ou sa page Web OTA.
- [Prévision solaire : configuration, courbes et alternance](GUIDE_PREVISION_SOLAIRE.md).
- [Questions fréquentes](FAQ_ECRAN.md).
- [Mémo de démarrage](RECAP_UTILISATEURS_V3.md).
- [Notes historiques de la version 4.7.0](GUIDE_UNIFIE_4.7.0.md).
- [Projet Moniteur Énergie sur GitHub](https://github.com/Chasticot/DEYE_LVGL_GUITION).
