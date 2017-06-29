When developing Apps that enable automation, observing best practices in coding and design can greatly improve the accessibility of that automation, its interaction with other Apps and services, and aid in tracing any errors during testing and in runtime.

This page documents best practices for App developers who are enabling automation features as Cytoscape Functions. For Cytoscape Commands, see XXXXXXXXXXXXXXXXXXXXXXX.

## App Resource Paths

A resource path identifies the REST endpoint associated with an API. To call your endpoint, the caller appends it to the CyREST base URL and uses the result in an actual REST call as shown below: 

**Resource path**: /cyndex2/v1/networks/{suid}  
**CyREST base URL:** http://localhost:1234  
**Actual REST call:** http://localhost:1234/cyndex2/v1/networks/{suid}

Additionally, if the resource path conforms to the standard REST document model, it can contain object references (e.g., {suid}) that resolve to actual Cytoscape objects.

You can use the JAX-RS ```@Path``` annotation to specify the resource path(s) served by your App. 

In the simplest case, a resource path identifies a single function in your app, and the resource path becomes synonymous with a single operation. However, you can arrange for your app to provide different functions for the same resource path, corresponding to different REST commands (e.g., GET, PUT, DELETE). For example, GET could return the resource, PUT could update the resource, and DELETE could remove the resource.

You can use the JAX-RS ```@GET```, ```@PUT```, and similar annotations to establish the function that responds for each HTTP command.

### Uniqueness

The paths you choose for your resources should be unique in the CyREST API; a path to any of your resources should not map to any existing path in CyREST, including the paths of other Apps. Violating this requirement could result in resources not being registered, or throwing runtime errors. We recommend making your App's namespace unique by using the app name as the root of all paths served by the app. For example, the [CyREST Best Practices Sample App](https://github.com/cytoscape/cytoscape-automation/tree/master/for-app-developers/cy-automation-cy-rest-best-practices-sample) uses the namespace cyrestbestpractices as the root of all its paths).

### Versioning

Since REST APIs may change in future implementations, it is good practice to ensure that future versions of your REST resources can co-exist with the resources you've implemented in the present day. A best practice for ensuring this is to include a version number in your resource (e.g., v1). This way, you can add new resources under a new version (e.g., v2) and still use the same path elements without breaking existing API contracts -- a resource v2/classroom/teacher can change its functionality without impacting v1/classroom/teacher.

## Data Models

### CIResponse

The CIResponse is a standardized data model that is used in multiple Cytoscape Cyberinfrastructure services, such as [nDEX](http://www.ndexbio.org/) and [Diffusion](https://github.com/idekerlab/diffusion). It is strongly advised to use this model for Cytoscape App functions to make communications between services and Apps simple and efficient.

The model follows the format below:

```
{
  "data": ...,
  "errors": [
    {
	"status": 0,
	"type": "string",
	"message": "string",
	"link": "string"
    }
  ]
}
```

The ```data``` field must always contain valid JSON, whether null or not.

Successful responses will contain an empty list of errors.

If errors contains entries, the data field should be ignored, and the query should be treated as failed.

#### Error Details

If errors are produced, the error entries should satisfy the following structure and requirements:

```
{
  "status": 500,
  "type": “urn:cytoscape:ci:(service):(service version):(resource):errors:(error #)”,
  "message": "The thing with the thing broke",
  "link": "/logresource",
}
```

* ```status``` is an HTTP status code.
* ```type``` is a unique, machine-readable URN, structured to indicate the service of the originating error as well as the resource name and a resource specific code. For example, the Cytoscape Diffusion app returns ‘urn:cytoscape:ci:diffusion-app:v1:diffuse:errors:1’ in this field if a network isn’t found while calling a resource the developer has labelled ‘diffuse’. Note that error# can be any alphanumeric value.
* ```message``` is a short human readable message indicating what broke.
* ```link``` is a link to a log resource, possibly with filters, that can offer more insight into the nature of the error.

Apps that themselves access services or libraries, such as Diffusion and nDEX, should read any errors received from those services and append them to any errors in their own response. When this is implemented it is easier to trace errors that involve multiple services or Apps.

For example, an App, while processing a request to a Cytoscape function, may access a service and receive a response that looks like the following:

```
{
	"data" : ...,
	"errors":[	
		{
			"status":"500",
			"type":"urn:cytoscape:ci:foo_service:v1:bar_resource:1",
			"message":"Error decoding token from stream, EOF",
			"link":"http://server.io/foo_service/log"
		}
	]
}
```

At this point, if the request to the App cannot succeed, the App should produce its own response with the service error, plus its own error, in the errors field. This response would look similar to the following:

```
{
	"data" : ...,
	"errors":[	
		{
			"status":"500",
			"type":"urn:cytoscape:ci:foo-service:v1:bar-resource:1",
			"message":"Error decoding token from stream, EOF",
			"link":"http://server.io/foo_service/log"
		},
		{	
			"status": 500,
			"type": "urn:cytoscape:ci:foo-app:v1:bar:1",
			"message": "Request to service failed",
			"link": "file:/Users/hodor/CytoscapeConfiguration/3/framework-cytoscape.log"
		}
	]
}
```

#### Example App

The [Diffusion App](https://github.com/idekerlab/diffusion) makes extensive use of the CIResponse and CIError models to deliver data and report errors.

## Error Handling

All App automation operations should return meaningful, human interpretable errors when they fail. Returning a stack trace, or worse, returning a generic 500 error with no information at all, should be avoided at all costs. The [CIResponse](#ciresponse) model was designed to coherently report errors, and the use of that model is strongly encouraged.