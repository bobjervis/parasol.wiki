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

The way to understand templates is to realize that for each distinct parameter value combination in a template reference, a distinct runtime class is generated, substituting the parameter values in the definition to arrive at the final class implementation.
Each unique combination of parameter values that appears in a Parasol arena, that combination names a _template class instance_.
A template class instance is a class like any other in the Parasol runtime and may contain static or non-static members and methods.

## Overloaded Template Classes

Like functions and methods, template classes can be overloaded.
You can declare any number of distinct template classes with the same name in the same scope as long as each declared template class has a distinct number or type of parameters.

Note: the current Parasol compiler only supports class parameters, so the number of class parameters is the only practical way to overload current template classes.
Future work on Parasol will relax this limitation to allow any type in the declaration of a template class parameter.

## Contingent Methods

For normal class declarations, all embedded methods and declarations must be syntactically valid.
All symbolic references must be to properly defined objects.
All type constraints must be satisfied.

In template classes, references inside class methods must be syntactically valid, but may contain references to undefined identifiers, and may contain expressions with unsatisfied type constraints.
If the method is not referenced, for a particular template class instance, then that method can contain such errors without being flagged.

An example of this is the `sort` method for vectors.
Clearly, having a sort method is useful for vectors of numeric values, for example.
But for element classes that are not ordered, such as a flags type, it makes no sense to allow a sort.
The body of the sort method calls a `compare` method on the elements of the vector. 
Vectors that do not call sort can be declared with an element type that does not contain a `compare` method.

### Contingent Methods on 'Built-in' Parasol Template Classes

The Parasol compiler does expect certain methods to be defined in a particular way for a variety of classes.
For example, `string` class is expected to have a number of methods defined.
For that set of classes that are tightly integrated into the compiler, there may be a set of methods that must be defined in order for the compiler integrations to work correctly.
In particular, shape classes must define a set of `get`, `set` and several more to be called from compiled code as necessary.

Parasol has been designed with the idea that users will innovate by writing custom shape classes, there will come a time when it is necessary to define the manner in which specific methods must be implemented.
For now, though, the expectation is that the compiler will issue error messages to identify which methods are missing from shape classes.