# 🇫🇷 Extraction d'images constituant le jeu de données

## 🎯 Objectif

L'objectif est de constituer un jeu de données exploitable par des data scientists en computer vision. <br/>
Pour cela, [le photoréalisme des données générées a été préalablement prouvé](https://github.com/twin-city/domainadaptation-benchmark). Par la suite, une [analyse de sensibilité](https://github.com/twin-city/pedestrian-detection-sensitivity-analysis) a été réalisée.<br/>

## 🌟 Avantages

Au-delà de fournir des données exploitables, les jeux de données Twincity présentent de nombreux avantages énumérés ci-dessous.

### ⚖️ Protéger les libertées individuelles des citoyennes et citoyens

Les scènes sont créées à partir de données cadastrales et n'exploitent aucune données à caractère personnel. Les données utilisées sont précisées ([données OpenStreetMap](https://www.openstreetmap.org/)). <br/>
Les objectifs sous-jacents sont d'apporter de la transparence, d'assurer le devoir de redevabilité propre aux agents du service public et l'explicabilité des algorithmes développés.

### ♾️ Fournir des images paramétrables à l'infini

L'utilisateur/ice peut jouer une multitude de scénarios et scènes différents afin d'obtenir les données répondant à ses besoins. Le nombre d'images désiré est également paramétrable.<br/>

#### 💡 Exemples 

Il/elle lui sera possible de générer un jeu de données constitué de 100 images de jour avec une foule de 200 personnes, puis un autre de 200 images avec 5 piétons de nuit avec du brouillard. <br/>
Les piétons et véhicules se déplacent progressivement sur les images, permettant d'obtenir un jeu de données varié.

### 🫱🏻‍🫲🏿 Replacer l'éthique au coeur de nos travaux

Le générateur de données a été réalisé par un duo mixte ([une développeuse / EIG](https://github.com/JehanneDussert/) et [un développeur](https://github.com/notraore/)). Les données représentent des personnes au physique, morphologie, couleur de peau, taille, variés.<br/>

👷 Axes d'amélioration : 
- obtenir des âges plus variés (actuellement, les piétons ont entre 25 et 50 ans)
- avoir des morphologies encore plus variées
- modéliser des personnes atteintes de handicap visibles (en fauteuil roulant, avec une canne etc) et simuler des démarches différentes 

## ⚙️ Fonctionnement

Afin de réaliser les captures d'images dans Twincity, il a fallu : 
- placer deux caméras : l'une avec vision RGB, l'autre avec la segmentation sémantique
- alterner d'une caméra à l'autre pour réaliser la prise de vue
- créer un tableau de Transform qui permettront de repositionner la caméra en fonction du choix de l'utilisateur/ice

### ⚠️ Difficultés rencontrées

#### 📸 Concernant la capture de la même image en RGB et sémantique

De par l'animation des piétons et véhicules, il a fallu entre les deux captures : 
- mettre en pause l'animation de chaque entité en mouvement
- set leur Max Walk Speed à 0 puis la remettre à leur valeur initiale (600)
Grâce à cela, les piétons ne bougent plus entre la capture RGB et la sémantique. Un délai après les deux captures est arbitrairement défini, afin que les piétons aient le temps de se déplacer entre les duos de captures d'écran.

#### 🎨 Concernant la génération de couleurs pour la segmentation sémantique

Pour avoir une vue différente selon la caméra choisie, il a fallu : 
- spawn deux post-process volumes
- définir un Material appelé PPM_CustomDepthFull afin de constituer un Mask de 255 couleurs (réalisées à la main)
- associer le PPM_CustomDepthFull à l'une des deux caméras
- set le Render CustomDepth Pass à True et définir pour chaque élément segmenté quel sera son CustomDepth Stencil Value

Dans le cas des piétons et personnes au sol, leur CustomDepth Stencil Value est directement set dans leur blueprint.

👷 Axes d'amélioration : 
- il serait intéressant et très utile d'automatiser la création des couleurs
- il faudrait trouver un moyen de ne pas être limité en termes de nombre de couleurs
- il serait possible d'ajouter, en plus des positions prévues pour les caméras, un slider afin d'approcher / reculer voire faire tourner la caméra et avoir plus de choix dans les prises de vue réalisées

### 👩‍🏫 Ressources utiles

- [How to Create Masks With the Custom Stencil Buffer | Tips & Tricks | Unreal Engine](https://www.youtube.com/watch?v=PiQ_JLJKi0M)
- [ Unreal Engine 4 Tutorial - Custom Depth ](https://www.youtube.com/watch?v=ZeYlal1nYrQ)

### 🎯 Résultats attendus

![RGB & semantic view](https://github.com/twin-city/unreal-project/blob/master/demo/Semantic.gif)

![RGB diving view](https://github.com/twin-city/unreal-project/blob/master/demo/rgb-diving-view.jpg)

![Semantic diving view](https://github.com/twin-city/unreal-project/blob/master/demo/semantic-diving-view.jpg)

***


# 🇬🇧 Dataset image extraction

## 🎯 Goal

The aim is to create a dataset that can be used by data scientists in computer vision. <br/>
To achieve this, [the photorealism of the generated data has been previously proven](https://github.com/twin-city/domainadaptation-benchmark). Subsequently, a [sensitivity analysis](https://github.com/twin-city/pedestrian-detection-sensitivity-analysis) was performed.<br/>

## 🌟 Advantages

In addition to providing usable data, Twincity datasets offer a number of advantages, listed below.

### ⚖️ Protecting citizens' personal freedoms

Scenes are created from cadastral data and do not use any personal data. The data used is specified ([OpenStreetMap data](https://www.openstreetmap.org/)).<br/>
The underlying objectives are to bring transparency, to ensure the accountability of public service agents and the explicability of the algorithms developed.

### ♾️ Provide infinitely variable images

Users can play a multitude of different scenarios and scenes to obtain the data they need. The number of images required is also configurable.<br/>

#### 💡 Examples 

S/he can generate a dataset consisting of 100 daytime images with a crowd of 200 people, then another of 200 images with 5 pedestrians at night in fog.<br/> 
Pedestrians and vehicles move progressively through the images, making it possible to obtain a varied dataset.<br/>

### 🫱🏻‍🫲🏿 Replacing ethics at the center of our work

The data generator was created by a mixed duo ([a woman developer / EIG](https://github.com/JehanneDussert/) and [a man developer](https://github.com/notraore/)). The data represents people of varying physique, morphology, skin color, height.<br/>

👷 Areas for improvement: 
- obtain more varied ages (currently, pedestrians are between 25 and 50 years old)
- have even more varied morphologies
- model people with visible disabilities (in wheelchairs, with canes, etc.) and simulate different approaches

## ⚙️ How it works

In order to capture images in Twincity, we had to : 
- place two cameras: one with RGB vision, the other with semantic segmentation
- alternate from one camera to the other to capture images
- create an array of Transforms to reposition the camera according to the user's choice

### ⚠️ Difficulties encountered

#### 📸 Capturing the same image in RGB and semantics

Due to the animation of pedestrians and vehicles, it was necessary between the two captures : 
- pause the animation of each moving entity
- set their Max Walk Speed to 0 and then back to their initial value (600)
As a result, the pedestrians no longer move between the RGB and semantic captures. A delay after the two captures is arbitrarily set, so that the pedestrians have time to move between the duos of screen captures.

#### 🎨 Color generation for semantic segmentation

To obtain a different view depending on the camera chosen, we had to : 
- spawn two post-process volumes
- define a Material called PPM_CustomDepthFull to create a Mask of 255 colors (created by hand)
- associate the PPM_CustomDepthFull with one of the two cameras
- set the Render CustomDepth Pass to True and define the CustomDepth Stencil Value for each segmented element.

In the case of pedestrians and people on the ground, their CustomDepth Stencil Value is set directly in their blueprint.

👷 Possible improvements: 
- it would be interesting and very useful to automate color creation
- it would be necessary to find a way of not being limited in terms of the number of colors
- it would be possible to add, in addition to the camera positions, a slider to move the camera closer / further back, or even rotate it, and have more choice in the shots taken.

### 👩‍🏫 Useful resources

- [How to Create Masks With the Custom Stencil Buffer | Tips & Tricks | Unreal Engine](https://www.youtube.com/watch?v=PiQ_JLJKi0M)
- [ Unreal Engine 4 Tutorial - Custom Depth ](https://www.youtube.com/watch?v=ZeYlal1nYrQ)

### 🎯 Expected results

![RGB & semantic view](https://github.com/twin-city/unreal-project/blob/master/demo/Semantic.gif)

![RGB diving view](https://github.com/twin-city/unreal-project/blob/master/demo/rgb-diving-view.jpg)

![Semantic diving view](https://github.com/twin-city/unreal-project/blob/master/demo/semantic-diving-view.jpg)