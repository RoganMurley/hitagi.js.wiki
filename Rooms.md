A Room is a saved collection of Entities ready to be loaded into the World. A 'Rooms' object takes a World parameter in its constructor function, and then exposes methods for saving Rooms and loading them into the World.

## Methods
* **saveRoom** - Saves an array of Entities as a Room. Rooms do not preserve Entity UIDs.
* **loadRoom** - Loads a Room into the World, clearing it first. Room Entities are assigned new UIDs.