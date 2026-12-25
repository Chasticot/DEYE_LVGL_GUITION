# Moniteur Énergie - Nouveautés depuis la 4.9.2

Cette page regroupe ce qui a changé entre la **4.9.2** (16 novembre 2026) et la version actuelle, la **6.1.21** (écran 16 Mo). La **4.10.4** est la dernière version des écrans 4 Mo.

[Mettre à jour](MISE_A_JOUR_ECRAN_GITHUB.md#mettre-lécran-à-jour) · [Guide des menus](GUIDE_UTILISATEUR_V3.md) · [Questions fréquentes](FAQ_ECRAN.md)

Les images sont rendues par le logiciel de l’écran avec des données simulées.

## Ce que contient chaque série

Le numéro affiché dans **Réglages → Système → Mise à jour** commence par **4** pour un écran 4 Mo ou par **6** pour un écran 16 Mo.

| Fonction | 4.10.4 (4 Mo) | 6.1.21 (16 Mo) |
| --- | --- | --- |
| Économies en euros (en option) | Non | Oui |
| Puissances relues toutes les 5 secondes environ | Non | Oui |
| Reprise rapide des mesures après une coupure du logger LSW | Non | Oui |
| Question « L’écran fonctionne correctement ? » après une mise à jour | Non | Oui |
| Remise à zéro des réglages depuis le menu | Non | Oui |
| Rapport d’assistance | Non | Oui |
| Cinq réseaux Wi-Fi mémorisés | Oui | Oui |
| Courant batterie, injection et soutirage sur le tableau de bord | Oui | Oui |
| Cumul du jour conservé après un redémarrage | Oui | Oui |
| Prévision et production mesurée sur la même courbe | Oui | Oui |
| Luminosité réglable | Oui | Oui |
| Relais à deux conditions | Oui | Oui |
| Relais selon la production solaire totale | Oui | Non |
| Borne Deye en Wi-Fi seul (bêta) | Oui | Oui |
| Borne Deye en LoRa + Wi-Fi | Non | Oui |
| Vues Maison solaire, Flux en direct et Journée solaire | Non | Oui |
| Assistant de mise en service et menus du client | Non | Oui |
| Mode démo | Non | Oui |
| Nouvelles fonctions à venir | Non | Oui |

La version 4 ne reçoit plus de nouvelles fonctions, seulement une correction si un problème l’exige. Le passage en version 6 est un nouveau partitionnement de la mémoire. Il augmente les capacités de l’écran et permet d’ajouter plus de fonctions. Il se fait une seule fois, par USB, avec une configuration neuve. [Préparer le passage](MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6).

L’écran **10,1 pouces** reprend les fonctions de la version 6, sauf le relais, avec un affichage dessiné pour le 1280 × 800. Il se met à jour par USB, avec l’assistance.

## Vos économies en euros (version 6.1.19)

![Vue Économies : montant du jour et détail.](images/menus/economies-jour-sombre.png)
![Option et prix du kWh.](images/menus/economies-prix-sombre.png)

L’écran peut afficher ce que le solaire et la batterie font économiser : aujourd’hui, ce mois-ci et depuis le début des compteurs de l’onduleur. Cette option est **désactivée au départ**.

1. Choisir d’abord son contrat dans **Réglages → Pilotage → Tarifs / Tempo**.
2. Ouvrir **Réglages → Énergie → Économies en euros**, activer l’affichage et saisir ses prix du kWh, TTC. Contrat Base : remplir seulement le prix HP. **Vente du surplus** : laisser 0 si le surplus n’est pas vendu.
3. Le montant du jour apparaît sur les vues de l’accueil, et une vue **Économies** s’ajoute avec les onglets **Jour**, **Mois** et **Total**.

**Compteurs précédents** ajoute au total les kWh d’avant une remise à zéro de l’onduleur, ou ceux d’un ancien onduleur.

Les montants sont une **estimation**, calculée avec les compteurs de l’onduleur et les prix saisis. Ils ne remplacent pas la facture. En monophasé, le premier mois et le total d’avant l’activation sont comptés à un prix moyen. En triphasé, le premier mois part du jour de l’activation. L’option n’est pas disponible avec un onduleur Sofar ni avec des registres personnalisés.

## Des mesures plus vivantes (version 6.1.19)

L’écran relit les puissances toutes les **5 secondes environ** avec un logger LSW, et renvoie sa demande après 1,5 seconde quand le logger ne répond pas. Avant, une seule réponse perdue pouvait figer l’affichage plus de dix secondes : sur l’installation d’essai, où plusieurs appareils partagent le même logger, les puissances changeaient en moyenne toutes les 16 à 23 secondes. Les autres appareils reliés au logger n’y sont pas ralentis.

Les compteurs du jour et la borne Deye sont relus toutes les 15 secondes environ. Il n’y a rien à régler.

## Une reprise plus rapide après une coupure du logger (version 6.1.21)

Quand un logger LSW ne répond plus pendant environ une minute, l’écran recherche son adresse sur le réseau, au cas où la box lui en aurait donné une autre. Avant, cette recherche pouvait arrêter les mesures 3 à 5 minutes, même si le logger était revenu entre-temps. L’écran réessaie maintenant l’adresse connue avant et pendant la recherche, et reprend les mesures dès que le logger répond. Il n’y a rien à régler.

Cette version supprime aussi un arrêt rare au démarrage, après lequel l’écran redémarrait seul.

## Des mises à jour plus sûres (version 6)

![Question posée après une mise à jour.](images/menus/question-mise-a-jour-sombre.png)
![Confirmation avant de revenir à l’ancienne version.](images/menus/retour-ancienne-version-sombre.png)

À partir de la 6.1.10, après une mise à jour par Wi-Fi, l’écran redémarre puis affiche **MISE A JOUR INSTALLEE** et demande s’il fonctionne correctement.

- **OK, GARDER CETTE VERSION** : la nouvelle version est gardée tout de suite.
- **REVENIR A L'ANCIENNE VERSION** : l’écran redémarre sur la version précédente, après une confirmation. Les réglages sont conservés.
- **Sans réponse** : la version est gardée après 90 secondes de fonctionnement.

Si la nouvelle version plante avant, l’écran revient seul à la version précédente. La page **Mise à jour** l’indique.

**Ne pas couper le courant avant d’avoir répondu** : la coupure annule la mise à jour.

## Repartir de zéro (version 6)

![Remise à zéro, en bas du menu Système.](images/menus/remise-a-zero-menu-sombre.png)
![Ce qui est effacé et ce qui est conservé.](images/menus/remise-a-zero-page-sombre.png)

La remise à zéro efface les réglages de l’écran, par exemple avant de le déplacer dans une autre maison. La version installée, l’historique de la carte microSD et les réglages de l’onduleur sont conservés, ainsi que l’activation.

1. **Depuis l’écran** : **Réglages → Système → Remise à zéro**, puis maintenir le bouton rouge 3 secondes.
2. **Depuis la page Web** : **Système → Sauvegarde**, puis taper **EFFACER**.
3. **Sans accès aux menus** : couper et remettre le courant 3 fois de suite, avec moins de 10 secondes allumé à chaque fois. L’écran demande alors confirmation. Sans réponse, il démarre normalement après 60 secondes.

Exporter les réglages avant : **Système → Sauvegarde des réglages**. L’installateur peut réserver la remise à zéro à son code.

## Un relais plus précis

![Seconde condition, reliée à la première par ET ou OU.](images/menus/relais-condition-2-sombre.png)

Dans **Réglages → Pilotage → Relais**, une seconde condition peut compléter la première avec **ET** ou **OU**. Chacune a son registre, son coefficient, son comparateur et son seuil. Réglée sur **Aucune**, la seconde condition ne change rien.

En version 4, **Source et comparaison** propose aussi **Total PV** : le seuil est alors en watts et l’écran utilise la même somme que le tableau de bord. Si une mesure nécessaire manque, le relais revient au repos.

## Recharge de la voiture

![Page de recharge d’une borne Deye en LoRa + Wi-Fi (version 6).](images/menus/borne-deye-sombre.png)

- **Borne Deye Wi-Fi (bêta)** : l’écran lit la SUN-EVSE par le logger Wi-Fi de la borne et règle la puissance. Ces commandes sont en bêta : surveiller la borne lors des premiers essais.
- **Borne Deye LoRa + Wi-Fi** (version 6) : l’onduleur pilote la borne en LoRa et l’écran lit ses mesures en Wi-Fi. Les modes **SOLAIRE** et **LIBRE**, la puissance maximale et l’arrêt sont sur une seule page.
- **Recharge LoRa** (version 4) : le mode Solaire ou Libre est reconnu quel que soit le seuil hors réseau. Le bouton d’arrêt a été retiré, car il n’arrêtait pas la borne.
- **VE-Tronic WB-01** : températures, mode heures creuses + solaire et paramètres de la passerelle depuis l’écran. La passerelle RS485 SD doit être en 4.2.3 ou plus récente.

## Wi-Fi, écran et mesures

- **Cinq réseaux Wi-Fi** : dans **Réseau / Heure → Wi-Fi / Réseau**, **+ AJOUTER** mémorise un réseau de plus, par exemple le partage de connexion d’un téléphone. Si le Wi-Fi est perdu, l’écran essaie les réseaux dans l’ordre de la liste. L’adresse IP fixe ne concerne que le premier.
- **Mot de passe visible** : **VOIR** affiche le mot de passe d’un réseau mémorisé.
- **Luminosité** : la page Web de l’écran, lien **Luminosité avancée**, permet d’essayer un niveau pendant 30 secondes avant de le garder. Elle peut aussi ajouter le réglage dans **Réglages → Écran → Luminosité**. Sans ce réglage, l’écran reste à pleine luminosité.
- **Tableau de bord** : courant batterie en ampères, kWh injectés et soutirés. La pastille HC/HP garde la couleur Tempo du jour pendant une coupure d’Internet.
- **Cumul du jour** : conservé après un redémarrage. Avec une carte microSD, la courbe mesurée de la journée est aussi retrouvée.
- **Time of Use** (version 6) : les plages sont écrites puis relues pour contrôle. Une écriture partielle est complétée au lieu d’être recommencée. Une charge anticipée interrompue peut reprendre après 30 minutes.
- **Écran 4 pouces sans carte microSD** (version 6.1.10) : la recherche périodique d’une carte pouvait provoquer un redémarrage isolé. C’est corrigé.

## Demander de l’aide plus facilement

À partir de la 6.1.10, dans la page Web de l’écran, **Diagnostic** propose **Télécharger le rapport SAV**. Ce fichier texte donne la version, la cause du dernier démarrage et l’état des lectures. Il ne contient ni mot de passe, ni nom de réseau Wi-Fi, ni numéro de série.

## Réservé à la version 6

![Mode démo : choix de l’installation simulée.](images/menus/mode-demo-sombre.png)
![Tableau de bord en mode démo, signalé sous l’heure.](images/menus/accueil-demo-sombre.png)

**Mode démo.** **Réglages → Système → Mode démo** montre l’écran avec une installation fictive : soleil, puissance, batterie, maison et borne au choix. Le Wi-Fi et toutes les commandes sont arrêtés pendant la démo. Les vrais réglages sont conservés. Pour revenir, maintenir **MODE DEMO** 2 secondes sur l’accueil, puis choisir **Passer en réel**.

**Vues de l’accueil.** Faire glisser l’accueil vers la gauche ou la droite pour passer du tableau de bord à **Maison solaire**, **Flux en direct** et **Journée solaire**. Les vues affichées se choisissent dans **Réglages → Écran → Vues de l’accueil**.

**Mise en service guidée.** L’assistant enchaîne le Wi-Fi, le numéro du logger et le modèle d’onduleur, puis propose les menus à laisser ouverts au client.

![Choix des menus laissés ouverts au client.](images/menus/menus-client-sombre.png)

## Versions précédentes

[4.9.2](NOTES_4.9.2.md) · [4.9.1](NOTES_4.9.1.md) · [4.9.0](NOTES_4.9.0.md) · [4.8.12](NOTES_4.8.12.md) · [fichiers 4 Mo publiés](https://github.com/Chasticot/DEYE_LVGL_GUITION/releases) · [fichiers 16 Mo publiés](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo/releases)
