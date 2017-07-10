Excellent API documentation is crucial to a user's ability to easily and successfully use Cytoscape Commands and Functions. Cytoscape enables users to discover and understand APIs (including your app's API) via the _Help --> Automation --> CyREST API_ and _Help --> Automation --> CyREST Command API_ menu items, both of which display Swagger documents in a browser. 

This page explains Cytoscape API conventions that app developers can use to produce Swagger document pages that in turn enable users to quickly understand and apply Cytoscape APIs. 

For each API, users benefit most if the documentation explains the purpose and context of the API, parameters that can be used, and results that can be returned. Swagger itself takes care of implementing the _Try it out!_ button that allows users to experiment with an API directly.

The audience for Swagger documents is both the new and expert user, with the new user trying to understand if and how the API can be used as a component of a specific workflow. The expert user will likely focus on the presence and form of specific parameters and return results. 

## Philosophy

In spirit, we model our documentation after the highly successful *NIX man pages, where every page has [standard layout and content](https://ss64.com/bash/dd.html):

* Command/Function name
* Narrative describing intended use and context
* List of parameters and meanings
* Return results
* Discussion of actual usage

Swagger allows pages to have a wide range of content, including virtually no content at all.

To position your apps (and Cytoscape Automation in general) to best serve users, we strongly recommend that app writers spend time developing meaningful and unambiguous content for each of these five categories, then packaging it using Swagger facilities as described below.

Combining this content with Swagger's availability, layout and "Try it now" button will enable users to spend time developing their workflows instead of trying to understand app Commands and Functions.

## App Tag Conventions

For the sake of organization in the Swagger UI, your app should be assigned a tag consisting of ```App: ``` followed by the actual name of the app. This Swagger tag enables Swagger to group pages for app operations under a single heading, thus making them easier to find.

A Java snippet from the Best Practices Sample App illustrates:

```java
@Api(tags="Apps: Best Practices")
@Path("/cyrestbestpractices/v1/classroom/")
public interface ClassroomResource {
   ...
}
```

These Swagger annotations produce the 'Apps: Best Practices' heading, as shown in the Swagger UI below:

<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/swagger_tag_conventions.png" width="600">

Individual app operations can be found by expanding the 'Apps: Best Practices' heading.

## Use Descriptive Fields in your Swagger Annotations

Being able to read a concise sentence or paragraph describing what an endpoint does is clearer than having to guess from its name or title. Swagger includes the option of using Markdown syntax to enhance the appearance of your documentation, which lets you use code snippets, text formatting, and HTTP links. There are several fields in Swagger's annotations that will appear prominently in the Swagger UI:

|Tag|Descriptive Fields|
|---|---|
|@ApiOperation|value,notes|
|@ApiParam|value|
|@ApiResponse|message|
|@ApiModel|value,description|
|@ApiModelProperty|value|

Note that Swagger tags all begin with ````@Api````, and Swagger uses them to construct page content. In addition, Swagger leverages JAX-RS tags (e.g., @Path, @Produces, @Consumes) to add HTTP-oriented content. This page describes the contribution of Swagger tags in page construction. JAX-RS tags' use and function are described in [Adding Automation to Existing Apps](./App-Developers:-Adding-Automation-to-Existing-Apps).

The following code two code snippets from the Best Practices Sample App demonstrate a few of these.

### Operation Annotations

App authors should us operation annotations to provide a narrative describing intended use and context of an endpoint, and the specifics of its use in practice. They apply to the endpoint in general, and not to specific parameters and results (called _models_, and described further below). For example: 

```java
@ApiOperation(
    value = "Replace the teacher",
    notes = "Replaces the classes teacher.\n\nYou can use this to 'edit' the teacher's information by replacing their entire record with a newer one.", 
    response=Person.class)
@Path("teacher")
@PUT
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public Person putTeacher(
    @ApiParam(value = "The new teacher data", required = true)
    Person teacher 
);
```
### Model Annotations

```java
@ApiModel(value="Person", description="Defines a person by name and age")
public class Person {
    @ApiModelProperty(value = "The persons's first name", example="Jeff")
    public String firstName;
    @ApiModelProperty(value = "The persons's last name", example="Winger")
    public String lastName;
    @ApiModelProperty(value = "The persons's age at the start of the semester", example="42")
    public int age;
}
```

The annotation above result in the Swagger UI operation shown below:

### Documented Swagger UI Operation
<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/swagger_notes.png" width="600">

## Use Models

Swagger can use POJOs to provide example JSON for input and output parameters. If your method returns a POJO (Plain Old Java Object), Swagger will use that POJO's class to generate a model for it, and that Model will appear in the Swagger UI. End users of your App's REST API will benefit from being able to see these models.

The two code snippets above, [Operation Annotations](#operation-annotations) and [Model Annotations](#model-annotations), indicate that the ```putTeacher``` operation uses the Person model, and then adds documentation and examples to that model.

As a result, the [Documented Swagger UI Operation](#documented-swagger-ui-operation) includes descriptions of the input and output, as well as common example values.

## Include sensible default Parameter example values

Swagger allows you to provide examples for fields inside your models using the ```example``` field in the ```@ApiModelProperty``` annotation. If possible, make these examples such that they will always be valid (the operation will always execute with them, regardless of the conditions). If you cannot ensure the validity of an example value, use one that a user can reasonably expect to see, and note the requirements in the ```value``` field of the ```ApiModelProperty``` annotation.

You can also limit the expected values to an explicit set by using the ```allowableValues``` field of the ```@ApiModelProperty``` annotation. Note that this will only be enforced by the Swagger UI, and your code must still account for all possible values.

## Use ```@ApiImplicitParams``` when Parameters cannot be Models 

It is possible to manually query the InputStream of the message body in JAX-RS instead of relying on Models. This can provide more advanced logic and efficient execution, but also makes it impossible for Swagger to introspect models for your input.

A Java snippet from CyREST demonstrates this:

```java
@POST
@Path("/{tableType}/columns")
@Consumes(MediaType.APPLICATION_JSON)
@ApiOperation(value="Create new column(s) in the table", notes="Creates a new, empty column in an assigned table.\n\n"
	 + "This resource can also accept an array of NewColumn objects to create multiple columns.")
	@ApiImplicitParams( value= {
			@ApiImplicitParam(value="New Column Info", dataType="org.cytoscape.rest.internal.model.NewColumn", paramType="body", required=true),
	})
	@ApiResponses ( value = {
			@ApiResponse(code=201, message="Column(s) createed"),
			@ApiResponse(code=412, message="Could not process column JSON")
	})
public Response createColumn(
	@PathParam("networkId") Long networkId, 
			@ApiParam(value="Table Type", allowableValues="defaultnode,defaultedge,defaultnetwork") 		
	@PathParam("tableType") String tableType,
			@ApiParam(hidden=true) final InputStream is) {
   ...
}
```

In cases such as these, it is advised to use the ```@ApiImplicitParam``` field of the ```@ApiOperation``` annotation to explicitly provide a model, as the above snippet demonstrates.

## Use ```@ApiOperation(response)``` when a Response can't be a Model

It is possible to manually construct Response objects in JAX-RS instead of relying on Models. This can provide more advanced logic to your responses, but also makes it impossible for Swagger to introspect models for your output.

A Java snippet from Diffusion illustrates this:

```java
@POST
@Produces("application/json")
@Consumes("application/json")
@Path("currentView/diffuse_with_options")
@ApiOperation(value = "Execute Diffusion Analysis on Current View with Options",
	notes = GENERIC_SWAGGER_NOTES,
	response = DiffusionAppResponse.class)
@ApiResponses(value = {@ApiResponse(code = 404, message = "Network or Network View does not exist", response = CIResponse.class)})
public Response diffuseWithOptions(@ApiParam(value = "Diffusion Parameters", required = true) DiffusionParameters diffusionParameters)
{
   ...
}
```

In cases such as these, it is advised to use the ```response``` field of the ```@ApiOperation``` annotation to explicitly provide a model, as the above snippet demonstrates.


