# Features
## 1. Enemy
To make the game more challenging and fun, I added enemies into the game. Below is the list of features I implemented on the enemy class:
* Movement
* Random direction change
* Collision
* Spawning
* Two types of enemy, Boss Enemy (not killable) and Normal Enemy (killable)

## 2. Two Player Mode
To allow gameplay between friends and adding in element of friendly competition, I implemented Two Player Mode using game state created by Jonathon in the Menu Interface, to only initialize Player Two object in Two Player Mode. Also added collision for all player object.

## 3. Mining and Building Rocks with keyboard input
In the original code base, all player actions (movement, mining and building rocks) were all done using mouse clicking. This made it impossible to have Two Player Mode as there is only one mouse per computer. To fix this, I change all player actions into keyboard input while making sure minerals mined can still be added into the inventory. Below is a list of notable changes:
* Player One movement (A, S, D, W = left, down, right, up respectively)
* Player Two movement (Leftkey, Downkey ,Rightkey, Upkey = left, down, right, up respectively)

**Mining and Building Rocks**
* Player's Direction + Mining to mine rocks (Player One = "F", Player Two = "K")
* Player's Direction + Building to build rocks (Player One = "G", Player Two = "L")
* Add minerals mined to inventory
* Make rocks on edge not mineable (prevents players and enemies from going out of the map)
* Rocks build have collision (build rocks to protect players from enemy)
