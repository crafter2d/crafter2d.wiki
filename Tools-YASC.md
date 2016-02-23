You can use YASC to compile one or more script files manually.

## Description
**Y**et **A**nother **S**cript is a custom script language that is based on the C# and Java programming languages. The script files need to be compiled in order to be used by the engine. The YAS **C**ompiler is the tool to do just that. It checks whether the script files comply to the language and then converts it to the _intermediate language_. This language is converted to byte code at runtime by the engine itself.

Normally you do not have to run this tool manually as it is fully embedded in the Crafter Workshop application. But in certain situation (e.g. when compiling the engines source script files) you will have to run it manually.

## Parameters
The following parameters may be specified:

_**-p**_ - The p(ath) argument is used to specify the paths to look for script files. You can add one or more paths separated by a semi-colon. Currently on mandatory path is the official released scripts path of the engine as it contains required implementation files.

_**-o**_ - The o(utput) argument can be used to specify where the compiled files should be written.

_**-r**_ - Use the r(ecursive) argument in case you have subfolders that contain script files that must be compiled.

The last argument specifies which files to compile. A star (*) can be used to match with any part of the filename.

## Example usage

To compile all scripts of the demo application invoke the following command:

    yasc.exe -p ..\scripts;..\demo\scripts -r -o ..\data\scripts ..\demo\scripts\*.as