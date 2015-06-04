# Overview

The Windows 64-bit implementation supports running Parasol programs on Windows 7 with an Intel x86-64 compatible instruction set.
Other versions of 64-bit Windows will probably work, but as of this writing only Windows 7 has been tested.

# Starting a Parasol Program

In the current build of the runtime, your current working directory must be the one where you installed the folder from https://github.com/bobjervis/parasol/tree/master/Parasol.
Running `bin\pc` will launch the runtime.
The form of the command line is:

`    bin\pc `_options main-file program-options_

If you type the command-line:

`    bin\pc --help`

The command will print a help page describing each of the command-line options.

The program-options are passed to any appropriate main function in the main file.
In Windows, wildcards are not expanded before being passed to the program.
