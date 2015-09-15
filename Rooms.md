A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object provides methods for saving Rooms and loading them into the World.

# Rooms

## Usage
```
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
    entities - Array of Entities to save to Room.
return: Room object
```

**loadRoom**:
Clears the World then loads a Room into it. Room Entities are assigned new UIDs.
```
parameters:
    room - Room to load.
```
