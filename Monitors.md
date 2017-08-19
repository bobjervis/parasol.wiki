**This section describes the monitor feature that is currently implemented.
Experince using this feature has shown that it requires significant revision.
As a result, any code written using this specification will require changes.**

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

## Common Methods

In the formal semantics of Parasol, an implementation must define the following methods for each monitor:

* void notify()
* void notifyAll()
* void wait()
* void wait(long timeout)
* void wait(long timeout, int nanos)

In the reference implementation, these methods are defined in a class named **parasol:thread.Monitor**.
This class is not public, but the compiler automatically declares an anonymous class for each named monitor object that extends this class to provide the methods required for monitors.

# Lock Statements

Lock statements in Parasol are very similar to **synchronized** statements in Java.
Both limit one thread at a time to enter the body of the statement.
However, where Java allows you to name any Java object in the **synchronized** expression, Parasol requires that you name a **monitor** object there instead.

Since locks are never common relative to objects (at least in any reasonable program), Java does not allocate storage for lock references in each object.
Instead it uses some variation of a lookup to find the associated lock, if any, for an object and creates one as needed.
Thus, Java trades time for space.

Parasol, by forcing you to create and name the monitors you are going to use, avoids this trade-off at runtime.
This should not be an excessive burden.
It also avoids possible confusion since you cannot accidentally lock a random wrong object.

Parasol, like Java, guarantees that no matter how a thread leaves a locked block, the lock will be released.
So, returning, breaking or continuing from inside a lock statement will all release locks as needed.
Similarly, if an exception is thrown from inside a lock statement and caught outside, the lock will be released.

## Anonymous Locks

_**This feature is not yet implemented. Using an anonymous lock will trigger an assertion failure in the compiler.**_

You may write a lock statement that does not name a monitor. For example, the following statement is valid:

`lock {
    logFile.write("Some text");
}`

In this case, the call to logFile.write will occur atomically with respect to other threads in the same process. In effect, a hidden monitor is used that is unique to this statement. 
If more than one anonymous lock statement occurs in a program, each lock is independent of all others. 
If you wish to coordinate multiple patches of code you must use a named monitor to do so.

You may not call monitor methods inside an anonymous lock statement.

# Monitor Methods

You may declare methods inside a monitor.
Unlike monitor member objects, monitor methods may be declared with public or private visibility (or left anonymous).
Unlike monitor member objects, public or namespace-private methods may be called from either within a lock statement or outside any lock statement.

Monitor methods called from outside a lock statement will automatically lock the monitor.
All monitor methods behave as if their outermost block had a lock statement as in:

    monitor a {
        public int foo() {
        }
    }

is equivalent to

    monitor a {
        public int foo() lock(*this) {
        }
    }

## Use of **this** and **super**

You may use both **this** and **super** inside a monitor method exactly as if the method were defined in a class.

The **this** keyword refers to the instance of the monitor enclosing the method itself.
It has **ref<>** type, so since lock statements require an expression of a monitor type, you will need an indirection operator (**\***).

The **super** keyword is provided so that if you override the definition of any of the common methods (e.g. **notify**), you can still call the base-method.
Since there are no common member objects defined for monitors, you will have no reason to use **super** otherwise.