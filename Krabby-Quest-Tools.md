# Welcome to the Krabby Quest Tools Sub!
This page is for all things Krabby Quest Tools.

## Getting Started
Use the **Installer Tool** to make a known-good **Resources Folder**. This is also known as a **Workspace Directory**.
_An example of a known-good Workspace Directory can be seen on the Installing the Game wiki._

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/4a79a3d6-c810-4ca9-89ef-f04b83508cd1)

Once completed, loading into the Krabby Quest Tools will take you to the **Editor Homepage**. 
Wherever you selected to install the game's **Workspace Directory** to in the **Installer**, drag that folder into the textbox that says "Workspace Directory" and click **Choose this Directory**.

_Note: The Game Resources folder is going to be required later only in the event you make changes to any of the databases that power the game engine; for this section of the wiki, it is not right now required._ 

## Editor Homepage
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/bcf02e4c-3444-4259-9149-0a44e8cafc1b" height=400px/>

The Homepage is the gateway to all functions of Krabby Quest Tools. It encompasses the following pages:
- [x] The Level Viewer
- [x] The Asset Database Editor
- [x] The Map Screen Editor
- [x] The Save File Editor
- [x] The Content Extractor
- [x] The Block Database Gallery 
- [x] The Blitz3D Object Tree Viewer

-----

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/f9545619-5f21-42da-9156-c63835a93169)

It also has a section that will open up to any level _(*.lv5)_ file found in the **Workspace Directory** in the _levels_ directory.

## The Level Viewer
The level viewer ("Level Editor") is a powerful tool that enables you to view the structure of any Krabby Quest level in the original game, as well as Custom Content levels as well. 

### The Level Preview
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/07ec622d-6233-44c4-bc65-db8d232ed7d7)

The level preview contains to "Layers" on the top right, **Integral and Decorative** layers. Each layer contains **Level Data Blocks**. 
- Integral Layer contains the structure of the level, such as Walls, Floors, Conveyors, Gates, Signs, etc. 
- Decorative Layer contains the placement of decorations, pickups, etc. 

You can use the _Fit to Screen_ button to resize the preview to match the Width and Height of your Window. 

Clicking on any **Level Data Block** will update the view to highlight all blocks of the same type. It will also open the **Information Pane** on the left to view information about the selected **Level Data Block**.

### The Information Pane
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/7bdb78ca-aed8-4a0e-9b12-97396ac4f158" height=600px />
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/61017e0c-70b0-4e4e-b43d-6b3cdfb9a518" height=600px />

This pane contains numerous cards each serving information about the currently selected **Level Data Block**. 

**Level Data Block**
> See more: [Level Data Block wiki](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/StinkyFile-Reference#level-data-block-structure)

**Block Parameters** 
> See more: [Block Parameters Programming Reference](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/Krabby-Quest-Game#block-parameters)

**Messages** 
> See more: [Level Strings](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/StinkyFile-Reference#level-data-file-structure-lv5)

**Map Data** 
> See more: [Using Level Properties & Data](https://github.com/JDrocks450/KrabbyQuestEmu/wiki/StinkyFile-Reference#using-level-properties--data)

**Todo List** 
> A legacy feature of the Editor that can list any **Level Data Blocks** in the level that have yet to be documented. This feature is rarely used as most > **Level Data Blocks** have been documented and discovered. 

_Any changes made to this pane must have the Save All button pressed thereafter._

## The Asset Database Editor
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/3a7e9c6b-0e79-45da-8bd7-d21fdf1cc550" height=500px/>

This tool allows the user to build connections between **Level Data Blocks, GameObjects (Game Engine) and Resource files**. 
Effectively, this tool allows a **Level Data Block** being interpreted by the Game Engine to have a set of Graphics, Models and Sounds it can call upon to do its normal gameplay functions.  

In the example above, the **Level Data Blocks** ROADREG and RESERVED are using the Texture Resource, "floorroad.jpg".

You can see the following fields in the example above:
1. **File Name:** The name the resource was given in the Content Pack files (res1.dat, res2.dat, etc.) _See: Content Extractor_
    - _This cannot be changed._
2. **Database Name:** The name you can give this to help you remember what significance it has. I named it, "floorroad" above.
    - _This will be the name displayed on the left, where you can select a resource to view. If no name is set, it will be the File Name._  
3. **Asset GUID:** This is a unique identifier given to this asset file, denoted with an "A" prefix. 
    - _This is awarded by StinkyFile, no it cannot be changed._
4. **Asset Type:** Generally selected automatically, this will describe how the game should interpret this resource. 
5. **References:** What **Level Data Blocks** (and by extension, **GameObjects**) reference the resource. 

To add a reference, simply select the **Level Data Block** you want to use this resource from the Gallery below. 

Make sure to click **Save**!

## The Map Screen Editor
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/b0d844fb-9d6a-46cd-b2b9-05f195e75281" height=500px/>

This screen will allow you design the map seen on the **Level Select Screen** in the **Game Engine**. 

These waypoints can be placed anywhere you like, and they will connect to each other in order the levels appear in the _levels directory in the Workspace_. 

### Placing a Marker
You can place a marker by selecting the level on the left side, and then clicking on the spot on the map where you want to place it. 

### Moving a Marker
You can move a placed marker by clicking **Move Marker** and proceeding to select a marker. Once you found a good spot, click again. 

### Removing a Marker
You can remove a placed marker by clicking **Delete Marker** and proceeding to select a marker. It will now be _Unplaced_ on the left pane. 

Changes made will go to the _mapsdb.xml_ file in the **Workspace directory**. 

## The Save File Editor
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/dcd37796-3a4d-44a2-9c52-dfc18fb5afcb" height=500px/>

This screen will allow you to view the contents of a **Krabby Quest EMU Save File**. _Sorry, original game save files are not supported._

To view a save file, drag it into the Drag & Drop box, or select it from the menu. 

### Viewing Game Totals
At the top, Game Totals are shown. TOTAL SCORE, SPATULAS LEFT, LEVELS UNLOCKED, LEVELS PASSED, PERFECT LEVELS are all totals that can be seen in this tool. 

### Viewing a Level's Scores
On the left, there are levels that can be selected. Select a level, and the right menu will be updated with the data for that level. LEVEL SCORE, PATTIES COLLECTED, BONUSES COLLECTED (Bonus Bubbles), RATING, and TIME REMAINING are shown. 

You can also see the last ten plays that were awarded a high score. 

## The Content Extractor
<img src="https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/d1621f65-51a5-4280-908f-e18e0cb1e147" height=500px/>

This screen will extract the contents of Content Pack files the game uses to ship its resources. They're packed in two pieces - a MANIFEST and a DATA file. 

> The installer uses all of these tools for you -- this is how you extract res1.dat and res2.dat.
> res1.dat is the manifest -- as in where all the data lives, and res2.dat is the actual data. 
> Plug those files in to both fields, and lo and behold you can preview the resources inside.

_The waterfall at the top is how much data each resource in these packs takes up._

Select from the left the resource's name to view it in a hex editor.

Clicking **Open File** will extract it to the **Workspace directory** then open it in the Default Program for that file association.

### Extracting Resources
Grabbing just one file? You can use the **Extract File** button at the bottom. Using **Extract All...** will automatically extract all assets to the **Workspace Directory** at the top in the _Graphics folder_. 
