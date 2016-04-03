# Introduction

Every object has a lifetime.
In the abstract machine used to define the semantics of Parasol, an object is created in the course of a computation and will disappear at some point in time after.

In the abstract machine, there is a specific sequence by which an object appears, is initialized, then is used and finally disposed of.
In many contexts, the determination of when and how an object comes into existence and when and how it is disposed of can be made.
In other contexts, the programmer must make that determination and explicitly decide when these events take place.

Note that in languages like Java, object disposal is fully automated and the programmer never needs to write code to control that process.
Parasol is, in this respect, much more like C++ where the programmer has much greater control over how objects are created and destroyed.

## Phases of an Object Lifetime

1. Allocation. Memory is allocated for the object, memory generally not used by any other object in the program. 
If you are writing your own memory allocator, the memory you use for a newly allocated object may come from the underlying operating system or it may come from a portion of other objects previously created.
Any declared members of the object's class must have memory allocated at the time when the object's memory is allocated.

1. Type labeling. Not all objects in a Parasol program have their allocated memory labeled, but some do. 
An object whose class is polymorphic must be labeled in order for polymorphic methods to behave correctly.
This type labeling must be done before any code that interacts with the allocated memory of the object executes, including constructors.
In addition, any declared members of the object's class must also be labeled as necessary.

1. Construction. If the object's class has a declared constructor, then one of the declared constructors must be used to complete initialization of the object.
If no constructor is declared, a default constructor will be defined for that class and that default constructor will be used to construct the object.
In addition, any declared members of the object's class must also be constructed using either a declared or implied default constructor.
Delcared members are constructed before the object itself, so any members can be used inside any constructor for the class.

1. Usage. The object can appear as an operand of an expression and be manipulated thereby.

1. Destruction. Before the memory of an object can be reclaimed, the object may run a destructor.
Any declared members of the object's class must also be destructed.
Destructors for members are run after the class' destructor.

1. De-allocation. Once the destructor has been called, the memory of the object can be reclaimed and returned to the underlying operating system or else re-used by a memory allocator to create a new object.

## Static object lifetimes

Static objects have their memory allocated before any code of the program is run.

Constructors for static objects are run in the order in which they are declared in a source file.
Constructors for static objects in different files are run in no particular order.

Destructors for static objects are run in the reverse-order in which the constructors were run.

# Constructors

# Destructors
