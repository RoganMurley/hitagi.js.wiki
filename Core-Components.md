# Position
Describes a position in 2D Cartesian space. Used by core systems VelocitySystem, CollisionSystem and PixiRenderSystem.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
     }));
```

## Constructor
```
parameters:
    params (object): {
        x (number): x co-ordinate
        y (number): y co-ordinate
    }
```

## Properties

**x**:
```
number
```

**y**:
```
number
```


# Velocity
Describes a change in position per tick, scaled according to delta time. Used by core system VelocitySystem.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
    }))
    .attach(new hitagi.components.Velocity({
        xspeed: 100,
        yspeed: 0
    }));
```

## Dependencies
Position

## Constructor
```
parameters:
    params (object): {
        xspeed (number): delta in x direction
        yspeed (number): delta in y direction
    }
```

## Properties

**xspeed**:
```
number
```

**yspeed**:
```
number
```

# Collision
Describes an AABB collision hitbox. Used by core system CollisionSystem.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
    }))
    .attach(new hitagi.components.Collision({
        width: 32,
        height: 32
    }));
```

## Dependencies
Position

## Constructor
```
parameters:
    params (object): {
        width (number, positive): hitbox width
        height (number, positive): hitbox height
        anchor (object): {
            x (number, between 0 and 1) [default: 0.5]: where to anchor hitbox horizontally,
            y (number, between 0 and 1) [default: 0.5]: where to anchor hitbox vertically
        }
    }
```

## Properties

**width**:
```
number, positive
```

**height**:
```
number, positive
```

**anchor**:
```
object: {
    x (number, between 0 and 1) [default: 0.5]
    y (number, between 0 and 1) [default: 0.5]
}
```

# Graphic
Describes things common to all graphics. To render an actual graphic, you need to attach a particular graphic Component as well. Used by the core system PixiRenderSystem.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Graphic({
        relative: false,
        anchor: {
            x: 0,
            y: 0
        }
     }))
    .attach(new hitagi.components.graphics.Rectangle({
        color: 0xffffff,
        width: 32,
        height: 32
    }));
```

```
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 16,
        y: 16
    }))
    .attach(new hitagi.components.Graphic())
    .attach(new hitagi.components.graphics.Rectangle({
        color: 0xffffff,
        width: 32,
        height: 32
    }));
```

## Dependencies
If relative is true, Position is a dependency.

## Constructor
```
parameters:
    params (object): {
        alpha (number, between 0 and 1) [default: 1]: alpha channel
        anchor (object): {
            x (number, between 0 and 1) [default: 0.5]: where to anchor graphic horizontally
            y (number, between 0 and 1) [default: 0.5]: where to anchor graphic vertically
        }
        relative (boolean) [default: true]: whether to use draw relative to Position component position
        scale (object): {
            x (number) [default: 1]: horizontal scale multiplier of graphic
            y (number) [default: 1]: vertical scale multiplier of graphic
        }
        tint (hex) [default: 0xffffff]: tint color of graphic
        translate (object): {
            x (number) [default: 0]: horizontal translation of graphic
            y (number) [default: 0]: vertical translation of graphic
        }
        visible (boolean) [default: true]: whether graphic is visible or not
        z (number) [default: 0]: z-index of graphic
}
```

## Properties

**alpha**:
```
number, between 0 and 1 [default: 1]
```

**anchor**:
```
object: {
    x (number, between 0 and 1) [default: 0.5]
    y (number, between 0 and 1) [default: 0.5]
}
```

**relative**:
```
boolean [default: true]
```

**scale**:
```
object: {
    x (number) [default: 1]
    y (number) [default: 1]
}
```

**tint**:
```
hex [default: 0xffffff]
```

**translate**:
```
object: {
    x (number) [default: 0]
    y (number) [default: 0]
}
```

**visible**:
```
boolean [default: true]
```

**z**:
```
number [default: 0]
```
