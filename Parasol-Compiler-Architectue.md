# Overview

There are definitely two stages to the Parasol compiler. 
The current code base represents a cumulative work that produced a self-hosted compiler useful for bootstrapping the resst of the language and Parasol runtime libraries.

It does not represent a compiler suitable for the envisioned purposes:

* Generation of a compiled binary that contains the Parasol compiler and runtime and that is capable of running arbitrary Parasol programs.
* An interactive Parasol 'console' that can be used to not only run existing bits of code, but that can load additional components to run larger Parasol programs.
* A support library that can be used to analyze and compile Parasol sources in support of any number of tools, including source-code color-highlighters, smart editors, source code indexers, etc.

This page attempts to outline the large-scale structure of the desired Parasol compiler and discusses how the current code can be adapted to those future purposes.
Substantial portions of the existing compiler code are going to work well in any future compiler, so a complete top-to-bottom rewrite is not prudent.
Rather, this is more of a re-engineering project where we salvage the compiler components that are worthwhile and focus only on the elements that need a new approach.

## The Challenges

The complexity of building a compiler is always a function of the capabilities of the language being compiled.
Parasol is a complex language, with many of the features found in languages like Java or C++.

One base assumption about the eventual Parasol language is that it would have full reflection support.
There must be an 'eval' function that is capable of compiling Parasol code inside a running Parasol program and that allows that compiled code to interact with and even add function code to the running program.
While I am willing to grant that in many applications it is undesirable to allow arbitrary code injection, because of the security implications of compiling and running un-vetted source code.

Nevertheless, an ability to easily write frameworks that define effective plug-ins is an enormous advantage in building large-scale applications.
Not having to recompile the entire program to install a plug-in is the benefit you get from 'eval', even though there are alternative mechanisms that are not as demanding, they tend to have the same security issues as 'eval'.

Any language that supports dynamic binding of components, as C++ and Java both do, must solve the problem of how to compile new components that depend on the objects and functions of an existing application.

C++ uses the notion of 'header files' that define the public interfaces of an application and expose them to the compilation of a new component.
Java relies on a generated 'class file' format that includes enough interface information to be able to connect a Java component to an existing application.

By de-emphasizing compiled components in favor of 'compilation-from-source', Parasol relies on symbol table information that need not have a published and supported binary format.
It also allows for rapid-development since a distinct compilation step should not be necessary.
The psychological impact of changing the Parasol model from the traditional edit-compile-run cycle to an edit-run cycle is not trivial.
In some ways, Parasol feels like a scripting language.

Of course, this also means that one must be able to plot and manage the lifetime of compiled code.
If you cannot purge a compiled component, you cannot use plug-ins effectively in a long-running service process.
And if you are not careful in your design of both your framework and your plug-ins, if may not be possible to know when a compiled component is truly not being used.

Part of this project is to explore the ways that frameworks can be built that are manageable, and that may entail language or runtime support to help.
While it is unfashionable to use a language that requires that you understand your object lifetimes and manage them, I have implemented a leak detector that has proven very useful in understanding exactly those issues.

### Extensibility

One of the really difficult aspects of Parasol is how additions to an Arena can potentially affect the behavior of existing code and objects.

For example, Parasol allows you to extend a class and overload methods.
Code written to call a method that can never be overloaded (because you have seen every bit that will ever be compiled) is faster than code written for a more general future where any existing (non-final) method could be extended.
Classes that only have non-overloaded methods (and those are many) can not only be faster, but they can consume substantially less memory.
Core numeric data types, for example, are so small that allowing programmers to extend them and support polymorphism on them will substantially increase their size (by at least double).
A byte, for example, would have to consume 16 bytes if it had to support sub-classes with overloaded methods.

One could mark a bunch of runtime classes as final as a way to manage performance.
Figuring out how to generate code that could be efficient while a class has no overloaded methods, but then have that code automatically mutate once a new component is added is daunting.
How do you avoid going back and re-compiling all the existing call sites that _could_ be polymorphic under the new definitions?
And what becomes of existing base class objects that have no polymorphic support wired in?
What happens to impacted functions that are already running?

It does appear that a liberal sprinkling of 'final' keywords around the runtime may be wise, since it is likely that unadorned classes will have to use conservative code sequences and memory layouts.


# Lifetime of a Parasol Program

Because Parasol is designed to eventually support creation of distributed applications, even though those features are still in the future, a number of basic design elements already exist.
A Parasol program starts with the creation of an Arena.

An Arena represents code and objects running in one or more processes.
Aside from security implications of having Parasol code from different Arenas sharing a common memory, that is exactly how the existing Parasol compiler works.
The compiler starts by creating a single-process Arena (the compiler) which then runs to compile and start another Arena (the compiled program).
Eventually the hope is that the compiler will just extend itself and use the runtime components compiled into the compiler itself as a basis and all subsequent compilations will be incremental on top of this core Arena.

The PXI file format was originally created to support the notion that we could deploy a common binary format across Windows and Linux machines using a common hardware architecture.
It turns out that Windows and Linux have differences in how C and C++ code is called in modern 64-bit X86 machines (most everything that anybody runs distributed applications on any more).
Alas, Parasol code must call out to C and C++ libraries to interact with the host operating system and get its work done.
One of the design tasks of the Linux port is exactly the evaluation of whether that goal is at all obtainable.
Right now, it looks bleak.

The PXI file for now contains a snapshot of the compiler's compiled code, serialized to disk.
The process of creating the PXI file requires that the compiler re-compile every runtime function and copy that to the PXI image.
For convenience, the logic that the compiler uses to compile and run subsequent Arenas will create an image in memory which then passes through essentially the same launch logic as a PXI.
That has to change.

