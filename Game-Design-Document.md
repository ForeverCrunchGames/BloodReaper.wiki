#Index

* [Introduction](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#introduction)

* Menus / Flow
 
* Mechanics
 * Cameras
 * Controls

* Game Elements
 * [User Interface](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#user-interface)
 * Enemies
 * Hazards
 * Items
    * Keys
    * Stones of knowledge
 * [Level Mechanics](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#level-mechanics)
    * [Doors System](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#doors-system)
    * [Platforms](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#platforms)
    * Destructible Props

 * Modes

* Levels
 * Props
   * Common
   * Level Tutorial
   * Island 1
   * Island 2
   * Island 3
* History 
* World description
* Extra:
 * Storyboard.
 * Análisis de negocio.

***

#Introduction

##Overview
>####Type: 
Plataformer, Hack & Slash
####View: 
2.5D
####Aesthetic:
Cartoon 3D
####Adjectives: 
Bloody, Fast, Fantasy, Floating Islands
####Target: 
International, +16 ([PEGI](http://www.pegi.info/en/index))
####Plataforms: 
PC & MAC
####Computer graphic requirements:
Low
####Controllers:
* Keyboard 
* Xbox 360 
* Xbox1 
* Ps3 
* Ps4

>####Launch: 
Med. 2017

##Gameplay

Your objective is to get to the end of the level before you loose all you **HP**, so you will have to move very quick through the **non-lineal stage**, combining platform jumping, wall sliding and a handful of level mechanics. At the same time you will have to kill **Pronaks** (main enemies in the game), to absorb their energy and gain life.

Through the levels you will find Pronak Spawners that you must destroy to stop their generation so the checkpoint will be activated and you will have a place to rest and recover HP during the frentic gameplay.

##Synopsis

Lidric, the best bounty hunter in the region gets involved in an adventure plenty of dangers. He must find the old sword made from the bones and energy of Avrae, the last dragon, to finish the menace of the _Pronak_ once again 

[Return to index](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#index)

***
#Game Elements
## User Interface

###Gameplay
![Gameplay UI](https://github.com/ForeverCrunchGames/BloodReaper/blob/develop/WikiResources/UI_Gameplay_00.jpg)
![Life Bar](https://github.com/ForeverCrunchGames/BloodReaper/blob/develop/WikiResources/UI_Gameplay_01.png)
### Life Bar
- Sprite 2D, non-diegetic type.
- Life bar sprite animation where a blood is pumping from hand to sword accompanied with a bump sound. 
- Red bar decreases over time from right to left.
- When life is lower it will shake so the player will notice that he needs to heal aswell as more sounds and animation.
The screen will be more grey as the player gets hurt and the borders of the screen will get more red aswell.
- When the player gets hit, a blood spark arises from the life bar (sprite effect) and shakes for short period of time.
- The sword of the player is connected to the amount of life that he has, as more life more the sword glows.. 

#### Time & Score
- Sprite 2D, non-diegetic.
- Time contained on a sphere.
- If time overpass sphere size limits, the font sieze will decrease.
- Blood sprite under score. 
- Score will be with a custom and big size font.
- When socre increases, it makes a sound and the number of the amount is added to the actual score increasing the number.
 
#### Item inventory
- Inventory is on the bottom right side of the screen, when ever you get a key or any other item, it goes there.
- The icons will be represented as a 2D sprite, and it will have a bouncing animation (very disimulated).

![Attack Icons](https://github.com/ForeverCrunchGames/BloodReaper/blob/develop/WikiResources/UI_Gameplay_02.png)
#### Attack icons
- 3 icons that represent every attack hability of the player, with a diamond like shape.
- They will be place in the mid-bottom of the screen.
- Every attack has a cooldown that is seen in the icon as a clock transition, that will make the icon darker untill the transition finishes.
- The icon will have a small pop-up when the attack is used.

[Return to index](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#index)

## Level Mechanics
### Doors System
- Logic:
  - If player touch the key, it plays a collectable sound, and it goes to the player inventory.
  - If player is in front of the door with the right key, an animation emerge and the key opens the door with the corresponding sound.
  - Glow effect from door and inventory key disappear, the door keeps open.  
- Door Model:
  - 2 meshes, door and glow effect.
  - Measurements ( - , 4m, 4.5m)
  - Max. 1000 triangles. (less better)
  - Style: 
    - Metal bars 
    - Big locker
    - Avoid gothic/victorian
    - 2 columns at the borders
    - 2 doors style gate
    - Good fit with environment tiling system
    - It can be oriented in 2 directions
  - Open animation with good cartoon easing. 
  - Light effect emerging from the locker (effect with mesh and animated white texture, to change the color in unity)
  - Textures:
    - 512 x 512
    - Diffuse map
    - Normal map
    - Do 3 sprite icons for inventory (measurement not defined yet)
    - Metallic or Specular
    - Emissive in white (to change the color in unity)

- Key Model:
  - 1 mesh
  - Style: With a element you can see the color of door that key opens, no common key style, can place inside locker
  - Max. 300 tris
  - Texture same of the door, in the same uv's to.
 
### Platforms
#### Normal
- Logic: Simple platform with a predefined path. + Bounce effect on jump in.
- Measurements: 2 models, (2, 1, 1) and (4, 1, 1). 
- Tris: Small 500, big 1000.
- Style: Only base model, like the tile system.
- Prefab: 3 variants of each one with different props (crystals, rocks, plants...).
- Texture: 512 x 512 all platforms (include falling) in the same UV (diffuse, normal, spec), 3 variant textures for each island. 

#### Falling
- Logic: Like normal but if the player stays in, the platform will fall exponentially, if player jumps off, the platform will return to it's origin. +Bounce effect on jump in.  
- Measurements: 2 models, (2, 1, 1) and (4, 1, 1). 
- Tris: Small 500, big 1000.
- Style: Only base model but cracked and old, like the tile system.
- Prefab: 3 variants of each one with different props (very small crystals, rocks, plants...).
- Texture: 512 x 512 all platforms (include normal) in the same UV (diffuse, normal, spec), 3 variant textures for each island.

***

#Levels
 ## Props
   ### Common
- Christals (3 types)
- Plants (5 types)
- Rocks (3 types for little, mid and large)
- Blocking rock
- Blocking tree log
   ### Level Tutorial
   ### Island 1
   ### Island 2
   ### Island 3

***

##Lore

After the great cataclysm, the land crashed and began to levitate. Centuries passed, and humans began to adapt to the new 
world. But one day, something came from the deep of the planet, something emerged, a enemy capable to destroy everything in it's path, hunger for **Levita**, the stone that came from the skies and makes the land levitate. From that stone, the creature was giving born to many monsters that he was emitting from inside and spreading around, killing everythinbg in their path...

Humanity, scattered around the planet wasn't able to face such a manace so they made a deal with the last dragon alive ,**Avrae** , whom survived the war for the control of the skies against humans many years ago, agreed to fight aganist that monster, because even him, the grat Avrae was in danger.

The dragon, fought the abomination for many days but with his power and his blood magic, he finally anihilated it...

![](https://github.com/ForeverCrunchGames/BloodReaper/blob/develop/WikiResources/Avrae%20vs%20Infernath.jpg)

Humans, after seeing the great power of the dragon, began to fear him, and with fear comes confusion...
So they took the decision, taking advantage of the fact that he was very weak after the fight, to kill him.

The las dragon was ended...

But, to honor him, the best human alquemists and conjurers created a sword with his vital energy and strongest bones making the person who carried it almost indestructible, but to feed the power of the sword there would be **a price to pay**... 

I the manace ever returned, humanity would be prepared...

[Return to index](https://github.com/ForeverCrunchGames/BloodReaper/wiki/Game-Design-Document#index)