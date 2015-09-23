Welcome to the Hitagi documentation! Navigate using the sidebar.


The Hitagi object which exposes the framework is structured as follows:
```
{
    Entity,
    World,
    Rooms,
    utils,
    components: {
        Collision,
        Position,
        Velocity,
        graphics: {
            Circle,
            Eclipse,
            Graphic,
            Line,
            Polygon,
            Rectangle,
            StaticSprite,
            Sprite,
            Text
        }
    },
    systems: {
        CollisionSystem,
        ControlsSystem,
        PixiRenderSystem,
        SoundSystem,
        VelocitySystem
    }
}
```
