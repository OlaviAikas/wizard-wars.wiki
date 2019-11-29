# CSE201 Project Report (Wizard Wars project) due 2019-11-29:

## Map Team

## UI/HUD Team

### Olavi
* I started working on the minimap and figured out how to draw it scaled to the resolution.
* Next week I'll finish the implementation of the minimap to show player locations and then figure out something new to do maybe add a config file for settings.

## Magic Team

### Seorim
* I drew the sprite for the projectile and I tried to install aseprite but failed because of cmake issues.
* I updated the spells branch and I worked on the spell casting part, but it seems like we need more time to debug. 

### Wanqi
* I debugged for the Spell class and Projectile class and classified the characteristics into these 2 classes more precisely in order to make the code look simpler. I merged my code and debugged.
* I spent some time studying the knowledge about usage and advanced application of lists online. I started to write the code to define a pointer to general spells and include it in the map object but it's remained to be finished next week.

##Networking Team

### Mihails
* I spent 4 hours on Thursday learning gdb and trying to understand why creating a spell hangs the game. My results so far are:
  - The bug occurs within the `Map::check_collisions()` function.
  - After talking with Olavi, the problem was isolated to the assignment `std::list<Spells>::iterator j = i++;`, indeed, `i++;` is the function `i = i+1;`, so the assigment should be `j = i + 1;` to avoid modyfing `i`.
* As git master, I helped and explained several merge conflicts.

## Networking Team

### Johannes
I tried to set up a cmake file for searching dependencies of allegro and boostasio for the makefile compiling the game. This turned out to be more time consuming than expected and not worth the effort. Next, I set up an asynchronous UDP server/client together with Uranchimeg to request and answer strings. Finally, I started writing classes to integrate the server/client in the existing game. I will continue this during the next week and work with the team on encoding data that needs to be transferred.