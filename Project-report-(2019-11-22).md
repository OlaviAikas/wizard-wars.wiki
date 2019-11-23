# CSE201 Project Report (Wizard Wars project) due 2019-11-22

## Map Team
[x] Add achievements here like this example

## UI/HUD Team
I fixed bugs in last weeks implementation of player.move(), and created a button class template. Next week I will probably work on some sort of minimap or other HUD element. - Olavi

I built allegro git version from source to fix a bug and run the game, and made a prototype of a menu in SDL. Unfortunately SDL isn't compatible with allegro so next week I will be designing/making the main menu. - Chloe

## Magic Team
We have attempted to code a simple spell but we have run into several problems:
* Integrating a spell into the MapObject class: in the end, we decided to create a Spell class and a class per spell type (beam, projectile, etc...)
* Integrating the change to make a spell work: we needed to understand how the drawing routines worked and where to shoehorn our code

In the end, we did not manage to make a spell work. A spell objet is created, added to its allocated list, but then the routine freezes and we haven't been able to isolate the cause.

We will continue working on this problem next week. 

* We made a table of spells that we are going to implement: the elements and the associated keys on the keyboard, the appearance (projectiles, beams, shields..) and specific features for certain elements (slowdown for ice spells, the idea of fire spells going against water spells...). We plan to split the work once we succeed to implement our first spell in the game.

-Wanqi, Yasamine, Mihails, Seorim

## Networking Team