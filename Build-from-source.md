Crafter 2D uses Premake version 5 for automated project generation.

## Libraries

To build the engine, you will need a couple of other libraries. The [[Required packages]] page contains a list of these libraries. The Premake project generation script that expects that the libraries are placed all in one folder with the include files in the folder include and the library files in the folder lib.

## Project generation

Crafter 2D uses Premake5 as project generator. It can generate solutions for the most modern development environments including Visual Studio and MonoDevelop.

Note that since the availability of the newer C++11 and C++14 features you will need an environment that supports these features. Currently the development of the framework takes place in the Visual Studio 2015 Community edition.

In the Premake project description script for Crafter 2D an additional argument --libdir=_path_ has been added that simplifies adding the dependencies of the required libraries. The _path_ argument should be set to the directory that contains the required libraries. 

I made a gen2013.bat file that contains the following line to easily generate the solution:

    premake5 --libdir=C:\Devel\externallibs\x32 vs2013

By executing the batch file the Crafter 2D solution is created with all projects. As an out-of-source build is used, you can find the solution in the build folder.

## Building & running
In order to build the framework you can load the generated project in your environment. Depending on your framework you can build all projects.

### Visual studio
To build everything in Visual Studio, load the solution and press the Build Solution context menu option in the solution explorer (or the button on the main toolbar). It might take a couple of minutes depending on your PC to compile the project. After that execute the game executable to start the demo game.

### gmake
If you generated the linux make file, you probably know better what to do than me. But normally you should navigate to the generated makefile and run make.
