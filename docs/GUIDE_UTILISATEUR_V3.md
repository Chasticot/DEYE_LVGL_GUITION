# Moniteur Énergie - Guide utilisateur illustré

**Édition du 25 décembre 2026 - version 6.1.19 (écran 16 Mo) et version 4.10.4 (écran 4 Mo).** [Nouveautés depuis la 4.9.2](NOUVEAUTES.md).

La 4.10.4 est la dernière version des écrans 4 Mo. Les nouvelles fonctions demandent le [passage en version 6](MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6), par USB, avec une configuration neuve.

**Pour commencer :** [Fiche rapide Wi-Fi + logger](DEMARRAGE_RAPIDE.md) · [Une page à imprimer](pdf/DEMARRAGE_RAPIDE.pdf).

**Première utilisation ou blocage ?** [Commencer par le parcours débutant illustré](DEMARRAGE_SIMPLE.md) · [PDF pas à pas](pdf/DEMARRAGE_SIMPLE.pdf).

**Notices par sujet :** [V2C Trydan / Pro](GUIDE_V2C_TRYDAN_BETA.md), [Tesla Gen 3 Wi-Fi](GUIDE_TESLA_GEN3_WIFI.md) et [veille sur un ou deux créneaux](GUIDE_VEILLE_HORAIRE.md).

Mettre en route l’écran, comprendre les mesures et retrouver chaque réglage avec des captures commentées. Les noms V3 des fichiers sont conservés pour les liens existants.

[Guide en PDF](pdf/GUIDE_UTILISATEUR_V3.pdf) · [Mémo de démarrage](RECAP_UTILISATEURS_V3.md) · [Questions fréquentes](FAQ_ECRAN.md).

**Les illustrations sont des captures de l’interface LVGL avec des données simulées, pas des photos prises sur une installation réelle.** Les adresses, numéros, dates, consignes et versions affichés sont des exemples. Utiliser les informations de votre propre installation. Les captures claires viennent de la 4.9.2 ; les captures sombres des chapitres 18, 27, 32 et 41 à 44 viennent du logiciel de décembre 2026. La présentation peut donc varier légèrement.

Les menus visibles dépendent de la version installée, du modèle et de la borne choisis. Surveiller le premier cycle de recharge anticipée : une consigne relue ne prouve pas un courant réel de charge.

## Démarrer sans se perdre

L’écran doit disposer de l’alimentation prévue par sa notice. Il n’a pas de batterie intégrée. Avant une première installation USB, utiliser le pack adapté à la carte et au partitionnement ; un écran qui fonctionne se met normalement à jour par OTA.

1. Si les mesures sont déjà correctes, utiliser l’écran directement : aucune réinstallation n’est nécessaire.
2. Pour une première connexion : Wi-Fi, choix de l’onduleur, connexion au logger, contrôle des mesures.
3. Ajouter ensuite les sources, la prévision ou la borne réellement présentes. Activer les automatismes après vérification.

**Deux IP à distinguer :** l’IP du logger relie l’écran à l’onduleur ; l’IP de l’écran ouvre Moniteur Énergie sur un téléphone. Le téléphone et l’écran doivent pouvoir communiquer sur le même réseau local.

