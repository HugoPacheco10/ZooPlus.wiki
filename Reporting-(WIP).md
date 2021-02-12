For reporting, I've decided to go for the Cucumber Reports Service.
In addition, I've used the Cucumber Options:

* pretty
* json _(with Custom Formatter)_
* html _(with Custom Formatter)_

The Results will be stored in a specific folder (/src/target/cucumber-reports) after each execution.
The subfolder /screenshot will store a screenshot (in the case of a failed step, on that specific step) but also a HTML file with detailed outcome per step.