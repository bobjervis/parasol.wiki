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

Right now, I have a single very small scale unit test that basically reads (it fails):

`int[] a, b;`
`int[] c;`
`c = -a;`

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
