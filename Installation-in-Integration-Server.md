#Deploy the package
With your usual method of deploying packages, deploy the _OrgWmAOP_ package to the server which has been enabled for mocking with the installation of the [wm-aop libraries in Integration Server](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server) (You need to have done this and restarted IS for this package to work)

From a browser, invoke the installation verification service.   You will be prompted for credentials as the service is not anonymous

`
http://<<your server>>:5555/invoke/org.wmaop.verify:checkFrameworkCorrectlyConfigured
`

This invokes a service that verifies can be created.  You should see a response indicating that all is fine:

`
status	Mocking framework operational
`

If you don't see that message, possible problems are:
* You haven't restarted IS having changed the invokemanager.cnf file
* There was a typo in the invokemanager.cnf file and it has been overwritten by IS when you restarted.  Check the formatting and for the correct java class and package name as per the [wm-aop installation instructions](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server)
* For some reason, the Java Services are causing problems, possibly indicating they are not compiled.  Recompile the java services within the package.   <<TODO show the way to recompile all in package>>