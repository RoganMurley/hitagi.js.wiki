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

# ControlsSystem
Allows you to bind actions to controls, and check if those actions are being performed. Registering this system disables the context menu, so that we can right click.

## Usage
```javascript
var world = new hitagi.World();
var controlsSystem = world.register(new hitagi.systems.ControlsSystem());

controlsSystem.bind(32, 'jump');
controlsSystem.bind(37, 'left');
controlsSystem.bind(39, 'right');
controlsSystem.bind(38, 'up');
controlsSystem.bind(40, 'down');
controlsSystem.bind('m1', 'shoot');

var jumping = controlsSystem.check('jump');
var shooting = controlsSystem.check('shoot', {once: true});
```

## Constructor
```
parameters:
    none
```

## Methods
**bind**:
Binds the name of an action to a controls input. Throws an error if the action name is already bound.
```
parameters:
    string: Keycode to poll, or 'm1'/'m2'
    string: Action name
return: nothing
```

**unbind**:
Unbinds an action. Throws an error if the action is not bound.
```
parameters:
    string: Action name
return: nothing
```

**check**:
Checks if an action is occurring. If the option 'once' is true, the action is considered only to occur once per input rather than as long as an input is occuring.
```
parameters:
    string: Action name
    options: {
        boolean: once
    }
return: boolean
```

**getMouse**:
Returns the current mouse position.
```
parameters:
    none
return: {
    number: x position of mouse
    number: y position of mouse
}
```
