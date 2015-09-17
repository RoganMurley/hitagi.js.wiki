Hitagi makes use of some utility functions. These are exposed on the utils object.

## Usage
```javascript
var dt = 60/1000;
var rawSpeed = 100;
var speed = utils.delta(rawSpeed, dt);
```

```javascript
var pointA = {x: 0};
var pointB = {};
utils.proxy(pointA, 'x', pointB, 'x');

pointB.x === pointA.x
pointA.x = 100;
pointB.x === pointA.x
pointB.x = -99;
pointB.x === pointA.x
```

```javascript
var pointA = {x: 0};
var pointB = {};
utils.readOnlyProxy(pointA, 'x', pointB, 'x');

pointB.x === pointA.x
pointA.x = 100;
pointB.x === pointA.x
pointB.x = -99; // Error!
```

```javascript
var point = {x: 0};
utils.look(
    point, 'x',
    function (newValue) {console.log('point.x changed to ' + newValue);}
);
```

## Functions
**delta**:
Adjusts a value to account for the delta time in milliseconds. A delta time of 1000 does not change the value, 500 halfs it 2000 doubles it e.t.c.

```
parameters:
    value: number
    dt: number
returns: number
```

**proxy**:
An implementation of ES6 proxies using getters and setters. Useful for propagating changes from Components to third-party libraries (PixiRenderSystem uses this extensively).

```
parameters:
    originalObject: object,
    originalProperty: string,
    targetObject: object,
    targetProperty: string
returns: nothing
```

**readOnlyProxy**:
Like a proxy, but read-only.

```
parameters:
    originalObject: object,
    originalProperty: string,
    targetObject: object,
    targetProperty: string
returns: nothing
```

**look**:
An implementation of a watch using getters and setters. Watches an object's given property, calling a callback function with the new value and any additional provided parameters when it changes. 

```
parameters:
    obj: object,
    prop: string,
    callback: function {
            params:
                changedValue: any,
                additionalCallbackParams: any
            return: nothing
        }
    additionalCallbackParams: any
returns: nothing
```