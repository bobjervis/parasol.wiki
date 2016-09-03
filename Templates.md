# Templates

Parasol supports template classes.
A _template_ is a parameterized class, typically used to implement collection classes as well as a variety of other extensible data structures.
An example declaration of a template ckass is:

    class Future<class T> { ... }

This class appears in the `thread` namespace and is used to manage asynchronous processes.
In this instance, a `Future` is an instance of an object that will be computed at some future time.
The parameter `T` represents the type of the object being encapsulated.
The methods on the class are designed to allow code to schedule the computation, record a value and signal its availability so that another thread can wait on it if desired.

Parasol collection classes include a map class:

    class map<class V, class K> { ... }

The `V` parameter is the type of the value and the `K` parameter is the type of the key.
In this case, the class implements a type-safe hash table.

## Contingent Methods