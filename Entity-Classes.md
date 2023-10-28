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
### Fields
 - #### `Action<int> AttackEvent`
 - #### `Inventory Inventory`
    - Defines an Inventory with a weapon, armor, utility item, and backpack.
 - #### `String Name`
    - Defines the Character's name.
 - #### `PlayerArchetype archetype`
    - Defines the Character's archetype.
 - #### `int defense`
    - Defines the character's resistance to attacks.
 - #### `int damage`
    - Defines the character's damage.
 - #### `int speed`
    - Defines the character's speed in combat
 - #### `int Health`
    - Defines the character's current health
 - #### `int MaxHealth`
    - Defines the charcter's maximum health. Defined by Archetype.

### Methods
 - #### `void OnAttack(int amount)`
    - Run when an attack is made, takes a modifier to the amount added to health. -1 removes 1 * strength from opponent's health;
 - #### `void AlterHealth(int amount)`
    - Add to or Subtract from a Character's Health
 - #### `void RestoreHealth()`
    - Restores a Character's Health to maximum.

## Collider

## Enemy

## Entity

## Game

## Inventory

## Item

## NPC

## Player