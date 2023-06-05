# 🇫🇷 Extraction d'informations décrivant le jeu de données

## 🎯 Objectif

L'objectif est de décrire les images extraites avec exactitude afin de comparer les résultats du modèle d'IA avec les vraies informations fournies à travers la génération d'un fichier de métadonnées.

### 💡 Exemple

☀️ Le fichier de métadonnées indiquent que 50 piétons sont présents sur la scène, et mon algorithme n'en a détecté que 47. Il s'agissait d'une scène de nuit.<br/> 
🌜 Sur la même scène prise de jour, mon modèle en détecte le bon nombre. <br/> 
👉 Je peux donc partir du postulat qu'un biais existe en fonction de la luminosité des images exploitées.

### 📝 Métadonnées à générer

Les métadonnées à générer ont été définies préalablement et sont énumérées [ici](https://github.com/twin-city/unreal-project/wiki/Choix-jeu-de-donn%C3%A9es-%7C-Relevant-dataset#-m%C3%A9tadonn%C3%A9es-pertinentes).

## ⚙️ Fonctionnement

Afin d'extraire les métadonnées, plusieurs étapes ont été nécessaires : 

### Création d'une classe C++

#### Structure métadata

Une structure est créée avec :
- le choix du quartier
- la date
- la météo
- la rotation de la caméra
- la position de la caméra
- le nombre de véhicules
- pour les piétons : une map associant un int (ID du piéton) à une FString (le code RGB)
- pour les personnes au sol : une map associant un int (ID de la personne) à une FString (le code RGB)

#### Deux fonctions C++ : WriteStructToJsonFile et WriteMetaDatasToFile

Ces fonctions permettent l'écriture de la structure dans un Json selon le chemin défini.<br/>
WriteStructToJsonFile peut être appelée dans un Blueprint.

### 📀 Fonction blueprint pour récupérer les données, les stocker, et les écrire dans un fichier

Une fois le nombre d'images précisé et le bouton "Générer" du menu pressé par l'utilisateur/ice, la fonction blueprint WriteMetaDatas est appelée.<br/>
Dans cette fonction, les informations de la caméra, des entités (piétons, personnes au sol, véhicules) sont récupérées et stockées dans la structure MetaData précédemment codée.<br/>
La fonction WriteStructToJsonFile est appelée avec en paramètre la structure et le chemin du fichier à créer.

### 🎨 Création des ID et code RGB des piétons et personnes au sol

L'intérêt de choisir une [TMap<int, FString>](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TMap/) pour stocker l'ID et le code RGB est que la key (l'ID) sera unique.<br/>
Chaque piéton / personne au sol se voit associer dans son construction script un code RGB de type Linear Color. La map associe ainsi l'ID unique du piéton à sa linear color et est stockée dans la structure.

### 🎯 Résultats attendus

Voici un exemple de fichier de métadonnées suite à la génération d'un jeu de données images : 

![Metadata file example](https://github.com/twin-city/unreal-project/blob/master/demo/metadatas.png)

👷 Amélioration possible : la date pourrait être au format ISO 8601 "YYYY-MM-DD” “HH:MM:SS" pour plus de clarté.

### 👩‍🏫 Ressources utiles

- [UE5 C++ 1 - Comment Lire et Écrire Fichiers Text avec C++? - Unreal Engine Tutoriel Éditeur CPP](https://www.youtube.com/watch?v=_d2KW7UCf1Y&t=187s)
- [UE5 C++ 2 - Comment Lire et Écrire Fichiers Json avec C++? - Unreal Engine Tutoriel Éditeur CPP](https://www.youtube.com/watch?v=Zpf5Bpe0GbE)


***


# 🇬🇧 Metadata extraction

## 🎯 Goal

The aim is to accurately describe the extracted images in order to compare the results of the AI model with the real information provided through the generation of a metadata file.

### 💡 Example

☀️ The metadata file shows 50 pedestrians in the scene, and my algorithm only detected 47. This was a night scene.
🌜 On the same scene taken in daylight, my model detects the right number. 
👉 I can therefore assume that a bias exists depending on the brightness of the images used.

### 📝 Metadata to be generated

The metadata to be generated has been defined in advance and is listed [here](https://github.com/twin-city/unreal-project/wiki/Choix-jeu-de-donn%C3%A9es-%7C-Relevant-dataset#-m%C3%A9tadonn%C3%A9es-pertinentes).

## ⚙️ How it works

In order to extract the metadata, several steps were necessary: 

### Creation of a C++ class

#### Metadata structure

A structure is created with :
- choice of district
- date
- weather
- camera rotation
- camera position
- number of vehicles
- for pedestrians: a map associating an int (pedestrian ID) with an FString (the RGB code)
- for people on the ground: a map associating an int (person ID) with an FString (the RGB code)

#### Two C++ functions: WriteStructToJsonFile and WriteMetaDatasToFile

These functions write the structure to a Json file according to the defined path.<br/>
WriteStructToJsonFile can be called in a Blueprint.

### 📀 Blueprint function for retrieving data, storing it and writing it to a file 

Once the number of images has been specified and the "Generate" menu button pressed by the user/ice, the WriteMetaDatas blueprint function is called. <br/>
In this function, information about the camera and entities (pedestrians, people on the ground, vehicles) is retrieved and stored in the previously coded MetaData structure. <br/>
The WriteStructToJsonFile function is called with the structure and path of the file to be created as parameters.

### 🎨 Creating IDs and RGB codes for pedestrians and people on the ground

The advantage of choosing a [TMap<int, FString>](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TMap/) to store the ID and RGB code is that the key (ID) will be unique. <br/>
Each pedestrian/person on the ground is assigned a Linear Color RGB code in its construction script. The map thus associates the pedestrian's unique ID with its linear color and is stored in the structure.

### 🎯 Expected results

Here's an example of a metadata file generated from an image dataset: 

![Metadata file example](https://github.com/twin-city/unreal-project/blob/master/demo/metadatas.png)

👷 Possible improvement: the date could be in ISO 8601 "YYYY-MM-DD" "HH:MM:SS" format for greater clarity.

### 👩‍🏫 Useful resources

- [UE5 C++ 1 - How to Read and Write Text Files with C++? - Unreal Engine CPP Editor Tutorial](https://www.youtube.com/watch?v=YcTa_wMjCzY&t=62s)
- [UE5 C++ 2 - How do I read and write Json files with C++? - Unreal Engine CPP Editor Tutorial](https://www.youtube.com/watch?v=4wJ45mrzrkM)