# CSE201 Project Report (Wizard Wars project) due 2019-12-06:

## Map Team

### Paul
* Worked on the collisions with the non-players objects, trying desperately to make it work. I finally managed on Sunday to understand why it was not working, and to fix the issue. Next week, I will finally be able to add the different boundaries on the map.
* Worked with Johannes and Joci to find a way of implementing their server and clients in the program. Also worked with them to find a way of encoding easily the state of the game in strings. We managed to found for some objects but not all. I implemented the encoding function for object of the player class.

### Damien

Added details and implemented methods to make animations smooth and include things such as a visible health bar. Added limits on camera movements to avoid going off bounds too far. Testing with temporary sprites on personnal computer. Merged personnal branch with master to get up to date and deleted redundant information. Many bugs to adress before pushing to master.
Next week I will have finished with the basic character animations. Will start working with the spells group to implement hit detection and core gameplay elements.

### Ruiyao

## UI/HUD Team

### Olavi

I ended up implementing the rock spell this week together with Seorim and debugging for a long time because in the end we had to change the entire implementation of the MapObject lists to use pointers due to object cutting. Next week I definitely intend to finish the minimap and I'll also debug the button class so Chloe can focus on the settings dialog.

### Chloe
I found a GUI compatible with allegro and started implementing the functions of the different settings buttons.

## Magic Team

### Seorim

* This week, as we changed the structure of the files (one header, cpp file for each spell and class structures), I tried to solve the conflicts with the name of the variables and I reorganised the files (putting the functions in the right files..).
* Also, I implemented the choice of elements before casting the spell, but I had some issues with it.
* I arranged the table of the spells and we plan to split the work.
* I implemented a new spell (Ice projectiles)
* I started to draw the sprites for the elements and other projectiles (ice, fire pellets)
* Next week, I plan to work on the implementation of some spells, and I am going to finish drawing other features.


### Wanqi
* To simplify our code, after inspiration by Olavi and group discussion, we abandoned some of the methods written before in the class Projectile. And instead, this week, I implemented a global vector in game.cpp which defines the direction of moving for every spell.
* I implemented a new spell(fire pellets).
* I started working on the other 2 classes which are beams and sprays. I asked for help from the tutor and finally have a basic idea to implement these 2 classes in way as efficient as possible. I also implemented the basic methods to draw a soft line(which is the basic model for beams) And I'm gonna try to make them successfully work next week. 


### Mihails
* Fixed the iterator bug from last week (`i + 1` doesn't work on iterators, one needs to use `std::next`)
* Helped with git
* Took way too much time to understand the 8am group's work
* Fixed a bug where pressing a spell button selected the spell twice or more

### Yasamin
After changing the structure of the files of our branch and making the first spell work with Olavi’s help, I started working on the next spell classes and more precisely, the Beam class but I still have some issues with my code. So for next week, I will try to solve the issues and help in the drawing of the rest of the spells.

## Networking Team

### Johannes
This week, I tried to debug the old implementation of the asynchronous UDP client and server, which had trouble with handling multiple requests. Thus, I restarted with a working synchronous implementation and set it up to run in multiple separate threads, with a message queue and respective event handlers. This now allows us to asynchronously transfer strings from the client to the server and back while running the game. Finally, I started integrating the Server and the Client as well as their parent class Interface into the latest version of the game in the master branch and enable basic synchronization between players. Next week, I will continue this task with the help of my colleagues.

### Joci
* I encoded the controlpoint and added a bool value to triger the message-sending whenever a change is made.
* Next week I'll keep up with the magic group for their classes' encoding.

### Ashish
* Worked on a template Encode file, will have to adapt it to the game network
* Worked on the design of the game network. A central server (Player 1) will receive requests from clients and will relay back (only on requests) to single players at a time
* Worked on creating a template server and client source code. Works as required, created an async_server and async_client that send and receives data packages. (Will have to adapt to game network)
* Working on creating an “interface” class that will supersede the server and client classes and have the entire network under one banner. 

### Uranchimeg
This week, we worked on the debugging of the previous week's asynchronous client and server codes. We are working on the efficient encoding and decoding techniques. Next week, I will continue working on the encoding and decoding.