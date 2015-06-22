# Overview

Parasol incorporates collections as first-class objects. 
For languages like C or Java, collections are primarily manipulated one element at a time or through libraries of similarly written code.

In Parasol, one of the primary means for expressing parallelism in a program is through the use of _shape_.
Formally, a shape is a mapping from an N-tuple of keys (K0, K1, ..., Kn) to a value space (V).
A shape is implemented by a template class, parameterized by the key and value types.
A shape class is responsible describing how the key space is arranged in memory so that the compiler can make intelligent decisions about generating code that manipulates objects with that shape.

Currently, the only shapes defined are vectors and maps.
A vector is a contiguous array of key values from 0 to _N_.
A map is a sparse array of any sort of key value (as long as the key type implements some kind of comparator and a hash method).
So far, these classes have minimal implementations and are not related in any way. 
Whatever special recognition they receive is entirely hard-coded into the compiler.

The current phase of the Parasol project finally entails getting real about how to build out shapes.

# Shape Conformance

One of the key design issues with arrays going back to the days of Pascal and beyond is the question of how well libraries can be built to handle various sizes and shapes of array.
Pascal made the wrong choice by insisting that for arrays to be conformant (for Pascal meant that they could be passed as parameters to a function) they had to have not only the same element type, but the same size as well.
C had such a weak notion of array as an entity that it was easy to write a conformant library.
The only real problem is that the array wasn't self-describing so the programmer had to communicate the array size explicitly as a different parameter.
And C still had the problem that for multi-dimensional arrays, you only got a free pass on the first one.

Earlier languages such as Algol had gone to great lengths to record array dimension information at runtime to allow libraries to process arrays of arbitrary dimension and size.
Of course, the array indexing code was not that fast because the runtime information had to be consulted at runtime.
Such is the trade-off involved in dynamic array element calculation.