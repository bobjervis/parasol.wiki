# Requirements

The Git repository includes a built Windows 7 binary of the Parasol runtime in Parasol/debug/Parasol.exe.
If you simply want to run Parasol programs, just pull the entire repository.

Currently, the scripts to run the Parasol compiler are not very flexible.
You must set your current working directory to the Parasol sub-directory of the repo.

## Rebuilding the Runtime

The Parasol runtime is a C++ program that includes the logic for loading the Parasol compiler and running it.
The runtime also include a byte-code interpreter intended for us in porting the language to a new operating environment.

You will need the [mingw-w64](http://mingw-w64.org/doku.php) GNU C++ build toolset. The current Parasol product is built with mingw version 3.0.0.
The mingw project has much newer versions, which will probably work but your mileage may vary.
Please report any issues and I will work to get the builds updated.

The .project file that is checked into the repo is for Eclipse Kepler for Windows.
I use Eclipse to do the actual recompilation of the C++ code.

The code generator for Parasol is not currently compatible with Linux.
There is an issue filed to do this, but no work has been done on it yet.
