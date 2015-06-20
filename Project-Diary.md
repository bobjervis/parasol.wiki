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
