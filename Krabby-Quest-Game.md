# Welcome to the Krabby Quest Game Wiki!
This is related to aspects of how the Game Engine works.

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/d541e540-797e-4a7b-ab4b-ed2cb3bc4a80)

# Gameplay Mechanics & Systems

## Block Parameters
![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/e0420b90-5819-4dc6-8f10-e6488011c1c4)

**Block Parameters** are integral to how the Game Engine can create the gameplay experience correctly.

In summary, these are a set of _properties_ that the game engine will apply to _ANY_ GameObject that have Block Parameters set.
There are a number of them to choose from:
* **Prefab** - `string PrefabName` 
  - Will load the prefab object referenced with the value parameter by name.  
* **Color** - `string Color [BLUE, AQUA, GREEN, WHITE, RED, PURPLE, PINK, YELLOW]` 
  - Used by Gates to denote their color. 
* **uScale** - `double Scalar` 
  - Scales all dimensions of the object by the scalar.
* **AllowMotion** - `boolean Passable`
  - Allows/Disallows Spongebob and Patrick to move over this object.
* **Templater** - `string TemplateName`
  - Used by Houses. One object puts its Assets (Textures, Models, Sounds) into a Template. All Templates are cleared when a new level is loaded. _See: ApplyTemplater_
* **ApplyTemplater** - `string TemplateName` 
  - Once a Templater has been set, this Object will load and apply the Assets from the Template onto itself. 
* **Button Color** - `string Color`
  - The color Gate this button activates/deactivates. _The color of the button._
* **WALL** - `string WallType [Low, Medium, High]`
  - This object will be loaded as a Wall prefab. The `WallType` parameter dictates how tall the wall is. 
* **FLOOR** - `boolean Value`
  - Marks this object as a floor. Parameter is technically unnecessary, although most-all occurances are `FLOOR = true`
* **Tex_Context_1** - `int TextureIndex`
  - When in Sandy Beach, the texture at index `TextureIndex` will be loaded. 
* **Tex_Context_2** - `int TextureIndex`
  - When in Jellyfish Fields, the texture at index `TextureIndex` will be loaded. 
* **Tex_Context_3** - `int TextureIndex`
  - When in Kelp Forest, the texture at index `TextureIndex` will be loaded. 
* **Tex_Context_4** - `int TextureIndex`
  - When in Phosphor Caves, the texture at index `TextureIndex` will be loaded. 
* **FillTexture** - `int TextureIndex`
  - Makes a new TextureMaterial and applies it to the object using the texture at the index provided. _AssetDB Textures are used here._ 
* **TransparentColor - `Color TransparentColor [0,0,0]`
  - Makes the specified R,G,B color transparent on the object at runtime. 
* **Bully_Ignore** - `boolean Ignore`
  - If true, Bullies will not react to this object. _Used on Streams so Bullies don't get pushed around._
* **PosY** - `double YValue`
  - Moves the object Up by the `YValue`. If negative, will move it down. _Used by Waterholes._ 
* **Material** - `string MaterialName`
  - Applies a Material specified by name. These are custom-made for the Game Engine. 
* **CanFloat** - `boolean CanFloat`
  - Specifies whether an object can float in Waterholes. _Steel Box and Beach Ball both use this property._
* **ExclusiveMode** - `int Player [0|1]`
  - This Pushable object can only be (0)Spongebob or (1)Patrick.
* **ServiceObject** - `boolean IsServiceObject`
  - Objects serving specific purposes. They can be walked over and invoke the ServiceObject script. _Spawnpoints and all 20 message blocks use this._ 
* **Message** - `int MessageID`
  - When activated will display the message at the specified index. 
* **Speed** - `double Speed`
  - Used by Ice. Unused in Game Engine at this time. 
* **Script** - `string ScriptName`
  - Adds the specified Game Engine script by name to this Object. _Used by Ice, Patties, Bonuses, Spawnpoints._
* **BOX_ForcePush** - `boolean ForceMove`
  - Forces a box to push another box if collided on this surface.
* **MotionSpeed** - `double Speed`
  - Used by Bullies. Sets their moving speed.
* **Enemy_ChaseSpeed** - `double ChaseSpeed`
  - Used by Bullies. Sets the speed they move at when giving chase. 
* **Major Item** - `string MajorItemName`
  - Used by Patties & Bonuses. These will increment a Major Item counter for the type provided. The UI, for example, watches the PATTY and BONUS major item counters to display running totals. 
* **ParticleMaterial** - `string ParticleMaterial`
  - Attaches a particle spawner to this object. _Bonuses will use bubbleparticle._
* **Primitive** - `string PrimitiveType [Ellipse]`
  - If set, the shape of this object will be set to the `PrimitiveType`. Only Ellipse is implemented. _Spawns a circle._ 
* **Pushable** - `boolean IsPushable`
  - Makes the object pushable by Spongebob and Patrick. 
* **CanDestory** - `boolean IsDestroyable`
  - Sets a Box to be destroyable. _Used by Wooden Boxes._
* **Particle_BurstCount** - `int ParticleCount`
  - If this object has a ParticleLoader attached, it will spawn in this many particles when Burst is called. _Used by Wooden Boxes when they explode._ 
* **ScaleX** - `double XScale`
* **ScaleY** - `double YScale`
* **ScaleZ** - `double ZScale`
* **Spawnpoint** - `string Character [Spongebob|Patrick]`
  - This spawnpoint is for either Spongebob or Patrick. 
* **ScaleModel** - `boolean ScaleModel`
  - Deprecated. Unknown usage as it is a very early property.

### Helpful Tip
Some properties are only used if their accompanying script is attached to the Object. For example, **PushableScript** uses the **Pushable** property. If the object doesn't have attached the **PushableScript**, this property goes unnoticed. 

### Using the Scripting API
These are used in the game engine easily. The Krabby Quest Game scripting API makes it easy to use these in your code. 

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/c1d552f8-cc3c-46ef-810c-6b2e91cb8ac0)

First, we look for the attached `DataBlockComponent` being added to our object. This is added by the `LevelObjectManager` when the world is spawned in. 

![image](https://github.com/JDrocks450/KrabbyQuestEmu/assets/16988651/6cd34add-d399-4476-9fd9-a9caaa1eac4f)

Next, when ready to retrieve our Block Parameter value, we ask for it by name and give it an expected value type as Generic `T`
> Note that this method will not throw exceptions as it has a `boolean` return type to indicate if it is successful. 