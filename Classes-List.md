List of all Script Classes in the Game, and their purpose / description

***
# Towers
* Tower - Generic Tower parent. Holds infor for base, turret, range, and if enemies are in range.
* TowerProjectile - Impliments Tower - Use for towers the fire projectiles. Holds info for projectile type pool and current target, as well as attack speed, projectile strength, and projectile speed and firing sound.
* TowerBomb - Impliments TowerProjectile - Use for towers who fire projectiles and have a pivoting cannon separate to the turret.
* TowerPulse - Impliments Tower - Use for towers who have a 360 degree pulse attack. Holds info for pulsar gameObject and pulse sound.
* TowerLaser - Impliments Tower - Use for towers who fire a laser at the target. Uses LineRenderer for laser. Holds info for laser color and laser sound.
# Attacks
* Attack - Generic Attack Parent. Holds info for attack strength