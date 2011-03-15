Overview and general requirements for the Power TAC software components are listed in the [Architecture section of the Power TAC public wiki](http://www.powertac.org/wiki/index.php/Power_TAC_Architecture).

## [Deployment configurations](Deployment configurations)
The server can be operated in two different deployment configurations: a research configuration, and a tournament configuration.

## [Server structure](Server structure)
Core entities of the Power TAC environment with their dependency relationships and responsibilities.

## [[Server Communication]]
Communication between the Server and Broker agents is by exchange of "command" instances, packaged as payloads in messages transported via ApacheMQ. 

## [Logging and Exception handling](Logging-and-Exception-handling)
What gets logged, and how are logfiles managed? What exceptions are we using, which ones are recoverable, how does the server recover from exceptions, and where are they raised and handled?

## [Visualizer architecture](Visualizer-architecture)
Game visualizer overview, technology overview and description.

## [Server roles and database tables](Role Concept)
Associations between major server roles and database tables.

## Time management
The CompetitionController sets up the TimeService to keep simulation time. Other entities can retrieve the current time, or can post actions to be executed at a later time. Several convenience constants are also provided, such as HOUR, DAY, and WEEK. Simulation time is derived from system time by a simple formula, so the parameters can be communicated to brokers, who may then keep their own time. This will keep server and brokers synchronized within milliseconds as long as all platforms are running ntp.

Time is represented as milliseconds since epoch in the UTC timezone, as in Unix/Linux. For convenience in representation, we use the joda.org time library. The basic type used to represent absolute time is org.joda.time.Instant. To see some examples of time representation, see org.powertac.common.TimeServiceSchedTest, under test/integration in the powertac-common repo.

##[[Tariffs and Contracts|Tariff-representation]]
Tariffs are published and revoked by the brokers. Customers can subscribe or negotiate a published tariff. A subscribed tariff is a contract and lasts one or more days. As the accounting service is responsible for storing tariffs and logging contract relationships it acts as an intermediary entity between brokers and customers.

## [Scenarios](Scenarios)
A collection of operational scenarios to help clarify and understand how the server works.