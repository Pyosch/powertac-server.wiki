Overview and general requirements for the Power TAC software components are listed in the [Architecture section of the Power TAC public wiki](http://www.powertac.org/wiki/index.php/Power_TAC_Architecture).

## [Deployment configurations](Deployment-configurations)
The server can be operated in two different deployment configurations: a research configuration, and a tournament configuration.

## [Server structure](Server-structure)
Core entities of the Power TAC environment with their dependency relationships and responsibilities.

## [[Server Communication]]
Communication between the Server and Broker agents is by exchange of "command" instances, packaged as payloads in messages transported via ApacheMQ. 

## [Logging and Exception handling](Logging-and-Exception-handling)
What gets logged, and how are logfiles managed? What exceptions are we using, which ones are recoverable, how does the server recover from exceptions, and where are they raised and handled?

## [Visualizer architecture](Visualizer-architecture)
Game visualizer overview, technology overview and description.

## [[Time management]]
How simulation time is measured and managed.

## [[Tariffs and Contracts|Tariff-representation]]
Tariffs are published and revoked by the brokers. Customers can subscribe or negotiate a published tariff. A subscribed tariff is a contract and lasts one or more days. As the accounting service is responsible for storing tariffs and logging contract relationships it acts as an intermediary entity between brokers and customers.

## [[Controllable capacity]]
Also known as "Demand-Side Management." Customers may have some portion of their consumption, production, or storage capacity that can be remotely controlled by the DU for balancing purposes, or by a Broker for cost reasons. 

## [Server configuration](Server-configuration)
How the server is configured, how configuration information is represented and communicated to the server.

## [Customer model structure](Customer-model-structure)
Structure and operation of customer models. There's also [information on specific customer models](Customer-models).

## [R-language Broker](R-broker)
Ideas for implementing a broker framework in the R language.

## [Scenarios](Scenarios)
A collection of operational scenarios to help clarify and understand how the server works.

## [Server roles and database tables](Role Concept)
**NOTE:** This applies only to the Grails prototype server. Associations between major server roles and database tables.
