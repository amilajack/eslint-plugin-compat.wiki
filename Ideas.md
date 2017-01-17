Here's an example of a situations that cannot be linted properly at the moment:

**Type Analysis**
```js
// Assume we're targeting Safari 8, which doesn't support the `fetch()` API
const foo = window
foo.fetch('bar') // This can't be caught 😢
```

A solution to this is to leverage a type system like flowtype or typescript and check if `foo` is a reference to the global `window` object.

**Event Listeners/Callbacks**
```js
let batteryIsCharging = false;

navigator.getBattery().then(function(battery) {
  batteryIsCharging = battery.charging;

  // Simple API checks won't do a good job of checking this
  // We need to know the types to validate this
  battery.addEventListener('chargingchange', function() {
    batteryIsCharging = battery.charging;
  });
});
```

This can be solved by parsing the `WebIDL` and converting it to an AST that can be used.