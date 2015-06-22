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
