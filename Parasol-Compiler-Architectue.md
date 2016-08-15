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
