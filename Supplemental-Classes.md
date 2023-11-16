## Archetype
Archetypes in this game allow players to choose what type of playstyle they want. Do they want to be fast and low health or slow and high health? That choice is up to them! This will also allow for variety in NPCs when they are added in the future.

Archetypes are implemented using an interface named `Archetype`. This interface defines multiple fields and methods that every archetype must define.

### Fields

- #### `string name`
  - string name of the archetype for console writing and leaderboard

- #### `int baseMaxHealth`
  - This field defines the base max health that the player will have with this archetype. This is different than the total max health as that can be 
altered and increased with items or abilities. This simply serves as the base when the game starts.

- #### `int baseDefense`
  - This field defines the base defense of the archetype, for further explanation on what `defense' means see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.

- #### `int baseDamage`
  - This field defines the base damage of the archetype. Like health, the archetype's damage can be increased by abilities or items. For that reason, we call it `baseDamage` instead of `damage`.

- #### `int baseSpeed`
  - This field defines the base speed of the archetype. For further information on speed and its influence on combat and mobility, see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) and mobility pages.

- #### `int hitMod`
  - This field defines the extra bonus that the archetype gives when determining if the attack will hit. This hit modifier is explained further in the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.

- #### `string opener`
  - Opening line in a battle with this archetype.

- #### `WeapnType Weapon_Type`
  - Defines the primary WeaponType used by this archetype. Characters that use weapons outside of this type will experience a reduction in damage.

### Methods

- #### `void specialMove(Character target)`
  - Defines a special move for an archetype. Meant to be used in situations where a Character needs to affect another Character in battle.


For a listing and explanation of the Player and Enemy archetypes, visit the [archetypes](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#archetypes) page in the gameplay section.

Each archetype is then created as a class that implements the `Archetype` interface. Upon instantiating the class, the proper stats are set for the fields and can be accessed. Each of these classes have the type `Archetype` which allows us to generalize without having to rely on switch cases.

These archetypes will be used for the player, enemies, and future NPCs to allow for cohesive and decoupled gameplay.

## Area
The `Area` class keeps track of all of the Items, Enemies, NPCs, and Structures in an Area.

### Fields

- #### `List<Enemy> Enemies`
  - Tracks the Enemies in the Area.

- #### `List<NPC> npcs`
  - Tracks the NPCs in the Area.

- #### `List<Item> Items`
  - Tracks the Items in the Area.

- #### `List<Structure> Structures`
  - Tracks the Structures in the Area.

- #### `bool Visited`
  - Tracks if a player has visited the area before.

- #### `string AreaName`
  - Defines the name of the area.

- #### `Dictionary<Direction, TravelSign> TravelSigns`
  - Defines the TravelSigns that takes you to adjacent areas based on the direction.

- #### `Dictionary<Direction, int> AdjacentAreas`
  - Stores the Area index for the Areas around this Area for `Game.Areas`

### Methods

- #### `AddStructure(Structure structure)`
  - Adds a Structure to the area.

- #### `AddItem(Item item)`
  - Adds an Item to the area.

- #### `AddEnemy(Enemy enemy)`
  - Adds an Enemy to the area.

- #### `AddNPC(NPC npc)`
  - Adds an NPC to the area.

- #### `SetAdjacentArea(Direction direction, int area)`
  - sets the index for the area at the Direction

- #### `SetTravelSign(Direction direction, TravelSign sign)`
  - defines what sign should be on what edge of the map and where it should take you.

- #### `MakeBossRoom()`
  - Creates the boss room

#### Direction
```C#
public enum Direction
{
    None,
    Left,
    Right,
    Up,
    Down,
}
```

 

## Collider
The `Collider` class creates a rectangle (typically around an Entity) that triggers an event when it intersects with another Collider.  For example, the Player's Collider intersecting an Enemy's Collider will trigger a battle.

### Fields

- #### `Rectangle rect`
  - Defines the Rectangle object that is used to check for collisions with other Collider objects.

- #### `bool Enabled`
  - Defines is a character can collide with the collider

### Methods

- #### `void Enable()`
  - Enables the collider

- #### `void Disable()`
  - Disables the collider

- #### `void MovePosition(int x, int y)`
  - Used to change the position of the Collider to the given x and y.

- #### `bool Intersects(Collider c)`
  - Checks to see if the given Collider intersects with the current Collider.


## Position
The `Position` class is used to keep track of the x and y coordinates of various entities.  

### Fields

- #### `float x`
  - Defines the x-position of the object.

- #### `float y`
  - Defines the y-position of the object.


## Inventory
The `Inventory` class keeps track of any items the Player picks up and ensures that the Player cannot possess items beyond the limit defined within the class.  Additionally, it allows the player to equip and unequip Items.

### Fields

- #### `Item Weapon`
  - Defines the Player's equipped weapon.

- #### `Item Armor` 
  - Defines the Player's equipped armor.

- #### `Item Utility`
  - Defines the Player's equipped utility.

- #### `Item[] Backpack`
  - Defines the Player's Backpack which limits the number of Items the Player can pick up.

### Methods
- #### `bool BackpackIsFull()`
  - Checks to see if each position in the Backpack array is filled.  Used to see if another Item can be picked up by the Player.

- #### `void UnEquipWeapon()`
  - Unequips the Player's current weapon. Drops it if the Character's backpack is full.

- #### `void UnEquipArmor()`
  - Unequips the Player's current armor. Drops it if the Character's backpack is full.

- #### `void UnEquipUtility()`
  - Unequips the Player's current utility. Drops it if the Character's backpack is full.

- #### `void EquipWeapon(Item item)`
  - Equips the weapon specified in the input.

- #### `void EquipArmor(Item item)`
  - Equips the armor specified in the input.

- #### `void EquipUtility(Item itemf)`
  - Equips the utility specified in the input.

- #### `void AddToBackpack(Item item)`
  - Places the specified Item into the Backpack if it isn't full.  The Item will be placed into the first open position in the array.

- #### `void RemoveFromBackpack(Item item)`
  - Removes the specified Item from the Backpack array or remove an Item.

- #### `void RemoveFromBackpack(int index)`
  - Removes the specified Item from the Backpack array or remove at the specified index.

- #### `void DropItem(Item item)`
  - Drops the specified Item onto the ground in front of the Player.

- #### `void DropAll()`
  - Drops every Item in the Player's inventory onto the ground.

- #### `void UseItem()`
  - Deletes the utility item

- #### `bool HasItem(Item item)`
  - returns a `boolean` representing whether an item is in a Character's backpack or not.

- #### `void TradeItem(Item item, Character receiver)`
  - Gives a character an item if their backpack is not full.


## Structure
 - `Structure(PictureBox Pic)`

### Fields

 - #### `PictureBox Pic`
    - Defines the PictureBox on the screen

 - #### `Collider Collider`
    - Defines the Collider of the Wall for character's running into it.



## Terrain
The `Terrain` class handles the generation of the level.  The level is assembled using "Tile's" which have different effects that limit the movement speed of the Player.  The level's overall terrain is generated using a seed which makes each level generation unique if a different seed is used.

### Fields

- #### `List<Tile> Tiles`
  - Defines the list that tracks the Tiles that are added to the level.

- #### `GridWidth`
  - Defines how many tiles can be placed horizontally.

- #### `GridHeight`
  - Defines how many tiles can be placed vertically.

- #### `TileSize`
  - Defines the Pixel size of the Tiles

- #### Tile Resources
```C#
private static Image water_grass = Resources.tile_water_grassy;
private static Image water_clear = Resources.tile_water_clear;
private static Image sand = Resources.tile_sand;
private static Image dirt_path = Resources.tile_dirt_path;
private static Image grass_light = Resources.tile_grass_light;
private static Image grass_dark = Resources.tile_grass_dark;
private static Image cobble_moss = Resources.tile_cobblestone_mossy;
private static Image cobblestone = Resources.tile_cobblestone;
private static Image stone_bricks = Resources.tile_stonebrick;
private static Image stony = Resources.tile_stony;
private static Image stony2 = Resources.tile_stony2;
```

- #### Terrain Biomes
```C#
private static Image[] beach = new Image[] { water_grass, water_clear, water_clear, sand, sand, grass_light };
private static Tile.EffectType[] beach_eff = new Tile.EffectType[] { Tile.EffectType.SuperSlowness, Tile.EffectType.SuperSlowness, Tile.EffectType.SuperSlowness, Tile.EffectType.Slowness, Tile.EffectType.Slowness, Tile.EffectType.None };

