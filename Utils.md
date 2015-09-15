Hitagi makes use of some utility functions. These are exposed on the utils object.

## Usage
```
var dt = 60/1000;
var rawSpeed = 100;
var speed = utils.delta(rawSpeed, dt);
```

```
var pointA = {x: 0};
var pointB = {};
utils.proxy(pointA, 'x', pointB, 'x');

pointB.x === pointA.x
pointA.x = 100;
pointB.x === pointA.x
pointB.x = -99;
pointB.x === pointA.x
```

```
var pointA = {x: 0};
var pointB = {};
utils.readOnlyProxy(pointA, 'x', pointB, 'x');

pointB.x === pointA.x
pointA.x = 100;
pointB.x === pointA.x
pointB.x = -99; // Error!
```

```
var point = {x: 0};
utils.look(point, 'x', function (newValue) {console.log('point.x changed to ' + newValue);});
```
## Functions
* **delta** - Adjusts a value to account for the delta time in milliseconds. A delta time of 1000 does not change the value, 500 halfs it 2000 doubles it e.t.c.
* **proxy** - An implementation of ES6 proxies. This is useful for propagating changes from Components to third-party libraries.
* **readOnlyProxy** - An implementation of ES6 proxies, however it is read-only so only works one way.
* **look** - An implementation of a watch. Watches an object's given property, calling a callback function with the provided parameters when it changes. 