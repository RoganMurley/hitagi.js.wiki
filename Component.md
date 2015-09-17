A **Component** represents some aspect of an [Entity's](https://github.com/RoganMurley/hitagi.js/wiki/Entity) state, following the principle of ['composition over inheritance'](https://en.wikipedia.org/wiki/Composition_over_inheritance). It is typically a [Plain Old JavaScript Object](https://en.wikipedia.org/wiki/Plain_Old_Java_Object), occasionally having some getters and setters to implement things like proxies to third-party libraries and read-only properties.

## Usage

Object literals are great for prototyping:
```javascript
var positionComponent = {
    $id: 'position',
    x: 0,
    y: 0
};
```

Constructor functions provide a more robust and reusable solution:
```javascript
var PositionComponent = function (params) {
    this.$id = 'position';
    this.x = params.x;
    this.y = params.y;
};
```

Example usage:
```javascript
var ScoreComponent = function () {
    this.$id = 'score';
    this.value = 0;
};

var world = new hitagi.World();
var entity = new hitagi.Entity
    .attach(new ScoreComponent());
world.add(entity);
```

## Required properties

**$id**:
Unique identifier used by Entities and Systems to identify Components.

```
string
```

## Optional properties

**$deps**:
Dependencies required when attached to an Entity. For example, a Velocity component requires a Position component to make any sense.

```
[string]
```
