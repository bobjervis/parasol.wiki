# Requirements

The Git repository includes a built Linux and Windows 7 binary of the Parasol runtime.
If you simply want to run Parasol programs, just pull the entire repository.
This will include the C++ source, the Parasol source and the test sources.

NOTE: The Windows port is obsolete and should not be used as is. The Linux version is current and working.

Once copied, you can install Parasol to /usr/local/bin (if it exists) using this command line:

`    sudo <repo-dir>/install.sh`

This installs two commands, 'pc' (the Parasol compiler) and 'paradoc' (Parasol API documentation generator), in /usr/local/bin if that directory exists.

Currently, on Windows the scripts to run the Parasol compiler are not very flexible.
There you must set your current working directory to the Parasol sub-directory of the repo.
Linux scripts have been written so that you should be able to put the bin directory of the repository in your path and be able to run the Parasol commands from any directory.
