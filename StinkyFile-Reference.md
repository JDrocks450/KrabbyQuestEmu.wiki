# Welcome to the StinkyFile Wiki!
This wiki is for all things StinkyFile -- the API powering the ability to extract, view, and maintain the files used in the Original Game. 

# Level Data Structure

## Level Data File Structure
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