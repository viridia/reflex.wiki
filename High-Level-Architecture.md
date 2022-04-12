Reflex includes a number of different modules and subsystems, as shown in the following illustration:

![reflex-arch](https://user-images.githubusercontent.com/1166135/162852026-e155d58b-63af-49f0-a6ca-178818524a17.png)

The arrows in this diagram depict dependencies between subsystems. Note that it is possible to use some parts of the library without others. For example, the **Observables** module only depends on the **Tracking Context** and **Type Descriptors** modules, and can be used indepdently from any of the other modules.

The next section will provide a brief description of each subsystem, starting from the lowest-level components and working upwards.

## Tracking Contexts

The `TrackingContext` class implements the classic observer pattern. It tracks a set of observable objects, and calls a reaction function whenever any of the observables reports a change.

## Type Descriptors

## Detailed Description

* Observables
* Tracking Contexts
* Type Descriptors

* Reflection
* Compiled Formulas
* Type operations

* Recording Contexts
* Hooks

* Observable Trees

## Reflex UI

## Reflex React
