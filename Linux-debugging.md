To debug the Crafter2D game framework on Linux I used the DDD debugger as I could not get CodeLite run it correctly. Please do not expect a fancy tool, it looks horrible, but it gets the job done. Follow the next steps to get going.

 * Install DDD & launch it
 * Open the Gamed executable in the bin directory (File - Open program)
 * Set up the GDB environment
 * Press F2 to start debugging

#### GDB environment
You can use the following commands to set up GDB:

    set environment LD_LIBRARY_PATH=<full path to bin dir>
    cd <full path to bin dir>

You can use the pwd command to check what the current working directory is of GDB.
content of the variables (double clicking on the variable).

#### GDB commands

 * _**backtrace**_ : display the call stack at the current frame