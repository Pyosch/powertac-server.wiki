[_up_](Architecture)<br/>
The Power TAC server is built on the Grails application framework, using a minimal skeleton application that delegates virtually all activities to a set of plugins. The set of plugins and their dependencies is shown below.

[[classDiagrams/ServerComponents.png|alt=server components|align=center]]

We now briefly describe the purpose of each of these plugins:

## powertac-common
Contains the domain model, including all the serializable types that are exchanged between broker agents and the server.

## server-interface
Contains interface definitions for the replaceable server plugins (AccountingService, Customer, DistributionUtility, etc.) along with a set of exceptions that can be used to communicate failures between server components.

## competition-controller
Responsible for startup, coordination, and shutdown of the server and its components. Coordination responsibilities include sequencing the timeslot cycle, and sequencing the daily tariff-market cycle.

## customers
Multiple customer plugins are supported, all of which must implement the Customer interface from server-interface. These are the customer models. In order for this to work, each must use a different package name for its implementation classes. 

Individual Customer implementations are of two types: individual customers (typically large industrial, institutional, or government entities), and customer populations that have some common characteristics, such as suburban families, or urban apartment-dwellers. Customers must participate in the timeslot cycle by generating their power production and consumption quantities, based on weather and tariff terms, and reporting production and consumption through the corresponding TariffSubscription instances (part of the common component). They participate in the tariff-market cycle by inspecting available tariffs, and potentially switching their subscriptions.

## accounting-service
Provides accounting services in support of other components, including customer billing and payments, market settlements, and credits and debits related to taxes and incentives.

## tariff-market
Receives, validates, and stores new tariffs, enforces tariff validity rules. Generates transactions to represent tariff publication fees. Operates asynchronously, does not participate in either the timeslot or daily cycles. Generates and serves the default tariff(s). 

## tax-authority
Implements tax and incentive schemes. Participates in server activities only through its API.

## distribution-utility
Responsible for power distribution (which brokers must pay for) and for running the balancing process in the current timeslot. Most balancing schemes are expected to make use of a balancing-market.

## forward-market
Combines day-ahead and intra-day markets for trading power with wholesale providers and customers.

## balancing-market
Models the real-time or ancillary services markets for real-time balancing.

## market-liquidity-service
Models external players in the wholesale market. In most cases this will be a proxy for an external data source that contains market bid history for some real-world market. Markets will access this information through an API, defined in server-interface.

## weather-service
Provides weather forecasts and current-hour weather conditions. Some customer models will use this information to influence energy consumption (temperature, for example), and production (wind speed, sky cover). Brokers who have subscribed customers that are weather-sensitive will also need this data to predict production and consumption. In most cases, this component will be a proxy for an external data source containing real-world weather and forecast history data.

Customer instances will retrieve weather reports and weather forecasts through the WeatherService API, defined in server-interface. The same data will be serialized and sent to Brokers. Forecasts will make predictions for the following 48 hours. Updated forecasts will be sent (or available through the API) every 24 hours, at midnight.