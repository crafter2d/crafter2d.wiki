The Crafter 2D source code contains unit tests to make sure that the code does what it should do. There are two types of unit tests available. The real C++ unit tests which test parts of the code software and scripted unit tests which make sure that the YAS language is working correctly. The later is executed in a C++ unit test, so no extra actions are required.

## Running the tests
To execute the unit tests navigate to the bin directory in a command prompt. Then run the UnitTest executable. If all test succeed your output should match the following text.

    Running tests
    Test results
    Nr test: 42
    Failures: 0
    Success: 16 tests passed.
    Test time: 0.52 seconds.

## Adding unit tests
Both C++ and YAS unit tests can be added.

### Adding a C++ unit test
In C++ the UnitTest++ testing framework is used. Below is a basic outline of a new test suite:

    SUITE(TestSuite)
    {
       TEST(testSomething)
       {
          CHECK(true);
       }
    }

## Updating scripted unit tests
If new unit tests to the scripted environment are added, the compiled **test.zip** file should be updated with the newly compiled sources. Use the following steps to update the file:

* Open command prompt and navigate to bin directory
* Run: yasc -p ..\scripts;..\src\unittest\unittests-r -o ..\src\unittest\test ..\src\unittest\unittests\*.as
* Go to the _src\unittest_ directory and zip the test folder (allow to overwrite)

Now the unit test will automatically use the newest scripted unit tests.