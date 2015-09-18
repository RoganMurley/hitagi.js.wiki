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
