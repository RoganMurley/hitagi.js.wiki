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

# RoomSystem
A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object provides methods for saving Rooms and loading them into the World.

## Usage
```javascript
var world = new hitagi.World();
var rooms = new hitagi.Rooms(world);

var entities = [new hitagi.Entity(), new hitai.Entity()];
var savedRoom = rooms.saveRoom(entities);
rooms.loadRoom(savedRoom);
```

## Constructor
```
parameters:
    world: Instance of a World.
```

## Methods

**saveRoom**:
Saves an array of Entities as a Room. Note that a Room does not preserve Entity UIDs.
```
parameters:
    entities - Array of Entities
return: Saved room
```

**loadRoom**:
Clears the World then loads a Room into it. Room Entities are assigned new UIDs.
```
parameters:
    room - Room to be loaded
```

# CollisionSystem
Allows testing for collisions between an Entity and other entities. Can also calculate a resolution vector between two entities.

## Usage
```javascript
var world = new hitagi.World();
var collisionSystem = world.register(new hitagi.systems.CollisionSystem());

var entity1 = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
    }))
    .attach(new hitagi.components.Collision({
        width: 32,
        height: 32
    }));

var entity2 = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 8,
        y: 8
    }))
    .attach(new hitagi.components.Collision({
        width: 32,
        height: 32
    }));

world.add(entity1);
world.add(entity2);

var hit = collisionSystem.collide(entity1, 'collision');
hit[0] == entity2
```

## Constructor
```
parameters:
    none
```

## Methods
**collide**:
Test for collisions between an Entity and other Entities with a given Component, returning an array of the colliding entities. You can pretend that the entity is at a different position than it actually is by putting 'x' and 'y' properties on the params object. 
```
parameters:
    entity: Entity
    string: Component ID
    params: {
        x: number: pretend that the Entity is at this x position
        y: number: pretend that the Entity is at this y position
    }
return: [entity]
```

**resolutionVector**:
Calculate the resolution vector between an entity and some given colliding entity. Like the 'collide' method, you can pretend that the entity is at a different position than it actually is by putting 'x' and 'y' properties on the params object
```
parameters:
    entity: Entity
    entity: Other entity to resolve against
    params: {
        x: number: pretend that the Entity is at this x position
        y: number: pretend that the Entity is at this y position
    }
return: {
    number: x resolution vector
    number: y resolution vector
}
```

# PixiRenderSystem
Renders Graphics to a canvas using the pixi.js graphics library. Will try to render using WebGL, but will use Canvas 2D as a fallback. Default canvas size is 600x400, but this can be changed by passing options to the constructor.

## Usage
```javascript
var world = new hitagi.World();
var renderSystem = new hitagi.systems.PixiRenderSystem();
world.register(renderSystem);

renderSystem.load('player.png');
document.body.appendChild(renderSystem.view);

var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
       x: 0,
       y: 0
    }))
    .attach(new hitagi.components.Graphic()
    .attach(new hitagi.components.staticSprite({
        path: 'player.png'     
    }));
world.add(entity);

requestAnimationFrame(animate);
function animate() {
    world.tick(1000);
    requestAnimationFrame(animate);
}
```

## Constructor
```
parameters:
    params: {
        number: width of canvas (default 600)
        number: height of canvas (default 400)
    }
```

## Properties
**view**:
Canvas context to be added to DOM. The system does all rendering to this context.

```
Canvas context
```

## Methods
**render**:
Render the graphics to the canvas context. The canvas context (see view property) must be in the DOM for you to actually see this.
```
parameters:
    none
return: nothing
```

**load**:
Load an asset so that it is ready to be rendered.
```
parameters:
    string - Path to asset.
return: nothing
```
