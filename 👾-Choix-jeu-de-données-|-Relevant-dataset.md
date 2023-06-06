# 🇫🇷 Choix des données générées

## 🎯 Objectif

Twincity permet aux data scientists en computer vision d'accéder facilement à des données synthétiques correspondant à leurs besoins. <br/>
L'objectif étant de détecter des biais algorithmiques (exemple : mon algorithme de détection de piétons fonctionne-il aussi bien sur des scènes de jour que de nuit ?), il a été nécessaire d'établir une feuille de route sur les données pertinentes à extraire.

## ⚙️ Critères de sélection

Pour choisir les données les plus pertinentes à extraire, j'ai procédé à une méthode en entonnoir, en partant des données les plus évidentes à extraire à celles plus spécifiques.

Les cas d'usage retenus étant la détection de piétons ainsi que de personnes au sol, les critères retenus étaient les suivants : 
- ouverture des données possible :
  - provenance des données réelles permettant la création du jumeau numérique : données cadastrales en open source disponibles sur [OpenStreetMap](https://www.openstreetmap.org)
  - absence de données à caractère personnel : les données représentant les piétons et véhicules sont purement fictives
- qualité des données extraites en termes de :
   - pertinence
   - photoréalisme
   - représentativité
   - précision : plus particulièrement en ce qui concerne les métadonnées
- jeu de données complet ou suffisant :
  - variété des images extraites
  - quantité d'images
- jeu de données exploitable : 
  - les données ne nécessitent pas de traitement supplémentaire pour être exploitées
  - format adapté : images et fichiers
  - annotation des images
  - labels et classes décrivant les images
  - extraction au format RGB et avec segmentation sémantique pour faire de la détection d'objets d'intérêt

### 👾 Données générales

Les données extraites sont : 
- des images photoréalistes du jumeau numérique afin de constituer un jeu de données exploitable
- des métadonnées stockées dans un fichier Json décrivant les scènes générées

### 📷 Données les plus évidentes à extraire

Dans un premier temps, il a été question de réaliser : 
- des immeubles (architecture haussmannienne)
- du mobilier urbain
- de la végétation
- des piétons avec des morphologies / tailles / couleurs de peau variées, le cas d'usage retenu étant la détection de piétons
- des véhicules
- des variations de luminosité pour extraire des données de jour et de nuit
- des variations de conditions météorologiques : ensoleillé, nuageux, pluvieux, brumeux etc

### 📷 Données plus spécifiques à extraire

Dans un deuxième temps, ont été retenues la conception et visualisation des données suivantes : 
- des personnes au sol, afin d'ajouter un nouveau cas d'usage de détection de personnes en danger
- des variations d'angle et de position de la caméra capturant les images (prise de vue frontale, en plongée, en contre-plongée)

### 📝 Métadonnées pertinentes

Dans un dernier temps, les métadonnées utiles aux data scientists en computer vision ont été affinées avec une description :
- des conditions météorologiques
- de la date (minutes/heure/jour/mois)
- de la rotation de la caméra (pitch/yaw/roll)
- de la position de la caméra (x/y/z)
- du nombre de véhicules
- des piétons à travers la génération d'un tableau comportant leur identifiant ainsi que leur code RGB uniques
- des personnes au sol à travers la génération d'un tableau comportant leur identifiant ainsi que leur code RGB uniques

Chaque jeu de données images se voit associer un fichier métadonnées décrivant ce dernier.


***


# 🇬🇧 Generated data selection

## 🎯 Goal

Twincity enables data scientists in computer vision to access easily to synthetic data corresponding to their needs. <br/>
With the aim of detecting algorithmic biases (e.g. does my pedestrian detection algorithm work equally well on day and night scenes?), it was necessary to draw up a roadmap of the relevant data to be extracted in computer vision.

## ⚙️ Selection criteria

To choose the most relevant data to extract, I used a funnel method, starting with the most obvious data to extract and moving on to more specific data.

Since the use cases selected were the detection of pedestrians and people on the ground, the criteria used were as follows: 
- data openness :
  - source of the real data used to create the digital twin: open source cadastral data available on [OpenStreetMap](https://www.openstreetmap.org)
  - absence of personal data: data representing pedestrians and vehicles is purely fictitious
- Quality of extracted data in terms of :
   - relevance
   - photorealism
   - representativeness
   - accuracy: particularly with regard to metadata
- complete or sufficient dataset :
  - variety of images extracted
  - quantity of images
- usable dataset : 
  - the data does not require additional processing to be exploited
  - suitable format: images and files
  - image annotation
  - labels and classes describing images
  - RGB and semantic segmentation extraction for object-of-interest detection

### 👾 General data

The data extracted are : 
- photorealistic images of the digital twin in order to constitute a usable dataset
- metadata stored in a Json file describing the scenes generated

### 📷 The most obvious data to extract

Initially, the aim was to create : 
- buildings (Haussmann-style architecture)
- street furniture
- vegetation
- pedestrians with various morphologies/sizes/skin colours, the use case chosen being pedestrian detection
- vehicles
- variations in luminosity to extract day and night data
- variations in weather conditions: sunny, cloudy, rainy, foggy, etc.

### More specific data to be extracted

In a second phase, the design and visualisation of the following data was selected: 
- people on the ground, in order to add a new use case for detecting people in danger
- variations in the angle and position of the camera capturing the images (frontal view, bird's-eye view, low angle view)

### 📝 Relevant metadata

Finally, the metadata useful to data scientists in computer vision has been refined with a description of :
- weather conditions
- date (minutes/hour/day/month)
- camera rotation (pitch/yaw/roll)
- camera position (x/y/z)
- number of vehicles
- pedestrians, by generating a table containing their unique identifier and RGB code
- people on the ground, by generating a table containing their unique identifier and RGB code.

Each image dataset is associated with a metadata file describing it.