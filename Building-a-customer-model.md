A customer model for the Power TAC simulator must provide several capabilities:
* Initialize, with properties set by a configuration file.
* Simulate the model elements in each timestep.
* Record state transitions in the state log file.
* Record significant events in the trace log file.
* Evaluate and subscribe to tariffs.
* Save model state to the bootstrap record, and reload state at the start of a sim session.

## Examples
There are two example customer models that use the structure described here. 

One is the cold-storage warehouse model in the customer-models module. It models a small collection of large cold-storage facilities, treating them as consumers with configurable amounts of thermal storage. Stock is moved in and out of them, so outgoing stock reduces thermal mass, and incoming stock has to be cooled down. Weather affects thermal leakage, and therefore energy consumption. There is a residual power draw for lighting and other uses that is not affected by temperature.

The other is the electric-vehicle model in the ev-customer module. It represents a collection of individual electric vehicles of various types, owned by a population across a spectrum of social and economic circumstances, with a variety of activities that involve driving. They support vehicle-to-grid behavior, in which energy stored in the vehicle's battery can be delivered back into the grid. This model is more complex than the cold-storage model because many details of population sizes and vehicle types are randomly selected at initialization, and those choices as well as the states of individual vehicles must be propagated from the end of a boot session to the start of a sim session through the bootstrap record.

## Architectural context

The Power TAC simulation server is a [Spring application](Server structure), composed of a set of Spring "services" that are activated by various events, such as the arrival of messages or the passage of time. Power TAC is a [discrete-time simulation](Time-management), in which each "tick" represents one hour in the simulated world. Each tick is processed in a series of "phases" to ensure consistency. The wholesale market runs in phase 1, customer models run in phase 2, the balancing market runs in phase 3, the tariff market runs in phase 4, etc. The actual assignment of services to phases is controlled by the Spring configuration file in server-main/src/main/resources/powertac.xml.

Many of the features needed to construct customer models are accessed through Java annotations. For example, if a class is labeled as `@Domain`, its constructor will generate a record in the state log. If a field or setter method is labeled as `@ConfigurableValue`, it can be initialized from a configuration file with little or no code other than the annotation.

## Initialization



## Simulation

## Tariff selection

## Handling the bootstrap-sim boundary

## Logging