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

### Mihails
* I spent 4 hours on Thursday learning gdb and trying to understand why creating a spell hangs the game. My results so far are:
  - The bug occurs within the `Map::check_collisions()` function.
  - After talking with Olavi, the problem was isolated to the assignment `std::list<Spells>::iterator j = i++;`, indeed, `i++;` is the function `i = i+1;`, so the assigment should be `j = i + 1;` to avoid modyfing `i`.
* As git master, I helped and explained several merge conflicts.

## Networking Team
