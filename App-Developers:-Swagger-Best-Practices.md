## App Tag Conventions

Apps should be given a single, correctly formatted Swagger tag, starting with the ```App: ``` prefix, and containing the App's unique name. This helps keep Apps grouped together in the Swagger UI and makes specific App operations easier to find.

A Java snippet from the Diffusion App illustrates:

```java
@Api(tags = {"Apps: Diffusion"})
@Path("/diffusion/v1/")
public class DiffusionResource {
   ...
}
```

## Use Implementation Notes for more complex Operations

## Document Parameters

## Use Models

### Overriding Message Bodies

It is possible to manually query the InputStream of the message body in JAX-RS instead of relying on Models. This can provide more advanced logic and efficient execution, but also makes it impossible for Swagger to introspect models for your input.

In cases such as these, it is advised to use the ```@ApiImplicitParam``` field of the ```@ApiOperation``` annotation to explicitly provide a model.

A Java snippet from CyREST illustrates this:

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

### Overriding Responses

It is possible to manually construct Response objects in JAX-RS instead of relying on Models. This can provide more advanced logic to your responses, but also makes it impossible for Swagger to introspect models for your output.

In cases such as these, it is advised to use the ```response``` field of the ```@ApiOperation``` annotation to explicitly provide a model.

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

## Where possible, include default Parameter example values that always allow an Operation to execute

For some 