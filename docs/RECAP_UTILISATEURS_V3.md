# Moniteur Énergie - Mémo de démarrage

**Édition du 26 décembre 2026 - version 6.1.21 (écran 16 Mo) et version 4.10.4 (écran 4 Mo).** [Nouveautés depuis la 4.9.2](NOUVEAUTES.md).

**Pour commencer :** [Fiche rapide Wi-Fi + logger](DEMARRAGE_RAPIDE.md) · [Une page à imprimer](pdf/DEMARRAGE_RAPIDE.pdf).

**Première utilisation ou blocage ?** [Commencer par le parcours débutant illustré](DEMARRAGE_SIMPLE.md) · [PDF pas à pas](pdf/DEMARRAGE_SIMPLE.pdf).

**Notices par sujet :** [V2C Trydan / Pro](GUIDE_V2C_TRYDAN_BETA.md), [Tesla Gen 3 Wi-Fi](GUIDE_TESLA_GEN3_WIFI.md), [veille sur un ou deux créneaux](GUIDE_VEILLE_HORAIRE.md).

[Guide illustré complet](GUIDE_UTILISATEUR_V3.md) · [Guide PDF](pdf/GUIDE_UTILISATEUR_V3.pdf) · [Mémo PDF](pdf/RECAP_UTILISATEURS_V3.pdf).

Si l’écran affiche déjà les bonnes mesures, l’utiliser directement. Une mise à jour n’impose pas une réinstallation USB.

## 1. Retrouver les menus

![Six rubriques : Installation, Énergie, Pilotage, Réseau / Heure, Écran et Système.](images/menus/navigation-tiles-light.png)

**Installation** relie l’onduleur et les sources. **Énergie** affiche production, prévision et historique. **Pilotage** regroupe borne, tarifs, batterie et relais. **Réseau / Heure**, **Écran** et **Système** regroupent les réglages de l’appareil.

Les captures sont issues du simulateur de l’interface : valeurs, adresses et références d’exemple. Ne pas les recopier. La présentation varie selon la version installée. Les anciennes rubriques DEYE / SOLARMAN et AFFICHAGE ont été réorganisées dans les menus récents.

<!-- pagebreak -->

## 2. Obtenir les premières mesures

![Choisir la puissance puis la référence exacte de l’étiquette.](images/menus/modele-v5-clair.png)
![Renseigner la connexion au logger puis rechercher et sauvegarder.](images/menus/logger-found-light.png)

1. **Réseau / Heure > Wi-Fi / Réseau** : SCAN, choisir le Wi-Fi 2,4 GHz, saisir son mot de passe et sauvegarder. Attendre le redémarrage. **+ AJOUTER** mémorise ensuite jusqu’à cinq réseaux.
2. **Installation > Mon onduleur** : puissance, référence complète et suffixes ; appliquer et laisser redémarrer.
3. **Installation > Connexion / logger** : type, IP locale, vrai numéro (remplacer 12345678 s’il apparaît), port et unité. Rechercher, vérifier puis sauvegarder.
4. Comparer SOC, tension et puissances au LCD du Deye. Régler la date et le fuseau avant d’utiliser les horaires.

**IP du logger = mesures. IP de l’écran = page Web, sauvegarde et OTA.** Ports proposés : LSW 8899, LSE 8899, DL1000B 502. Le numéro est celui du logger, pas de l’onduleur.

Pour DL1000B, suivre le [guide d’activation Modbus TCP](GUIDE_DL1000B_MODBUS_TCP.md). Si le numéro n’est pas vérifié, identifier l’appareil dans RESULTATS avant de choisir son IP.

<!-- pagebreak -->

## 3. Solaire, historique et microSD

![Énergie donne accès à la production, la prévision et l’historique.](images/menus/navigation-group-1-light.png)
![Gestion microSD : état, sauvegarde et retrait sécurisé.](images/menus/history-storage-light.png)

1. Pour une passerelle supplémentaire : **Installation > Sources solaires / PV5 à PV8**, puis ouvrir le QR code sur le même réseau. Tester en **Afficher séparément** avant de choisir l’ajout au total.
2. Si GEN mesure déjà cette production, choisir **Déjà mesurée par le port GEN**. Ne pas ajouter deux fois les mêmes watts et kWh.
3. **Énergie > Prévision solaire** : régler position, panneaux et orientation. Latitude puis longitude, chacune en degrés décimaux ; **8 000 Wc = 8 kWc**. Une prévision est une estimation ; les mesures réelles restent distinctes.

**Annuler PV5 :** décocher **Activer cette source PV** sur sa page Web ; attendre la confirmation, sans réinitialiser l’écran.

Depuis 4.8.9, les mesures microSD sont regroupées avant écriture, environ toutes les trente minutes. **Sauvegarder maintenant** avant une coupure prévue ; **Retirer en sécurité**, attendre la confirmation, puis retirer la carte. Après insertion, reconnecter/vérifier.

**Formater la carte efface tous ses fichiers.** Télécharger les archives utiles d’abord. Sans carte, les dernières 24 h restent en mémoire vive.

