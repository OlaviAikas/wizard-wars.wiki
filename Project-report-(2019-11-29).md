# CSE201 Project Report (Wizard Wars project) due 2019-11-29:

## Map Team

### Paul
* I redid the map in order to have something that was at the right scale.
* I finished the implementation of control points and modified the makefile so that it compile.
* Next week, I will try to take care of the statics, and see why now static object do not collide as they should. I think it is due to a bug in the Map::check_collisions(), maybe the same that Mihails found for the spells. I also intend to check with the others our short-term objectives (for the next two weeks).

### Damien
* This week, I implemented code for character animations. It works for two sprites as of now.
* Next week, I will create more sprites to test and complete the animations and fix bugs.

### Ruiyao

## UI/HUD Team

### Olavi
* I started working on the minimap and figured out how to draw it scaled to the resolution.
* Next week I'll finish the implementation of the minimap to show player locations and then figure out something new to do maybe add a config file for settings.

### Chloe
* I implemented a mouse input inside of button.hpp and I added the new game and end game buttons to the menu. They are both functional but there is an issue with the button left corner that I have narrowed down.

## Magic Team

### Seorim
* I drew the sprite for the projectile and I tried to install aseprite but failed because of cmake issues.
* I updated the spells branch and I worked on the spell casting part, but it seems like we need more time to debug. 

### Wanqi
* I debugged for the Spell class and Projectile class and classified the characteristics into these 2 classes more precisely in order to make the code look simpler. I merged my code and debugged.
* I spent some time studying the knowledge about usage and advanced application of lists online. I started to write the code to define a pointer to general spells and include it in the map object but it's remained to be finished next week.

### Mihails
* I spent 4 hours on Thursday learning gdb and trying to understand why creating a spell hangs the game. My results so far are:
  - The bug occurs within the `Map::check_collisions()` function.
  - After talking with Olavi, the problem was isolated to the assignment `std::list<Spells>::iterator j = i++;`, indeed, `i++;` is the function `i = i+1;`, so the assigment should be `j = i + 1;` to avoid modyfing `i`.
* As git master, I helped and explained several merge conflicts.

### Yasamin
* I am working on the spells but did not manage to make any progress this week, I will keep working and try to find a way to make one work.

## Networking Team

### Johannes
* I tried to set up a cmake file for searching dependencies of allegro and boostasio for the makefile compiling the game. * This turned out to be more time consuming than expected and not worth the effort. Next, I set up an asynchronous UDP server/client together with Uranchimeg to request and answer strings. Finally, I started writing classes to integrate the server/client in the existing game. I will continue this during the next week and work with the team on encoding data that needs to be transferred.

### Joci
* I studied several async-server and client demos and wrote a simple version of server, found a website for available UDP port number and wrote the first version (not very successful though...) messages' classes based on Johannes's servent and client code.
* I'll keep working on the messages' classes and study the multicasting server model and see if it works better.

### Ashish
* I implemented a sample UDP network with both server and client source codes (should be available on Wizard Wars github.) 
* I discussed the implementation of the network in game context. Will encode data in “string” type.
* I will have to now design an initial “Encode” program that will encode the data sent over the network

### Uranchimeg