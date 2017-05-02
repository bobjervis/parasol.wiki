# Requirements

The Git repository includes a built Linux and Windows 7 binary of the Parasol runtime.
If you simply want to run Parasol programs, just pull the entire repository.

Currently, on Windows the scripts to run the Parasol compiler are not very flexible.
There you must set your current working directory to the Parasol sub-directory of the repo.
Linux scripts have been written so that you should be able to put the bin directory of the repository in your path and be able to run the Parasol commands from any directory.

## Rebuilding the Runtime

The Parasol runtime is a C++ program that includes the logic for loading the Parasol compiler and running it.

You will need the [mingw-w64](http://mingw-w64.org/doku.php) GNU C++ build toolset. The current Parasol product is built with mingw version 3.0.0.
The mingw project has much newer versions, which will probably work but your mileage may vary.
Please report any issues and I will work to get the builds updated.

The .project file that is checked into the repo is for Eclipse Kepler for Windows.
I use Eclipse to do the actual recompilation of the C++ code.

The code generator for Parasol is not currently compatible with Linux.
There is an issue filed to do this, but no work has been done on it yet.
