### Scope
Login and Newsletter Features are the scope of this Test Plan.

### Out of scope
All Features not listed in "Scope"

### Assumptions
It is assumed that Recover Password is a separate Feature from Login.

### Schedules
Test Scenario prep - 1 day
Test Documentation - Effort 1 day. Should be kept up-to-date.
Test Execution - as ready, should be run every day for regression, or, for every deployment of fixes/changes.

### Roles and Responsibilities
Test Manager - to control the activities and to keep documentation up-to-date.
Test Automation Engineer - to develop and maintain the Test Automation Framework.

### Environment
Two environments (excluding PROD) should be delivered. QA and UAT (names can be discussed).
A SysAdmin should be responsible for maintaining both environments.

### Tools
Jira will be used for progress management regarding each ticket/feature. Both for Development of the Solution as for the Test Automation Framework.

### Defect Management
Jira will be used as Defect Repository.

### Risks and Risk Management
If Login Feature doesn't comply the timelines, there is a risk many other Feature (out of scope) will need to shift their timelines also - all those who require a logged in Customer.

### Exit criteria
Solution can be considered good-to-go when 95% of the P0 (higher priority) features are tested with success.