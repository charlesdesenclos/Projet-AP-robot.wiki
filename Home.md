Rapport Projet AP :




Récupération de l’information fourni par le capteur de couleur





Sommaire



I.	Présentation du projet
II.	Pièces nécessaire
III.	Présentation de la libraire 
IV.	Montage du projet 
V.	Présentation du code
VI.	Source






















Présentation du Projet

Le projet principal est de créer un robot type micro mouse qui doit pouvoir se déplacer sur une piste en utilisant les couleurs pour savoir le sens et de pouvoir se déplacer dans un circuit.

Nous nous allons nous intéresser à la partie qui va récupérer l’information fourni par le capteur de couleur. Le capteur doit récupérer la couleur vers le shield. Puis via le code interpréter les valeurs récupérer puis les stocker dans des variables spécifiques pour chaque valeur pour red, green, blue pour que l’autre groupe qui gère la stratégie de détection du sens de marche à partir d’un code de couleur au sol qui puisse utiliser les chiffres renvoyés pour chaque couleur primaire pour avoir leurs couleurs bleu, blanc, rouge.






Pièces nécessaire

Les pièces :

-	Une carte arduino
-	Un shield 
-	Un capteur de couleur Grove 101020341
-	Un câble 4 conducteurs
-	Un câble pour relier le pc à la carte arduino



Capteur de couleur Grove 101020341 :

Le capteur permet de détecter la couleur d’une source lumineuse ou d’un objet. Il est basé sur le capteur TCS34725FN et communique via un port I2C.

Le capteur est composé de 16 photodiodes avec différentes filtres ( 4 rouges, 4 verts, 4 bleus et 4 sans filtre).

Le capteur se raccorde sur un port I2C du Grove Base Shield ou du Mega Shield via un câble 4 conducteurs inclus.

Information  technique:

-	Interface : compatible Grove
-	Alimentation : 3.2 à 6 Vcc
-	Protocole : I2C 16 bits
-	Température de service : -40 à +85  °C
-	Dimensions : 40 * 20 * 12 mm
-	Version 2.0
-	Compatible avec les supports Wrapper 1 * 2

Principe de fonctionnement du capteur :

 

Le capteur est utilisé pour détecter la couleur lumineuse ou la couleur des objets. Il peut être utilisé pour détecter la couleur d’une source lumineuse, l’interrupteur LED doit être éteint et la source lumineuse doit éclairer directement le capteur sinon s’il est utilisé pour détecter la couleur d’un objet, la LED doit être allumée. Le capteur détecte la couleur grâce à la détection de réflexion.

Information complémentaire sur le capteur :
 











Présentation de la librairie

La bibliothèque Grove_I2C_Color_Sensor_TCS3472 a été créer par Kevin Townsend pour Adafruit Industries, Licence BSD.

La bibliothèque utilise le port I2C pour communiquer et 2 broches sont nécessaires pour l’interface.

Pour inclure la bibliothèque dans le code il faut : 
#include "Adafruit_TCS34725.h"










Présentation du code


 
 
 
 

Source

Lien du projet sur github : 
https://github.com/charlesdesenclos/Projet-AP-robot

Lien du capteur :

https://www.gotronic.fr/art-capteur-de-couleur-grove-101020341-26487.htm

Lien de la procédure pour l’installation de la bibliothèque :

https://wiki.seeedstudio.com/Grove-I2C_Color_Sensor/

Lien de la librairie :

https://github.com/Seeed-Studio/Grove_I2C_Color_Sensor_TCS3472

