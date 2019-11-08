4 teams:
* Map
* Magic team
* UI/HUD
* Networking

## Map
* Main size: 2620x3080 (4k)
* The camera size: 1920x1080 (FHD)

We have a big map and a class of MapObjects with the properties:
* Position
* Hitbox
* Noclip (is clippable)
* Draw / Outline

Code the clipping logic and calling of OnHit()    
FOV around the wizard (everything black outside a circle)

### Types of objects on the map
* Players
* Projectiles/Spells
* Trees/static

## Spells / Magic team
You can start working on spells   
Red cube should shoot spells    
Spells should be working by the time we have the map

## UI/HUD
User interface: main screen, pause    
No widgets in Allegro: draw rectangles    
HUD: Heads-Up Display    
Within the screen it should show:
* Health points
* Elements selected
* Minimap
* Last used spells (cooldowns)
Take into acct that the screen moves, a FOV around the wizard.    
Moving the screen is independent of moving the wizard.    
Walk and shoot.    
No pathfinding for now: if spell hits tree, it stops.

## Controls
WASD: camera    
Right click: move    
Left click: cast    
QAZXCE...: spells selection

## Networking
Player 1 and everyone connects to Player 1.    
On every tick send the game state to P1 and P1 sends his game state.    
P1 has the authority.

## Split
2 people Networking    
3 people Map    
2 people UI/HUD    
All else on spells

## Spells
6 or 7 elements
* Life - beam
* Death - beam
* Shield - just a shield - see yellow thing in the group video - noclip
* Fire - spray
* Water - spray
* Ice - ice shard (projectile)
* Rock - rock (projectile)

Ignore this:
* Life and life - healing beam
* Death and Death - attack beam
* Life and Death - forbidden
* Shield and Life - healing if go through
* Shield and Death - death shield 
* Shield and Shield - normal shield
* Life and Fire - Beam that burns and heals people
* Death and Fire - Beam that is more efficient at killing people
* Fire and Shield - protects from ice a wall
* Fire and Fire - cone of fire
* Ice and Fire - ice spray

First shape, second effect.

Paul's idea: instead of 2 selection boxes, there is a third one for shapes: shield, shape, projectile, spray -> Overriden.

## Team assignments:
### Team 1: Map:
* Olavi
* Paul
* Johannes
* Ruigas

### Team 2: UI/HUD:
* Chloe

### Team 3: Magic:
* Mihails
* Jasamin
* Seorim
* Wanqi

### Team 4: Networking:
* Ashish

### Easiness rating:
* Networking
* UI

### For those who aren't here:
Assign yourselves to the free teams.