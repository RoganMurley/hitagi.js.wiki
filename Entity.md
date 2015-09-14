An Entity represents the state of something in the game. It could represent something tangible, like a player, enemy or obstacle, or something intangible like a score or timer. They are made of 'building blocks' called Components.

## Properties
* **c** - Entities store their components for easy access as the property 'c', an object mapping component IDs to components. You should not add/remove components from here yourself, instead using the add/remove methods, but you're free to edit individual components.
* **uid** - Entities automatically generate their own unique identifier (UID). These UIDs are used by the World and Systems to identify the Entity. They are NOT preserved on World load/save, instead a new ID is given to an Entity when it's loaded. 
* **world** - Entities store a reference to the World they've been added to.

## Methods
* **attach**
* **detach**
* **has**