# January 16th, 2016

Been working on exception handling and managed to make the most trivial program pull in a huge amount of the runtime. 
Now, the eventual plan is to have the runtime symbol table pre-parsed and fully resident (it is the same information that's needed for reflection), so the problem will simply disappear once reflection is fully implemented.

In the meantime, I will have to get destructors working and get the compiler to manage it's object lifetimes. 
I have completely ignored that issue up until now. And as a result, it takes somewhere over 50GB of RAM to run the regression tests. 
I only own an 8GB machine to run them on.
As a result, they take forever and consume the machine's resource for over 15 minnutes.

On the good side, I just completed some code improvements (basically getting rid of the arrays-returned-by-value I had coded up for the compiler).
So, compile speeds are around 3.2 million lines per minute.
It means that running truly massive code bases will require some sort of binary step, or else more lazy compilation.
A 3.2 LPM rating at this stage of development is quite good, I think.

So, now I am turning to the memory management issue. I am betting that by using the planned no-release allocators for parse trees and symbol tables, I'll get much smaller memory foot print (that 50GB for the regression tests would fall to 40GB or so) and with a properly code destructor for Arena objects, I should also re-use memory much more effectively and remove that horribly large test memory number entirely.

So, the problem in triggering implied constructors and destructors is knowing when to apply them. 
In either case, a simple call to the default constructor or the destructor needs to be inserted at appropriate places in the code.
Because of the complexity of call code generation, it is better to insert SEQUENCE and CALL trees into the parse tree before code generation starts.

To begin with, the case of default constructors:

Default constructors must be called for uninitialized instance variables at unit scope or any auto scopes at the point of their declaration.
Note that temporary variables may require constructors be called, depending on the access pattern of the temporary.

Default constructors also must be called for member variables.
These calls must be inserted early in the constructors for the member's enclosing class.
They must be inserted after any calls to super constructors and before any of the code of the constructor itself.

Then, the case of destructors:

In general, destructors must be called at the moment that their variable's lifetime ends.

Destructors must be called for instance variables at unit scope before returning from that scope (but after any main function has been called).

Destructors must be called for member variables in reverse order of declaration at the end of the destructor of the enclosing class.
If a class contains any member (recursively) that requires a destructor, then if it has none coded, then a default destructor is created to contain the members' destructor calls.

Destructors must be called for auto variables in reverse order of declaration at any point where control flow leaves the scope of the variables.
Calling other functions is not counted as 'leaving the scope' because the variables' lifetimes span the call.
There are five circumstances in which control flow triggers destructors:

1. break statements.
1. continue statements.
1. return statements.
1. throw statements.
1. 'falling through' the bottom of a block.

At each of these points, only those auto variables that have had constructors called (if any were defined) need to have destructors called.
In other words, declaration sites that appear after the above listed statements will not trigger the call of a destructor in those statements.
Obviously, at the closing brace of a block all variables in the block should have any destructors run.

In the case of break or continue statements or the end of a block, the destructor calls should be run before transferring control to the appropriate point.

For return or throw statements, the values of these statements must be calculated first, and then destructors must be run.

If a transfer of control 'jumps through' multiple scopes, then the destructors should be run in order from the inner-most scope to the outer-most.
Return statements always 'jump through' all enclosing scopes of the statement itself.

Throw statements 'jump through' only the scopes between the statement itself and the body of any enclosing try statement.
The exception must be checked against the catch clauses of that try statemen.
This is because, if the thrown exception is caught by that try statement, any outer variables must still be usable within the catch calsue (and subsequently).

If a thrown exception reaches a given try statement and matches no catch clauses, that try statement will trigger destructors there.

To guard against inadvertent memory leaks in the presence of thrown exceptions, an implied try statement must be implemented around any scope that contains variables that need destructors.
An implied try statement has no catch clauses, but does implement a finally clause that calls the appropriate destructors.

Similarly, any explicit try statements must run the destructors for the try statement's body before entering any catch clause.
In fact, these can be run before running the catch selection logic.
In order to ensure that an exception runs the correct set of destructors, the compiler must generate distinct implied try statements for each object affected.
So, there may be multiple entry points that, depending on the exception tables generated, eventually converge on the catch selection code.

If a try statement completes execution of its body without throwing any exceptions, then its destructors must be called before entering any finally clause for the statement itself.

Obviously, a delete statement will run any destructor defined or implied for the object being deleted.

Note that if a destructor throws an exception, memory to be freed after the point of the throw will not be freed.

Yikes, that's a lot of analysis that must be done, a lot of exception tables that must be generated and a lot of injected destructor calls to make it all hang together.

I'm going to start with the happy path and let exceptions cause havoc for now.

# August 30th, 2015

I got simple Linear Regression checked in yesterday. 
I had to get the add-reduce operator implemented as well as mixed shaped/scalar operations (so now you can add 5 to each element of a vector with a simple 'v + 5' expression).
The LinearRegression class also exposed some bugs in template code generation as well as some basic holes in floating-point generation.

I still have to implement vectorized function calls, vector assignment operators, vectorized conditional and loop statements and vector coercions to get the core vector functions implemented.
That's still a fair amount of work remaining.
Nonetheless, it feels like the hardest problems are solved (other than maybe vectorized function calls).
Vector coercions are just a gazillion special cases, no one of which is particularly hard.

I'm starting to think about the shape of the roadmap past the current work items.
There are so many pieces I want to implement that it's hard to pick what to do next.

# August 8th, 2015

Back from vacation and posted back the vector-binary shift operators. 
This completes the basic unary and binary operators. 
What remains are all the various coercions, compound-assignment operators, vectorized function calls and complex operands (including side-effects). 
A lot of issues, but each one can be addressed in isolation. The hardest is probably the function overloading rules. 
They are plenty complicated as it is, and having to deal with partial vector operands, yikes.

What about var? Var operations should be completely dynamic at run-time, including vectorization. Full implementation of variant hasn't even been written up as a work item yet, so it is a ways off. I'll deal with variant support for vector operands then.

# July 1st, 2015

I've been pursuing parallel paths the last week or more.
First, I am refactoring the class types a little.
The code needed to recognize the special cases of vectors, maps, refs and pointers is rather nasty.
So I am introducing top-level TypeFamily's for each special case.
The other path I've been investigating is figuring out what math libraries to implement to show off Parasol's shape features.

The refactoring involves using annotations to unambiguously mark the declarations.
The prior logic involved checking various attributes of the class declaration,such as whether ref and pointer classes derived form the `address` type.
There are still some validations that need to be written to bullet-proof the annotations.
That can come at a later date.
For now I want to be able to know what is a 'shaped' object without a whole lot of folderol.

As far as the libraries are concerned, I've been looking at various interesting possibilities, such as an automatic speech recognizer (ASR) using a neural-net algorithm.
There's also a slew of analytic math libraries that will be needed at various points, so regression libraries are another contender.

The idea is to write such libraries with an eye toward using the language features, so I need to study some of the more new-fangled algorithms to look for good candidates.

Right now, I have a single very small scale unit test that basically reads:

`int[] a, b;`
`b = -a;`

Right now it fails.

When I've figured out this little example, that will mean I have finished up much of the refactoring project.
It will also give me more time to evaluate proof-of-concept projects.

# June 19th, 2015

I've had the Parasol code published now for three weeks or so.
I am currently wrapping up testing of the floating-point stuff. 
I've got the printf formatting working now, but that tripped over a codegen bug, so I'm now taking care of the regressions I set off fixing the bug.
So, the full floating-point support should be done by tomorrow.

The next major bit of feature work is in adding vectorization.
At this point, the primary goal is to get functional vector operations working.
Once the feature is functional, there will undoubtedly be substantial performance work to first improve the basi c code generation.
Then there are some very interesting vector instructions in the x64 instruction set that can make a substantial performance difference.
And then there is all the support for distributed collections.
That will mean even more scalable performance, and tons of work to realize it.

Up until now the project has had the goal to get a performant, self-hosted compiler.
That was achieved only recently, so there's lots of this sort of foundational work still to be done.

It's also becoming clear that I am going to need to create some proof-of-concept libraries in Parasol that take advantage of the vector features.
I am inclined to assemble some analytics around text processing, either search or some variation of content analysis looks possible.
There is much more likelihood that Parasol would be valuable to folks if it supported the kinds of analysis tools that aren't that readily available from other environments (though in the modern world of software, everything is available in massive quantities and all free).