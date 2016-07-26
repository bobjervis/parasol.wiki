# Introduction

A monitor is a synchronization primitive (see the [Wikipedia article](https://en.wikipedia.org/wiki/Monitor_(synchronization))) first developed in the early 1970's that is quite versatile. 
Java synchronized blocks combined with the wait and notify methods provide essentially monitor semantics.
Parasol makes monitors a little more explicit than Java does, and adds some extra capabilities.

A Parasol monitor is a special form of class with three discrete capabilities:

* Thread exclusion. The **lock** statement ensures that a given block of code can only be executed by one thread at a time. This makes it relatively easy to ensure that modifications to shared data are carried out in a predictable and atomic manner.
* Semaphores. The **wait()** and **notify()** primitives allow threads to wait for resources to become available without wasting time repeatedly testing conditions.
* Protected members. A monitor can be declared with embedded members. These member objects can only be accessed from within a **lock** statement. This exceeds Java in that there is no way to formally associate any data objects with a specific synchronized block in Java. Many synchronization patterns involve locking one or more data objects under the protection of a specific lock. In Parasol, this is expressed by declaring the protected objects within the monitor that protects them.

# Monitor Declarations

# Lock Statements

# Monitor Methods