<!-- pagebreak -->

## 4. Recharge de la voiture et batterie de la maison

![Pilotage regroupe la borne, les tarifs, le TOU, le relais et l’anticipation batterie.](images/menus/tempo-battery-menu-light.png)
![Choix de la borne en version 4 ; Aucune désactive la fonction.](images/menus/bornes-choix-4.10.png)

1. **Pilotage > Borne de recharge > Activation / tarifs** : choisir le matériel, enregistrer et attendre le redémarrage. Pour WB01, renseigner ensuite l’IP de sa passerelle.
2. Les horaires de **Tarifs / Tempo** sont distincts des six plages **Time of Use** de l’onduleur. À partir de la 6.1.19, **Énergie > Économies en euros** affiche les économies, une fois les prix du kWh saisis.
3. **Batterie / anticipation** concerne la batterie de la maison. L’option est désactivée par défaut ; vérifier TOU, SOC, heure et plages HC avant activation.

La recherche IP de V2C/Tesla est automatique ; choisir dans la liste si plusieurs bornes répondent. V2C propose le pilotage local, Tesla Wi-Fi le suivi uniquement. La borne **Deye Wi-Fi** seule est en bêta. En version 6, préférer **Deye LoRa + Wi-Fi**, pilotée par l’onduleur.

**Exemple corrigé 4.8.10 :** moins de 10 kWh → 90 %, moins de 20 kWh → 60 %, moins de 30 kWh → 30 %, avec priorité à la **première règle remplie**. À 10 kWh exactement, la cible est 60 % ; à 20 kWh, 30 %. Sans règle correspondante et sans repli fixe, le TOU habituel est conservé.

**Relais** : une ou deux conditions reliées par ET / OU. La version 4 accepte aussi la production solaire totale.

Le bouton Web **Exemple Tempo** remplit seulement le brouillon. Vérifier puis sauvegarder pour l’utiliser, et surveiller le premier cycle. Changer le choix de borne n’arrête pas une voiture déjà en charge.

<!-- pagebreak -->

## 5. Heure, veille, sauvegarde et mise à jour

![Système : mise à jour, sauvegarde, diagnostic et remise à zéro.](images/menus/remise-a-zero-menu-sombre.png)
![Question après une mise à jour : garder la version ou revenir à l’ancienne.](images/menus/question-mise-a-jour-sombre.png)

1. **Réseau / Heure** : Paris = UTC+01:00 + Auto Europe ; Antilles françaises = UTC-04:00, sans heure d’été. Sans NTP, saisir la date et l’heure manuellement ; les vérifier après une coupure.
2. **Réglages > Écran > Veille horaire** : activer un ou deux créneaux, y compris à cheval sur minuit. L’écran s’éteint et se réveille au toucher. Les lectures et le Web continuent. Sans heure valide, l'écran reste allumé. La luminosité se règle depuis la page Web, lien **Luminosité avancée**.
3. **Système > Sauvegarde des réglages** : exporter le JSON avant une modification importante. Il contient les clés des passerelles PV5-PV8 : garder ce fichier privé. Les mots de passe Wi-Fi, identifiants Web et CSV de la carte SD restent exclus.
4. **Mise à jour** : vérifier, **INSTALLER**, confirmer, attendre le redémarrage. À partir de la 6.1.10, toucher ensuite **OK, GARDER CETTE VERSION**. Sans réponse, la version est gardée après 90 secondes. Ne pas couper le courant avant.
5. **Remise à zéro** (à partir de la 6.1.10) : maintenir le bouton rouge 3 secondes. Sans accès aux menus, couper le courant 3 fois de suite avec moins de 10 secondes allumé à chaque fois, puis confirmer sur l’écran.

**Passer de la version 4 à la version 6** : par USB, avec l’assistance, puis refaire les réglages. Ne pas importer l’ancienne sauvegarde. [Étapes](MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6).

Par le Web, sur un écran 4 Mo seulement, envoyer le fichier **_OTA.bin**. Ni ZIP, ni bootloader, ni image USB fusionnée. Le scintillement pendant l’installation est normal ; garder l’alimentation jusqu’au redémarrage. Une OTA compatible conserve les réglages.

Si la page Web ne s’ouvre pas, vérifier l’IP actuelle de l’écran et le réseau du téléphone. Si les mesures manquent, contrôler logger, IP, numéro, port/unité et modèle. Une récupération USB demande le pack adapté au matériel.

Pour l’assistance : version de l’écran, référence d’onduleur, logger, réseau, message précis et, à partir de la 6.1.10, **rapport SAV** de la page Web **Diagnostic**. Pour une mesure incohérente, photos de Moniteur Énergie et du LCD prises au même instant. Garder mots de passe et exports privés.

[FAQ et dépannage](FAQ_ECRAN.md) · [Sources et historique](GUIDE_MICRO_SD_SOFAR.md) · [Prévision solaire](GUIDE_PREVISION_SOLAIRE.md) · [Notes 4.8.10](NOTES_4.8.10.md).
