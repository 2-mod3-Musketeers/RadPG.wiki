## Game

## Collider

## Position

## Inventory

## Terrain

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

### Main

Input: String[]

Output: None

The Main function creates the FrmLevel that will be used until the program is ended.




