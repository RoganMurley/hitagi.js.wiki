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

# SoundSystem
Provides methods for loading and playing sounds.

## Usage
```javascript
var world = new hitagi.World();
var soundSystem = world.register(new hitagi.systems.SoundSystem());

soundSystem.load('boom.wav');
soundSystem.play('boom.wav');
```

## Constructor
```
parameters:
    none
```

## Properties
**volume**:
Volume to play sounds. Should be between 0 and 1.
```
number
```

## Methods
**load**:
Load a sound so that it is ready to play. Doing this in advance reduces latency when you play a loaded sound.
```
parameters:
    string - Path to sound.
return: Loaded Sound
```

**play**:
Plays a sound.
```
parameters:
    string - Path to sound.
return: nothing
```