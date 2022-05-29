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

Setting a signal's value will notify any subscribers that have subscribed to that signal. To understand how subscribers work, let's create an "effect":

```ts
const [getValue, setValue] = createSignal(0);

// This will print "The value of the signal is: 0"
createEffect(() => {
  console.log('The value of the signal is:', getValue());
});

// This will print "The value of the signal is: 1"
setValue(1);

// This will print "The value of the signal is: 2"
setValue(2);

// Prints nothing, since the value did not change.
setValue(2);
```

The `createEffect()` function takes a function as its argument; that function is called immediately, and any dependencies used within that function are tracked. In this case, because the getter function `getValue()` was called within the body of the effect, the signal we created is automatically added to the tracking scope for the effect.

When the value of the signal changes, the signal reports a change to its subscriber, the effect, which causes the effect function to get re-executed. This also causes the tracking scope to get re-built: each time the effect is run, the list of subscribers is generated based on the signals accessed within the body of the effect function.

## Tracking Scopes

In its simplest form, a tracking scope is a collection of signals being tracked, and an action function that gets called whenever any of those signals report a change. In the example of the previous section, the call to `createEffect()` automatically created a tracking scope which subscribed to the signals used within the body of the effect.

It's possible to create a tracking scope manually via `new TrackingScope(actionFunction)`, but most of the time you'll work with functions like `createEffect` that create scopes implicitly.

Whenever a signal is read (meaning that its getter function is called), the current tracking scope will add the signal to its list of subscribers. When the signal is written, all of the current subscribers are notified. Afterwards, the subscriber lists are cleared - in other words, the subscriptions are "notify once" and must be re-subscribed each time. In most cases, the action function associated with the tracking scope will re-run the same calculation that originally caused the signals to be subscribed, so running that calculation again will cause those same signals to be re-subscribed.

## Using Scopes and Roots - Differences from Solid

Although the basic concepts of signals comes from the [Solid](https://www.solidjs.com/) framework, they way that they tend to be used in Reflex is very different. In a web frontend, there is typically a single "root" tracking scope which corresponds to the root of the HTML DOM, with sub-scopes that correspond to the components that make up the web page. Those components get re-rendered when their dependencies changes.

In Reflex, however, tracking scopes are used for simulation, not rendering. For rendering, there is already a root object which is the 3D scene graph, and that is typically managed by a 3D rendering framework such as three.js or Babylon.js. The task of the simulation is to modify the scene graph in response to signals.

How the tracking scopes are to be arranged is a design choice. One obvious approach is to create a root tracking scope for each "actor", that is, each dynamically animated object in the scene. Within that root scope, we can create a number of reactive objects such as effects that control parameters for that actor. However, we can also create scopes for other parts of the game engine, such as the user interface or the resource loading system.

Another difference is that in Solid, tracking scopes are almost always hidden - they are created implicitly by calls to `createEffect()` and `createRoot()`, and are hardly ever dealt with by application code. However, in the world of Reflex, with its heterogenous mix of multiple scopes, dealing with scopes explicitly is relatively common.