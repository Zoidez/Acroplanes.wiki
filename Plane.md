<a name="Plane">Plane</a> represents the player object in the game. It is the biggest class so far.

---
Specifics:
---
Class name: Plane
Plane.name: plane
Plane.width: 60
Plane.height: 13
Plane.x: random value to plane the plane anywhere on the ground besides the rightmost 1000 pixels.
Plane.rotation: 0
Plane.velRotation: 0
Plane.cursorRotation: 0
Plane.health: 0
Plane.engineOn: false
Plane.landed: true
Plane.landedLeft: true
Plane.readyToFire: false


---
Children objects:
---
test: [[TestUI|TestUI]]
gravity: [[Force|Force]]
---
Methods:
---
[[Plane.damage()|Plane.damage()]]

[[Plane.die()|Plane.die()]]

[[Plane.tick()|Plane.tick()]]
---