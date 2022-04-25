List of all Script Classes in the Game, and their purpose / description

***
# Towers - Aidan Pohl
* Tower - Generic Tower parent. Holds in for for base, turret, range, and if enemies are in range.
* TowerProjectile - Impliments Tower - Use for towers the fire projectiles. Holds info for projectile type pool and current target, as well as attack speed, projectile strength, and projectile speed and firing sound.
* TowerBomb - Implements TowerProjectile - Use for towers who fire projectiles and have a pivoting cannon separate to the turret.
* TowerPulse - Implements Tower - Use for towers who have a 360 degree pulse attack. Holds info for pulsar gameObject and pulse sound.
* TowerLaser - Implements Tower - Use for towers who fire a laser at the target. Uses LineRenderer for laser. Holds info for laser color and laser sound.
# Attacks - Aidan Pohl
* Attack - Generic Attack Parent. Holds info for attack strength. 
# Waypoints - Jason Alfrey
* WaypointBehavior - Allows enemies to follow a set of waypoints. 
# Enemies - Jason Alfrey
* WaveBehavior - Spawn enemy waves on the map according to certain parameters. 
* SpawnEnemy - Add the enemy to the map through instantiation of the enemy prefab. 
# Technical - Garron Denney 
* DragAndDrop
* Radius
* SpawnGameObject

