## IDE

From an IDE (I've used IntelliJ), after getting the project from the Repository, the tester can simply right click on the TestRunner file, and select RUN.

If the tester is queried to Manage/Create a Run Configuration, he/she should define the Java Version and also the target Class (runner.TestRunner).

With the Run Configurations saved, tester can also simply access the top nav bar **_Run_** -> _**Run Test Runner**_.

Note: It may be necessary to include **Selenium Client & WebDriver Language Bindings** (Java) as External Library.

## From the Command Line

From the Terminal, the tester can type the following (generic) command:

_mvn test -Dcucumber.options="--tags '@tagExample1 and @tagExample1'"_

For this specific ATF, two examples could be:

_mvn test_

_mvn test -Dcucumber.options="--tags '@smoke'"_

Check "Available tags" Page to see the available options.

**NOTE:** Maven should be installed, otherwise the command _mvn_ won't be recognised.