Reflex includes a number of different building blocks, as shown in the following illustration:

![reflex-arch](https://user-images.githubusercontent.com/1166135/166412154-7a88a5f3-1f5f-4b1c-a179-d26171988c27.png)

It is possible to use some parts of the library without others. For example, the **Components** block only depends on the **TrackingScope** and **Type Descriptors** blocks, and can be used independently from any of the other blocks.

The next section will provide a brief description of each building block, starting from the lowest-level components and working upwards.

## Tracking Scopes

The `TrackingScope` type implements the classic observer pattern. It tracks ("observes") a set of observable objects (called "dependencies"), and calls a reaction function whenever any of those dependencies reports a change. When the tracking scope is `disposed()`, all references to dependencies will be unsubscribed and released.

Tracking scopes are also used to track allocation of resources and are used to store context information (more on this later).

Tracking scopes support 'batched' updates, so that a swarm of small changes will trigger a single reaction instead of many small reactions.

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

Type descriptors are used in multiple ways. One important use case is to automatically generate a user interface, such as a PropertyGrid widget, that can edit data for a given type. Another use case is to generate error messages when compiling formulas that reference data of a particular type.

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

Reflex provides a set of functions for working with reactive state. The core functions are inspired by the [Solid](https://www.solidjs.com/) framework, although there are some differences:

* `createSignal()` - creates mutable variable with a getter and a setter which tracks observers and reports changes.
* `createEffect()` - runs an effect function whenever its dependencies change.
* `createMemo()` - manages a reactive, memoized value and recomputes it when its dependencies change.
* `createRoot()` - creates an untracked scope with explicit disposal.
* `createQuery()` - for dealing with asynchronous requests in a reactive manner.
* `createWhen()` - runs an action function once when the given reactive condition returns true.
* `createMutex()` - a reactive variable that allows only one holder at a time.
* `createAtom()` - a low-level primitive that facilitates making more complex reactive structures.

(Until I get around to writing the detailed API docs for these functions, I recommend reading the Solid documentation.)

## Cells

"Cells" are object properties that are reactive: when you read the value of the property, it remembers this fact and adds the current tracking scope to a subscriber list; when you write the value, it notifies all of the subscribers of the change.

There are two types of cells: value cells (which can either be read or written) and formula cells (which can only be read - the value of the cell is computed via a function that can depend on other reactive sources).

Cells also contains a reference to a type descriptor, so it is always possible to determine, at runtime, the type of a cell.

## Reflection

The reflection subsystem takes an ordinary JavaScript class and makes its properties observable. Under the hood, it replaces the class properties with getter and setter methods that access a hidden `Observable`.

This means that tracking contexts can now subscribe to changes to those properties. Instead of calling `Observable.set()`, you simply assign to the property like you normally would. It also means that recording contexts can remember which properties were accessed during a reaction.

## Components

The `Component` class implements a reactive tree structure, where different parts of the tree can be updated independently based on reactive computations. It is similar in concept to the React virtual DOM (although in implementation it more closely resembles the DOM of Solid.js). The major difference is that the tree being built does not represent an HTML DOM, it is more general than that, and can be used to manage any kind of tree.

The main use case for `Component` is to manage hierarchical goal trees. However, `Component` by itself is abstract, and needs to be subclassed in order to do anything useful. Reflex doesn't provide an implementation of character goals, because those goals will be highly game-specific; but implementing goals on top of `Component` is relatively easy.

## Formula Parser

Reflex allows reactive formulas to be defined in a number of ways: As JavaScript functions, as hierarchies of objects, and as data loaded from a resource. For the latter case, it is often useful to be able to embed formula expressions inside of other game resources. The formula parser can take a simple expression like `distance(player, opponent) < 10` and transpile that into a JavaScript function which can then be executed directly. The formula parser only supports a limited set of operations, and strictly limits access to variables and globals outside the scope of the formula - preventing possible security exploits and vulnerabilities.

# Other Reflex packages

## Reflex React

`reflex-react` is a collection of React hooks that bridge between the world of observables and the world of React. For example, `useObservable()` is a hook which triggers a re-render of the React component whenever an `Observable` changes state.

## Reflex UI

`reflex-ui` is a set of user interface widgets used in creating property-sheet editors for reflected classes and objects.

Next: [[Using Signals and Scopes]]