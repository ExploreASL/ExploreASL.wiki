
### Folder structure

The folder `ExploreASL/Testing/` contains all unit test relevant scripts. The **main script** to execute all unit tests is `xASL_test_UnitTesting`. To run this script, you need to clone the `ExploreASL/Testing` repository first. If you clone this repository to the same directory as **ExploreASL**, the `xASL_test_UnitTesting` script should be able to find it. If not, just specify it during the `xASL_test_UnitTesting` execution.

### Writing your own unit test

First of all, please checkout the `xASL_ut_UnitTest_Template`. The individual unit tests are stored in `ExploreASL/Testing/UnitTests/`, so feel free to check out some examples there, as well.

Let's assume we want to test a function called `xASL_io_TestMe.m`.

1. Copy paste the `xASL_ut_UnitTest_Template` to `ExploreASL/Testing/UnitTests/`.
2. Rename the copy to `xASL_ut_UnitTest_function_TestMe.m`.
3. Change the first line of the code to `function UnitTest = xASL_ut_UnitTest_function_TestMe(TestRepository)`.
4. Define the unit test name within the script `UnitTest.name = 'xASL_io_TestMe';`.
5. Define if you are testing a function, submodule or module: `UnitTest.unit = 'Function';`.

Now we can run individual subtests. You'll need at least one subtest.

`UnitTest.tests(1).testname = 'My first subtest of io_TestMe (default options)';`

After that, there should be a code section with the following comment: `% Run your test here`. This means after this line, you should run `xASL_io_TestMe.m`. If this requires test files, add them to the `ExploreASL/Testing` repository first. This could look somehow like this:

```
testFile = fullfile(TestRepository,'UnitTesting','testFile.txt');
outputTest = xASL_io_TestMe(testFile);
```

**Great!** Now we have to check if the test was successful. This could look like this:

```
% Define one or multiple test conditions here
testCondition = true; % Fallback
if outputTest=='failed'
    testCondition = false; % Test failed
end
```

**That's it!** You can add additional tests or test conditions. To run this unit test from the main script, just add a line to `xASL_ut_UnitTesting`. This would look like this:

```
% Unit test: xASL_io_TestMe
UnitTests(testNumber) = xASL_ut_UnitTest_function_TestMe(TestRepository);
```


