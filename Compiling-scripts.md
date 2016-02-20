In Crafter 2D there are three places where scripts must be compiled. Generally you will only have to compile one, as the other two locations are already compiled in a release build. In all situations I assume that you run the Yasc compiler from the bin directory on a command prompt.

The first location is the script of your game. Normally they are automatically compiled when you build your game in the Crafter Workshop application. In case you want to compile them manually is here the command:

    yasc -p ..\scripts;..\demo\scripts -r -o ..\data\scripts ..\demo\scripts\*.as

For developers changing the Yas language my want to edit and run the unit tests. Those can be compiled with the following command:

    yasc -p ..\scripts;..\src\unittest\unittests -r -o ..\src\unittest\compiledtests ..\src\unittest\unittests\*.as

Finally you may want to compile the scripts provided by the engine. You do that with this command:

    yasc -p ..\scripts -r -o ..\compiled ..\scripts\*.as
