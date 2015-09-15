A **Component** represent some aspect of an [Entity's](https://github.com/RoganMurley/hitagi.js/wiki/Entity) state, following the principle of ['composition over inheritance'](https://en.wikipedia.org/wiki/Composition_over_inheritance). They are typically [Plain Old JavaScript Objects](https://en.wikipedia.org/wiki/Plain_Old_Java_Object), occasionally having getters and setters to implement things like proxies and read-only properties.

## Usage
#TODO

## Required properties

**$id**:
Unique identifier used by Entities and Systems to identify Components.

'''
string
'''

## Optional properties

**$deps**:
Dependencies required when attached to an Entity. For example, a Velocity component requires a Position component to make any sense.

'''
[string]
'''

## Making components

Object literals are great for prototyping Components:
```
var positionComponent = {
    $id: 'position',
    x: 0,
    y: 0
};
```

Constructor functions provide a more robust and reusable solution:
```
var PositionComponent = function (params) {
    this.$id = 'position';
    this.x = params.x;
    this.y = params.y;
};
```