## Goals
* Placable towers with collision detection with other towers and path
* Enemy following preset path
* Progressive difficulty
* Multiple towers
* Realtime lighting System
* Sound effects for towers and enemies
## Difficulties
* High number of temporary game objects (implement pooling?)
* Changing Map Size
* Tower targeting
* Camera Positioning and framing to fit Map and Shop

## Roles
* Jason Alfrey - Level Development, Enemy Behavior, Wave Creation
* Aidan Pohl - Artwork, Tower Mechanics, Sound, Game Management, Logic, Level Design
* Garron Denney - Enemy Spawning, Technical Fixes
* Xingzhou Li - Enemy Logic

## Code Conventions
# Naming
* All variables should be in camel case (i.e _maxHealth_)
* Derived classes should end with name of parent class (_Parent_, _Child Parent_)
* All Methods should be proper case (i.e. MethodOne() )
# Variables
* public - only when need to be edited from inspector or called from script.
* protected - use when making parent classes
* private - If the variable is generated and used only within the current script, use this.
# Methods
* public - if another script will need to call this
* virtual - when making a parent class use this for all methods
* protected - use for all methods in a parent class
* private - default, use for internal organization/calculations
# Loops
* for - when iterating through a array or list and the index is important
* for-each - when index is not important and iterating through a group
# Conditionals
* if looking for the existence of an object use **if(object)**
* if checking if object is active use **if(object.active)**
* tag checking **if(object.tag == "tag")**
# GameStates
* Idle - Timer isnt moving, Players can use UI
* Playing - Timer is running and enemies can spawn
* GameLost - PLayer has no more lives, moves to the Game Over scene
# Miscellaneous 
* Documentation should take the form of a header comment at the top of each file indicating who last created, as well
  as who last edited the file and when. The header comment also includes a short class synopsis. 

## External Libraries and Assets
*  The external libraries used in this project are. 
## Game Glossary
*  Tower - A place-able entity which possesses specific abilities depending on its attributes to destroy enemies. Towers must not be placed on one another.
*  Path - The trail along which the enemies follow, from the spawn point to the end of the map. Towers are unable to be placed on the path. 
*  Enemy - The entities which travel along the path. The players must place towers to damage enemies before they are able to reach the end of the map. 
*  Wave - A collection of enemies with specific attributes. As the waves become higher, the number and frequency of enemies which spawn will increase.
*  Map - The in world area that makes up the Path and surrounding terrain where Enemies and Towers are placed and move.
## UML Diagram

## Branching Policy
*  The branching policy for the project subsisted of separate branches for each member of the project. Specific contributions were made based on group member task lists. Merges were tested on regular intervals to ensure compatibility with the rest of the project. The main branch contains the completed project. The branches were named according to each member's name. 

