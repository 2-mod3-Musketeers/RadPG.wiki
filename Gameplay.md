# Combat
Here we will explain how the combat works within the game.

## Attacking
When inside a battle, the player can click the "attack" button. When this happens, a comparison is made between the player's and the enemy's [speed](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basespeed). If the player has a higher speed than the enemy they will attack first, if not then the enemy will.

To calculate the damage a character will give, a simple equation is used: `damage + rand.Next(1, archetype.archetypeDamage + 1)`. `damage` is the total damage from the player's [baseDamage](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedamage) and any additional damage from items/abilities. `rand.Next(1, archetype.archetypeDamage + 1)` creates a random number that ranges from 1 to the additional damage found in the archetype. This damage emulates the potency of an attack with a "critical" ultimately meaning double damage on an attack. The `+1` is there because the `rand.Next()` method is exclusive.

When dealing damage to a character (either player or non-player), another comparison is made. The total damage from the attack is compared to the target's [defense](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedefense). If the damage exceeds the defense, then the target will take the damage. If not, then the target will take no damage.

### Battle Example
The player, who chose the archetype Swordsman, just started a battle with an enemy minion. When the player clicks attack, a comparison is made in speed. The player's speed is 3 while the enemy has a speed of 2. Because the player's speed is higher, they will attack first. The player's base damage is 8 because of the archetype that they chose, the additional damage was randomized to be 5 which results in the total damage of 13. Because 13 is higher than the enemy's defense of 10, the enemy will take 13 damage. Because the enemy is still alive, the enemy will now make their damage calculations. This damage is 5. Because 5 is equal to the player's defense of 5, no damage will be taken by the player and combat will continue.

## Enemies

## Health


# Archetypes
Archetypes in the game allow for variability of play in not only the player, but in enemies and NPCs too. For a deeper dive into how the archetypes work in the code space, visit the [Archetype](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#archetype) page. For information on how the individual stats affect combat, visit the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.

## Player Archetypes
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

## Enemy Archetypes
Along with these archetypes, more exist that are used for enemies and NPCs. These archetypes are not available to the player:
- ### Minion
  - Basic enemy that the player will encounter.
    - baseMaxHealth = 20
    - baseDefense = 0
    - baseDamage = 10
    - baseSpeed = 2
    - archetypeDamage = 0

# Inventory

## Items

### Dropping Items

### Equipping Items

### Picking Up Items







