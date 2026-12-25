# Moniteur Énergie · compatible Deye

Un écran tactile qui montre en direct la production solaire, la batterie, la consommation de la maison et le réseau d’un **onduleur hybride Deye**.

L’écran interroge l’onduleur sur le réseau local, à travers son logger. Il n’a besoin ni de Home Assistant, ni d’un ordinateur allumé, ni d’un compte cloud.

<p align="center"><a href="docs/images/presentation/accueil-4-pouces.png"><img src="docs/images/presentation/accueil-4-pouces.png" alt="Tableau de bord de l’écran 4 pouces : production, batterie, consommation et réseau" width="440"></a></p>

**[Première mise en route](docs/DEMARRAGE_SIMPLE.md)** · **[Mettre à jour](docs/MISE_A_JOUR_ECRAN_GITHUB.md#mettre-lécran-à-jour)** · **[Nouveautés](docs/NOUVEAUTES.md)** · **[Questions fréquentes](docs/FAQ_ECRAN.md)**

## Quel écran avez-vous ?

| | 4 pouces, version 6 | 10,1 pouces, version 6 | 4 pouces, version 4 |
| --- | --- | --- | --- |
| Définition | 480 × 480 | 1280 × 800 | 480 × 480 |
| Mémoire utilisée | 16 Mo | 16 Mo | 4 Mo |
| Version actuelle | **6.1.21** | fournie par l’assistance | **4.10.4**, dernière version |
| Évolution | nouvelles fonctions | nouvelles fonctions | corrections seulement |
| Mise à jour | par Wi-Fi, depuis l’écran | par USB, avec l’assistance | passer en version 6, par USB |
| Fichiers | [Dépôt 16 Mo](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo) | fournis par l’assistance | [Fichiers 4 Mo](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases/latest) |

Le numéro affiché dans **Réglages → Système → Mise à jour** commence par **4** ou par **6**. Les fichiers des deux versions ne sont pas interchangeables.

**Votre écran est en version 4 ?** Elle ne reçoit plus de nouvelles fonctions. Le passage en version 6 est un nouveau partitionnement de la mémoire : il augmente les capacités de l’écran et permet d’ajouter plus de fonctions. Il se fait une seule fois, par USB, avec une configuration neuve pour éviter les conflits avec les anciens réglages. [Préparer le passage en version 6](docs/MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6)

## Ce que l’écran sait faire

- **Suivre l’installation en direct** : production PV par voie, batterie (charge, tension, courant, puissance), maison, réseau, injection et soutirage du jour.
- **Comparer la production à la prévision** : courbes d’aujourd’hui et de demain, jusqu’à huit expositions de panneaux, sans compte ni clé à saisir.
- **Ajouter d’autres sources solaires** : jusqu’à quatre passerelles de micro-onduleurs ou onduleurs secondaires (PV5 à PV8), dont Hoymiles, APsystems, Enphase et Sofar. [Matériels et limites](docs/GUIDE_MICRO_SD_SOFAR.md)
- **Piloter la recharge de la voiture** : VE-Tronic WB-01 avec sa passerelle, [V2C Trydan / Pro](docs/GUIDE_V2C_TRYDAN_BETA.md), borne Deye SUN-EVSE (bêta). La [Tesla Gen 3 Wi-Fi](docs/GUIDE_TESLA_GEN3_WIFI.md) est suivie sans être commandée.
- **Gérer les tarifs et la batterie** : heures creuses, couleurs Tempo, tableau Time of Use de l’onduleur, charge anticipée avant une journée peu ensoleillée ou un jour rouge.
- **Voir ses économies en euros** (version 6, en option) : aujourd’hui, ce mois-ci et depuis le début, avec un contrat Base, heures creuses ou Tempo.
- **Commander un relais** sur les écrans 4 pouces qui en ont un, avec une ou deux conditions.
- **Garder l’historique** sur carte microSD et le consulter depuis un téléphone.
- **Se régler depuis un navigateur** : la page Web de l’écran reprend les réglages, les sauvegardes et le diagnostic.

La version 6 ajoute les économies en euros, les vues Maison solaire, Flux en direct et Journée solaire, un assistant de mise en service, la borne Deye en LoRa + Wi-Fi, la remise à zéro depuis le menu et un mode démo. [Comparer les versions](docs/NOUVEAUTES.md#ce-que-contient-chaque-série)

<!-- galerie-sombre-debut -->
## Le projet en images — mode sombre

Images rendues par le logiciel des écrans avec des données simulées. Les valeurs et les adresses ne décrivent pas une installation réelle. Cliquer sur une image pour l’agrandir.

### Écran 4 pouces

<table>
<tr>
<td align="center"><a href="docs/images/presentation/maison-solaire-4-pouces.png"><img src="docs/images/presentation/maison-solaire-4-pouces.png" alt="Vue Maison solaire" width="250"></a><br><em>Maison solaire (version 6)</em></td>
<td align="center"><a href="docs/images/presentation/flux-4-pouces.png"><img src="docs/images/presentation/flux-4-pouces.png" alt="Vue Flux en direct" width="250"></a><br><em>Flux en direct (version 6)</em></td>
<td align="center"><a href="docs/images/presentation/journee-solaire-4-pouces.png"><img src="docs/images/presentation/journee-solaire-4-pouces.png" alt="Vue Journée solaire en mode démo" width="250"></a><br><em>Journée solaire, en mode démo (version 6)</em></td>
</tr>
<tr>
<td align="center"><a href="docs/images/menus/prevision-mesure-sombre.png"><img src="docs/images/menus/prevision-mesure-sombre.png" alt="Prévision solaire d’aujourd’hui et de demain" width="250"></a><br><em>Prévision et production mesurée</em></td>
<td align="center"><a href="docs/images/menus/borne-deye-sombre.png"><img src="docs/images/menus/borne-deye-sombre.png" alt="Recharge de la voiture avec une borne Deye" width="250"></a><br><em>Borne Deye en LoRa + Wi-Fi (version 6)</em></td>
<td align="center"><a href="docs/images/menus/relais-condition-2-sombre.png"><img src="docs/images/menus/relais-condition-2-sombre.png" alt="Seconde condition du relais" width="250"></a><br><em>Relais à deux conditions</em></td>
</tr>
<tr>
<td align="center"><a href="docs/images/presentation/tou-sombre.png"><img src="docs/images/presentation/tou-sombre.png" alt="Tableau Time of Use de l’onduleur" width="250"></a><br><em>Time of Use de l’onduleur</em></td>
<td align="center"><a href="docs/images/presentation/v2c-sombre.png"><img src="docs/images/presentation/v2c-sombre.png" alt="Recharge V2C Trydan / Pro" width="250"></a><br><em>Recharge V2C Trydan / Pro</em></td>
<td align="center"><a href="docs/images/presentation/reglages-sombre.png"><img src="docs/images/presentation/reglages-sombre.png" alt="Les six rubriques de réglages" width="250"></a><br><em>Les six rubriques de réglages</em></td>
</tr>
</table>

### Écran 10,1 pouces

<p align="center"><a href="docs/images/presentation/accueil-10-pouces.png"><img src="docs/images/presentation/accueil-10-pouces.png" alt="Tableau de bord de l’écran 10,1 pouces" width="760"></a><br><em>Tableau de bord</em></p>

<table>
<tr>
<td align="center"><a href="docs/images/presentation/maison-solaire-10-pouces.png"><img src="docs/images/presentation/maison-solaire-10-pouces.png" alt="Vue Maison solaire sur 10,1 pouces" width="380"></a><br><em>Maison solaire</em></td>
<td align="center"><a href="docs/images/presentation/journee-solaire-10-pouces.png"><img src="docs/images/presentation/journee-solaire-10-pouces.png" alt="Vue Journée solaire sur 10,1 pouces" width="380"></a><br><em>Journée solaire</em></td>
</tr>
<tr>
<td align="center"><a href="docs/images/presentation/production-10-pouces.png"><img src="docs/images/presentation/production-10-pouces.png" alt="Production par source sur 10,1 pouces" width="380"></a><br><em>Production par source</em></td>
<td align="center"><a href="docs/images/presentation/borne-10-pouces.png"><img src="docs/images/presentation/borne-10-pouces.png" alt="Borne de recharge sur 10,1 pouces" width="380"></a><br><em>Borne de recharge</em></td>
</tr>
</table>
<!-- galerie-sombre-fin -->

## Commencer ici

![Le parcours de première utilisation en cinq étapes](docs/images/demarrage/parcours-demarrage.svg)

1. [Fiche rapide : Wi-Fi et logger](docs/DEMARRAGE_RAPIDE.md), aussi en [une page à imprimer](docs/pdf/DEMARRAGE_RAPIDE.pdf).
2. [Bien démarrer, pas à pas](docs/DEMARRAGE_SIMPLE.md), pour un premier écran ou un blocage.
3. [Guide complet des menus](docs/GUIDE_UTILISATEUR_V3.md), en images, ou en [PDF](docs/pdf/GUIDE_UTILISATEUR_V3.pdf).
4. [Mémo](docs/RECAP_UTILISATEURS_V3.md) des réglages à garder sous la main.

Notices par sujet : [DL1000B et Modbus TCP](docs/GUIDE_DL1000B_MODBUS_TCP.md) · [prévision solaire](docs/GUIDE_PREVISION_SOLAIRE.md) · [sources PV5 à PV8 et microSD](docs/GUIDE_MICRO_SD_SOFAR.md) · [veille et réveil tactile](docs/GUIDE_VEILLE_HORAIRE.md) · [V2C](docs/GUIDE_V2C_TRYDAN_BETA.md) · [Tesla Gen 3](docs/GUIDE_TESLA_GEN3_WIFI.md).

## Mettre un écran déjà installé à jour

1. Exporter les réglages depuis la page Web de l’écran.
2. Sur l’écran, ouvrir **Réglages → Système → Mise à jour**, lancer la vérification, puis toucher **INSTALLER**.
3. Laisser l’écran redémarrer. À partir de la 6.1.10, il demande si tout fonctionne : toucher **OK, GARDER CETTE VERSION**. Ne pas couper le courant avant.

Cette mise à jour reste dans la même version : un écran en version 4 ne reçoit pas la version 6 par Wi-Fi. [Procédure complète, retour à l’ancienne version et récupération USB](docs/MISE_A_JOUR_ECRAN_GITHUB.md#mettre-lécran-à-jour).

## Compatibilité et anciennes notices

L’onduleur **et** le logger comptent tous les deux.

| Logger | Ce qu’il faut savoir |
| --- | --- |
| LSW3 / LSW5 | Port 8899. Fonctionnement confirmé avec ces familles. |
| LSE | Port 8899. Testé sur LSE3 en Ethernet. |
| DL1000B-WIFI | Firmware du logger 1.7.2 minimum, Modbus TCP à activer, port 502. [Mode opératoire](docs/GUIDE_DL1000B_MODBUS_TCP.md) |

Le catalogue contient plus de cent références d’onduleurs hybrides Deye, monophasés et triphasés. Certaines sont marquées « à confirmer » : comparer les premières mesures à l’afficheur de l’onduleur. [Vérifier son matériel](docs/MISE_A_JOUR_ECRAN_GITHUB.md#vérifier-la-compatibilité-avant-de-commencer).

Les commandes de la borne Deye en Wi-Fi seul sont en bêta. La charge anticipée de la batterie est désactivée par défaut : surveiller le premier cycle.

Les notes des anciennes versions restent disponibles : [4.9.2](docs/NOTES_4.9.2.md) · [4.9.1](docs/NOTES_4.9.1.md) · [4.9.0](docs/NOTES_4.9.0.md) · [4.8.x](docs/NOTES_4.8.12.md) · [toutes les versions publiées](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases).

## Aide

La [FAQ](docs/FAQ_ECRAN.md) répond aux blocages les plus fréquents. Pour demander de l’aide, préparer la [liste des informations utiles](docs/MISE_A_JOUR_ECRAN_GITHUB.md#demander-de-laide-sans-multiplier-les-échanges). Ne pas publier de mot de passe, de numéro d’appareil ni d’export de réglages.

## À propos de ce dépôt

Ce dépôt distribue les fichiers de mise à jour, leurs empreintes SHA-256 et les guides. Le code source n’est pas publié. Conditions d’utilisation et composants tiers : [NOTICE](NOTICE.md).

Projet indépendant, sans lien avec le fabricant Deye. Les marques citées appartiennent à leurs propriétaires et servent seulement à indiquer la compatibilité.
