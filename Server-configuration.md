[_up_](Architecture)

The Power TAC server is a collection of configurable modules. The goal of this discussion is to arrive at a clear, consistent set of principles for how, when, and from where various configuration information is introduced to the server.

Here are some goals for an ideal configuration model:

* Information about what properties and behaviors are configurable should be readily accessible and understandable by all users who might have an interest in creating a non-standard configuration. This includes users who wish to create configurations by editing text files, those who wish to edit configurations through a simple web interface on the server, and those who wish to configure tournament or experimental games to be run at a later time.
* Since the server is modular, configuration data sources should also be modular.
* Configurability should not introduce unnecessary duplication. Ideally, the presence of a setter method with appropriate annotation and documentation would be enough. Otherwise, there is always the problem of keeping configurable code, documentation (including descriptions on web pages) and the config files in sync.
* Reasonable default values should be provided and documented. Ideally these are simply hard-coded to avoid duplication and extra work.
* A reasonable set of types for configuration values should be available, including String, integer and floating numbers, lists, and perhaps maps.
* Constraints on configuration values should be automatically communicated and applied to the extent possible.
* It should be possible to write expressions for configuration values that include the values of other
configuration values as variables.
* Configuration expressions should be able to create and configure new instances of domain types, such as Gencos.

As of version 0.1.0 (December 2011), the server is configured by reading several configuration files:

1. The Spring config file `powertac.xml`, found in the classpath. In the development env, this is in server-main/src/main/resources. This file sets up Apache MQ, and injects configuration data into a number of specific class instances. For example, this is how the `timeslotPhase` value is set in the various service modules, thereby implementing the basic per-timeslot server activity cycle. This data clearly needs to be global to the server, rather than local to the individual services.
2. A properties file `server.properties`, also on the classpath. This is a properties-format file that sets basic competition parameters such as timeslot length, bootstrap length, etc.
3. A configuration file for household-customer.
3. A configuration file for factored-customer.
3. The bootstrap-data file.
4. PluginConfig instances.

Clearly, neither the Spring context configuration nor simple Java properties files satisfies all our needs. [Apache commons configuration](http://commons.apache.org/configuration/index.html) comes closer, but by itself does not solve the duplication problem.