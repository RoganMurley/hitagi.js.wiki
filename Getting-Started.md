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