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

The `Observable` class is the base class for all observable values - that is, 

## Recording Context
## Hooks
## Formula Parser
## Compiled Formulas
## Reflection
## Observable Trees


# Other packages
## Reflex UI

## Reflex React
