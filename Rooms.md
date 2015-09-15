A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object provides methods for saving Rooms and loading them into the World.

# Rooms

## Usage
```
var rooms = new hitagi.Rooms(world);

var savedRoom = rooms.saveRoom(entities);
rooms.loadRoom(savedRoom);
```

## Methods

**saveRoom**
Saves an array of Entities as a Room. Rooms do not preserve Entity UIDs.
```
parameters:
    entities - Array of Entities to save
return: Room object
```

**loadRoom**
Loads a Room into the World, clearing it first. Room Entities are assigned new UIDs.
