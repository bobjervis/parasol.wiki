# Requirements

The Git repository includes a built Linux and Windows 7 binary of the Parasol runtime.
If you simply want to run Parasol programs, just pull the entire repository.
This will include the C++ source, the Parasol source and the test sources.

Once copied, you can safely delete most of the directories unless you are interested in modifying the Parasol runtime itself. You will only need the **bin**, **lib** and **src** directories.

Note that you will need the **src** directory because Parasol compiles from source code directly, without using intermediate binary output files. As a result, the compiler needs the sources available for your compiles.

Currently, on Windows the scripts to run the Parasol compiler are not very flexible.
There you must set your current working directory to the Parasol sub-directory of the repo.
Linux scripts have been written so that you should be able to put the bin directory of the repository in your path and be able to run the Parasol commands from any directory.
