A **System** describes how the game state responds to changes in the [World](https://github.com/RoganMurley/hitagi.js/wiki/World). They can be told to track certain [Components](https://github.com/RoganMurley/hitagi.js/wiki/Component), allowing them to keep references to all [Entities](https://github.com/RoganMurley/hitagi.js/wiki/Entity) with those [Components](https://github.com/RoganMurley/hitagi.js/wiki/Component) at any time.

## Usage
TODO

## Optional properties
**update**
Systems can implement an **update** property. This is an object mapping Component IDs to update functions. The update functions are called passing an Entity and a delta time every world tick for each Entity with that Component ID.

**build**
Systems can implement a **build** property. This is an object mapping Component IDs to build functions. The build functions are called passing an Entity when an Entity is added to the World.

**destroy**
Systems can implement a **destroy** property. This is an object mapping Component IDs to destroy functions. The destroy functions are called passing an Entity when an Entity is removed from the World.

**$tracking**
Systems can implement a **$tracking** property. This is an object mapping Component IDs to a tracking type, which is a string of value 'many' or 'single'. This causes the System to keep a reference to every Entity with those Component IDs on a property called **$tracked**. The **$tracked** property is an object mapping Component IDs to Entities. If the tracking type is 'single' then the IDs map to a single entity, an throw an error whenever the World has more than one of these Components. If the tracking type is 'many' then the ID maps to an object mapping Entity UIDs to Entities.

**$tracked**

## Optional methods
**tickStart**
Called by the World at the start of every tick, before updates occur.
```
parameters:
    dt - Delta time (time since last tick).
return: nothing
```

**tickEnd**
Called by the World at the end of every tick, after updates occur.
```
parameters:
    dt - Delta time (time since last tick).
return: nothing
```

**deregister**
Called by the World when the system is deregistered. Used for cleanup.
Called by the World at the start of every tick, before updates occur.
```
parameters:
    none
return: nothing
```
