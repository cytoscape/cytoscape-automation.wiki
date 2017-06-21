In many cases, it may be virtuous to add or improve a Cytoscape App's automation capabilities. 

With the wide variety of approaches available for adding functionality to Cytoscape through apps, the process of adding automation can involve many decisions. We have organized some of the major ones into the chart below. 

<img src="https://raw.githubusercontent.com/wiki/cytoscape/cytoscape-automation/resources/add_automation_chart.png" width="600">

The end result is automation that falls into three categories:
1. App is GUI Only
   * This kind of App is the least desirable for automation: either it is reliant on real-time GUI interaction, or it exposes no code or services that would enable automation.
2. Shimmed CyREST App
   * This App cannot be updated at the code level, possibly because the code is not public. However, it exposes some services to the OSGi context, such as TaskFactories, which we can improve the interface to by writing a JAX-RS shim, which adds Swagger documentation and could better manage parameters and output.
3. Automated App
   * The App is the most desirable kind of App for automation. Its code can be updated to add JAX-RS and Swagger Annotations, or to register TaskFactory instances as Commands. This gives ownership of the automation operations directly to the App developers. 

As we previously mentioned, there are many decisions to be made when considering the route we will take to adding automation to an app, and these will all be dependent on the unique situation that each app presents. To illustrate some of this process, we offer a case study of how automation was added to the Diffusion App. 
