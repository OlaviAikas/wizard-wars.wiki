# CSE201 Project Report (Wizard Wars project) due 2019-12-06:

## Map Team

### Paul

### Damien

### Ruiyao

## UI/HUD Team

### Olavi

### Chloe

## Magic Team

### Seorim

* This week, as we changed the structure of the files (one header, cpp file for each spell and class structures), I tried to solve the conflicts with the name of the variables and I reorganised the files (putting the functions in the right files..).
* Also, I implemented the choice of elements before casting the spell, but I had some issues with it.
* I arranged the table of the spells and we plan to split the work.
* I implemented a new spell (Ice projectiles)
* I started to draw the sprites for the elements and other projectiles (ice, fire pellets)
* Next week, I plan to work on the implementation of some spells, and I am going to finish drawing other features.


### Wanqi

### Mihails

### Yasamin

## Networking Team

### Johannes
This week, I tried to debug the old implementation of the asynchronous UDP client and server, which had trouble with handling multiple requests. Thus, I restarted with a working synchronous implementation and set it up to run in multiple separate threads, with a message queue and respective event handlers. This now allows us to asynchronously transfer strings from the client to the server and back while running the game. Finally, I started integrating the Server and the Client as well as their parent class Interface into the latest version of the game in the master branch and enable basic synchronization between players. Next week, I will continue this task with the help of my colleagues.

### Joci

### Ashish

### Uranchimeg