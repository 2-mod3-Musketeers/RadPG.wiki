## Game
The `Game` class is meant to contain references to objects and variables that affect the entire game such as a reference to the Player object.

## Collider
The `Collider` class creates a rectangle (typically around an Entity) that triggers an event when it intersects with another Collider.  For example, the Player's Collider intersecting an Enemy's Collider will trigger a battle.

### Fields
- #### `Rectangle rect`
  - Defines the Rectangle object that is used to check for collisions with other Collider objects.

### Methods
- #### `void MovePosition(int x, int y)`
  - Used to change the position of the Collider to the given x and y.
- #### `bool Intersects(Collider c)`
  - Checks to see if the given Collider intersects with the current Collider.
- #### `bool ContainsEntity(Entity e)`
  - Checks to see if a particular Entity is contained within the Collider.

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
- #### `void UnEquipWeapon(Position position, Facing facing)`
  - Unequips the Player's current weapon and places it on the ground in front of where the Player is facing.
- #### `void UnEquipArmor(Position position, Facing facing)`
  - Unequips the Player's current armor and places it on the ground in front of where the Player is facing.
- #### `void UnEquipUtility(Position position, Facing facing)`
  - Unequips the Player's current utility and places it on the ground in front of where the Player is facing.
- #### `void EquipWeapon(Item item, Position position, Facing facing)`
  - Equips the weapon specified in the input.
- #### `void EquipArmor(Item item, Position position, Facing facing)`
  - Equips the armor specified in the input.
- #### `void EquipUtility(Item item, Position position, Facing facing)`
  - Equips the utility specified in the input.
- #### `void AddToBackpack(Item item)`
  - Places the specified Item into the Backpack if it isn't full.  The Item will be placed into the first open position in the array.
- #### `void RemoveFromBackpack(Item item or int index)`
  - Removes the specified Item from the Backpack array or remove an Item at the specified index.
- #### `void DropItem(Item item, Position position, Facing facing)`
  - Drops the specified Item onto the ground in front of the Player.
- #### `void DropAll(Position position)`
  - Drops every Item in the Player's inventory onto the ground.


## Terrain
The `Terrain` class handles the generation of the level.  The level is assembled using "Tile's" which have different effects that limit the movement speed of the Player.  The level's overall terrain is generated using a seed which makes each level generation unique if a different seed is used.

### Fields
- #### `List<Item> Items`
  - Defines the list that tracks the Items that are added to the level.
- #### `List<Wall> Walls`
  - Defines the list that tracks the Walls that are added to the level.
- #### `List<Tile> Tiles`
  - Defines the list that tracks the Tiles that are added to the level.

### Methods
- #### `void AddWall(Wall wall)`
  - Adds the specified Wall to the Walls list.
- #### `void AddItem (Item item)`
  - Adds the specified Item to the Items list.
- #### `void AddTile(Tile tile)`
  - Adds the specified Tile to the Tiles list.
- #### `void GenerateTerrain(int height, int width, int seed, double amplification = 0)`
  - Randomly generates the level based on the given seed.
- #### `PictureBox MakePictureBox(Bitmap pic, Point location)`
  - Creates a PictureBox using the given Bitmap at the given location.

## Tile
 - `Tile(PictureBox Pic, EffectType Effect)`
 - `Tile(PictureBox Pic)` Effect = None

### Fields

 - #### `EffectType Effect`
    - Defines the Effect that the tile gives the Character.
 - #### `PictureBox Pic`
    - Defines the PictureBox on the screen
 - #### `Collider Collider`
    - Defines the Collider of the Wall for character's running into it.
 - #### `Position Position`
    - Defines the Walls position

## Wall
 - `Wall(PictureBox Pic)`

### Fields

 - #### `PictureBox Pic`
    - Defines the PictureBox on the screen
 - #### `Collider Collider`
    - Defines the Collider of the Wall for character's running into it.
 - #### `Position Position`
    - Defines the Walls position

## Program
  - `Program()`
  - The Program class contains starts the execution of all code within the codebase.

- ### `void Main(String[] args)`
  - The Main function creates the FrmLevel that will be used until the program is ended.