In the eventual compiler, we have to assume that there is a set of objects, functions and symbol table information describing the currently running Arena.
Any new compilation must create an extension to those tables that both integrates with them and yet can be separated from them so the extension can be eventually deleted.

In a distributed environment, I assume that there is some infrastructure that the compiler can leverage to obtain additional resources (e.g. processes and storage on other machines) and which it will use to ensure that each process in an Arena is running 'the same program'.
Once obtained, the processes participating in an Arena will need a set of protocols to manage their lifetimes and communicate successfully with each other.
While essential to having successful distributed applications, for the purposes of the compiler we can again assume that such infrastructure will be created outside the compiler (probably as a combination of library code in each process and supporting services running outside the Arena itself).
That design effort lies in the future.

## Splash Contexts

I began using the idea of a 'splash context' as a way to talk about the unit of information added to an Arena to describe a newly compiled set of objects.
The image of stuff 'splashing' into the existing Arena with ripples out to the edges seemed apropos.
Of course, the hope is that the ripples die down, and when the time comes, the splash context is metaphorically a little self-contained boat on the surface of the Arena that can be neatly picked off without destroying the underlying environment.

Of course, this does not exclude a splash context from having enormous ripples and becoming so embedded in the Arena that it cannot effectively be removed.
Let's hope that the rules of 'safe splashing' are not that bad.

So what goes into a splash context?
Well, the compiler takes a set of source files, plus whatever the symbol table (i.e. the reflection data) is to create a set of assets.
These assets include the code, the constants, the static data plus the symbol table describing all of those goodies.

Less obvious are template instances.
A common template instance, in fact, will be a ref<T>.
For any class T that gets defined in a code fragment, there is a good likelihood that there will need to be a ref<T> template instance created.

So, how do we decide that a splash context can be harvested?
Some of those compiled assets implement a particular class, let's say.
As long as there continues to live any instance of that class, then the class and any potential secondary assets needed for that class must remain alive.

It should be possible to implement an object heap that allows us to browse all allocated objects.
Since we have a symbol table that identifies all static objects, and we could in principle generate stack code that provides a reliable map of all stack objects.

The term transparent allocator (such as the static, heap and stack allocators) refers to an allocator that creates a browsable map of all allocated objects. 
In effect, all they have to do is provide an iterator that correctly reports each object with their type.
An opaque allocator (such as the compiler's no-release allocator) does not do so and may contain any number and type of objects.

Taken together, it should be possible to garbage collect a splash context provided that we can assert these following things:

1. We can assert that all live objects are undamaged. 
No stray pointers have accidentally scribbled where they shouldn't have.

1. We can assert that there are no opaque memory allocators that contain important references.

1. Eventually all references to the splash context do expire.

Until that utopia arrives, programmers will have to make a determination that they know their own object lifetimes.
That effectively precludes anyone in their right mind from compiling and running unvetted Parasol code taken off the Internet.
In particular, a service would be insane to take a snippet of Parasol code submitted from a remote system outside your control and run it.
Parasol's data model demands that unvetted code be run in a quarantined process.
I don't think this is such a bad thing as all of the extensive SQL injection literature could attest.
Even a type-safe language can allow damaging code to be run if careless programmers do not do some basic validation.

# Compiler Processing

When I put together the existing compiler, I chose a construction that was internally structured into phases, even if they weren't called out that clearly.
All of the source code is parsed and all of the symbol table built, all template instances cloned, etc. before any code generation is done.
One of the design goals, remember is to have a library useful in doing a tool-supporting compiler subset.
These initial computations yield a parse tree that is fully attributed to be able to identify each identifier in the source and link it to the corresponding declaration of that identifier.
Although the information is not that readily usable, it would also be possible to mine the parse tree for a set of expand/collapse options for a smart editor.

Folding re-arranges nodes of the parse tree in ways that violate the rule that infix and reverse-infix traversals of the parse tree yield appropriately monotonic source locations.
That is intentional.
For the code generation application that a folded tree is prepared for, it is better to have locally accurate source locations without much regard for their lexical order.
Debugging can be maddening, trying to step through heavily sliced and diced code, but any effort in such a situation to try and pretend that the execution is doing something more comprehensible is misleading.

Recently, I discovered a nasty bug in code generation.

Parasol templates follow a rule that the body of a method in a template class will be parsed, but no type assignment is performed unless the method gets called for that particular variant of the template.
The supported case is the 'sort' method of class vector.
In order for you to be able to both declare arrays of non-numeric type and to sort arrays of numeric (or any ordered) type you have to be able to code the 'sort' method having it call a 'compare' method on the element class.
As long as you don't try to sort an array of, for example, boolean values you won't get a compile-time error.

I found a case where the type assignment phase did not detect that a particular constructor was needed for a template class until well into code generation.
That triggered a deep review of the compiler design, which amongst other things yielded this essay on the compiler architecture.
As I was writing this essay I realized that I had been thinking incorrectly about the solution.
I had at first concluded that the best way forward was for the compiler to break down the walls of this two phase process.
And then it occurred to me that part of the reason that I cannot rely on the code generator to pull in needed template methods.

I also need to ensure that if such methods have type errors in them, that the compiler correctly diagnoses the errors.
Since one goal of the compiler structure is to provide a clean parse tree annotated with, amongst other things, error messages.
The command-line compiler mines those messages out and reports them with source line numbers.
An IDE would annotate the source code editor to convey the error messages in context.

So, nothing that the code generator does should be necessary to trigger important error messages.
I will need a target-independent analysis that will ensure a properly annotated parse tree.

What I can do is review the outputs of the type analysis so that I can reduce the amount of code in the code generator that has to detect the need for this particular template constructor.
