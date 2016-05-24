# Welcome
OrgWmAOP is the Integration Server supporting package for the wm-aop mocking framework.   When deployed in conjuction with wm-aop, this package will allow you to:
* Create mocks of IS services
* Apply conditions to mocks so that they only execute when the pipline contents meet that condition
* Raise an exception based on a condition or in place of a service
* Capture the pipeline to file before or after a service is called
* Modify or insert content into the pipeline
* Have a series of conditions for a mocked service with a default if none of the conditions match
* Create assertions that can apply before or after a service so that its possible to prove a service has been executed.   Assertions can also have conditions to verify that the pipeline had the expected content.
* Return either random or sequenced content from a mock to very its output every time its called
* Use the wm-jbehave functionality for Behaviour Driven Unit Testing within Designer

# Getting started
* Obtain the latest release version [ ![Download](https://api.bintray.com/packages/wmaop/generic/OrgWmAOP/images/download.svg) ](https://bintray.com/wmaop/generic/OrgWmAOP/_latestVersion)
* Ensure you have [installed the wm-aop libraries within Integration Server](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server).
* Once done and the server restarted, [install this OrgWmAOP package into the same IS instance](Installation-in-Integration-Server).

