# Welcome to the 16BitStudio wiki!

16 Bit Studio is a game engine for 16-bit systems. The current version supports the Amiga and the Atari ST. Support for the Sega Mega Drive (=Sega Genesis) is also planned.

In order to generate code with the best possible performance, a game template is always selected first. Currently there are already or are planned:

- Vertical Shooter: Vertical scrolling shooter (support for Amiga OCS, Atari ST)

- Vertical Shooter Extended: Vertical scrolling shooter that also allows horizontal scrolling (Amiga OCS only)

- Vertical Run&Gun: Dynamically scrolling run&gun shooter (support for Amiga OCS, Atari ST)

- Vertical Run&Gun Extended: Dynamically scrolling run&gun shooter that also allows horizontal scrolling (Amiga OCS only)

- Horizontal Jump&Run: Alpha Test Version (Atari ST only)


## Alpa Release 0.9, Known Issues:
- Sometimes crashes at the end of the level 
- Atari ST:
- Score/Life in the footer, cause problems with 8 pixel font
- Footer is still updated in every frame
- Sound "hangs" sometimes


## How To:

### Settings:
- Basic settings

### Levels:
- Level maps
- Triggers that belong to the respective map (if triggers are used)

### Screens:

There are 3 mandatory screens: start screen, end screen and game over screen. All must be configured for a game. In the in-game screen you can define the position of score and life. Optionally, a footer can also be created

### Sounds:

There are sound effects and music. Unlike bitmaps, sounds must always be defined for all supported platforms. For example, a WAV for the Amiga and an SNDH tune for the Atari ST

### EnemyTypes:

The type class for enemies. Contains the bitmaps, animation and basic settings of an enemy

### Enemy:

Can be created by right-clicking on the map. Each Enemy can be individually assigned a path and bullets.

### EnemyPath:

Spline paths can be created with the path editor. 

### Player:

Defines the player. Depending on the game tempate, different animation schemes can be used

### Pots:

Can be attached to the player as an extra

### BulletTypes:

Bullets can be defined here. These can be used for enemies as well as for the player

### Explosions:

Defines all types of explosions

### Extras:

Definition of different types of extras (extra lives, pots, etc.)

### Fonts:

8*8 or 16*16 pixel fonts can be defined. One font is mandatory



