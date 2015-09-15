Systems describe how the game state responds to changes in the World. They can also be told to track certain Components, allowing them to keep references to all Entities with those Components at any time.

There is no minimum set of properties or methods a System must have. Instead, it can implement any combination of those below.

Systems can implement a **tickStart** method. This is called at the start of every World tick, passing the delta time as a parameter.

Systems can implement a **tickEnd** method. This is called at the end of every World tick, passing the delta time as a parameter.

Systems can implement an **update** property. This is an object mapping Component IDs to update functions. The update functions are called passing an Entity and a delta time every world tick for each Entity with that Component ID.

Systems can implement a **build** property. This is an object mapping Component IDs to build functions. The build functions are called passing an Entity when an Entity is added to the World.

Systems can implement a **destroy** property. This is an object mapping Component IDs to destroy functions. The destroy functions are called passing an Entity when an Entity is removed from the World.

Systems can implement a **$tracking** property. This is an object mapping Component IDs to a tracking type, which is a string of value 'many' or 'single'. This causes the System to keep a reference to every Entity with those Component IDs on a property called **$tracked**. The **$tracked** property is an object mapping Component IDs to Entities. If the tracking type is 'single' then the IDs map to a single entity, an throw an error whenever the World has more than one of these Components. If the tracking type is 'many' then the ID maps to an object mapping Entity UIDs to Entities.