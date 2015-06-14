[Scopes and Definitions](https://github.com/bobjervis/parasol/wiki/Scopes-and-Definitions)

# Program Structure

A Parasol program describes a computation in an abstract machine.
The Parasol runtime is responsible for carrying out the actual computation described by the program source in any manner that conforms to the semantics of the abstract machine.
Some details of the behavior of a Parasol program are not fixed and depend on the specific behavior of the runtime.

An _implementor_ that creates a Parasol runtime will have to document a number of specific details of how that runtime handles various details of the abstract machine.
It is not possible to define all behavior of a Parasol program without reference to aspects of the hardware and operating systems on which it runs.
In the documentation, the description _implementation defined_ specifies important information about Parasol that will be needed by people writing Parasol programs for that runtime. 

## Starting Parasol Programs

How a Parasol program is started depends heavily on the operating system running the program.
The following pieces of information must be included when starting a Parasol program:

* A _main file_ of Parasol source code.
* A set of zero or more string _command-line arguments_.
* A set of additional Parasol source files that define any symbols imported by the main file.

How these pieces of information are specified is implementation defined.

## Storage

When a Parasol program starts, the runtime creates a container called an _arena_.
All objects of the running program will exist in that arena.
One distinguished object is also created in that arena at start time, the _main thread_.

An object is a region of storage within the arena.
The storage region is not necessarily contiguous or contained within a single process or machine.

It is routine to think of an object having a type.
This is not exactly the case.
It is the expression used to manipulate an object that has a type.
This fine distinction comes into play when an expression involves indirect references (pointers).

The set of static objects created in the program is derived from a designated _main file_, identified when the program is run.
The root objects are present in all Parasol programs.

## Root Objects

The following set of functions and classes are defined in all Parasol source files. 
Any of the root objects' names may be redefined in any source file and in any nested scope.

The set of root objects supplied by a particular runtime beyond those defined here is _implementation defined_.

The classes included in the root objects are:

* address
* boolean
* byte
* char
* double
* float
* int
* long
* map<class K, class V>
* pointer<class T>
* ref<class T>
* string
* unsigned
* var
* vector<class E>
* vector<class E, class I>
* void

The functions included in the root objects are:

* allocz
* assert
* free
* memcpy
* memset
* print
* printf

## Execution Sequence

The main thread then executes the following steps:

1. Allocate memory for all of the static objects.
1. Perform the statements of each file in the program (other than the main file). There is no ordering specified among the files, except that the statements of the main file are performed last. The statements of the file are performed in lexical order within each file.
1. Perform the statements of the main file.
1. If the main file contains a function named **main** that takes a single array-of-string argument and returns an int value, call it. The parameters passed in the array do not include the name of the program being invoked.
1. Perform the destructors for all static objects.
1. Free the memory of static objects.

In general, file statements should not rely on initialization code having run in another file.

