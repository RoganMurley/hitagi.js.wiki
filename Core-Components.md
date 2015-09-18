# Position
Describes a position in 2D Cartesian space.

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
x co-ordinate
```
number
```

**y**:
y co-ordinate
```
number
```