# Intro
Hitagi is easy to get started with, but requires some boilerplate as it's a framework rather than an engine. This page will walk you through getting a basic Hitagi game working.

# An (Almost) Blank Slate
For historical reasons JavaScript code should be put in something called [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode). This stops a lot of common errors from failing silently and avoids countless other headaches. See below for an example of some code in strict mode:

```
(function () {
    "use strict";

    // OUR CODE HERE
} ());
```

# Creating the World
A [World](https://github.com/RoganMurley/hitagi.js/wiki/World) wires parts of our game together.

```
(function () {
    "use strict";

    var world = new hitagi.World();
} ());
```

# Registering Systems
[Systems](https://github.com/RoganMurley/hitagi.js/wiki/System) describe our game's behaviour. For now we just want to draw something on the screen, so we'll need a render system.

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);
} ());
```

# Adding Entities
[Entities](https://github.com/RoganMurley/hitagi.js/wiki/Entity) describe our game's state, with each one representing the state of some particular thing. Following programming tradition we'll add a piece of text saying 'Hello, World!' to the game as an Entity.

Entities are made of 'building blocks' called [Components](https://github.com/RoganMurley/hitagi.js/wiki/Component). An Entity with no Components attached doesn't really represent much of anything. We attach a Position component to give the entity a position on the page, a Graphic component to make it renderable by our render system and a Text component to describe, you guessed it, our 'Hello, World!' text!

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);

    world.add(
        new hitagi.Entity()
            .attach(new hitagi.components.Position({
                x: 300,
                y: 200
            }))
            .attach(new hitagi.components.graphics.Graphic())
            .attach(new hitagi.components.graphics.Text({
                copy: 'Hello, World!',
                style: {
                    font: '32px monospace',
                    fill: 'white'
                }
            }))
    );
} ());
```

# Seeing the Canvas
Hitagi renders to a [canvas](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas) DOM element. In order to see what's being rendered we need that DOM element in our document! It's exposed as the `view` property of our render system, so we just append that to our document.

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);

    document.body.appendChild(renderSystem.view);

    world.add(
        new hitagi.Entity()
            .attach(new hitagi.components.Position({
                x: 300,
                y: 200
            }))
            .attach(new hitagi.components.graphics.Graphic())
            .attach(new hitagi.components.graphics.Text({
                copy: 'Hello, World!',
                style: {
                    font: '32px monospace',
                    fill: 'white'
                }
            }))
    );
} ());
```

# The Game Loop
A game isn't much fun unless it changes over time, which we do by calling the World's `tick` method. A simple way to do this is to call the browser's function `requestAnimationFrame` recursively.

We pass a delta time into the `tick` method which gets propagated to systems. For this simple example we'll use a fixed deltatime, but make sure to check out this [legendary post](http://gafferongames.com/game-physics/fix-your-timestep/) if you're doing anything more serious.

As well as ticking the world forward, we also need to render stuff. This isn't done automatically in the world tick as it's often desirable to have rendering not tied to your update loop.

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);

    document.body.appendChild(renderSystem.view);

    world.add(
        new hitagi.Entity()
            .attach(new hitagi.components.Position({
                x: 300,
                y: 200
            }))
            .attach(new hitagi.components.graphics.Graphic())
            .attach(new hitagi.components.graphics.Text({
                copy: 'Hello, World!',
                style: {
                    font: '32px monospace',
                    fill: 'white'
                }
            }))
    );

    requestAnimationFrame(animate);

    function animate() {
        // Update the world.
        world.tick(1000/60);

        // Render.
        renderSystem.render();

        // Next frame.
        requestAnimationFrame(animate);
    }
} ());
```

You should now be able to see our 'Hello, World!' text!

# Interaction
A game needs interaction, which Hitagi helps us with using the 'ControlsSystem'. We can register the system and then bind an action to a key or mouse press. For this example we bind pressing mouse1 to the action 'doStuff'.

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);

    document.body.appendChild(renderSystem.view);
  
    var controlsSystem = new hitagi.systems.ControlsSystem();
    world.register(controlsSystem);

    controlsSystem.bind('m1', 'doStuff');

    world.add(
        new hitagi.Entity()
            .attach(new hitagi.components.Position({
                x: 300,
                y: 200
            }))
            .attach(new hitagi.components.graphics.Graphic())
            .attach(new hitagi.components.graphics.Text({
                copy: 'Hello, World!',
                style: {
                    font: '32px monospace',
                    fill: 'white'
                }
            }))
    );

    requestAnimationFrame(animate);

    function animate() {
        // Update the world.
        world.tick(1000/60);

        // Render.
        renderSystem.render();

        // Next frame.
        requestAnimationFrame(animate);
    }
} ());
```

# Making our own Components
Let's change our 'Hello, World!' text to text showing the score. Although we have an entity representing text, semantically we don't know what that entity represents. To tell our systems that our text represents the score we need to add a component.

However, Hitagi has no component to represent score. So what do we do? We make our own! A barebones component is just a standard JavaScript object with a property `$id` that identifies it. We just create the component in an object literal and attach it to our entity.

```
(function () {
    "use strict";

    var world = new hitagi.World();

    var renderSystem = new hitagi.systems.PixiRenderSystem();
    world.register(renderSystem);

    document.body.appendChild(renderSystem.view);
  
    var controlsSystem = new hitagi.systems.ControlsSystem();
    world.register(controlsSystem);

    controlsSystem.bind('m1', 'doStuff');

    world.add(
        new hitagi.Entity()
            .attach(new hitagi.components.Position({
                x: 300,
                y: 200
            }))
            .attach(new hitagi.components.graphics.Graphic())
            .attach(new hitagi.components.graphics.Text({
                copy: 'Hello, World!',
                style: {
                    font: '32px monospace',
                    fill: 'white'
                }
            }))
            .attach({$id: 'score'})
    );

    requestAnimationFrame(animate);

    function animate() {
        // Update the world.
        world.tick(1000/60);

        // Render.
        renderSystem.render();

        // Next frame.
        requestAnimationFrame(animate);
    }
} ());
```