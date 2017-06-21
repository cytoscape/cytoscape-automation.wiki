In many cases, it may be virtuous to add or improve a Cytoscape App's automation capabilities. 

With the wide variety of approaches available for adding functionality to Cytoscape through apps, the process of adding automation can involve many decisions. We have organized some of the major ones into the chart below. 

<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/add_automation_chart.png">

The end result is automation that falls into three categories:
1. App is GUI Only
   * This kind of App is the least desirable for automation: either it is reliant on real-time GUI interaction, or it exposes no code or services that would enable automation.
2. Shimmed CyREST App
   * This App cannot be updated at the code level, possibly because the code is not public. However, it exposes some services to the OSGi context, such as TaskFactories, which we can improve the interface to by writing a JAX-RS shim, which adds Swagger documentation and could better manage parameters and output.
3. Automated App
   * The App is the most desirable kind of App for automation. Its code can be updated to add JAX-RS and Swagger Annotations, or to register TaskFactory instances as Commands. This gives ownership of the automation operations directly to the App developers. 

As we previously mentioned, there are many decisions to be made when considering the route we will take to adding automation to an app, and these will all be dependent on the unique situation that each app presents. To illustrate some of this process, we offer a case study of how automation was added to the Diffusion App. 

## App Automation Case Study: Diffusion

The [Diffusion App](http://apps.cytoscape.org/apps/diffusion) allows users of Cytoscape to interact with the Diffusion service to analyze networks. The current code for this app resides in [this GitHub repository](https://github.com/idekerlab/Diffusion).

For the purpose of studying how automation is added, we will use two snapshots of the repository, which be can referenced if necessary with the following links:

* [Before Automation](https://github.com/idekerlab/Diffusion/tree/98f96958c52be05154d5bbd2c1cd0e1f157f509c)
* [After Automation](https://github.com/idekerlab/Diffusion/tree/0ec3cef81b8c0f0f6b271cbdc278620fe5ed31fa)

### Identifying Automatable Operations

The primary functionality of the Diffusion App is accessed through the ```Diffuse``` sub-menu that appears when a popup menu is opened in a Cytoscape Graph View. The two submenu items, ```Selected Nodes``` and ```Selected Nodes with Options``` execute the necessary query to the Diffusion service, and when results are returned, a result panel is shown to aid in analyzing them.

We chose to automate the functionality of selecting either the ```Diffuse-->Selected Nodes``` or ```Diffuse-->Selected Nodes with Options``` menu items. These would add useful data to the graph, and their results could be passed on to the caller for further analysis in R or Python, going beyond the functionality offered by the output panel.

### Exploring Existing Operations

The original implementation of Diffusion exposed two TaskFactory implementations to perform our two operations: ```DiffuseSelectedTask.java``` and ```DiffuseSelectedWithOptionsTask```. The App author had implemented these with ```Tunable``` annotations, making them relatively simple to add as Commands. By registering them as Commands, we were able to quickly add them to CyREST Command API, as demonstrated in the code snippet below:

```java
...

diffusionTaskFactoryProps.setProperty(COMMAND_NAMESPACE, "diffusion");
diffusionTaskFactoryProps.setProperty(COMMAND, "diffuse");
diffusionTaskFactoryProps.setProperty(COMMAND_DESCRIPTION, "Execute Diffusion on Selected Nodes");

...

wOptsProps.setProperty(COMMAND_NAMESPACE, "diffusion");
wOptsProps.setProperty(COMMAND, "diffuse_advanced");
wOptsProps.setProperty(COMMAND_DESCRIPTION, "Execute Diffusion with Options");

...

```

This made our endpoint available, and accessible via the ```GET /v1/commands/diffusion/diffuse``` and ```GET /v1/commands/diffusion/diffuse_advanced``` paths.

### Improving Input and Output

One limiting aspect of the previous implementation was that ```DiffuseSelectedTask``` and ```DiffuseSelectedWithOptionsTask``` offered no feedback to the Command Line or REST caller. The data produced by the each operation was saved to columns in the node table. To improve this, ```DiffuseSelectedTask``` was expanded to store the names of the new columns, and return them via the ```getResults(Class)``` method of the ```ObservableTask``` interface.

```java
@Override
public <R> R getResults(Class<? extends R> type) {
    if (type.equals(String.class))
    {
        return (R)(diffusionResultColumns != null ? "Created result columns: ("+diffusionResultColumns.heatColumn+"),("+diffusionResultColumns.rankColumn+")" : "No result columns available");
    }
    else if (type.isAssignableFrom(DiffusionResultColumns.class)){
        return (R) diffusionResultColumns;
    }
    return null;
}
```

Take note that ```DiffusionResultColumns``` is a very basic POJO. This was a deliberate choice; structuring the object this way would allow us some options if we chose to use JAX-RS later on.

### Improving the User Experience

Exposing our TaskFactories as commands and offering usable feedback for users was a definite improvement, however, the documentation exposed to users was less informative than we wanted. The state of the documentation at this point is illustrated in the Swagger UI shown below:

<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/diffusion_command_swagger.png">

The decision was then made to make a wrapper for both TaskFactories annotated with JAX-RS and Swagger. This would allow us to provide documentation via Swagger, and to better structure the input and the output. This wrapper and its supporting classes were created in the new ```org.cytoscape.diffusion.rest``` package. The ```DiffusionResource``` class provided the JAX-RS resource, ```DiffusionTaskObserver``` helped observe the execution of the existing tasks, and ```DiffusionParameters``` and the previously mentioned ```DiffusionResultColumns``` provided models for input parameters and output data.

The results of these changes were a set of REST operations that had well defined and documented functionality, parameters, and output. The Swagger UI for one of those operations is included below.

<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/diffusion_swagger.png">





### Improving Documentation via Swagger

The ```DiffusionResource``` class contains many Swagger annotations, which allow us 




 
