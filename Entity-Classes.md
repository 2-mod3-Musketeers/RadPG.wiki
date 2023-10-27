## Archetype
Archetypes in this game allow players to choose what type of playstyle they want. Do they want to be fast and low health or slow and high health? That choice is up to them! This will also allow for variety in NPCs when they are added in the future.

Archetypes are implemented using an interface named `Archetype`. This interface defines multiple fields and methods that every archetype must define. These fields are the following:
- `int baseMaxHealth`: This field defines the base max health that the player will have with this archetype. This is different than the total max health as that can be altered and increased with items or abilities. This simply serves as the base when the game starts.
- `int baseDefense`: This field defines the base defense of the archetype, for further explanation on what `defense' means see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.
- `int baseDamage`: This field defines the base damage of the archetype. Like health, the archetype's damage can be increased by abilities or items. For that reason, we call it `baseDamage` instead of `damage`.
- `int baseSpeed`: This field defines the base speed of the archetype. For further information on speed and its influence on combat and mobility, see the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) and mobility pages.
- `int archetypeDamage`: This field defines the extra variable damage that the archetype inflicts when attacking. This extra damage is explained further in the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.
- `PictureBox image`: This field defines the image that will be used to represent the character that has this archetype.

From the archetypes in the game, these are those that are available to the player:
- ### Tank
  - This archetype is all about taking damage. Players with this archetype will have increased defense and health allowing them to take hit after hit. However, their damage and speed will be lower as it takes them a while to move around with all that armor on. The stats of the Tank archetype are as follows:
    - baseMaxHealth = 100
    - baseDefense = 10
    - baseDamage = 5
    - baseSpeed = 0
    - archetypeDamage = 5
- ### Rogue
  - If you like sneaking around, being fast, and fighting only when you have to then this archetype is for you. Players that choose this archetype will have increased speed and damage to quickly take out enemies. They must be careful however, as their low health will mean big trouble if they come across an enemy that takes too long to defeat. Here are the stats for the Rogue archetype:
    - baseMaxHealth = 20
    - baseDefense = 2
    - baseDamage = 10
    - baseSpeed = 5
    - archetypeDamage = 10
- ### Swordsman
  - Some players like to forge their own path and make a build that works with them instead of working with a build. The Swordsman archetype supports that playstyle. Their stats are mid-ranged, but they are very versatile and allow for many different combinations of items and abilities. The stats for the Swordsman archetype are:
    - baseMaxHealth = 50
    - baseDefense = 5
    - baseDamage = 8
    - baseSpeed = 2
    - archetypeDamage = 8

Along with these archetypes, more exist that are used for enemies and NPCs. These archetypes are not available to the player:
- ### Minion
  - Basic enemy that the player will encounter.
    - baseMaxHealth = 20
    - baseDefense = 0
    - baseDamage = 5
    - baseSpeed = 2
    - archetypeDamage = 0

## Character

## Collider

## Enemy

## Entity

## Game

## Inventory

## Item

## NPC

## Player