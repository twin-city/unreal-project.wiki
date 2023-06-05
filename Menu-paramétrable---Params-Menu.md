# 🇫🇷 Menu paramétrable

## 🎯 Objectif

Afin de rendre l'outil le plus maniable possible par un utilisateur/ice externe, j'ai décidé de proposer un menu pour paramétrer son monde et ainsi, les images ou vidéos qui en seront extraites.

L'objectif de cet onglet est de permettre de paramétrer le quartier généré, plus précisément :
- concernant l'environnement : choisir le nombre de piétons se déplaçant, ceux au sol, le nombre de véhicules ;
- concernant la météo : choix de la date (jour/mois), du moment de la journée (heure/minutes), des conditions météorologiques (ensoleillé, brumeux, pluvieux...), possibilité de laisser le temps passer ou non pendant la génération d'images ;
- concernant la caméra : choix du nombre d'images générées, de l'angle de prise de vue (frontale, plongée, contre-plongée), possibilité de passer en vue sémantique.

## 🌤️ Conditions météorologiques

En computer vision, les variations de luminosité (jour/nuit) et de conditions météorologiques (pluie, de la neige, brouillard, soleil) sont particulièrement utiles afin de complexifier la détection de piétons.

### 💻 Comment j'ai procédé

Les ressources qui m'ont été utiles :
- [Le Dynamic Volumetric Sky](https://www.unrealengine.com/marketplace/en-US/product/dynamic-volumetric-sky)
- [HTF do I? Use the Check Box Widget in UMG](https://www.youtube.com/watch?v=k4Px74AS9es)
- [Faire un MENU de A à Z sur Unreal Engine 5 #1](https://www.youtube.com/watch?v=zUOmumKDF9o&t=1201s)

Et plus généralement, la documentation d'Unreal.

### Résultat

![Menu - cars view](https://github.com/twin-city/unreal-project/blob/master/demo/cars.png)

![Menu - park view](https://github.com/twin-city/unreal-project/blob/master/demo/park.png)

![Menu - semantic view](https://github.com/twin-city/unreal-project/blob/master/demo/semantic.png)

***

# 🇬🇧 Params menu

## 🎯 Goal

In order to make the tool as easy to use as possible for an external user, I've decided to provide a menu for setting the parameters of the world and the images or videos that will be extracted from it.

The aim of this tab is to allow you to set the parameters of the neighbourhood generated, and more specifically :
- environment: choose the number of pedestrians moving around, those on the ground, the number of vehicles, etc;
- weather: choose the date (day/month), time of day (hour/minutes), weather conditions (sunny, foggy, rainy, etc.), and whether or not to let the weather pass during image generation;
- camera: number of images to be generated, shooting angle (frontal, plunge, low angle), ability to switch to semantic view.

## 🌤️ Weather conditions

In computer vision, variations in luminosity (day/night) and weather conditions (rain, snow, fog, sun) are particularly useful for making pedestrian detection more complex.

### 💻 How I went about it

Resources that were useful:
- [The Dynamic Volumetric Sky](https://www.unrealengine.com/marketplace/en-US/product/dynamic-volumetric-sky)
- [HTF do I? Use the Check Box Widget in UMG](https://www.youtube.com/watch?v=k4Px74AS9es)
- [Making a MENU from A to Z on Unreal Engine 5 #1](https://www.youtube.com/watch?v=zUOmumKDF9o&t=1201s)

And more generally, the Unreal documentation.

### Result

![Menu - cars view](https://github.com/twin-city/unreal-project/blob/master/demo/cars.png)

![Menu - park view](https://github.com/twin-city/unreal-project/blob/master/demo/park.png)

![Menu - semantic view](https://github.com/twin-city/unreal-project/blob/master/demo/semantic.png)