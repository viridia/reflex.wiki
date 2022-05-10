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

## Using Scopes

Although the basic concepts of signals comes from the [Solid](https://www.solidjs.com/) framework, they way that they tend to be used in Reflex is very different. In a web frontend, there is typically a single "root" tracking scope which corresponds to the root of the HTML DOM, with sub-scopes that correspond to the components that make up the web page. Those components will be re-rendered when the signals that are tracked by those scopes report changes.

In Reflex, however, tracking scopes are used for simulation, not rendering. For rendering, there is already a root object which is the 3D scene graph, and that is typically managed by a 3D rendering framework such as three.js or Babylon.js.

The goal of simulation is to make changes to the scene graph in response to signals. One obvious method of organization is to create a root tracking scope for each Actor, that is, each dynamic animated object. Within that scope, we can create a number of reactive objects that control parameters for that actor.