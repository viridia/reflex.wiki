## Signals

A "signal" is the simplest unit of reactivity, it corresponds to a single mutable variable that has a read and write method:

```ts
// Create a signal and initialize it to some value, in this case 0.
const [getValue, setValue] = createSignal(0);

// Print the current value of the signal.
console.log(getValue());

// Set the value of the signal.
setValue(1);
```

Setting a signal's value will notify any subscribers that have subscribed to that signal. To understand how subscribers work, we need to introduce the concept of tracking scopes.

## Effects

To show how reactivity works, let's create an "effect" - a calculation that is run whenever a signal changes:

```ts
const [getValue, setValue] = createSignal(0);

// This will print "The value of the signal is 0"
createEffect(() => {
  console.log('The value of the signal is:', getValue());
});

// This will print "The value of the signal is 1"
setValue(1);

// This will print "The value of the signal is 2"
setValue(2);

// Prints nothing, since the value did not change.
setValue(2);
```

The function that is passed to createEffect is immediately run, and then re-run each time the signal changes. Because the getter function `getValue()` was called within the body of the effect function, the signal is automatically added to the tracking scope for the effect.

## Tracking Scopes

In its simplest form, a tracking scope is a collection of signals, and an action function that gets called whenever any of those signals report a change. There are two TypeScript types that define tracking scopes: `ITrackingScope` is the general interface, and `TrackingScope` is a concrete implementation of that interface.

Whenever a signal is read (meaning that its getter function is called), the current tracking scope will add the signal to its list of subscribers. When the signal is written, all of the current subscribers are notified. Afterwards, the subscriber lists are cleared - in other words, the subscriptions are "notify once" and must be re-subscribed each time. In most cases, the action function associated with the tracking scope will re-run the same calculation that originally caused the signals to be subscribed, so running that calculation again will cause those same signals to be re-subscribed.

## Using Scopes and Roots

Although the basic concepts of signals comes from the [Solid](https://www.solidjs.com/) framework, they way that they tend to be used in Reflex is very different. In a web frontend, there is typically a single "root" tracking scope which corresponds to the root of the HTML DOM, with sub-scopes that correspond to the components that make up the web page. Those components will be re-rendered when the signals that are tracked by those scopes report changes.

In Reflex, however, tracking scopes are used for simulation, not rendering. For rendering, there is already a root object which is the 3D scene graph, and that is typically managed by a 3D rendering framework such as three.js or Babylon.js.

The goal of simulation is to make changes to the scene graph in response to signals. One obvious method of organization is to create a root tracking scope for each Actor, that is, each dynamic animated object. Within that scope, we can create a number of reactive objects that control parameters for that actor.