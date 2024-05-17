 # EnemyType

An EnemyType is the basis for all enemies. The type contains all global settings for all instances of an EnemyType. Of course, this primarily includes the graphical representation. EnemyTypes can be created as bob and sprite, provided the selected template allows this. Bob types are more generic and have fewer restrictions. Sprites are a special case of the Amiga and are subject to some restrictions, but they are much faster to display on the Amiga than Bobs. On the other platforms, no distinction is made between bobs and sprites, the technical implementation is identical. 

## Bob Types

First select an image for the animation phases. 

![BobEnemyType](https://github.com/Iceman1975/16BitStudio/assets/6102969/8f314228-91b0-4ad0-ba9c-2dc71a05b2b4)


The width must be divisible by 16. The height is flexible. The image must use the colours of the tilemap. If it has more colours or other colours, these must be edited with ‘Reduce/Map Colors’. 

![reduceColors](https://github.com/Iceman1975/16BitStudio/assets/6102969/7bf7870f-c8f3-43d2-ba14-50afbd7d7c77)


The animation must now be specified. You can choose whether it simply repeats from the first frame to the last (DEFAULT), always runs from the beginning to the end and back again (DEFAUL AND BACK) or runs backwards (and repeats) (BACK).
The animation speed indicates the speed in frames.

‘Parse’ creates the individual frames of the animation:

![BobEnemyType_parse](https://github.com/Iceman1975/16BitStudio/assets/6102969/9c8e55e1-e03f-4189-b1a2-671857550613)

Before the final save, the hit points and score points can be defined. 

Once created, the EnemyType now appears on the left-hand side of the tree. If you select it, you can make further settings:   

![bobtypeDetails](https://github.com/Iceman1975/16BitStudio/assets/6102969/0874a1ba-5c14-4222-905b-8f8f117cf918)

You could adapt the collider (default is the entire image), select an explosion animation, add damgae points (if player/enemy collision is activated) or you could add a behaviour script. 

## Special Case HAM Bobs

It is possible to create so-called HAM bobs in the special Amiga HAM templates. There are no color restrictions, but the background must be defined. In general, HAM bobs always have a size of 32*32 pixels analogous to the size of the HAM tiles. Instead of “Reduce/Map Color”, a button appears here to select a tile which serves as the background for all animation phases. This selection of a tile is mandatory. 

## Sprite Type

As already mentioned above, it is also possible to use sprites for the representation of enemies. These are only displayed on the screen using the Amiga's hardware. However, there is no special sprite implementation for the Atari ST and Sega. The display is analogue to Bobs. On the Amiga, however, sprites can be displayed much faster on the screen. Also, the screen does not have to be ‘repaired’ after each display, which saves additional computing time. 

Creation is relatively analogue to the bob types. However, there are more restrictions. The width is limited to 16 pixels. Sprites always use the 2 palette (which only differs for pure Amiga templates). 

![SpriteEnemyType](https://github.com/Iceman1975/16BitStudio/assets/6102969/d0b867a6-b69e-4900-a68c-a930f0e4cc17)

**Important** All SpriteTypes use the same Sprite Channels (6,7), which means that all Enemies of the Sprite Type must not overlap vertically!
