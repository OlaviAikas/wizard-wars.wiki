# CSE201 Project Report (Wizard Wars project) due 2019-12-20:

## Map Team

### Paul
This week, I finished the implementation of death, it now does work and the game stops when a team don't have any lives left. I also transferred to the Network team, since most of the work on the map team is done (we just need to put the map objects on the map, which is simple but long). Therefore, I talked a lot with the team to understand how their code is working. Once done, I implemented a program for the game to know if it's a client or a server (and identify its server or clients). Over the holidays I will try to actually produce a fist connection through the game on two different computers.

### Damien
- This week, I reworked the way the control points work. Currently working on bugfixes.
- During the vacations I will be helping out the Spells group in implementing different spells such as a turret.
### Ruiyao

## UI/HUD Team

### Olavi

I made another HUD element this week to show what elements you have selected, although its not bound correctly yet as the spell branch isn't merged. Next week I'll keep debugging the segfault upon quitting and help the other branches merge to master.

### Chloe

I built the settings button and started implementing the settings functions.

## Magic Team

### Seorim

 * This week, I continued working on the implementation of zone spells, and it is almost done.
 * During the break, I plan to finish all the zone spells (drawing sprites, implementation of on collision). I will also draw the sprites of the elements (life, shield, fire..) for the UI.

### Wanqi

 * I continued to work on the beam spells this week, made sure about some issues about the working principles about mouse-clicking(related to the tic thing) in allegro for some special characteristics of the beam spell. And we also created some new kinds of spells to be implemented.
 * I plan to finish beams and also implement other new kinds of spells during the break.

### Mihails
* Helped Paul with some parts of the code related to death
* Finished implementing collisions for all types of projectiles
* Fixed a bug where spells collided with noclip objects

### Yasamin
This week, I drew the sprite for the basic shield and kept improving the main shield class.
During the holidays, I am planning to finish all the shield spells and its subcategories and draw their corresponding sprites.

## Networking Team

### Johannes

 * I continued working on synchronizing game states / player positions between clients and the server
 * I plan to get a working synchronization during the break

### Joci
1. Added reset method to reset havechanged to false after encoding and decoding
2. Finished decoding for player and controlpoint
3. Changed a bit of the encoding format  
I'll keep working on decoding for spell.

### Ashish

### Uranchimeg

This week I wrote the transmit_change function to send messages when there is a change in the players or in the spells. Next week, I am going to work on decoding.