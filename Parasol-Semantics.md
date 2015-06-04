# Program Structure

A Parasol program describes a computation in an abstract machine.
The Parasol runtime is responsible for carrying out the actual computation described by the program source in any manner that conforms to the semantics of the abstract machine.

When a Parasol program starts, the runtime creates a container called an _arena_.
All objects of the running program will exist in that arena.
One distinguished object is also created in that arena at start time, the _main thread_.

An object is a region of storage within the arena.
The storage region is not necessarily contiguous or contained within a single process or machine.

It is routine to think of an object having a type.
This is not exactly the case.
It is the expression used to manipulate an object that has a type.
This fine distinction comes into play when an expression involves indirect references (pointers).

The main thread allocates memory for all of the static objects.
It then executes the statements of each file in the program.
There is no ordering specified among the files, except that the statements of the main file are performed last.
The main thread then calls.