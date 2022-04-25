## Goals
* Placable towers with collision detection with other towers and path
* enemy following path
* Progressive difficulty
* Multiple towers
* Realtime lighting System
* Sound effects for towers and enemies
## Difficulties
* High number of temporary game objects (implement pooling?)
* Changing Map Size
* Tower targeting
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

## Game Glossary

## UML Diagram
