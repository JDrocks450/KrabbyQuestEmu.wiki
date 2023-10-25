# Welcome to the KrabbyQuestEmu wiki!

In this wiki you can find various guides and information on the various functions of Krabby Quest EMU.

This project is divided into multiple parts. A brief summary of each of the aspects of the project is described below.

## Krabby Quest Tools (KQT)
> See more: [Krabby Quest Tools wiki](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Tools/#welcome-to-the-krabby-quest-tools-sub)

This is the powerful editor tool for all things about the project. It includes tools to interact with the original game's files, as well as tools to interact with KrabbyQuestEMU Save Files, Blitz3D models and animations, and view levels.

This tools works together with the Krabby Quest EMU Game to create the modern gameplay experience. _All changes made in the editor must be pushed to the game directory to be usable._

## StinkyFile
> See more: [StinkyFile Reference](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/StinkyFile-Reference#welcome-to-the-stinkyfile-wiki)

This is the API backend tool the Krabby Quest Game and Editor (KQT) use to interact, extract, manipulate, etc. the original game's files.
It is also responsible for the following functionalities:
1. Installation of the project using the **installer tool**. 
2. Opening Level Files, serving the LevelDB.
3. Opening Game Assets, serving the AssetDB.
4. Opening and Maintaining Save Data files.
5. Serving the WaypointDB, which keeps track of where all the flags on the map screen are positioned.
6. Exporting 3D models using Blender. 

## StinkyFile.Blitz3D
This is a C# implementation of Blitz3D's model pipeline. It can load models, animations, etc. and represent them in a object-tree model. 
It also contains functionality to build a visual representation of the structure of the 3D mesh/model. 

## Krabby Quest Game
> See more: [Krabby Quest Game wiki](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Game#welcome-to-the-krabby-quest-game-wiki)

This is the gameplay experience to play the original game. It uses databases to power the gameplay experience that can be edited using the Krabby Quest Tools.
The game engine is capable of, but not limited to:
1. Level progression
2. Saving player game data
3. Compiling and building AnimationControllers and AnimationClips to make animations for the gameplay experience from Blitz3D files.
4. Building and displaying original game levels from the original game's data.
5. Using connections made in KrabbyQuestTools to make objects function like the original game. 
6. Displaying levels made in custom level creation tools. 
7. Score-keeping, bonus bubbles, golden spatulas. 



This wiki also contains references for certain topics/aspects of these parts of the project on the right.

See an issue? Suggest a change!
