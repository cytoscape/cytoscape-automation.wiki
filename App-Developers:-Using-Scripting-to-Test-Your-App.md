As part of the development process, writing integration test cases in languages outside of Java (e.g., Python) can be very helpful. These tests are intended to be executed with a running version of Cytoscape, and as such are not integrated with the Maven build.

There are several advantages of this type of testing:

* It encourages the App writer to view their application from the viewpoint of a likely user (the R/Python/javascript programmer).
* It can involve code written by App users. Bug reporters can be encouraged to share code that replicates failure conditions, which can later be included as test cases.
* Tests written in non-compiled languages (e.g., Python) often can be modified and rerun quickly, which greatly reduces overall development time.

> Hint: When creating tests, it is often handy to have the Cytoscape Swagger pages open in a browser (via Cytoscape's _Help --> Automation --> CyREST API_ menu) so you can use the _Try it now!_ button to easily experiment with operations, parameters, and results.

Tests such as these should be included in a clearly named directory in your App's root directory, and shared in a public repository, such as GitHub. This directory should include a README.md file clearly stating the intent of the tests, and any necessary instructions on how to run them.

Comments should be provided in code to describe the tests and how they are to be executed.

### Examples

Examples of Integration Testing can be found in some of our Sample Apps:

* [CyREST Basic Sample App](https://github.com/cytoscape/cytoscape-automation/tree/master/for-app-developers/cy-automation-cy-rest-basic-sample/python_tests)
* [CyREST Best Practices Sample App](https://github.com/cytoscape/cytoscape-automation/tree/master/for-app-developers/cy-automation-cy-rest-best-practices-sample/python_tests)
* [TaskFactory Sample](https://github.com/cytoscape/cytoscape-automation/tree/master/for-app-developers/cy-automation-taskfactory-sample/python_tests)