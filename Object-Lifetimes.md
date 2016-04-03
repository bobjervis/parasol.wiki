# Introduction

Every object has a lifetime.
In the abstract machine used to define the semantics of Parasol, an object is created in the course of a computation and will disappear at some point in time after.

In the abstract machine, there is a specific sequence by which an object appears, is initialized, then is used and finally disposed of.
In many contexts, the determination of when and how an object comes into existence and when and how it is disposed of can be made.
In other contexts, the programmer must make that determination and explicitly decide when these events take place.

Note that in languages like Java, object disposal is fully automated and the programmer never needs to write code to control that process.
Parasol is, in this respect, much more like C++ where the programmer has much greater control over how objects are created and destroyed.


# Constructors

# Destructors
