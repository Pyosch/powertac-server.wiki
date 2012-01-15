The Power TAC server is a collection of configurable modules. The goal of this discussion is to arrive at a clear, consistent set of principles for how, when, and from where various configuration information is introduced to the server.

Here are some goals for an ideal configuration model:

* Information about what properties and behaviors are configurable should be readily accessible and understandable by all users who might have an interest in creating a non-standard configuration.
* Since the server is modular, configuration data sources should also be modular.
* Configurability should not introduce gratuitous duplication.

As of version 0.1.0 (December 2011), the server is configured by reading several configuration files:

1. The Spring config file `powertac.xml`, found in the classpath. In the development env, this is in server-main/src/main/resources. This file sets up Apache MQ, and injects configuration data into a number of specific class instances. For example, this is how the `timeslotPhase` value is set in the various service modules, thereby implementing the basic per-timeslot server activity cycle. This data clearly needs to be global to the server, rather than local to the individual services.
2. A properties file `server.properties`, also on the classpath. This is a properties-format file that sets basic competition parameters such as timeslot length, bootstrap length, etc.
3. A configuration file for household-customer.
3. A configuration file for factored-customer.
3. The bootstrap-data file.