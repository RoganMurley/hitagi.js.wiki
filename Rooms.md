A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object provides methods for saving Rooms and loading them into the World.

# Rooms

## Usage
```
var world = new hitagi.World();
var rooms = new hitagi.Rooms(world);

var entities = [new hitagi.Entity(), new hitai.Entity(), new hitagi.Entity()];
var savedRoom = rooms.saveRoom(entities);
rooms.loadRoom(savedRoom);
```

## Constructor
```
parameters:
    world: World instance
```

## Methods

**saveRoom**
Saves an array of Entities as a Room. Rooms do not preserve Entity UIDs.
```
parameters:
    entities - Array of Entities to save to Room.
return: Room object
```

**loadRoom**
Clears the World then loads a Room into it. Room Entities are assigned new UIDs.
```
parameters:
    room - Room to load.
```
