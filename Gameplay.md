# Combat
Here we will explain how the combat works within the game.

## Attacking
Here we will walk through each of the steps of battle and how the different attributes effect combat.

### Speed
When inside a battle, the player can click the "attack" button. When this happens, a comparison is made between the player's and the enemy's [speed](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basespeed). If the player has a higher speed than the enemy they will attack first, if not then the enemy will.

### Defense
Next, we must determine if the attack by the player is a hit or a miss. To do this, we generate a random number from 1 - 20 and compare it with the adversaries [defense](https://github.com/2-mod3-Musketeers/RadPG/wiki/Supplemental-Classes#int-basedefense). If the random number is a 20, then the hit is declared a critical hit. Otherwise, the character's [hit modifier](https://github.com/2-mod3-Musketeers/RadPG/wiki/Supplemental-Classes#int-hitmod) is applied to the number. This is to emulate a character's skill in combat.

If this final number is greater than the adversary's defense, then the adversary is hit, and damage is calculated. If the number is less than the adversary's defense, then the adversary is not hit, and combat continues.

### Damage
To calculate the damage a character will give, a simple equation is used: `damage + randomNumber(1, baseDamage + 1)`. `damage` is the total damage from the player's [baseDamage](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedamage) and any additional damage from items/abilities. `randomNumber(1, baseDamage)` creates a random number that ranges from 1 to the baseDamage found in the archetype. This damage emulates the potency of an attack.

When dealing damage to a character (either player or non-player), another comparison is made. The total damage from the attack is compared to the target's [defense](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-basedefense). If the damage exceeds the defense, then the target will take the damage. If not, then the target will take no damage.

## Party System
In the game, you can find NPCs and invite them to fight with you. When you do this, the combat changes slightly. 

### Attack Order
With a party, an attack order is created when the battle starts. This attack order puts all [Characters](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#character) in the battle into a sorted list from the top [speed](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-speed-1) to lowest [speed](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#int-speed-1). This then determines the order in which attacks will take place. When the player clicks "Attack" this order is iterated through and all characters attack until it returns to the player's turn.

### Attacking Party Members
When the player has a party size larger than 0, the enemy will randomly choose an enemy in the party including the player to attack.

# Archetypes
Archetypes in the game allow for variability of play in not only the player, but in enemies and NPCs too. For a deeper dive into how the archetypes work in the code space, visit the [Archetype](https://github.com/2-mod3-Musketeers/RadPG/wiki/Entity-Classes#archetype) page. For information on how the individual stats affect combat, visit the [combat](https://github.com/2-mod3-Musketeers/RadPG/wiki/Gameplay#combat) page.

## Player Archetypes
From the archetypes in the game, these are those that are available to the player:
- ### Tank
  - This archetype is all about taking damage. Players with this archetype will have increased defense and health allowing them to take hit after hit. However, their damage and speed will be lower as it takes them a while to move around with all that armor on. The stats of the Tank archetype are as follows:
    - baseMaxHealth = 100
    - baseDefense = 10
    - baseDamage = 2
    - baseSpeed = 0
    - hitMod = 2
- ### Rogue
  - If you like sneaking around, being fast, and fighting only when you have to then this archetype is for you. Players that choose this archetype will have increased speed and damage to quickly take out enemies. They must be careful however, as their low health will mean big trouble if they come across an enemy that takes too long to defeat. Here are the stats for the Rogue archetype:
    - baseMaxHealth = 20
    - baseDefense = 10
    - baseDamage = 10
    - baseSpeed = 5
    - hitMod = 5
- ### Swordsman
  - Some players like to forge their own path and make a build that works with them instead of working with a build. The Swordsman archetype supports that playstyle. Their stats are mid-ranged, but they are very versatile and allow for many different combinations of items and abilities. The stats for the Swordsman archetype are:
    - baseMaxHealth = 50
    - baseDefense = 5
    - baseDamage = 8
    - baseSpeed = 2
    - hitMod = 3

## Enemy Archetypes
Along with these archetypes, more exist that are used for enemies and NPCs. These archetypes are not available to the player:
- ### Minion
  - Basic enemy that the player will encounter.
    - baseMaxHealth = 20
    - baseDefense = 10
    - baseDamage = 5
    - baseSpeed = 2
    - hitMod = 0
- ### Brute
  - A tougher enemy that the player will encounter
    - baseMaxHealth = 30;
    - baseDefense = 12;
    - baseDamage = 3;
    - baseSpeed = 1;
    - hitMod = 1;
- ### Lizard Wizard
  - A Lizard that just so happens to be a Wizard
    - baseMaxHealth = 35;
    - baseDefense = 10;
    - baseDamage = 7;
    - baseSpeed = 3;
    - hitMod = 3;
- ### Whelp
  - A tiny dragon that likes to attack players
    - baseMaxHealth = 50;
    - baseDefense = 8;
    - baseDamage = 3;
    - baseSpeed = 3;
    - hitMod = 3;
- ## Dragon
  - A powerful dragon and the final boss of the game
    - baseMaxHealth = 65;
    - baseDefense = 15;
    - baseDamage = 10;
    - baseSpeed = 5;
    - hitMod = 6;

# Inventory

## Items

### Dropping Items
Items can be dropped from the Player's Backpack using the inventory screen.

### Equipping Items
Items can be equipped from the Player's Backpack using the inventory screen.

### Picking Up Items
Items can be picked up by walking over them.

# Movement
This section will explain how movement works within the game.

## Controls
Use W A S D to move.
E opens and closes the Inventory.
Escape opens the pause Menu.

## Terrain
Certain terrain will have effects on the player's movement speed.

### Bricks
Bricks will cause the player to move quickly.

![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)![tile_bricks](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/05c96ef8-daa9-4fd3-93d5-a90ec9a97cdc)

### Clear Water
Clear water will cause the player to move very slowly.

![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)![tile_water_clear](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/c271de9a-995e-4ad4-8164-453cadf0d09a)

### Cobblestone
Cobblestone will have no effect on player movement speed.

![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)![tile_cobblestone](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4da01760-e792-42d1-9d8b-b5a3fbce79a6)

### Dark Grass
Dark grass will have no effect on player movement speed.

![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)![tile_grass_dark](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/0c35e754-a26d-45dd-aead-478d5457ba8b)

### Dirt Path
Dirt paths will have no effect on player movement speed.

![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)![tile_dirt_path](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/59a4d148-b905-401b-adb2-91d1afae94e0)

### Grassy Water
Grassy water will cause the player to move very slowly.

![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)![tile_water_grassy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/4699914d-5cc8-432b-bbeb-83ceaa4a9b4d)

### Light Grass
Light grass will have no effect on player movement speed.

![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)![tile_grass_light](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/94b3cd1a-d26b-4cc5-939b-12a99d67f833)

### Mossy Cobblestone
Mossy cobblestone will have no effect on player movement speed.

![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)![tile_cobblestone_mossy](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/d4d3fe9d-5ebd-4101-90fd-bafa989e2078)

### Sand
Sand will cause the player to move slowly.

![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)![tile_sand](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/f4f16409-b147-4fe9-9034-1d2fcfe63d3f)

### Stonebrick
Stonebrick will cause the player to move quickly.

![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)![tile_stonebrick](https://github.com/2-mod3-Musketeers/RadPG/assets/35932971/6bdb689a-c5a4-4c58-94ad-93e7a90c7848)







