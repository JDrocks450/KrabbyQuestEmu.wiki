# Welcome to the StinkyFile Wiki!
This wiki is for all things StinkyFile -- the API powering the ability to extract, view, and maintain the files used in the Original Game. 

# Level Data Structure

## Level Data File Structure (*.lv5)
`public partial class StinkyLevel`
 _See: StinkyLevel.cs_

Level Data Files are made up of Level Data Blocks. 

They contain valuable metadata about how the level should behave, as well as other information related to the level itself. 
Their structure in the original game data can be seen below: 

* `string HEADER` The version of the Stinky & Loof Level File. This header can be:
   - [ ] Stinky & Loof Level File v3 _Not Supported_
   - [x] Stinky & Loof Level File v5 (Krabby Quest, Supported)
   - [x] Stinky & Loof Level File v6 (Supported, not used by Krabby Quest)
* `string LEVEL WORLD NAME` The developer-name of the world.
* `int32 ID` The ID for the level.
* `string NAME` The name for the level, displayed everywhere in the Editor and Game.

-----

**Version 3 _(Supported Level Strings is set to: 5)_**
* `int32 LEVEL TIME` Time to complete the level.

**Version 5 _(Supported Level Strings is set to: 20)_**
* `int32 Unknown`
* `string CustomHouse`
* `int32 Unknown`
* `string CustomModel`
* `int32 LEVEL TIME` Time to complete the level.

**Version 6 _(Supported Level Strings is set to: 5)_**
_Everything from version 5 plus:_
* `int32 Unknown`
* `string CustomTexture`
* `int32 Unknown`
* `string CustomBackground`

-----

* `int32 LevelTexture` 
* `int32 LevelBackground`
* `int32 Columns` The amount of Columns of Level Data Blocks there are stored. 
* `int32 Rows` The amount of Columns of Level Data Blocks there are stored. 

-----

_Level Data Sections here._

INTEGRAL Data goes first, which is `4 bytes * Rows * Columns`

DECORATIVE Data goes next, which is, again, `4 bytes * Rows * Columns`

-----

* `string[] LEVEL STRINGS` The amount of Strings stored in this level. Strings are used for Signposts in Krabby Quest to tell the player about stuff. _This can range from 5 to 20 depending on Version number._
* `int32 LEVEL MUSIC` The music the level will play.

See: `internal void LoadFromDat(byte[] data, int index)` in StinkyLevel.cs

### Creating a Level Data File Parser
Using the API is simple and straightforward. To load a level, do the following:

Instantiate the `StinkyParser` object. This enables the ability to parse level data. 

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/b8e3c648-7c3c-4721-9f8f-90809622aa6d)

The parser then has multiple functions such as:

### Find All Levels in a Folder
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/94f9051a-d4b3-4a4d-81a9-e2b5e7b291b7)

In this example, I used the parser's `FindAllLevels` function to find every level file stored in the **Workspace Directory** in a folder called _levels_. 


![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/90f21ff9-30de-497a-85e8-2332eae180a5)

I can then use the `StinkyParser.LevelInfo` property to iterate over all loaded `StinkyLevel` instances.

### Loading a Singular Level
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/c35a47dc-eef1-43c9-9cfc-78017f7e95be)

In this practical example, I used the `StinkyParser.LevelRead` function to load a level from a file path the user dropped into my program. 

### Using Level Properties & Data
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/4267bd4a-d585-4903-9c1c-d3d0e5c77853)

Before attempting to use the `StinkyLevel` instance that I have been given, I am careful to call `RefreshLevel` when ready to use the data.
_This is to save on memory/resources._

**`StinkyLevel` contains all of the metadata for a level file in the form of properties you can access in your code.** 

<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/61017e0c-70b0-4e4e-b43d-6b3cdfb9a518" height=600px />

As you can see, there are numerous values you can use in your code for various applications. 

**Search Function Example**

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/d34985d2-f050-4dab-8485-b8c0816040ed)

In this example, I am making a basic search function. I am using the Properties `Name` and `LevelWorldName` to help the user search for the level they would like to play. 
_As you can see, accessing Level properties is simple by using the publicly-accessible properties on the `StinkyLevel` object._

### Reading Level Data Blocks
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/1cb07779-74f6-4ef0-85d6-c5a05db1fa74)

In this real-world example, I am using the `StinkyLevel.IntegralData` and `StinkyLevel.DecorationData` arrays to access `LevelDataBlock` instances containing data at specific X/Y coordinates as dictated by `row` and `column`.

Using these `LevelDataBlock` instances, I can access the following data:

## Level Data Block Structure
`public class LevelDataBlock` _See: LevelDataBlock.cs_

In the original game, these are stored as 4 bytes. These 4 bytes dictate which Level Data Block should go at the Row and Column it is at, in the order they appear in the file. 

There are two layers of these **Level Data Blocks** in the `StinkyLevel`: **INTEGRAL** and **DECORATIVE**.

StinkyFile expands on this greatly, adding lots of functionality to these Level Data Blocks that can be seen in the Krabby Quest Tools editor. 

-----

<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/7bdb78ca-aed8-4a0e-9b12-97396ac4f158" height=600px />

### Name
The name you have given to the **Level Data Block** to help you identify it. 

### Color 
The color the Editor will display it as in the **Level Preview** 

### Texture
The texture attached to it in the [Asset Database Editor](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Tools/_edit#the-asset-database-editor)

### Context
The WORLD this level is displayed in dictates what textures the WALLS, FLOORS, etc. the **Level Data Block** has access to. This Context property will show you what WORLD the level is in, and therefore what textures are being used. 

_Remember that Jellyfish Fields has Grassy Floors, where Sandy Beach (Goo Lagoon) has Sandy floors. This property dictates that._

### Rotation
The game will rotate the object to the cardinal direction selected. 

### Layer and ID
The layer and the ID of the **Level Data Block**. IDs are given to these by **StinkyFile** and are used to find this data in the **BlockDB**.

----

### Accessing Referenced Assets
_Before using this feature in your code, make sure to use the [Asset Database Editor](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Tools/#the-asset-database-editor) to reference some assets first!_

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/dc65caf2-52cd-4e71-9f0f-144aabfc1587)

Directly accessing this list, while **public** to empower developers, is ultimately not recommended. _Instead, try these helper methods._

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/7376cef0-59db-494a-b273-32fd25160bd8)

`GetFirstTextureAsset` is a macro-function to help you find the first texture conveniently. 

`GetReference` will return the Asset with the given AssetID. _This can be found in the AssetDB._

`GetReferences` will return all Assets of the given type, `TEXTURE`, `MODEL`, and `SOUND`

### Accessing Referenced Block Parameters
_Before using this feature in your code, make sure to use the Level Editor to reference some Block Parameters first!_

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/e86a1627-71c3-4233-81eb-7720cbdcf1e6)

`GetParameterByName` will help you get Parameters by their name and convert the type to the declared type safely. 

For more information, visit: [Block Parameters Programming Reference](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Game#block-parameters)