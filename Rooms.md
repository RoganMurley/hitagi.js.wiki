A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object provides methods for saving Rooms and loading them into the World.

# Rooms

## Usage
```
var rooms = new hitagi.Rooms(world);

var savedRoom = rooms.saveRoom(arrayOfEntities);
rooms.loadRoom(savedRoom);
```

## Methods
* **saveRoom** - Saves an array of Entities as a Room. Rooms do not preserve Entity UIDs.
* **loadRoom** - Loads a Room into the World, clearing it first. Room Entities are assigned new UIDs.