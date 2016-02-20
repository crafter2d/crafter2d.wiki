In Crafter 2D there are three places where scripts must be compiled. Generally you will only have to compile one, as the other two locations are already compiled in a release build.

The first location is the script of your game. Normally they are automatically compiled when you build your game in the Crafter Workshop application. In case you want to compile them manually is here the command:

    yasc -p ..\scripts;..\demo\scripts -r -o ..\data\scripts ..\demo\scripts\*.as