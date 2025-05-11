# Code Conventions

**Spacing:** when writing new code its always spaced equally 
When setting up public objects and stuff ensure the first word is lowercase and the second word is uppercase case eg. enemyUnit

# Systems

**Sanity system:** The sanity system works by checking a slider's max value and then subtracting this value until it would hit zero. Then there is a trigger that checks when you enter and exit a safe zone and will reset this back to the max value. This will then continue to tick down back to zero. 

**Player controller:** this is a very simple controller that checks and makes sure the player is on the ground. It then checks the inputs of the keyboard and moves the player in that way. There is then another script that checks the camera and ensures it follows the player and also limits it to how far it can rotate around the player. 

**Enemy patrol:** Currently we are using Navmesh for enemy path finding. If the player is in its view bubble it will start to chase the player (Even if the player is behind the enemy, will work on making the view a cone rather than a circle.). There is a secondary bubble that is considered an attack bubble, however we will disregard this since when the player and enemy boxes collide it will force the player into turn-based combat.

**Pickup System:** the game checks where the player is and if you are to then reach an object eg. spider, the game checks the trigger and then allows the player to pick it up and then the game will get rid of the object on the floor. This then enters the player hand until it is used or dropped.

**Inventory system:** this system uses units to keep up with what's been picked up or changed. There is then a system that holds this units and tracks the amount of them for the player to then check and use.

**Turn-based combat:** turn-based combat checks the variables of the player and takes you to a separate scene when you interact with an enemy on the field. The game then grabs the matching units and puts them on the field. The game then separates into **4 stages**: start, player turn, enemy turn, fight win, fight lose. The game then checks the states of each unit and adds or divides the amount equal to the attacks and then goes about checking how the game state has changed, then continues this loop until the enemy is dead or the player. The game then changes back to the overworld scene and continues on.
