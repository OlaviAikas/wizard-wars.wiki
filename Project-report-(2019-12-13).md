# CSE201 Project Report (Wizard Wars project) due 2019-12-13:

## Map Team

### Paul
After consultation with Damien and Olavi, I did not put the map objects on the map as originally planned, but tried to solve the bug on the collisions Control Points(CP)/Players. With Mihails, we managed to solve it. Then, I implemented a bar to show what time remains to capture a CP. Finally, I began to implement death of player. I will finish it next week.

### Damien
This week I finalized the animations of the character (with test sprites), despite some bugs that will need to be adressed. I have started implementing a new way to detect hitboxes, in order to make the game smoother. Next week I will have resolved all the issues concerning animations, implement a health bar and finish the hitbox detection.

### Ruiyao

## UI/HUD Team

### Olavi

This week I finally finished minimap, figured out the problem with the button class (template), and then pulled out many hairs trying to fix the segfault that occurs when you quit the game, but to no avail. Next week I intend to finish most of the HUD, especially to indicate what elements you have selected, and then maybe help others like the networking team, since Johannes is about to leave.

### Chloe
I searched for a allegro comparable GUI and started implementing the settings.

## Magic Team

### Seorim
* This week, I tried to implement the zone spells, but I still need to work on it. I finished implementing the healing projectiles, and I fixed the problem with the rotation of the sprite.
* Next week, I am going to continue working on zone spells, and actually implement specific features on it (like a fog spell that can hide players). Also, I am planning to work on the animation of the spell sprites with Mihails. 
### Wanqi
* I drew the bitmaps of the fire projectiles, the healing beams and the focusing water beams. I implemented the fire projectiles.
* I started the category of the beam spell. I started by implementing the primitive using allegro library. Now the beam can be shown on the game as a straight line with certain width. And after discussion we decided to create some sprites so I plan to improve the class for beam to make it look nicer next week and I'm also gonna deal with the collision thing of the beam and obstacles and the continuous rotation with moving of mouse next week.

### Mihails
* I created VS Code configurations for testing and debugging the game directly from VS Code
* I rewrote the makefile entirely, making use of wildcards and prerequisites to avoid having to add to the makefile every time a new file is created and for speeding up the make process
* I rewrote some code related to the selection of a spell, making it a series of if-else statements
* Made the spell collisions work. This required making the `on_collision` functions virtual, creating a garbage collection system in the map, creating functions in the Player class for hitting and dying.
* Helped Paul with Controlpoint code

### Yasamin
This week, after splitting the different spells thanks to the first spell that worked, I started working on the shield spells. However, I am not done yet with it and still need to work on it. I also started drawing the shields sprites.
For next week, I will continue doing the same thing and fixing the problems with the code of shield spells.

## Networking Team

### Johannes

This week, I started continued the integration of the Client and Server in the game by setting up a structure to access the game status from the Client/Server class and to call respective methods updating the game. Also, I helped my colleagues on the networking team to get working on their part of the project. Next week, I will continue this job and clean/comment all my code such that the rest of the team can easily build upon my work once I have gone.

### Joci
I finished adding bool value "havechanged", wrote the beginning part of message decoding.
I'll change the encoding part a little bit to faciliate decoding after it's pushed, continue working on decoding, try to use "havechanged" to trigger clients' message sending.

### Ashish

* Began the process of adapting the general network template to the game as was required last week. 
* Discussed with the team as to how to go forward in distributing the workload and discussions may further continue.
* Helped some teammates fix their IDE environments, were minor bugs due to updates. All were solved.
* Will continue to debug any code in the networking group and discuss possible further improvements.
* Will begin to comment code so, in the end, we are not all confused what our earlier code meant.

### Uranchimeg
I encoded the spells this week. Planning to do more encoding in the upcoming week.
