## Entity
The `Entity` class is the top level class that all entity types inherit from.  The class's purpose is to define the standard characteristics of each of its subclasses.  Its subclasses include: [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character), [Enemy](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#enemy), [Item](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#item), [NPC](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#npc), and [Player](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#player).

### Fields

- #### `int SPEED`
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

- #### `Facing LastFacing`
  - Defines the direction you were facing before this.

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

- #### `void HideEntity()`
  - Hides the PictureBox and disables the collider.

- #### `void RestoreEntity()`
  - Shows the PictureBox and enables the collider.

- #### `void SetEntityPosition(Position pos)`
  - Sets the current Entity Position to the input Position.


## Character

The `Character` class is a superclass that inherits from the `Entity` class and has [Player](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#player), [Enemy](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#enemy), and [NPC](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#npc) as children. The purpose of this class is to define the behavior and characteristics of all entities within the game that the player can interact with.

### Fields

 - #### `Action<int> AttackEvent`

 - #### `Inventory Inventory`
    - Defines an Inventory with a weapon, armor, utility item, and backpack. More information about this inventory can be found at the [Inventory](https://github.com/2-mod3-Musketeers/RadPG/wiki/Other-Classes#inventory) page.

 - #### `Archetype archetype`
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

- #### `Random dice`
    - Defines the random number generator for the character's attack rolls.

### Methods

 - #### `void TakeDamage(int amount)`
    - This method is called when an attack is made, either against the player or against an enemy/NPC. The method takes a modifier to the amount removed from the character's health.

 - #### `void GiveHealth(int amount)`
    - The method takes a modifier to the amount added to the character's health.

 - #### `void UpdateStats()`
   - Update's the player's defense and damage stats based on their equipped Armor and Weapon

 - #### `void ApplyEffect(EffectType Potion, int stat)`
   - Gives a player an effect based on the `EffectType Potion`. The modifier is the `int stat`.

 - #### `void RemoveEffect()`
   - Called after a battle. Removes all Potion effects on a character.



## Player
The `Player` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to record player status and perform operations on the player such as altering health.

### Fields

- #### `NPC[] Party`
   - Defines the array of NPCs currently in the player's party.

### Methods

- #### `bool isPartyFull()`
   - returns a `boolean` representing whether or not the party is full.

- #### `int PartyCount()`
   - returns an `int` representing the number of NPCs in the party. Does not count the player as a party member.

- #### `void addPartyMember(NPC newMember)`
   - adds the NPC provided to the player's party


## NPC
The `NPC` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to hold the status of any Non-Player Character's (NPC's) in the game.

### Fields

- #### `string Dialog`
   - Defines the dialog shown when conversing with the NPC

- #### `string InviteRejection`
   - Defines the dialog shown when an NPC rejects the player's invite to their party.

- #### `bool CanJoinParty`
   - `Boolean` that represents whether or not an NPC can join the player's party.

- #### `Bitmap ConverseImage`
   - `Bitmap` of the image shown when the player converses with the NPC
 
### Methods

None

## Enemy
The `Enemy` class inherits from the [Character](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) class. The purpose of this class is to define the characteristics of each enemy in the game.

### Fields

- #### `Enemy[] party`
   - Defines the array of Enemies for the enemy party.

- #### `bool canFlee`
   - Defines whether or not the player can flee an encounter with this enemy.

### Methods

- #### `void AddToParty(Enemy newMember)`
   - adds the Enemy provided to the enemy's party


## Item
The `Item` class inherits from the [Entity](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#entity) class. The purpose of this class is to create and contain item states and functions.

### Fields

- #### `int Stat`
  - Defines the item's strength

- #### `string Desc`
  - Defines the item's description

- #### `ItemType Type`
  - Defines the type of item.  Options include: Weapon, Armor, or Utility.

- #### `EffectType Potion`
  - Defines the type of effect the item provides if it is a Utility Item

- ### `WeaponType Weapon_Type`
  - Defines the type of weapon the item is if it is a Weapon

```C#
       public enum ItemType
       {
           Weapon,
           Armor,
           Utility
       }

       public enum WeaponType
       {
           Sword,
           Dagger,
           War,
           Fist,
           Spear,
           Any,
           None
       }

       public enum EffectType
       {
           Healing,
           Speed,
           Strength,
           Accuracy
       }
```
