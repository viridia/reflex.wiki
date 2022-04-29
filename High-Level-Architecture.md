Reflex includes a number of different building blocks, as shown in the following illustration:

![reflex-arch](https://user-images.githubusercontent.com/1166135/162852026-e155d58b-63af-49f0-a6ca-178818524a17.png)

The arrows in this diagram depict dependencies between blocks. Note that it is possible to use some parts of the library without others. For example, the **Observables** block only depends on the **Tracking Context** and **Type Descriptors** blocks, and can be used indepdently from any of the other blocks.

The next section will provide a brief description of each buulding block, starting from the lowest-level components and working upwards.

## Tracking Scopes

The `TrackingScope` type implements the classic observer pattern. It tracks ("observes") a set of observable objects (called "dependencies"), and calls a reaction function whenever any of those dependencies reports a change. When the tracking scope is `disposed()`, all references to dependencies will be unsubscribed and released.

Tracking scopes are also used to track allocation of resources and are used to store context information (more on this later).

## Type Descriptors

The type descriptors block provides a collection of data structures that hold runtime information about various JavaScript types. This includes primitive types such as booleans, numbers and strings; as well as more complex types such as arrays, classes, unions and so on. In most cases, these type descriptors will be created statically using type constructor functions, as in the following example:

```ts
ExampleClass.descriptor = classType<ExampleClass>({
  name: 'ExampleClass',
  properties: {
    optionalProp: optionalField(stringType()),
    arrayProp: optionalField(arrayType(integerType())),
  },
});
```

Type descriptors are used in multiple ways. One important use case is to automatically generate a user interface that can edit data for a given type. Another use case is to generate error messages when compiling formulas that reference data of a particular type.

In addition, the descriptors package includes a suite of functions for operating on type descriptors, including:

* serialization and deserialization of descriptors (`encode()` / `decode()`)
* serialization and deserialization of data that is described by the descriptors (`marshal()` / `unmarshal()`)
* type predicates (`assignable()`, `istype()`)
* cloning and creating data (`clone()`, `create()`)
* type transformations (`transform()`)
* data validation (`validate()`)
* equality testing (`equalTypeDescriptors()`, `equalPropValues()`)
* string formatting of descriptors and debugging output (`formatDescriptor()`)
* named type registration (`class TypeRegistry`)

## Signals and Effects

Reflex provides a set of functions for working with reactive state. The core functions are inspired by the Solid framework:

* `createSignal()` - creates an atom of mutable state with a getter and a setter.
* `createEffect()` - runs an effect function whenever it's dependencies change.
* `createMemo()` - manages a reactive, memoized value and recomputes it when its dependencies change.
* `createRoot()` - creates an untracked scope that can be disposed explicitly.
* `createQuery()` - for dealing with asynchronous requests in a reactive manner.

## Formulas

The `AbstractFormula` class is an abstract base class for formulas. It maintains a list of observers (`TrackingScope`s) and triggers a reaction when the observed data changes. This reaction is batched and debounced, so that a swarm of small changes will trigger a single reaction instead of many small reactions.

The `AbstractFormula` class also contains a reference to a type descriptor, so it is always possible to determine, at runtime, the type of an observable.

Different subclasses of `Observable` produce values in different ways. `Variable` is the simplest type, which allows values to be stored directly. `Derivation` is an observable that computes a value based on other observables. More complex types of observables such as `CompiledFormula` and `ObservableTree` are described in later sections.

## Recording Context

One drawback of observables is the need to manually subscribe observers using `addObserver()`. However, this subscription can be done automatically by settings up a *recording context* - a `TrackingContext` which automatically remembers which observables have been accessed in the previous update cycle.

Here's an example of performing an action within the scope of a recording context.
```ts
const result = withRecordingContext(trackingContext, () => action());
```

Any `Observables` that are accessed during the call to `action()` will be added to the tracking context.

(If you have ever used the MobX framework, this pattern will be familiar.)

## Hooks

Reflex provides a set of 'hook functions' that are very similar to the [ones provided in React](https://reactjs.org/docs/hooks-overview.html):

* `withState()`
* `withReducer()`
* `withEffect()`
* `withMemo()`
* `withCallback()`
* `withRef()`

These functions operate mostly identically to their React counterparts, although they are a separate implementation that does not depend on React. The main difference is that when state changes happen, these hooks don't trigger a re-render, but rather a recomputation of the current formula.

These aren't the only hook functions Reflex provides, however, there are others:

* `withQuery()`
* `withQueries()`
* `withFlipFlop()`
* `withMonoid()`
* `withReaction()`

In addition, you can write your own hooks based on these.

Reflex uses a naming convention that hooks begin with the word `with`, similar to the way React hooks begin with `use` and Solid hooks begin with `create`. It's possible to use both Reflex and React in the same app - after all, a game needs a UI layer - so being able to tell the two kinds of hooks apart is important!

All of these hooks are designed to be used in the context of observables and tracking contexts, triggering a reaction and recomputation whenever the state of a hook changes.

## Formula Parser

Reflex allows reactive formulas to be defined in a number of ways: As JavaScript functions, as hierarchies of objects, and as data loaded from a resource. For the latter case, it is often useful to be able to embed formula expressions inside of other game resources. The formula parser can take a simple expression like `distance(player, opponent) < 10` and transpile that into a JavaScript function which can then be executed directly. The formula parser only supports a limited set of operations, and strictly limits access to variables and globals outside the scope of the formula - preventing possible security exploits and vulnerabilities.

## Compiled Formulas

A `CompiledFormula` is the next step up from formulas that have been parsed, and combines several of the subsystems that have already been discussed: it uses a combination of recording contexts, hooks, observables and parsed formulas to create an `Observable` that automatically recomputes its value whenever any of its dependencies change.

## Reflection

The reflection subsystem takes an ordinary JavaScript class and makes its properties observable. Under the hood, it replaces the class properties with getter and setter methods that access a hidden `Observable`.

This means that tracking contexts can now subscribe to changes to those properties. Instead of calling `Observable.set()`, you simply assign to the property like you normally would. It also means that recording contexts can remember which properties were accessed during a reaction.

## Components

The `Component` class implements a reactive tree structure, where different parts of the tree can be updated independently based on reactive computations. It is similar in concept to the React virtual DOM (although in implementation it more closely resembles the DOM of Solid.js). The major difference is that the tree being built does not represent an HTML DOM - it's *any* kind of tree.

The main use case for `Component` is to manage hierarchical goal trees. However, `Component` by itself is abstract, and needs to be subclassed in order to do anything useful. Reflex doesn't provide an implementation of character goals, because those goals will be highly game-specific; but implementing goals on top of `Component` is relatively easy.

# Other Reflex packages

## Reflex React

`reflex-react` is a collection of React hooks that bridge between the world of observables and the world of React. For example, `useObservable()` is a hook which triggers a re-render of the React component whenever an `Observable` changes state.

## Reflex UI

`reflex-ui` is a set of user interface widgets used in creating property-sheet editors for reflected classes and objects.