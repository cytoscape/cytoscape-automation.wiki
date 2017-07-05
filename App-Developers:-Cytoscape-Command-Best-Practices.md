When developing Apps that enable automation, observing best practices in coding and design can greatly improve the accessibility of that automation, its interaction with other Apps and services, and aid in tracing any errors during testing and in runtime.

This page documents best practices for App developers who are enabling automation features as Cytoscape Commands. For Cytoscape Functions, see [JAX RS Best Practices](./App-Developers:-JAX-RS-Best-Practices) for and [Swagger Best Practices](./App-Developers:-Swagger-Best-Practices).

## Command Namespaces

The namespace you choose for your command via the ```ServiceProperties.COMMAND_NAMESPACE``` property should succinctly and uniquely describe its place among all other commands. For example, all _layout_ commands are registered with the _layout_ namespace. 

## Non-UI Tunables

## Documentation

