# CSE201 Project Report (Wizard Wars project) due 2019-11-29:

## Map Team


## UI/HUD Team

## Magic Team

### Seorim
* I drew the sprite for the projectile and I tried to install aseprite but failed because of cmake issues.
* I updated the spells branch and I worked on the spell casting part, but it seems like we need more time to debug. 

### Mihails
* I spent 4 hours on Thursday learning gdb and trying to understand why creating a spell hangs the game. My results so far are:
  - The bug occurs within the check_collisions() function.
  - After talking with Olavi, the problem was isolated to the assignment ˋstd::list<Spells>::iterator j = i++;ˋ, indeed, ˋi++;ˋ is the function ˋi = i+1;ˋ, so the assigment should be ˋj = i + 1ˋ to avoid modyfing ˋiˋ.
* As git master, I helped and explained several merge conflicts.

## Networking Team
