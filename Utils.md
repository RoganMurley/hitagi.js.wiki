Hitagi makes use of some utility functions. These are exposed as methods on the Utils object.

## Methods
* **delta** - Adjusts a value to account for the delta time in milliseconds. A delta time of 1000 does not change the value, 500 halfs it 2000 doubles it e.t.c.
* **proxy** - An implementation of ES6 proxies. This is useful for propagating changes from Components to third-party libraries.
* **readOnlyProxy** - An implementation of ES6 proxies, however it is read-only so only works one way.
* **look** - An implementation of a watch. Watches an object's given property, calling a callback function with the provided parameters when it changes. 