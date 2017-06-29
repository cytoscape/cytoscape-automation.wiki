As you create Commands and Functions, you will likely want to test them and share them with others. This section explains how to access automation features in your app by various methods. The following requirements are necessary for any of these methods:

Execution requirements:

1. Start Cytoscape from the command line. Be mindful that -R option (normally './cytoscape.sh -R 1234' or 
     './cytoscape.exe -R 1234') sets the REST port that you will use to access the CyREST server.
2. Using the Cytoscape App Manager, ensure that CyREST is installed, and is up to date -- it is installed by default, but new releases frequently hit the app store.
3. Install your sample app jar through the Cytoscape App Manager by using the 'Install from file...' button.

## Accessing through CyREST's Swagger UI

If you have implemented valid Swagger annotations for your Functions, or included the necessary documentation for TaskFactories registered as Commands, your automation features will be exposed in CyREST's in-application Swagger UI. The CyREST App provides a Help sub-menu called Automation, accessible through via _Help --> Automation_ in the Cytoscape menu bar, which allows access to two API's that cab be displayed as Swagger pages in your web browser.

* Functions (as JAX-RS annotated operations) are available through the _CyREST API_ menu item.
* Commands (as TaskFactories implementing the commands API) are available through the _CyREST Command API_ menu item.

Swagger gives readers access to documentation on path parameters, query parameters, results and contextual information. It also allows a reader to frame and execute calls to Functions and Commands instead of requiring the reader to write and execute separate programs or command scripts.

## Accessing through a Web Browser

HTTP GET operations (i.e., Commands and some Functions) are very easy to execute through a web browser, such as Google Chrome, as they require no message body to be included. Any operation can be requested by entering its path in the browser's URL area (e.g., ```http://localhost:1234/v1/```).

Experiment: See simple CyREST-based Cytoscape access via a browser:
1. Start Cytoscape and a web browser. 
2. On the address bar, enter ```http://localhost:1234/v1/``` CyREST operation. 
3. The browser should display Cytoscape information similar to: 
    {"apiVersion":"v1",
     "numberOfCores":2,
     "memoryStatus": {"usedMemory":497,"freeMemory":2112,"totalMemory":2610,"maxMemory":5067}}

[BD] Fill this out with prettier presentation and the Swagger version, too.

Though this method of testing can be convenient for quick tests, it has many limitations. HTTP operations outside of GET (e.g., POST, PUT, DELETE, PATCH) can require message bodies and might not be possible to access as intended through a browser. In addition, browsers normally request HTML data by default, and in some cases may not return other types, such as the plaintext or JSON results returned by Commands and Functions.

## Accessing through a REST Client

REST clients (e.g., curl) allow more control over operation access, allowing users to set message bodies, path parameters, query parameters, HTTP headers, etc.

Some browsers accept plugins that implement a full-featured REST testing environment that allows all HTTP operations (e.g., [Advanced REST Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)).
