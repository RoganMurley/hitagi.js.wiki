An Entity represents the state of something in the game. It could represent something tangible, like a player, enemy or obstacle, or something intangible like a score or timer. They are made of 'building blocks' called Components.

## Usage
```
var world = new hitagi.World();
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
    }))
    .attach(new hitagi.components.graphics.Graphic()
    .attach(new hitagi.components.graphics.Rectangle({
        width: 32,
        height: 32,
        color: 0xffffff
    })));
world.add(entity);
```

## Constructor
```
parameters:
    none
```

## Properties

**c**:
Entities store their components for easy access as the property 'c', an object mapping component IDs to components. This property is sealed, so make sure to attach or remove components using the appropriate methods.

**uid**:
Entities automatically generate their own unique identifier (UID). These UIDs are used by the World and Systems to identify the Entity. They are NOT preserved on World load/save, instead a new ID is given to an Entity when it's loaded. 

**world**:
Entities store a reference to the World they've been added to.

## Methods

**attach**:
Attaches a Component to the Entity, throws an error if it's dependencies are not satisfied.
```
parameters:
    component - Component to be attached to Entity.
return: Entity, for chaining
```

**detach**:
Detaches a Component from an Entity. Throws an error if the Entity's components no longer satisfy their dependencies.
```
parameters:
    componentID - ID of component to be detached from Entity.
return: nothing
```

**has**:
Checks if an Entity has the given Component attached.
```
parameters:
    componentID - Component to check for.
return: Boolean
```
