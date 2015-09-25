Welcome to the Hitagi documentation! Navigate using the sidebar.


The Hitagi object which exposes the framework is structured as follows:
```
{
    Entity,
    World,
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
    prefabs: {
        Base,
        Body,
        Static,
        StaticBody
    }
    systems: {
        CollisionSystem,
        ControlsSystem,
        PixiRenderSystem,
        RoomSystem,
        SoundSystem,
        VelocitySystem
    }
}
```
