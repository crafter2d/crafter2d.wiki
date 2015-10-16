The following applies to a windows build:

Make sure that you have installed perl & python and that both are in the PATH environment variable.

In a Visual Studio command prompt (either 32 or 64) enter the following commands:

    c:> git clone git://gitorious.org/qt/qt5.git qt5
    c:> cd qt5
    c:> perl init-repository -no-webkit
    c:> configure -opensource -developer-build -nomake tests -nomake examples -platform win32-msvc2013 -opengl desktop
    c:> nmake

You can add the -mp argument if you like to the configure program to compile the sources in parallel. If you want to use it, I recommend to turn of your virus scanner (and eventually Windows Search Indexer). This setting definitely decreases compile time of QT.

If you need the WebKit component, you should omit the -no-webkit argument to init-repository. Expect longer build times and additional requirements (e.g. Ruby and ICU).
