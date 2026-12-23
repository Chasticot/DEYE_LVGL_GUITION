# Veille de l'écran — un ou deux créneaux

Pendant les créneaux choisis, l'affichage LCD est désactivé et le rétroéclairage est éteint. **Le tactile reste actif pour réveiller l'écran.** La luminosité pendant l’éveil est un réglage séparé : page Web de l’écran, lien **Luminosité avancée** (depuis les versions 4.10.2 et 6.0.9). Elle ne varie pas selon l’heure.

Les lectures de l'onduleur, les bornes, les automatismes et l'accès Web continuent pendant cette veille. Elle concerne l'affichage, sans mettre le processeur en sommeil profond.

## Régler les horaires

1. Ouvrir **Réglages → Écran → Veille horaire**.
2. Activer **Activer la veille**.
3. Renseigner **Créneau 1 : début** et **fin**, par exemple **23:00 → 07:00**.
4. Pour un second horaire, activer **Activer le créneau 2**, puis saisir ses heures, par exemple **13:00 → 14:00**. Laisser cette option désactivée pour conserver un seul créneau ; ses heures sont alors masquées sur l'écran.
5. Régler la **Durée de réveil (s)**, **60 secondes par défaut**, de 1 à 3 600 secondes.
6. Toucher **Enregistrer** et laisser l'écran redémarrer.

Les heures suivent l'heure locale de l'écran. Chaque créneau peut traverser minuit ; son heure de fin doit différer de son heure de début lorsqu'il est actif. Les créneaux peuvent se chevaucher ou se suivre : la veille continue tant qu'au moins l'un des deux s'applique.

Le même paramétrage existe dans la page Web, rubrique **Écran → Veille et réveil tactile**. Les réglages sont sauvegardés après redémarrage/OTA et inclus dans l'export/import de configuration. Un ancien réglage ou export à un seul créneau conserve ses horaires ; le deuxième reste désactivé.

![Premier créneau et activation facultative du second.](images/menus/veille-clair.png)

![Après défilement : deuxième créneau actif et durée de réveil. Les horaires sont des exemples.](images/menus/veille-deux-creneaux-clair.png)

Captures rendues par le logiciel de l’écran avec des données simulées ; ne pas recopier les horaires sans les adapter.

## Réveiller l'écran

Pendant la veille, toucher normalement l'écran pour le rallumer temporairement. Le contact est filtré pour écarter les parasites. **Le toucher de réveil n'actionne aucun bouton** : relâcher le doigt, puis toucher la commande voulue.

Chaque nouveau contact confirmé prolonge le réveil. À l'expiration de la durée choisie, l'affichage et le rétroéclairage s'éteignent à nouveau si un créneau est encore actif. À la sortie du dernier créneau, l'écran reste allumé normalement.

Comme auparavant, une entrée dans un créneau, notamment après la première mise à l'heure, laisse aussi cette durée de réveil avant l'extinction. Cela laisse accès aux réglages au démarrage. Une opération OTA maintient l'affichage éveillé pendant son déroulement.

**Sans heure valide, l'écran reste allumé.** Vérifier **Réseau / heure → Heure / NTP** ou régler l'heure manuellement si nécessaire.

## En cas de doute

- **Écran noir en journée** : toucher l'écran, puis vérifier les deux créneaux, l'heure et le fuseau.
- **L'écran ne s'éteint jamais** : vérifier que l'heure est réglée et que la veille est activée.
- **L'écran se rallume seul** : relever la version et l'heure du réveil, puis les transmettre à l'assistance.
