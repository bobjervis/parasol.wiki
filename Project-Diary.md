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
