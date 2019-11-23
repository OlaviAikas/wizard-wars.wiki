# CSE201 Project Report (Wizard Wars project) due 2019-11-22

Sorry for the lateness, I misunderstood the deadline, it won't happen again. Also, the spells team mostly dealt with their organization and splitting up the tasks, with the general choices of the way of implementing spells, so they told me they couldn't really split their parts in individual ones, since they worked together for nearly everything. So, for the reports :

## Map Team
### Paul Balavoine
I installed the VN in my computer (like everyone I suppose), and designed a better version of the map than the rough sketch we had before. I also corrected the bug on the player's collision, and began to implement a class which will take care of control points. I plan to finish next week the implementation, and once it will be done, to place them on the map, along with the obstacles in which the player can't go.

## UI/HUD Team
### Olavi Äikäs
I fixed bugs in last weeks implementation of player.move(), and created a button class template. Next week I will probably work on some sort of minimap or other HUD element. - Olavi

### Chloe Semaan
I built allegro git version from source to fix a bug and run the game, and made a prototype of a menu in SDL. Unfortunately SDL isn't compatible with allegro so next week I will be designing/making the main menu. - Chloe

## Magic Team
* We made a table of spells that we are going to implement: the elements and the associated keys on the keyboard, the appearance (projectiles, beams, shields..) and specific features for certain elements (slowdown for ice spells, the idea of fire spells going against water spells...). We plan to split the work once we succeed to implement our first spell in the game.

* We have attempted to code a simple spell but we have run into several problems:
    - Integrating a spell into the MapObject class: in the end, we decided to create a Spell class and a class per spell type (beam, projectile, etc...): Wanqi's report is provided in the next bullet point:
        - This week basically I've written the class spells with the common characteristics of spells. I write the class for one kind of spells which is projectiles. Projectile should also inherit the spell class. I'm gonna fix some problems and test it this weekend. - Wanqi Hong
    - Integrating the change to make a spell work: we needed to understand how the drawing routines worked and where to shoehorn our code

In the end, we did not manage to make a spell work. A spell objet is created, added to its allocated list, but then the routine freezes and we haven't been able to isolate the cause. We will continue working on this problem next week. 

-Wanqi, Yasamin, Mihails, Seorim

## Networking Team
### Ashish Nayak
We were able to fix all compile errors regarding the virtual machine. I did an overview of libraries required and installed them accordingly (Allegro, Boost). Completed a basic tutorial of how the Boost library works. Learnt the basics of UDP networks and discussed how to encode it in C++ program. We plan to implement a sample TCP socket client and server to test how networks work and build from there.

## Joci Jiexuan
I installed the VM and networking libraries "Boost asio" and went through its tutorials this week.
I'll study some UDP demos and try to write a simple program next week.

## Johannes Kunz
I set up a Ubuntu VM and built the boostasio library from the source to provide a common base for the networking team and to start implementing the networking. I got familiar with the boostasio library by following the tutorial in the documentation. Next week, I am going to set up a cmake or pkg-config script for setting up dependencies on diverse machines and I am going to set up a UDP server/client together with the team.