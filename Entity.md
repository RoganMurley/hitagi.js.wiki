An Entity represents the state of something in the game. It could represent something tangible, like a player, enemy or obstacle, or something intangible like a score or timer. They are made of 'building blocks' called Components.

## Properties
* c
* uid - Entities automatically generate their own unique identifier (UID). These UIDs are used by the World and Systems to identify the Entity. They are NOT preserved on World load/save, instead a new ID is given to an Entity when it's loaded. 
* world

## Methods
* attach
* detach
* has