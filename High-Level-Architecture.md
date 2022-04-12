Reflex includes a number of different modules and subsystems, as shown in the following illustration:

![reflex-arch](https://user-images.githubusercontent.com/1166135/162852026-e155d58b-63af-49f0-a6ca-178818524a17.png)

The arrows in this diagram depict dependencies between subsystems. Note that it is possible to use some parts of the library without others. For example, the **Observables** module only depends on the **Tracking Context** and **Type Descriptors** modules, and can be used indepdently from any of the other modules.

The next section will provide a brief description of each subsystem, starting from the lowest-level components and working upwards.

## Tracking Contexts

The `TrackingContext` class implements the classic observer pattern. It tracks ("observes") a set of observable objects, and calls a reaction function whenever any of those observables reports a change. When the tracking context is `disposed()`, all references to observables will be unsubscribed and released.

## Type Descriptors

The type descriptors subsystem provides a collection of data structures that hold information about various JavaScript types. This includes primitive types such as booleans, numbers and strings; as well as more complex types such as arrays, classes, unions and so on. In most cases, these type descriptors will be created statically using type constructor functions, as in the following example:

```ts
ExampleClass.descriptor = classType<ExampleClass>({
  name: 'ExampleClass',
  properties: {
    optionalProp: optionalField(stringType()),
    arrayProp: optionalField(arrayType(integerType())),
  },
});
```

Type Descriptors are used in multiple ways. One important use case is to automatically generate a user interface that can edit data for a given type. Another use case is to generate error messages when compiling formulas that reference data of a particular type.

In addition, the descriptors package includes a suite of functions for operating on type descriptors, including:

* serialization and deserialization of descriptors (`encode()` / `decode()`)
* serialization and deserialization of data that is described by the descriptors (`marshal()` / `unmarshal()`)
* type predicates (`assignable()`, `istype()`)
* cloning and creating (`clone()`, `create()`)
* type transforms (`transform()`)
* data validation (`validate()`)
* equality testing (`equalTypeDescriptors()`, `equalPropValues()`)
* string formatting of descriptors (`formatDescriptor()`)
* named type registration (`class TypeRegistry`)

## Observables

The `Observable` class is an abstract base class for all observable values. It maintains a list of observers (`TrackingContext`s) and triggers a reaction when the observed data changes. This reaction is batched and debounced, so that a swarm of small changes will trigger a single reaction instead of many small reactions.

The `Observable` class also contains a reference to a type descriptor, so it is always possible to determine, at runtime, the type of an observable.

Different subclasses of `Observable` produce values in different ways. `Variable` is the simplest type, which allows values to be stored directly. `Derivation` is an observable that computes a value based on other observables. More complex types of observables such as `CompiledFormula` and `ObservableTree` are described in later sections.

## Recording Context

One drawback of observables is the need to manually subscribe observers using `addObserver()`. However, this subscription can be done automatically by settings up a recording context - a `TrackingContext` which automatically remembers which observables have been accessed in the previous update cycle.

```ts
const result = withRecordingContext(trackingContext, () => action());
```

Any `Observables` that are accessed during the call to `action()` will be added to the tracking context.

(If you have ever used the MobX framework, this pattern will be familiar.)

## Hooks

Reflex provides a set of 'hook functions' that are very similar to the ones provided in React:

* `useState()`
* `useReducer()`
* `useEffect()`
* `useMemo()`
* `useCallback()`
* `useRef()`

These functions operate identically to their React counterparts, although they are a separate implementation that does not depend on React. These aren't the only hook functions Reflex provides, however, there are others:

* `useQuery()`
* `useQueries()`
* `useFlipFlop()`
* `useMonoid()`
* `useScheduledReaction()`

In addition, you can write your own hooks based on these.

All of these hooks are designed to be used in the context of observables and tracking contexts, triggering a reaction and recomputation whenever the state of a hook changes.

## Formula Parser

Reflex allows formulas to be defined in a number of ways: As JavaScript functions, as hierarchies of objects, and as data loaded from a resource. For the latter case, it is often useful to be able to embed formula expressions inside of other game resources. The formula parser can take a simple expression like `distance(player, opponent) < 10` and transpile that into a JavaScript function which can then be executed directly. The formula parser only supports a limited set of operations, and strictly limits access to variables and globals outside the scope of the formula - preventing possible security exploits and vulnerabilities.

## Compiled Formulas

A `CompiledFormula` is the next step up from formulas that have been parsed, and combines several of the subsystems that have already been discussed: it uses a combination of recording contexts, hooks, observables and parsed formulas to create an `Observable` that automatically recomputes its value whenever any of its dependencies change.

## Reflection
## Observable Trees


# Other packages
## Reflex UI

## Reflex React
