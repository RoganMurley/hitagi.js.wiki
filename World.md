A **World** contains and wires together [Entities](https://github.com/RoganMurley/hitagi.js/wiki/Entity) and [Systems](https://github.com/RoganMurley/hitagi.js/wiki/System). When something happens, such as adding/removing an [Entity](https://github.com/RoganMurley/hitagi.js/wiki/Entity) or ticking time forward, corresponding methods on the [Systems](https://github.com/RoganMurley/hitagi.js/wiki/System) are called. The **World** also exposes methods to export its [Entites](https://github.com/RoganMurley/hitagi.js/wiki/Entity) as [Rooms](https://github.com/RoganMurley/hitagi.js/wiki/Rooms).

## Usage
```
    var world = new hitagi.World();
    world.register(new hitagi.systems.VelocitySystem());

    var entity = new hitagi.Entity()
        .attach(new hitagi.components.Position({
            x: 0,
            y: 0
        }))
        .attach(new hitagi.components.Velocity({
            xspeed: 0,
            yspeed: 0
        }));
    world.add(entity);

    requestAnimationFrame(animate);
    function animate() {
        world.tick(1000);
        requestAnimationFrame(animate);
    }
```

## Methods
**add**:
Add an Entity to the World. All registered Systems build the Entity and track it if they choose to.

**remove**:
Remove an Entity from the World. All registered Systems destroy the Entity and stop tracking it if they are.

**register**:
Register a System to the World. This builds and tracks all Entities, so should happen before Entities are added to the World if possible for performance reasons.

**deregister**:
Deregister a System from the World. This should be done sparingly as it causes all Entities in the World to be rebuilt.

**rebuild**:
Destroy and untrack an Entity from all registered Systems, then build and track it again. This is used when an Entity goes under a large enough change that it needs to undergo some 'initialisation' again. Setting the 'just' parameter to a Component ID causes only build/destroy methods specific to that Component.

**clear**:
Remove all Entities from the World.

**save**:
Export all Entities in the World to a Room.

**load**:
Load a Room into the World. Does not clear the World, so Entities are appended to existing ones.
