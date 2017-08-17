Pour que le Firmware fonctionne, il faut au préalable installer les librairies Arduino et Processing.

1. [Téléchargez les sources](/grouan/traceur-suspendu/wiki/Sources-à-télécharger) : l'ensemble des librairies se trouvent dans l'archive des sources 😃 
2. Installez les librairies (ci-dessous)

## // Arduino

### Quelles librairies
Pas de question à se poser : toutes les librairies sont incluses dans l'archive des sources ⬆️ . Pour mémoire, en voici le détail :
* AccelStepper
* Adafruit_MotorShield
* AFMotor
* UTFT
* UTouch

⚠️ Le Motor Shield 1ère génération (avec 3 gros L293D apparents) fonctionne avec la [librairie Adafruit Motor Shield v.1](https://github.com/adafruit/Adafruit-Motor-Shield-library)

### Comment les installer
1. Lancez le logiciel Arduino (IDE)
2. Cliquez sur `Arduino > Préférences...`
3. Notez l'emplacement du carnet de croquis (en fait, le répertoire dans lequel il faut placer les fichiers qui fonctionnent avec Arduino). Pour Mac OSX, c'est qqch comme `/Users/xxxnomdutilisateurxxx/Documents/Arduino` + ajoutez `/libraries` pour repérer le dossier qui contient les librairies
4. Copiez le contenu du dossier `arduino-sources/libraries` que vous avez téléchargé dans les sources
5. Revenez dans le dossier Arduino dont vous avez noté le chemin en 3. Ex. pour Mac OSX : `/Documents/Arduino/libraries`
6. Collez les `arduino-sources/libraries`
7. Redémarrez le logiciel Arduino (IDE) pour que cela soit pris en compte

PS : on peut aussi installer via le logiciel Arduino : `Croquis > Inclure un bibliothèque > Ajouter la bibliothèque .ZIP...` Il faut dans ce cas zipper chaque librarie et les ajouter une à une...

## // Processing

### Quelles librairies

### Comment les installer
