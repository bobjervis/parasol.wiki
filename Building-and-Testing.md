# Building The Parasol.exe Runtime Host

Currently, the C++ code of the Parasol runtime host is built using the Eclipse C++ build process, integrated with mingw-64.
This generates the file debug\Parasol.exe as well as some .o files in a few sub-directories under debug. You can delete the directories containing .o files at any time.
The Eclipse project is set up so that you should not submit any of the .o files, but take care to avoid submitting .o files to the repository.

When a port of the runtime to Linux is undertaken (it's one of the outstanding tickets), the build get a little more complicated.

# Building the Parasol.pxi Runtime

The script **bin\rebuild** will build a new pxi file and test it.
Try to avoid checking in changes while this script fails.

# Testing

The script **bin\regress** will run the full suite of tests based on the current state of the compiler/runtime sources.
This script will run over 1300 tests and verify that the compiler successfully builds itself.
It takes about 2 minutes to complete.

If one of the 'run' tests fails, or indeed any of the test files found in test\src, you can run them individually by using the **bin\unit** script, with the base name of the source file.
For example, if you wanted to run the script test/src/coerce_ops.p, you would use the command line:

`    bin\unit coerce_ops`

Most of these individual tests run almost instantly and none take more than a couple of seconds to complete.
