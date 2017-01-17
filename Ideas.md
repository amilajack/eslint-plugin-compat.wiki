Here's an example of a situations that cannot be linted properly at the moment:

```js
// Assume we're targeting Safari 8, which doesn't support the `fetch()` API
const foo = window
foo.fetch('bar') // This can't be caught 😢
```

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