private static Image[] grassland = new Image[] { dirt_path, grass_dark, grass_dark, grass_light, grass_light, grass_light };
private static Tile.EffectType[] grassland_eff = new Tile.EffectType[] { Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None };

private static Image[] village = new Image[] { grass_dark, grass_light, dirt_path, cobblestone, stone_bricks, cobble_moss};
private static Tile.EffectType[] village_eff = new Tile.EffectType[] { Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.Speed, Tile.EffectType.Speed, Tile.EffectType.Speed };

private static Image[] mountain = new Image[] { grass_dark, stony, stony2, stony, dirt_path, grass_light };
private static Tile.EffectType[] mountain_eff = new Tile.EffectType[] { Tile.EffectType.None, Tile.EffectType.Slowness, Tile.EffectType.Slowness, Tile.EffectType.None, Tile.EffectType.None, Tile.EffectType.None }
```

- #### Biome
```C#
public enum Biome
{
    Beach,
    Grassland,
    Village,
    Mountain
}
```

### Methods

- #### `void AddTile(Tile tile)`
  - Adds the specified Tile to the Tiles list.

- #### `void GenerateTerrain(int seed, Biome Biome, double amplification = 0)`
  - Randomly generates the level based on the given seed and optional amplification.


## Tile
 - `Tile(PictureBox Pic, EffectType Effect)`
 - `Tile(PictureBox Pic)` Effect = None

### Fields

 - #### `EffectType Effect`
    - Defines the Effect that the tile gives the Character.

 - #### `Image Pic`
    - Defines the Image to display.

 - #### `Position Position`
    - Defines the Tile's position

#### EffecType
```C#
public enum EffectType
{
    SuperSlowness = 1,
    Slowness = 2,
    None = 3,
    Speed = 4
}
```

## TravelSign
The TravelSign class creates an interactable object that transports you to a different Area.

### Fields

- #### `string Location`
  - Stores the name of the Area the sign transports you to.

- #### `PictureBox Pic`
  - Stores the Picture to display when displayed on the screen.

- #### `Collider collider`
  - Stores the collider to check for Character collisions.

 
## Program
The Program class starts the execution of all code within the codebase.

### Methods
- #### `void Main(String[] args)`
  - The Main function creates the FrmLevel that will be used until the program is ended.

## Game
The `Game` class is meant to contain references to objects and variables that affect the entire game such as a reference to the Player object.

### Fields

- #### `Player player`
  - Current player

- #### `Area[] Areas`
  - Array of Area Obects. Defines every area in the game.

- #### `Area CurrentArea`
  - Defines the Area that the player is currently in.

- #### `Size itemSize`
  - Defines the size for the items

- #### `Dictionary<string, Item> Items = new Dictionary<string, Item>()`
  - Defines every item in the game and their positions.

- #### `Dictionary<string, Enemy> Enemies = new Dictionary<string, Enemy>()`
  - Defines every enemy in the game and their positions.

- #### `Dictionary<string, NPC> NPCs = new Dictionary<string, NPC>()`
  - Defines every NPC in the game and their positions.

- #### `Dictionary<string, Structure> Structures = new Dictionary<string, Structure>()`
  - Defines every Structure in the game and their positions.

- #### `Dictionary<string, bool> Objectives = new Dictionary<string, bool>()`
  - Defines Objectives to track events in the game.

### Methods
- #### `void PopulateWorld()`
  - Creates the entire world and instantiates every item, npc, and structure.

- #### `void CheckObjectives`
  - Checks the status of Game Objectives and updates the world based on them.

