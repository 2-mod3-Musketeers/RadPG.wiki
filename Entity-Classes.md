## Archetype
Archetypes in this game allow players to choose what type of playstyle they want. Do they want to be fast and low health or slow and high health? That choice is up to them! This will also allow for variety in NPCs when they are added in the future.

Archetypes are implemented using an interface named `Archetype`. This interface defines multiple fields and methods that every archetype must define. These fields are the following:
- #### `int baseMaxHealth`
  - This field defines the base max health that the player will have with this archetype. This is different than the total max health as that can be altered and increased with items or abilities. This simply serves as the base when the game starts.
- #### `int baseDefense`
  - This field defines the base defense of the archetype, for further explanation on what `defense' means see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.
- #### `int baseDamage`
  - This field defines the base damage of the archetype. Like health, the archetype's damage can be increased by abilities or items. For that reason, we call it `baseDamage` instead of `damage`.
- #### `int baseSpeed`
  - This field defines the base speed of the archetype. For further information on speed and its influence on combat and mobility, see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) and mobility pages.
- #### `int archetypeDamage`
  - This field defines the extra variable damage that the archetype inflicts when attacking. This extra damage is explained further in the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.
- #### `PictureBox image`
  - This field defines the image that will be used to represent the character that has this archetype.

For a listing and explanation of the Player and Enemy archetypes, visit the [archetypes](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#archetypes) page in the gameplay section.

Each archetype is then created as a class that implements the `Archetype` interface. Upon instantiating the class, the proper stats are set for the fields and can be accessed. Each of these classes have the type `Archetype` which allows us to generalize without having to rely on switch cases.

These archetypes will be used for the player, enemies, and future NPCs to allow for cohesive and decoupled gameplay.

## Character
The `Character` class is a superclass that inherits from the `Entity` class and has [Player](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#player), [Enemy](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#enemy), and [NPC](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#npc) as children. The purpose of this class is to define the behavior and characteristics of all entities within the game that the player can interact with.

### Fields
 - #### `Action<int> AttackEvent`
 - #### `Inventory Inventory`
    - Defines an Inventory with a weapon, armor, utility item, and backpack. More information about this inventory can be found at the [Inventory](https://github.com/2-mod3-Musketeers/RadPG/wiki/Other-Classes#inventory) page.
 - #### `String Name`
    - Defines the Character's name.
 - #### `PlayerArchetype archetype`
    - Defines the archetype that will be used be the character. For more information about archetypes, visit the [Archetypes](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#archetype) page.
 - #### `int defense`
    - Defines the character's resistance to attacks using a combination of both the [archetype's defense](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedefense) and any additional defense provided by items. For more information about defense in gameplay visit the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.
 - #### `int damage`
    - Defines the character's damage. This is based on the combination of the character's [archetype damage](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedamage) and any additional damage provided by items/abilities. For more information about how defense is calculated visit the [attacking](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#attacking) page under the combat section in gameplay.
 - #### `int speed`
    - Defines the character's speed in combat. Like damage and defense, this too is based on the [archetype's speed](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basespeed) and items/abilities. For more information about how speed interacts with combat and movement, visit the [gameplay](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay) page.
 - #### `int Health`
    - Defines the character's current health.
 - #### `int MaxHealth`
    - Defines the character's maximum health. Defined by [archetype's base max health](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basemaxhealth).

### Methods
 - #### `void OnAttack(int amount)`
    - This method is called when an attack is made, either against the player or against an enemy/NPC. The method takes a modifier to the amount added to health. -1 removes 1 * strength from opponent's health.
 - #### `void AlterHealth(int amount)`
    - Add to or Subtract from a Character's Health
 - #### `void RestoreHealth()`
    - Restores a Character's Health to maximum.


## Enemy
The `Enemy` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to define the characteristics of each enemy in the game.

### Fields
- #### `Color Color`
  - Defines the background color that will be present on the battle window for a particular Enemy.
- #### `Image Img`
  - Defines the image representing the particular Enemy.


## Entity
The `Entity` class is the top level class that all entity types inherit from.  The class's purpose is to define the standard characteristics of each of its subclasses.  Its subclasses include: [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character), [Enemy](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#enemy), [Item](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#item), [NPC](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#npc), and [Player](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#player).

### Fields
- #### `int GO_INC`
  - Defines the increment that the Entity will move per movement tick.
- #### `PictureBox Pic`
  - Defines the PictureBox control used to represent the Entity.
- #### `Position MoveSpeed`
  - Defines the movement speed of the Entity.
- #### `Position LastPosition`
  - Defines the last position the Entity was in prior to moving.  Used to restore the position given certain conditions.
- #### `Collider Collider`
  - Defines the Entity boundary to help register collision events.
- #### `Rectangle Size`
  - Defines the length and width of the entity.  Represented using a Rectangle object.
- #### `Position Position`
  - Defines the current Position of the Entity.
- #### `string Name`
  - Defines the name of the Entity.
- #### `Facing facing`
  - Defines the direction the Entity is facing.

### Methods
- #### `void Move()`
  - Changes the Entity Position based on the MoveSpeed field which also accounts for direction.
- #### `void MoveBack()`
  - Sets the current Position of the Entity to its last Position.
- #### `void MoveLeft()`
  - Changes the direction of the MoveSpeed field to go left.
- #### `void MoveRight()`
  - Changes the direction of the MoveSpeed field to go right.
- #### `void MoveUp()`
  - Changes the direction of the MoveSpeed field to go up.
- #### `void MoveDown()`
  - Changes the direction of the MoveSpeed field to go down.
- #### `void ResetMoveSpeed()`
  - Sets the MoveSpeed field to be zero (not moving).
- #### `void RemoveEntity()`
  - Changes the position of the Entity and Collider to be offscreen while making it invisible.
- #### `void RestoreEntity()`
  - Changes the Entity Position to be its LastPosition and makes it visible.  Meant to be used after the RemoveEntity() function to put it back into its previous Position.
- #### `void SetEntityPosition(Position pos)`
  - Sets the current Entity Position to the input Position.

## Item
The `Item` class inherits from the [Entity](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#entity) class. The purpose of this class is to create and contain item states and functions.

### Fields
- #### `int Stat`
  - Defines the item's strength
- #### `ItemType Type`
  - Defines the type of item.  Options include: weapon, armor, or utility.

## NPC
The `NPC` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to hold the status of any Non-Player Character's (NPC's) in the game.

## Player
The `Player` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to record player status and perform operations on the player such as altering health.