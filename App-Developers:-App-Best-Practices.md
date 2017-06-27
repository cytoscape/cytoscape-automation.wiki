## App Resource Paths

The ```@Path``` annotation in JAX-RS and the path structure of your resources in an automated App are important considerations when deciding how your App is to be presented and integrated with other Apps and automation APIs.

### Uniqueness

The paths you choose for your resources should be unique in the CyREST API; a path to any of your resources should not map to any existing path in CyREST, including the paths of other Apps. Violating this requirement could result in resources not being registered, or throwing runtime errors. A simple way to satisfy the uniqueness requirement is to use the best practice of making your App's namespace unique. For example, the [CyREST Best Practices Sample App](https://github.com/cytoscape/cytoscape-automation/tree/master/for-app-developers/cy-automation-cy-rest-best-practices-sample) uses the namespace cyrestbestpractices as the root of all its paths).

### Versioning

Since REST APIs may change in future implementations, it is good practice to ensure that future versions of your REST resources can co-exist with the resources you've implemented in the present day. A best practice for ensuring this is to include a version number in your resource (v1 for example). This way, you can add new resources under a new version (v2 for example) and still use the same path elements without breaking existing API contracts (a resource v2/classroom/teacher can change its functionality without impacting v1/classroom/teacher).