**Sans box :** une connexion directe au point d’accès d’un logger compatible reste possible. Rejoindre ce réseau avec l’écran puis le téléphone et conserver la connexion même si elle indique « sans Internet ». L’IP AP souvent rencontrée sur LSW, 10.10.100.254, n’est pas l’IP à recopier dans une installation reliée à la box. Les mesures locales peuvent fonctionner sans cloud ; l’heure manuelle est alors utile. Voir le [parcours réseau détaillé](MISE_A_JOUR_ECRAN_GITHUB.md#connexion-directe-au-logger-sans-box).

<!-- pagebreak -->

## Sommaire des menus

- [1. Se repérer dans les réglages](#1-se-repérer-dans-les-réglages)
- [2. Ouvrir les réglages de l’installation](#2-ouvrir-les-réglages-de-linstallation)
- [3. Comprendre le choix du modèle](#3-comprendre-le-choix-du-modèle)
- [4. Confirmer un changement de modèle](#4-confirmer-un-changement-de-modèle)
- [5. Relier un logger LSW ou LSE](#5-relier-un-logger-lsw-ou-lse)
- [6. Configurer un DL1000B](#6-configurer-un-dl1000b)
- [7. Choisir une IP et comprendre la reconnexion](#7-choisir-une-ip-et-comprendre-la-reconnexion)
- [8. Régler les voies PV et le port GEN](#8-régler-les-voies-pv-et-le-port-gen)
- [9. Ajouter des sources PV5 à PV8](#9-ajouter-des-sources-pv5-à-pv8)
- [10. Lire le détail de la production](#10-lire-le-détail-de-la-production)
- [11. Ouvrir les fonctions Énergie](#11-ouvrir-les-fonctions-énergie)
- [12. Configurer la prévision solaire](#12-configurer-la-prévision-solaire)
- [13. Afficher les courbes et l’alternance](#13-afficher-les-courbes-et-lalternance)
- [14. Gérer la carte microSD](#14-gérer-la-carte-microsd)
- [15. Comprendre le formatage de la carte](#15-comprendre-le-formatage-de-la-carte)
- [16. Choisir une fonction de pilotage](#16-choisir-une-fonction-de-pilotage)
- [17. Régler les tarifs et les heures creuses](#17-régler-les-tarifs-et-les-heures-creuses)
- [18. Choisir la borne de recharge](#18-choisir-la-borne-de-recharge)
- [19. Utiliser la recharge Deye LoRa](#19-utiliser-la-recharge-deye-lora)
- [20. Relier et commander une Vetronic WB01](#20-relier-et-commander-une-vetronic-wb01)
- [21. Reconnaître une borne hors ligne](#21-reconnaître-une-borne-hors-ligne)
- [22. Lire et modifier le Time of Use](#22-lire-et-modifier-le-time-of-use)
- [23. Confirmer les jours et le brouillon TOU](#23-confirmer-les-jours-et-le-brouillon-tou)
- [24. Préparer la batterie de la maison](#24-préparer-la-batterie-de-la-maison)
- [25. Vérifier les trois seuils solaires](#25-vérifier-les-trois-seuils-solaires)
- [26. Utiliser l’exemple Tempo corrigé](#26-utiliser-lexemple-tempo-corrigé)
- [27. Régler le relais intégré](#27-régler-le-relais-intégré)
- [28. Connecter le Wi-Fi et ouvrir le Web](#28-connecter-le-wi-fi-et-ouvrir-le-web)
- [29. Régler la date, l’heure et le fuseau](#29-régler-la-date-lheure-et-le-fuseau)
- [30. Choisir le thème et la veille](#30-choisir-le-thème-et-la-veille)
- [31. Utiliser le clavier et les pages longues](#31-utiliser-le-clavier-et-les-pages-longues)
- [32. Sauvegarder et diagnostiquer](#32-sauvegarder-et-diagnostiquer)
- [33. Mettre à jour le logiciel de l’écran](#33-mettre-à-jour-le-logiciel-de-lécran)
- [34. Choisir le bon fichier et retrouver de l’aide](#34-choisir-le-bon-fichier-et-retrouver-de-laide)

- [35. Régler le second créneau de veille](#35-régler-le-second-créneau-de-veille)
- [36. Piloter une V2C Trydan / Pro](#36-piloter-une-v2c-trydan--pro)
- [37. Vérifier les mesures et le réseau V2C](#37-vérifier-les-mesures-et-le-réseau-v2c)
- [38. Suivre une Tesla Gen 3 Wi-Fi](#38-suivre-une-tesla-gen-3-wi-fi)
- [39. Retrouver une Tesla et lire un état hors ligne](#39-retrouver-une-tesla-et-lire-un-état-hors-ligne)
- [40. Terminer le démarrage guidé](#40-terminer-le-démarrage-guidé)
- [41. Répondre à la question après une mise à jour](#41-répondre-à-la-question-après-une-mise-à-jour)
- [42. Remettre les réglages à zéro](#42-remettre-les-réglages-à-zéro)
- [43. Utiliser le mode démo](#43-utiliser-le-mode-démo)
- [44. Suivre ses économies en euros](#44-suivre-ses-économies-en-euros)

<!-- pagebreak -->

## 1. Se repérer dans les réglages

**Chemin :** Tableau de bord > bouton de réglages.

![Les six familles de réglages, thème clair.](images/menus/navigation-tiles-light.png)
![Les mêmes accès, thème sombre.](images/menus/navigation-tiles-dark.png)

1. **Installation** : onduleur, logger et sources supplémentaires. **Énergie** : production, prévision et historique.
2. **Pilotage** : borne, tarifs, batterie et relais. **Réseau / Heure** : Wi-Fi, date et accès Web.
3. **Écran** : thème, horaires, veille et luminosité si elle est activée. **Système** : mise à jour, sauvegarde, diagnostic, réglages avancés et remise à zéro.

**À vérifier :** Sur les anciennes versions, ces accès peuvent encore porter les noms DEYE / SOLARMAN et AFFICHAGE. Les chemins de ce guide suivent les versions actuelles.

<!-- pagebreak -->

## 2. Ouvrir les réglages de l’installation

**Chemin :** Réglages > Installation.

![Les quatre accès de la rubrique Installation.](images/menus/navigation-group-0-light.png)
![Choix de la puissance et de la référence de l’onduleur.](images/menus/modele-v5-clair.png)

1. Commencer par **MON ONDULEUR** : relever la puissance et la référence complète sur la plaque, suffixes compris.
2. Choisir la puissance, puis la référence. Lire le récapitulatif avant **APPLIQUER / REDÉMARRER**.
3. Après redémarrage, ouvrir **CONNEXION / LOGGER**. Configurer les sources supplémentaires une fois les mesures principales correctes.

**À vérifier :** Une même puissance ne garantit pas le même protocole. Si la référence manque, faire confirmer le profil plutôt que choisir au hasard.

<!-- pagebreak -->

## 3. Comprendre le choix du modèle

**Chemin :** Réglages > Installation > Mon onduleur.

![Liste des références pour la puissance sélectionnée.](images/menus/modeles-liste.png)
![Aide à l’identification du modèle.](images/menus/modele-v5-aide.png)

1. Dérouler la liste et rechercher la référence exacte. Le nombre de voies PV et les fonctions disponibles dépendent de ce choix.
2. Utiliser l’aide si les suffixes de la plaque sont difficiles à interpréter.
3. Un bouton grisé peut indiquer que le modèle choisi est déjà actif ou indisponible. Comparer ensuite SOC, tension et puissances au LCD du Deye.

**À vérifier :** Les noms, valeurs et références visibles sur les captures servent d’exemples ; ils ne décrivent pas votre installation.

<!-- pagebreak -->

## 4. Confirmer un changement de modèle

**Chemin :** Réglages > Installation > Mon onduleur.

![Un profil expérimental est explicitement signalé.](images/menus/modele-v5-experimental.png)
![Confirmation avant application et redémarrage.](images/menus/modele-v5-confirmation.png)

1. Lire l’avertissement quand un profil est expérimental. La présence dans la liste ne valide pas toutes les fonctions du matériel.
2. Contrôler la puissance, la référence et les suffixes dans la confirmation.
3. Après application, laisser redémarrer puis vérifier les premières mesures avant toute commande.

**À vérifier :** Ne modifier ni coefficient ni registre pour masquer une erreur de modèle. Les essais matériels dépendent de la famille d’onduleur.

<!-- pagebreak -->

## 5. Relier un logger LSW ou LSE

**Chemin :** Réglages > Installation > Connexion / logger.

![Connexion LSW / Solarman V5 et résultat de recherche simulé.](images/menus/logger-found-light.png)
![Connexion LSE / Ethernet Modbus TCP.](images/menus/logger-lse-light.png)

1. Choisir le type de logger réellement installé. Renseigner son **IP locale**, son vrai numéro de série (remplacer 12345678 s’il apparaît) et l’unité Modbus de l’onduleur.
2. Les ports proposés sont **8899 pour LSW**, **8899 pour LSE** et **502 pour DL1000B**. Conserver un autre port si votre installation l’exige.
3. Toucher **RECHERCHER**, vérifier le résultat, puis **SAUVEGARDER**. Attendre le redémarrage et comparer les mesures au LCD.

**À vérifier :** L’IP du logger sert aux lectures. L’IP de l’écran sert à ouvrir Moniteur Énergie sur le téléphone. Les numéros et adresses des captures sont fictifs ; ne pas les recopier.

<!-- pagebreak -->

## 6. Configurer un DL1000B

**Chemin :** Réglages > Installation > Connexion / logger.

![Rappel et QR code du guide Modbus TCP.](images/menus/logger-dl1000b-help-light.png)
![Formulaire DL1000B ; le numéro peut contenir des lettres.](images/menus/logger-dl1000b-light.png)

1. Suivre d’abord le [guide illustré DL1000B](GUIDE_DL1000B_MODBUS_TCP.md) pour le firmware du logger et l’activation **Link1 ou Link2 / Modbus TCP**, selon la configuration.
2. Choisir **DL1000B - Modbus TCP**, renseigner l’IP, le vrai numéro, le port et l’unité.
3. Vérifier une lecture locale. La présence de données dans DeyeCloud ne suffit pas à prouver que le port local est activé.

**À vérifier :** Une réponse Modbus TCP ne vérifie pas automatiquement le numéro du logger. Identifier l’appareil avant de retenir une IP proposée.

<!-- pagebreak -->

## 7. Choisir une IP et comprendre la reconnexion

**Chemin :** Réglages > Installation > Connexion / logger > Résultats.

![Choix explicite parmi les IP qui répondent.](images/menus/logger-candidates-light.png)
![Exemple de récupération automatique d’IP en LSW.](images/menus/logger-auto-light.png)

1. Si **numéro non vérifié** apparaît, ouvrir **RESULTATS**, identifier l’appareil puis toucher **CHOISIR CETTE IP**.
2. Revenir au formulaire et **SAUVEGARDER**. Une sélection dans la liste ne remplace pas l’enregistrement.
3. En LSW, le vrai numéro enregistré permet la récupération automatique d’une nouvelle IP après une perte durable. Pour LSE/DL1000B, contrôler manuellement l’IP, le port et l’unité.

**À vérifier :** Une réservation DHCP dans la box aide à conserver la même IP. Une recherche peut suspendre temporairement les lectures, sans prouver une panne de l’onduleur.

<!-- pagebreak -->

## 8. Régler les voies PV et le port GEN

**Chemin :** Réglages > Installation > Sources et comptage / GEN.

![Exemple du port GEN utilisé pour une production supplémentaire.](images/menus/sources-gen-mo.png)
![Bas du formulaire : cumul GEN et affichage des kWh du port GEN.](images/menus/gen-current-bottom.png)

1. Choisir l’usage réel : **Automatique**, **Port non utilisé**, **SmartLoad**, **Production solaire supplémentaire** ou **Groupe électrogène**.
2. Activer les voies PV utiles. Pour du solaire sur GEN, ajouter GEN au total uniquement si cette énergie n’est pas déjà comptée.
3. Faire défiler pour les options du bas, puis **ENREGISTRER**. Les kWh GEN dépendent du profil ; une énergie estimée est repérée par **~** sur les versions qui la proposent.

**À vérifier :** Ce menu adapte l’affichage ; il ne change pas le mode électrique du port de l’onduleur. Le groupe électrogène reste exclu du total solaire.

<!-- pagebreak -->

## 9. Ajouter des sources PV5 à PV8

**Chemin :** Réglages > Installation > Sources solaires / PV5 à PV8.

![Accès local par QR code pour configurer les sources supplémentaires.](images/menus/portal-0-light.png)
![Avec huit sources configurées, le tableau de bord alterne les lignes affichées.](images/menus/pv-eight-light.png)

1. Connecter le téléphone et l’écran au même réseau. Scanner le QR code ou saisir l’adresse indiquée sur votre écran.
2. Choisir une installation libre, un nom, la marque et la connexion locale. Les quatre installations correspondent à **PV5, PV6, PV7 et PV8**.
3. Enregistrer d’abord en **Afficher séparément** et attendre **Lecture OK**. Comparer avec l’application du matériel avant tout ajout au total.

**Pour annuler PV5 :** sur sa page Web, décocher **Activer cette source PV** puis attendre la confirmation ; l’arrêt est immédiat. Voir le [pas à pas](DEMARRAGE_SIMPLE.md#7-annuler-une-source-pv5-commencée-par-erreur).

**À vérifier :** Choisir **Déjà mesurée par le port GEN** si GEN compte déjà cette production. Le guide [sources et historique](GUIDE_MICRO_SD_SOFAR.md) détaille les profils et leurs limites.

<!-- pagebreak -->

## 10. Lire le détail de la production

**Chemin :** Réglages > Énergie > Production par source, ou tableau de bord > PRODUCTION PV.

![Haut de la liste : les voies PV1 à PV4 de l’onduleur.](images/menus/pv-details-light.png)
![Bas de la liste : PV5 à PV8 et leur indication de comptage.](images/menus/pv-details-bottom-light.png)

1. Ouvrir le détail pour voir toutes les sources au lieu d’attendre leur alternance sur le tableau de bord.
2. Faire défiler jusqu’en bas. Une source peut être visible sans être ajoutée au total ; lire son indication de comptage.
3. **0 W** est une mesure reçue à zéro ; **-- W** signale une mesure absente ou trop ancienne. Un total partiel ne doit pas être pris pour la production complète.

**À vérifier :** PV1 à PV4 appartiennent à l’onduleur principal. Une passerelle PV5 à PV8 représente toute sa production, pas nécessairement un seul panneau.

<!-- pagebreak -->

## 11. Ouvrir les fonctions Énergie

**Chemin :** Réglages > Énergie.

![Production par source, prévision solaire et historique.](images/menus/navigation-group-1-light.png)
![Détail de la prévision solaire et des dernières informations reçues.](images/menus/solar-detail-light.png)

1. **PRODUCTION PAR SOURCE** explique les puissances réellement mesurées.
2. **PRÉVISION SOLAIRE** affiche une estimation et donne accès aux réglages de l’installation.
3. **HISTORIQUE / CARTE SD** permet de revoir les mesures et de gérer leur conservation. À partir de la 6.1.19, **ÉCONOMIES EN EUROS** ouvre [l’option du chapitre 44](#44-suivre-ses-économies-en-euros).

**À vérifier :** Une prévision est une estimation, distincte des mesures de l’onduleur. Les écrans de démonstration ne prédisent pas votre production.

<!-- pagebreak -->

## 12. Configurer la prévision solaire

**Chemin :** Réglages > Énergie > Prévision solaire > Réglages.

![Activation et paramètres de l’installation solaire.](images/menus/solar-config-light.png)
![Choix de l’exposition 8 et saisie de sa puissance, de son inclinaison et de son orientation.](images/menus/solar-exposure-8-light.png)

1. Renseigner la position, la puissance des panneaux et leur orientation selon l’installation réelle. **Latitude puis longitude**, un nombre décimal par champ ; **8 000 Wc = 8 kWc**.
2. Répartir les panneaux entre **huit expositions au maximum**, avec puissance, inclinaison et orientation pour chacune ; laisser les groupes inutilisés à **0 kWc**. La position est commune et les prévisions sont additionnées. Voir le [guide de prévision](GUIDE_PREVISION_SOLAIRE.md).
3. Enregistrer, attendre une actualisation puis vérifier la date et le résultat. Contrôler Internet et l’heure si les données restent absentes.

**À vérifier :** La prévision seule n’envoie aucune commande. L’anticipation batterie est une option distincte, désactivée par défaut.

<!-- pagebreak -->

## 13. Afficher les courbes et l’alternance

**Chemin :** Prévision solaire > Réglages d’affichage.

![Réglages du bandeau et de l’affichage solaire.](images/menus/solar-display-settings-light.png)
![Exemple de page affichée pendant l’alternance.](images/menus/solar-alternate-light.png)

1. Choisir le bandeau et l’alternance souhaités dans les réglages dédiés.
2. Revenir au tableau de bord et laisser passer le délai choisi pour voir le changement de page.
3. Si le résultat manque, vérifier d’abord les données de l’installation et la dernière actualisation.

**À vérifier :** Les courbes de prévision et de mesure n’ont pas le même sens. Une interruption de mesure reste une donnée manquante, pas une production nulle.

<!-- pagebreak -->

## 14. Gérer la carte microSD

**Chemin :** Réglages > Énergie > Historique / carte SD.

![État de la carte, espace disponible et commandes de gestion.](images/menus/history-storage-light.png)
![Bas de la page : archives, formatage, actualisation et accès téléphone.](images/menus/history-bottom.png)

1. Vérifier l’état de la carte et son espace libre. Pour consulter une journée ou télécharger son CSV, utiliser l’accès Web de l’historique.
2. **SAUVEGARDER MAINTENANT** écrit les mesures en attente. **RETIRER EN SÉCURITÉ** ferme les fichiers : attendre la confirmation avant de retirer la carte.
3. Après réinsertion, utiliser **RECONNECTER / VÉRIFIER**. La durée de conservation et l’archivage se règlent depuis le Web.

**À vérifier :** Depuis 4.8.9, les mesures prises toutes les cinq minutes sont écrites par groupes, environ toutes les trente minutes. Une coupure peut perdre les mesures encore en attente ; sans carte, les dernières 24 h restent en mémoire vive.

<!-- pagebreak -->

## 15. Comprendre le formatage de la carte

**Chemin :** Historique / carte SD > Formater la carte.

![Confirmation explicite avant formatage de toute la carte.](images/menus/history-format-confirm-light.png)
![Le même avertissement en thème sombre.](images/menus/history-format-confirm-dark.png)

1. Télécharger les archives utiles avant de demander un formatage. Une carte FAT32 de 4 à 32 Go est le format conseillé par le guide de cette version.
2. **FORMATER LA CARTE** efface tous ses fichiers, y compris ceux d’autres appareils. **ANNULER** quitte la confirmation sans lancer l’opération.
3. Si l’opération est confirmée, laisser la carte et l’alimentation en place jusqu’au résultat. **EFFACER LES ARCHIVES** est une autre action : elle vise seulement les CSV datés de deye-history.

**À vérifier :** Aucun formatage n’est automatique. Les captures montrent une confirmation simulée.

<!-- pagebreak -->

## 16. Choisir une fonction de pilotage

**Chemin :** Réglages > Pilotage.

![Les accès du Pilotage, dont Batterie / anticipation.](images/menus/tempo-battery-menu-light.png)
![Les mêmes accès en thème sombre.](images/menus/tempo-battery-menu-dark.png)

1. **BORNE DE RECHARGE** concerne la voiture. **BATTERIE / ANTICIPATION** concerne la batterie de la maison.
2. **TARIFS / TEMPO** définit les heures creuses et l’affichage Tempo ; **TIME OF USE / BATTERIE** reprend le programme de l’onduleur.
3. **RELAIS** règle la sortie intégrée de l’écran. Commencer par vérifier les mesures avant d’activer une règle.

**À vérifier :** Sur Sofar utilisé comme onduleur principal, les commandes Deye, TOU, recharge et automatismes de relais sont indisponibles. Les captures de pilotage présentent un profil Deye.

<!-- pagebreak -->

## 17. Régler les tarifs et les heures creuses

**Chemin :** Réglages > Pilotage > Tarifs / Tempo.

![Début du formulaire des tarifs et des heures creuses.](images/menus/tarifs.png)
![Bas du formulaire : options Tempo et couleurs accessibles.](images/menus/tarifs-bottom.png)

1. Choisir **2 plages** pour les horaires personnels ou **Tempo** selon le contrat.
2. Saisir les débuts et fins des heures creuses au format HH:MM. Faire défiler pour **Afficher Tempo** et **Couleurs accessibles**.
3. **ENREGISTRER**, puis vérifier le comportement et l’heure locale après redémarrage.

**À vérifier :** Ces horaires de l’écran sont distincts des six plages TOU du Deye. Les dates et couleurs d’exemple ne doivent pas être utilisées comme information tarifaire du jour.

<!-- pagebreak -->

## 18. Choisir la borne de recharge

**Chemin :** Réglages > Pilotage > Borne de recharge.

![Bornes proposées en version 4.](images/menus/bornes-choix-4.10.png)
![Options tarifaires de la recharge de la voiture.](images/menus/options-ve.png)

1. Sélectionner la borne réellement installée. **Aucune** conserve le suivi sans pilotage de recharge par l’écran.
2. Choisir les restrictions tarifaires souhaitées : réseau en HC seulement et interdiction des HP rouges Tempo, selon les options disponibles.
3. **ENREGISTRER**, laisser redémarrer puis ouvrir la page de la borne. Le choix de Deye LoRa dépend du profil compatible ; WB01 nécessite sa passerelle.

**Borne Deye Wi-Fi** (bêta) lit et commande une SUN-EVSE par son logger Wi-Fi : renseigner l’IP et le numéro du logger **de la borne**. En version 6, **Deye LoRa + Wi-Fi** laisse l’onduleur piloter la borne et lit ses mesures en Wi-Fi.

Choisir **V2C Trydan / Pro** pour son pilotage local ou **Tesla Gen 3 Wi-Fi** pour le suivi uniquement. L'écran cherche automatiquement l'IP de la borne sélectionnée et l'enregistre après vérification de l'identité et des mesures, si la réponse est unique. En cas d'ambiguïté, choisir dans la liste puis laisser l'écran vérifier. Les commandes de charge Tesla restent dans l'application Tesla ; les tarifs de l'écran ne la commandent pas. Voir les [notices V2C](GUIDE_V2C_TRYDAN_BETA.md) et [Tesla](GUIDE_TESLA_GEN3_WIFI.md).

**À vérifier :** Changer de borne ou désactiver son utilisation dans l’écran n’arrête pas une charge en cours. Utiliser d’abord la commande d’arrêt si la charge doit être stoppée.

<!-- pagebreak -->

## 19. Utiliser la recharge Deye LoRa

**Chemin :** Réglages > Pilotage > Borne de recharge > Recharge Deye LoRa.

![Commandes de recharge Deye LoRa sur un profil compatible.](images/menus/recharge-ve.png)
![Page de recharge d’une borne Deye en LoRa + Wi-Fi (version 6).](images/menus/borne-deye-sombre.png)

1. Vérifier que le modèle, les registres VE et la liaison correspondent au matériel pris en charge.
2. Lire le mode et la puissance affichés. Préparer la consigne avec les commandes proposées, puis utiliser l’action de validation de la page.
3. Après une demande, contrôler l’état relu et la borne elle-même. Une consigne affichée n’est pas une preuve que le véhicule charge. En version 4, le bouton d’arrêt LoRa a été retiré, car il n’arrêtait pas la borne.

**À vérifier :** Le profil historique Deye LoRa concerne le SUN-12K-SG02LP1-EU-AM2 ; ne pas sélectionner ce modèle sur un autre onduleur pour faire apparaître la fonction.

<!-- pagebreak -->

## 20. Relier et commander une Vetronic WB01

**Chemin :** Réglages > Pilotage > Borne de recharge > VE Tronic WB01.

![Adresse IP de la passerelle de la WB01.](images/menus/vetronic-reseau.png)
![Page de pilotage de la WB01 en thème clair.](images/menus/vetronic-clair.png)

1. Saisir l’IP de la **passerelle ESP32 WB01** compatible avec le projet, puis enregistrer. Cette IP est distincte de celles du logger et de l’écran.
2. Vérifier la liaison, les mesures et les protections SOC. Choisir le mode voulu : arrêt, manuel, solaire ou rendre la main à la borne.
3. Après une commande, vérifier l’état retourné. **Rendre la main** laisse la borne suivre son propre fonctionnement.

**À vérifier :** La configuration Wi-Fi de la passerelle reste distincte de celle de Moniteur Énergie. Les intensités visibles sont des valeurs de démonstration.

<!-- pagebreak -->

## 21. Reconnaître une borne hors ligne

**Chemin :** Page de recharge WB01.

![Une liaison perdue rend les mesures indisponibles.](images/menus/vetronic-hors-ligne.png)
![Exemple d’un profil où Deye LoRa est indisponible, WB01 restant proposée.](images/menus/options-ve-lp3.png)

1. Face à des tirets, vérifier l’alimentation, le réseau et l’adresse de la passerelle.
2. Vérifier le choix de borne après une migration. L’absence de Deye LoRa sur un profil ne signifie pas que WB01 est indisponible.
3. Attendre le retour d’une mesure récente avant d’interpréter une ancienne valeur ou de conclure à la réussite d’une commande.

**À vérifier :** La perte de liaison de l’écran ne prouve pas l’arrêt physique de la borne. Contrôler son propre état si nécessaire.

<!-- pagebreak -->

## 22. Lire et modifier le Time of Use

**Chemin :** Réglages > Pilotage > Time of Use / batterie.

![Les six plages TOU lues dans l’onduleur.](images/menus/tou-table-light.png)
![Brouillon local de modification d’une plage.](images/menus/tou-edit-light.png)

1. Lire les six lignes : début et fin, puissance, seuil batterie et autorisations de charge réseau/groupe.
2. Toucher une ligne pour préparer une modification. **GARDER** conserve un brouillon dans l’écran ; il ne commande pas encore le Deye.
3. Vérifier l’activation et les jours, examiner le tableau puis **APPLIQUER** et confirmer. Attendre la relecture de contrôle et comparer au LCD.

**À vérifier :** La fin d’une ligne est le début de la suivante ; la dernière boucle sur la première. Un échec partiel demande une comparaison de toutes les lignes avant une nouvelle tentative. Les profils non pris en charge restent indisponibles.

<!-- pagebreak -->

## 23. Confirmer les jours et le brouillon TOU

**Chemin :** Time of Use > Jours / activation, puis Appliquer.

![Activation du TOU et choix des jours ; faire défiler pour le week-end.](images/menus/tou-days-current.png)
![Confirmation du brouillon avant envoi des consignes au Deye.](images/menus/tou-confirm-current.png)

1. Choisir les jours et l’activation, puis **GARDER** pour revenir au tableau avec le brouillon.
2. Sur le tableau, relire les valeurs puis **APPLIQUER**. La confirmation envoie les modifications ; **ANNULER** quitte cette confirmation.
3. **RELIRE** remplace le brouillon par les valeurs de l’onduleur. Après application, contrôler la relecture et le LCD.

**À vérifier :** Les écritures successives prennent effet au fil des commandes. En cas d’interruption, vérifier toutes les lignes et les jours ; ne pas supposer un retour automatique à l’ancien tableau.

<!-- pagebreak -->

## 24. Préparer la batterie de la maison

**Chemin :** Réglages > Pilotage > Batterie / anticipation.

![Début du formulaire : activation, déclenchement et cible Tempo.](images/menus/tempo-battery-light.png)
![Premier seuil de l’exemple : moins de 10 kWh et cible 90 %.](images/menus/battery-rule-1.png)

1. Laisser l’option désactivée pendant la préparation. Choisir **Jour rouge** pour Tempo ou **Prévision PV** pour les règles de prévision avec vos HC.
2. Faire défiler pour les trois règles : activation, **Moins de / Plus de**, seuil kWh et cible SOC. Contrôler ensuite **Si plusieurs règles**.
3. Sur le Web, **Exemple Tempo** remplit le brouillon sans activer ni enregistrer. Vérifier les valeurs et la priorité avant de sauvegarder ; l’enregistrement sur l’écran provoque son redémarrage.

**À vérifier :** Ce réglage concerne la batterie de la maison. Il exige un TOU compatible, actif, en mode SOC, une heure correcte et au moins une plage entièrement incluse dans les HC. Un cycle réel reste à valider.

<!-- pagebreak -->

## 25. Vérifier les trois seuils solaires

**Chemin :** Batterie / anticipation > faire défiler les règles.

![Deuxième seuil : moins de 20 kWh et cible 60 %.](images/menus/battery-rule-2.png)
![Troisième seuil : moins de 30 kWh et cible 30 %.](images/menus/battery-rule-3.png)

1. Chaque règle possède son interrupteur, son comparateur, son seuil et sa cible. Vérifier les quatre informations.
2. Pour cet exemple, activer les trois règles et choisir **Moins de** pour chacune ; conserver les seuils dans l’ordre 10, 20 et 30 kWh.
3. Faire encore défiler pour **Si plusieurs règles : Première**. La page suivante explique le résultat aux valeurs limites.

**À vérifier :** Les captures présentent un brouillon d’exemple, avec l’automatisme global encore désactivé. La cible d’une règle est un SOC souhaité ; elle ne demande pas une décharge forcée.

<!-- pagebreak -->

## 26. Utiliser l’exemple Tempo corrigé

**Chemin :** Web local > Pilotage > Time of Use · batterie, ou Batterie / anticipation sur l’écran.

![Priorité Première et rappels avant activation de l’anticipation.](images/menus/battery-priority.png)

1. Règle 1 : **moins de 10 kWh → 90 %**. Règle 2 : **moins de 20 kWh → 60 %**. Règle 3 : **moins de 30 kWh → 30 %**.
2. Sélectionner la priorité **Première règle remplie**. Ainsi : 5 kWh → 90 %, 15 kWh → 60 %, 25 kWh → 30 %.
3. Les comparaisons sont strictes : exactement 10 kWh → 60 %, exactement 20 kWh → 30 %, à partir de 30 kWh → TOU habituel si le repli fixe reste décoché.

**À vérifier :** Les anciens réglages 4.8.9 conservent leur priorité et leurs signes. Pour remplacer l’ancien exemple, utiliser celui corrigé, vérifier puis sauvegarder. Une prévision requise indisponible bloque la nouvelle charge anticipée.

<!-- pagebreak -->

## 27. Régler le relais intégré

**Chemin :** Réglages > Pilotage > Relais.

![Début de la règle : état, registre, signe et coefficient.](images/menus/relais.png)
![Seconde condition, reliée à la première par ET ou OU.](images/menus/relais-condition-2-sombre.png)

1. Identifier la mesure à utiliser. Renseigner son registre, son caractère signé et son coefficient seulement s’ils sont connus.
2. Choisir le comparateur **<**, **=** ou **>**, le seuil et le délai. Lire la phrase récapitulative « ON si… ».
3. Ajouter si besoin une seconde condition avec **ET** ou **OU**. En version 4, **Source et comparaison** accepte aussi **Total PV**, avec un seuil en watts.
4. Activer la règle si le résultat convient, **ENREGISTRER**, puis vérifier la mesure relue et l’état réel de la sortie.

**À vérifier :** Le relais intégré est une sortie de l’écran ; il ne s’agit pas du port GEN du Deye. Une mesure indisponible entraîne l’état OFF prévu par la règle.

<!-- pagebreak -->

## 28. Connecter le Wi-Fi et ouvrir le Web

**Chemin :** Réglages > Réseau / Heure > Wi-Fi / Réseau.

![Wi-Fi, date et heure, accès à la page Web locale.](images/menus/navigation-group-3-light.png)
![Formulaire Wi-Fi : réseau, mot de passe et IP de l’écran.](images/menus/wifi-settings-light.png)

1. Dans **WIFI / RÉSEAU**, toucher **SCAN**, choisir le Wi-Fi 2,4 GHz et saisir son mot de passe. **SAUVEGARDER**, puis attendre le redémarrage.
2. Pour mémoriser d’autres réseaux, jusqu’à cinq, toucher **+ AJOUTER**. Si le Wi-Fi est perdu, l’écran les essaie dans l’ordre de la liste. **VOIR** affiche un mot de passe mémorisé.
3. Revenir relever **IP Serveur Web / Écran**. Sur le téléphone connecté au même réseau, ouvrir http:// suivi de cette IP, ou l’accès Web proposé dans le menu.
4. Utiliser les identifiants habituels de l’écran si une protection est active. Le mot de passe vide d’un réseau déjà enregistré peut conserver celui mémorisé.

**À vérifier :** Si le téléphone annonce « sans Internet » sur un réseau local, conserver la connexion pour ouvrir la page de l’écran. Sans box, suivre le parcours réseau du guide de démarrage. Le champ sous le nom du réseau sert au mot de passe Wi-Fi ; le laisser vide conserve le mot de passe du même réseau. Ne cocher la remise à zéro des accès Web que si elle est nécessaire.

<!-- pagebreak -->

## 29. Régler la date, l’heure et le fuseau

**Chemin :** Réglages > Réseau / Heure > Date / Heure / Fuseau UTC.

![Page d’heure : les versions récentes proposent un décalage UTC et une règle d’été.](images/menus/clock-ntp-light.png)
![Réglage manuel de la date et de l’heure locales.](images/menus/clock-manual-light.png)

1. Avec Internet, vérifier les serveurs NTP et le fuseau. Paris : **UTC+01:00 + Auto Europe** ; Antilles françaises : **UTC-04:00 + heure d’été désactivée**.
2. Sans synchronisation, ouvrir l’heure manuelle : date **AAAA-MM-JJ**, heure **HH:MM**, puis **APPLIQUER**.
3. Après une coupure d’alimentation sans NTP, vérifier à nouveau l’heure. Vérifier aussi l’horloge de l’onduleur pour le TOU.

**À vérifier :** La date de la capture est fictive. Changer le fuseau de l’écran ne change ni l’horloge ni les plages TOU de l’onduleur. La présentation du fuseau varie selon la version.

<!-- pagebreak -->

## 30. Choisir le thème et la veille

**Chemin :** Réglages > Écran.

![Choix du thème et de sa plage horaire, sans variation de luminosité.](images/menus/theme-schedule-light.png)
![Veille horaire : premier créneau et activation facultative du second.](images/menus/veille-clair.png)

1. Ouvrir **THÈME / HORAIRES**, choisir clair ou sombre et l'alternance horaire souhaitée. Pour la luminosité, ouvrir la page Web de l’écran, lien **Luminosité avancée** : essayer un niveau 30 secondes, puis le confirmer. Une case ajoute le réglage dans le menu Écran.
2. Ouvrir **VEILLE HORAIRE** : activer l'option, saisir les heures du premier créneau et la durée de réveil, puis activer le second créneau si nécessaire. Les horaires peuvent traverser minuit. Toucher **ENREGISTRER**.
3. Si l'écran devient noir à heure fixe, vérifier cette page. Un contact confirmé le réveille temporairement pendant la durée prévue, 60 secondes par défaut. Le premier toucher sert uniquement au réveil ; relâcher avant de toucher une commande.

**À vérifier :** Pendant la veille, le tactile, les lectures et l'accès Web restent actifs. Sans heure valide, l'écran reste allumé. En version 6, **VUES DE L’ACCUEIL** choisit les vues affichées. Voir le [guide de veille](GUIDE_VEILLE_HORAIRE.md).

<!-- pagebreak -->

## 31. Utiliser le clavier et les pages longues

**Chemin :** Dans un formulaire de réglages.

![Un toucher dans l’horaire ouvre le clavier.](images/menus/veille-clavier.png)
![Exemple de saisie de l’adresse de la passerelle WB01.](images/menus/vetronic-clavier.png)

1. Toucher la case à modifier, saisir la valeur puis fermer ou valider le clavier.
2. Faire glisser le contenu vers le haut pour atteindre les champs du bas ; les boutons de retour et d’enregistrement restent à part.
3. Vérifier les valeurs avant **ENREGISTRER / SAUVEGARDER**. Le bouton du clavier ne remplace pas l’enregistrement de la page.

**À vérifier :** Si le clavier cache une information, le fermer avant de contrôler le formulaire. Ne pas recopier les IP et horaires des captures.

<!-- pagebreak -->

## 32. Sauvegarder et diagnostiquer

**Chemin :** Réglages > Système.

![Mise à jour, sauvegarde, diagnostic, réglages avancés et remise à zéro.](images/menus/remise-a-zero-menu-sombre.png)

1. **SAUVEGARDE DES RÉGLAGES** ouvre l’accès local pour exporter le JSON. Garder une copie avant une mise à jour ou un changement important.
2. **DIAGNOSTIC / AIDE** ouvre l’état des connexions et des lectures sur la page Web. À partir de la 6.1.10, **Télécharger le rapport SAV** crée un fichier texte à envoyer à l’assistance, sans mot de passe, nom de réseau ni numéro de série.
3. **RÉGLAGES AVANCÉS** concerne les registres et coefficients. Ne les modifier qu’après identification de la cartographie et sauvegarde.

**À vérifier :** L’export des réglages inclut les jetons et clés des passerelles PV5-PV8 et la famille Sofar. Garder ce fichier privé ; il ne contient ni le mot de passe Wi-Fi ni les identifiants Web, ni les CSV de la carte SD. Une réussite de connexion ne valide pas tous les registres ni toutes les commandes.

<!-- pagebreak -->

## 33. Mettre à jour le logiciel de l’écran

**Chemin :** Réglages > Système > Mise à jour.

![Page de mise à jour : version installée et état de la vérification.](images/menus/github-ota-light.png)
![Recherche automatique activée : contrôle périodique, installation toujours manuelle.](images/menus/github-ota-auto-on-light.png)

1. Exporter les réglages. Vérifier le Wi-Fi, l’heure et l’alimentation, puis toucher **VÉRIFIER SUR GITHUB** (écran 4 Mo) ou **VÉRIFIER LA MISE À JOUR** (écran 16 Mo).
2. Lire la version réellement proposée. Si elle convient, toucher **INSTALLER** puis confirmer. Un scintillement pendant l’installation est normal.
3. Attendre le redémarrage sans couper l’alimentation, puis, à partir de la 6.1.10, [répondre à la question affichée](#41-répondre-à-la-question-après-une-mise-à-jour). Une mise à jour compatible conserve les réglages.

**À vérifier :** La recherche automatique est désactivée par défaut ; l’activer est facultatif. La capture montre une simulation de contrôle, sans téléchargement ni installation réelle. Le logiciel de l’écran ne met à jour ni l’onduleur ni le logger. Fichiers publiés : [écran 4 Mo](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest), [écran 16 Mo](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo/releases/latest).

<!-- pagebreak -->

## 34. Choisir le bon fichier et retrouver de l’aide

**Chemin :** Page Web locale > Mise à jour OTA.

1. Sur un écran 4 Mo, utiliser uniquement le fichier **_OTA.bin**. Un écran 16 Mo se met à jour depuis son menu, sans fichier à envoyer. Ni ZIP, ni bootloader, ni partitions, ni image USB fusionnée dans ce formulaire.
2. Pour un écran vierge ou une récupération USB, utiliser le pack fourni pour ce matériel. Décompresser tout le ZIP avant INSTALLER.bat ; un effacement complet peut supprimer les réglages.
3. En cas de problème, relever la version, l’onduleur, le logger, le réseau et le message. Joindre des photos simultanées du LCD et de Moniteur Énergie pour une mesure incohérente.

**À vérifier :** Pour les détails : [FAQ](FAQ_ECRAN.md), [DL1000B](GUIDE_DL1000B_MODBUS_TCP.md), [prévision](GUIDE_PREVISION_SOLAIRE.md), [sources / microSD](GUIDE_MICRO_SD_SOFAR.md), [correction Tempo 4.8.10](NOTES_4.8.10.md).

<!-- pagebreak -->

## 35. Régler le second créneau de veille

**Chemin :** Réglages > Écran > Veille horaire > faire défiler.

![Second créneau activé, de 13:00 à 14:00, et réveil de 60 secondes : exemple.](images/menus/veille-deux-creneaux-clair.png)
![Saisie d’un horaire au clavier ; fermer le clavier pour contrôler les autres champs.](images/menus/veille-clavier.png)

1. Activer la veille, puis **Activer le créneau 2** uniquement si deux plages sont utiles.
2. Saisir début et fin de chaque créneau et la durée du réveil au toucher. Les créneaux peuvent traverser minuit.
3. Fermer le clavier, contrôler les horaires puis **ENREGISTRER**. Le premier toucher en veille sert au réveil ; relâcher avant de commander.

**À vérifier :** Les horaires montrés sont des exemples. Sans heure valide, l’écran reste allumé ; les lectures et le Web continuent pendant la veille.

<!-- pagebreak -->

## 36. Piloter une V2C Trydan / Pro

**Chemin :** Réglages > Pilotage > Borne de recharge > V2C Trydan / Pro.

![Page Charge : mesures reçues, courant proposé et modes disponibles.](images/menus/v2c-charge-light.png)
![Page Réglages : sélectionner une fonction, lire sa valeur puis préparer une modification.](images/menus/v2c-settings-light.png)

1. Choisir V2C comme borne, enregistrer et laisser redémarrer. Ouvrir **RÉSEAU** pour établir la liaison locale.
2. Dans **CHARGE**, lire l’état avant de choisir un courant ou un mode. Vérifier ensuite la réponse de la borne.
3. Dans **RÉGLAGES**, ne changer que les fonctions connues. Les réglages d’installation demandent une confirmation.

**À vérifier :** Une consigne n’est pas une puissance mesurée. Les commandes disponibles dépendent de la réponse et du firmware V2C. Voir la [notice complète](GUIDE_V2C_TRYDAN_BETA.md).

<!-- pagebreak -->

## 37. Vérifier les mesures et le réseau V2C

**Chemin :** Page V2C > Mesures ou Réseau.

![Mesures : session, puissance, courants et tensions ; un tiret signale une donnée absente.](images/menus/v2c-measures-light.png)
![Réseau : adresse locale, port, lecture de la borne et identification.](images/menus/v2c-network-dark.png)

1. Relier la borne et l’écran au même réseau. Dans **RÉSEAU**, utiliser la recherche ou saisir l’IP de la borne et le port HTTP adapté.
2. **ENREGISTRER / TESTER**, puis **RELIRE LA BORNE**. Contrôler l’identification et l’état de connexion.
3. Dans **MESURES**, comparer les valeurs à celles de V2C pendant une vraie charge. En cas d’échec, conserver le diagnostic.

**À vérifier :** Les IP, identifiants, courants et puissances montrés sont simulés. La découverte réseau ne démarre pas une charge.

<!-- pagebreak -->

## 38. Suivre une Tesla Gen 3 Wi-Fi

**Chemin :** Réglages > Pilotage > Borne de recharge > Tesla Gen 3 Wi-Fi.

![Suivi Tesla : état de charge, puissance estimée et informations de session.](images/menus/tesla-suivi-light.png)
![Connexion : adresse locale, alimentation mono/tri et compteurs de lecture.](images/menus/tesla-connexion-light.png)

1. Sélectionner Tesla, enregistrer et laisser redémarrer. La borne et l’écran doivent être sur le même réseau local.
2. Dans **CONNEXION**, utiliser la recherche ou saisir l’adresse et choisir l’alimentation réelle. **ENREGISTRER / TESTER**.
3. Consulter **SUIVI** et **MESURES**, puis comparer avec la borne pendant une charge réelle.

**À vérifier :** Cette intégration est en lecture seule. Commandes, tarifs et horaires restent dans l’application Tesla. Voir la [notice complète](GUIDE_TESLA_GEN3_WIFI.md).

<!-- pagebreak -->

## 39. Retrouver une Tesla et lire un état hors ligne

**Chemin :** Page Tesla > Connexion > faire défiler.

![Plusieurs bornes détectées : choisir l’adresse et l’identité avant vérification.](images/menus/tesla-discovery-choices-light.png)
![Borne indisponible : les mesures sont masquées au lieu d’afficher des zéros trompeurs.](images/menus/tesla-offline-dark.png)

1. Faire défiler **CONNEXION** pour **RECHERCHER AUTOMATIQUEMENT**. Garder le réseau et la configuration stables pendant le parcours.
2. Si plusieurs bornes répondent, identifier la bonne, puis **VÉRIFIER / UTILISER CETTE BORNE**. Les identités des captures sont fictives.
3. En cas de perte de liaison, vérifier Wi-Fi, IP et alimentation avant d’actualiser. **--** signifie indisponible, pas une charge nulle.

**À vérifier :** La découverte ne commande pas la charge. Une réponse HTTP quelconque ne suffit pas à identifier une borne Tesla.

<!-- pagebreak -->

## 40. Terminer le démarrage guidé

**Chemin :** Installation > Démarrage rapide, ou fenêtre de première utilisation.

![Début du parcours : Wi-Fi et logger à configurer, mesures encore absentes.](images/menus/quick-setup-new-light.png)
![Parcours prêt à terminer après connexion, lectures et comparaison des mesures.](images/menus/quick-setup-ready-light.png)

1. Ouvrir **1. WIFI**, sauvegarder et attendre le retour du parcours. Faire de même avec **2. LOGGER**.
2. Vérifier la référence dans **MON ONDULEUR**. **VOIR MESURES** permet de comparer PV, batterie, maison et réseau au LCD de l’onduleur.
3. Cocher la comparaison seulement après l’avoir faite. **TERMINER** devient disponible quand les connexions et lectures requises sont valides.

**À vérifier :** Les captures montrent des états simulés en version 4. **PLUS TARD** reporte le parcours ; une sauvegarde réussie ne prouve pas à elle seule que les mesures sont justes. En version 6, l’assistant de mise en service remplace cette fenêtre et enchaîne les mêmes étapes.

<!-- pagebreak -->

## 41. Répondre à la question après une mise à jour

**Chemin :** affichage automatique après le redémarrage.

![Question posée après une mise à jour.](images/menus/question-mise-a-jour-sombre.png)
![Confirmation avant de revenir à l’ancienne version.](images/menus/retour-ancienne-version-sombre.png)

1. Regarder si les mesures arrivent et si le tactile répond, puis toucher **OK, GARDER CETTE VERSION**.
2. En cas de problème, toucher **REVENIR A L'ANCIENNE VERSION**, puis **REVENIR ET REDEMARRER**. Les réglages sont conservés.
3. Sans réponse, la version est gardée après 90 secondes. Si elle plante avant, l’écran revient seul à la précédente et l’indique sur la page **Mise à jour**.

**À vérifier :** Ne pas couper le courant avant d’avoir répondu, sinon la mise à jour est annulée. Cette question existe à partir de la version 6.1.10. Elle ne s’affiche pas après une installation par USB.

<!-- pagebreak -->

## 42. Remettre les réglages à zéro

**Chemin :** Réglages > Système > Remise à zéro (à partir de la 6.1.10).

![Ce qui est effacé et ce qui est conservé.](images/menus/remise-a-zero-page-sombre.png)
![Question affichée après trois coupures de courant.](images/menus/remise-a-zero-question-sombre.png)

1. Exporter les réglages, puis maintenir le bouton rouge **3 secondes**. L’écran redémarre sur la première mise en route. La page Web propose la même action dans **Système > Sauvegarde** : taper **EFFACER**.
2. Sans accès aux menus, couper et remettre le courant **3 fois de suite**, avec moins de 10 secondes allumé à chaque fois. L’écran demande alors confirmation.
3. **ANNULER : GARDER MES REGLAGES** quitte sans rien effacer. Sans réponse, l’écran démarre normalement après 60 secondes.

**À vérifier :** La version installée, la carte microSD et les réglages de l’onduleur sont conservés, ainsi que l’activation. Pour un problème de Wi-Fi ou de logger, corriger seulement ce réglage.

<!-- pagebreak -->

## 43. Utiliser le mode démo

**Chemin :** Réglages > Système > Mode démo (à partir de la 6.1.10).

![Choix de l’installation simulée.](images/menus/mode-demo-sombre.png)
![Tableau de bord en mode démo.](images/menus/accueil-demo-sombre.png)

1. Choisir l’ensoleillement, la puissance, la consommation, la batterie et la borne, puis toucher **ACTIVER LA DEMO**.
2. Le Wi-Fi et toutes les commandes sont arrêtés pendant la démo. Les vrais réglages sont conservés.
3. Pour revenir, maintenir **MODE DEMO** 2 secondes sur l’accueil, puis toucher **PASSER EN REEL**.

**À vérifier :** Toutes les valeurs affichées en démo sont fictives. Le mode démo est refusé pendant une recharge anticipée ou une mise à jour.

<!-- pagebreak -->

## 44. Suivre ses économies en euros

**Chemin :** Réglages > Énergie > Économies en euros (à partir de la 6.1.19, écran 16 Mo).

![Option et prix du kWh, contrat heures creuses.](images/menus/economies-prix-sombre.png)
![Vue Économies : montant du mois et détail.](images/menus/economies-mois-sombre.png)

1. Vérifier d’abord le contrat dans **Pilotage > Tarifs / Tempo**. Activer **Afficher les economies**, saisir les prix TTC du kWh, puis enregistrer. Contrat Base : laisser **HC** vide. Tempo : saisir au moins les prix HP des trois couleurs.
2. Le montant du jour apparaît sur les vues de l’accueil. La vue **Économies**, accessible en faisant glisser l’accueil, propose **Jour**, **Mois** et **Total**.
3. **COMPTEURS PRECEDENTS** ajoute au total les kWh d’avant une remise à zéro de l’onduleur, ou d’un ancien onduleur. Le jour et le mois ne changent pas.

**À vérifier :** Les montants sont une estimation, à partir des compteurs de l’onduleur et des prix saisis. Modifier les prix quand le contrat change. Option indisponible avec un onduleur Sofar ou des registres personnalisés.
