## With IDE

From an IDE (I have used IntelliJ), after getting the project from the Repository, the tester can simply right click on the TestRunner file, and select RUN.
With the Run Configurations saved, tester can simply access the top nav bar **_Run_** -> _**Run Test Runner**_.

## Command Line

From the Terminal, the tester can type the following (generic) command:

_mvn test -Dcucumber.options="--tags '@tagExample1 and @tagExample1'"_

For this specific ATF, one example could be:

_mvn test -Dcucumber.options="--tags '@smoke'"_

Check "Available tags" Page to see the available options.