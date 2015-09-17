# VelocitySystem
Moves Entities with a Velocity Component each tick by changing their Position Component.

## Usage
```javascript
var world = new hitagi.World();
world.register(new hitagi.systems.VelocitySystem());

var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
     }))
     .attach(new hitagi.components.Velocity({
         xspeed: 1,
         yspeed: 0 
     }));

requestAnimationFrame(animate);
function animate() {
    world.tick(1000);
    requestAnimationFrame(animate);
}
```

## Constructor
```
parameters:
    none
```
