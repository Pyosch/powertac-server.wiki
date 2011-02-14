[_up_](Architecture)<br/>
The Power TAC server is built on the Grails application framework, using a minimal skeleton application that delegates virtually all activities to a set of plugins. The set of plugins and their dependencies is shown below.

[[classDiagrams/ServerComponents.png|alt=server components|align=center]]

We now briefly describe the purpose of each of these plugins:

## powertac-common
Contains the domain model, including all the serializable types that are exchanged between broker agents and the server.

## server-interface
Contains interface definitions for the replaceable server plugins (AccountingService, Customer, DistributionUtility, etc.) along with a set of exceptions that can be used to communicate failures between server components.

## competition-controller
Responsible for startup, coordination, and shutdown of the server and its components.

## customers
Multiple customer plugins are supported, all of which must implement the Customer interface from server-interface. These are the customer models. In order for this to work, each must use a different package name for its implementation classes.

## accounting-service
Provides accounting services in support of other components, including customer billing and payments, market settlements, and credits and debits related to taxes and incentives.

## tariff-validator
Enforces tariff validity rules.

## tax-authority
Implements tax and incentive schemes.

## distribution-utility
Responsible for power distribution (which brokers must pay for) and for running the balancing process in the current timeslot. Most balancing schemes are expected to make use of a balancing-market.

## forward-market
Combines day-ahead and intra-day markets for trading power with wholesale providers and customers.

## balancing-market
Models the real-time or ancillary services markets for real-time balancing.

## market-liquidity-service
Models external players in the wholesale market. In most cases this will be a proxy for an external data source that contains market bid history for some real-world market.

## weather-service
Provides weather forecasts and current-hour weather conditions. Some customer models will use this information to influence energy consumption (temperature, for example), and production (wind speed, sky cover). Brokers who have subscribed customers that are weather-sensitive will also need this data to predict production and consumption. In most cases, this component will be a proxy for an external data source containing real-world weather and forecast history data.