# StaticSprite
Describes a sprite that does not animate.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.Position({
        x: 0,
        y: 0
    }))
    .attach(new hitagi.components.graphics.Graphic())
    .attach(new hitagi.components.graphics.StaticSprite({
        path: 'player.png'
    }));
```

## Constructor
```
parameters:
    params (object): {
        path (string): path to load sprite asset from,
        rotation (number) [default: 0]: sprite rotation in radians
    }
```

## Properties

**path**:
```
string
```

**rotation**:
```
number [default: 0]
```
