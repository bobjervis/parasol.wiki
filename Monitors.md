# Introduction

A monitor is a synchronization primitive (see the [Wikipedia article](https://en.wikipedia.org/wiki/Monitor_(synchronization))) first developed in the early 1970's that is quite versatile. 
Java synchronized blocks combined with the wait and notify methods provide essentially monitor semantics.
Parasol makes monitors a little more explicit than Java does, and adds some extra capabilities.

A Parasol monitor is a special form of class with three discrete capabilities:

* Thread exclusion. The **lock** statement ensures that a given block of code can only be executed by one thread at a time. This makes it relatively easy to ensure that modifications to shared data are carried out in a predictable and atomic manner.
* Semaphores. The **wait()** and **notify()** primitives allow threads to wait for resources to become available without wasting time repeatedly testing conditions.
* Protected members. A monitor can be declared with embedded members. These member objects can only be accessed from within a **lock** statement. This exceeds Java in that there is no way to formally associate any data objects with a specific synchronized block in Java. Many synchronization patterns involve locking one or more data objects under the protection of a specific lock. In Parasol, this is expressed by declaring the protected objects within the monitor that protects them.

# Monitor Declarations

A monitor declaration declares a specific object, not a class.
Future extensions to Parasol may include monitor classes, but for now you declare monitor member objects within another class to create multiple instances of a monitor.

The declaration of a monitor uses syntax similar to a class as follows:

    monitor myMonitor {
        int sampleMember;
    }

In this example, the object instance is named 'myMonitor'.
This monitor protects one **int** object named 'sampleMember'.
Only code appearing inside a lock statement that names 'myMonitor' can refer to any protected members.

You do not have to use protected members.
If you declare a monitor without any contents at all, you may still synchronize methods using **lock** statements.

The following declarations are equivalent:

    monitor mon {
    }

and

    monitor mon;

In the formal semantics of Parasol, an implementation must define the following methods for each monitor:

* void notify()
* void notifyAll()
* void wait()
* void wait(long timeout)
* void wait(long timeout, int nanos)

In the reference implementation, these methods are defined in a class named **parasol:thread.Monitor**.
This class is not public, but the compiler automatically declares an anonymous class for each named monitor object that extends this class to provide the methods required for monitors.

# Lock Statements

# Monitor Methods