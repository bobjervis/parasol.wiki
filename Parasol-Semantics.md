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

The main thread then executes the following steps:

1. allocates memory for all of the static objects.
1. It then executes the statements of each file in the program.
There is no ordering specified among the files, except that the statements of the main file are performed last.
The main thread then calls.

The executable code that appears at the file level is performed in lexical order within each file.

The designated _main file_ of a Parasol application will have its top-level code performed last of all files.
Otherwise, the order of execution of top-level code in supporting files is unspecified.
In general, top-level code should not rely on initialization code having run in another file.

If the main file contains a function named **main** that takes a single array-of-string argument and returns an int value, that function is called after all top-level code has been executed.
The parameters do not include the name of the program being invoked.
