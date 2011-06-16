[_up_](Architecture)<br/>
The Power TAC server is built on the Grails application framework, using a minimal skeleton application that delegates virtually all activities to a set of plugins. The set of plugins and their dependencies is shown below.

[[classDiagrams/ServerComponents.png|alt=server components|align=center]]

Here is a topological sort of plugin dependencies as of Release 0.3, mid-June 2011:

1. powertac-random-0.2, powertac-common-0.10, powertac-db-stuff-0.3.0, powertac-style-0.2
2. powertac-server-interface-0.2, powertac-web-app-0.1, powertac-demo-agent-grails, powertac-weather-server
3. powertac-accounting-service-0.4, powertac-genco-0.2, powertac-household-customer-0.2, powertac-visualizer-0.1, powertac-physical-environment-0.1
4. powertac-auctioneer-pda-0.2, powertac-default-broker-0.2, powertac-distribution-utility-0.1
5. powertac-server

We now briefly describe the purpose of each of these plugins:

## competition-control
Responsible for startup, coordination, and shutdown of the server and its components. Coordination responsibilities include sequencing the timeslot cycle, and sequencing the daily tariff-market cycle. Because this module is central the simulation, and because there is little chance of alternate competition controls being built, this is not packaged as a plugin, but will be part of the base server package.

*Activation:* This is an autonomous component, running in its own thread to start the game. The per-timeslot behaviors may run in threads initiated by the TimeService. The competition-controller will not receive messages, but will certainly send
messages through the broker-proxy, such as the initialization messages needed by Brokers at the beginning of a game.

## powertac-common
Contains the domain model, including all the serializable types that are exchanged between broker agents and the server.

*Activation:* Some elements of this plugin have significant behavioral components, such as Tariff and associated classes. All behavior in this plugin is invoked by method calls from other plugins. Some elements of this plugin, such as TariffSubscription, do database insertions and updates.

## server-interface
Contains interface definitions for the replaceable server plugins (AccountingService, Customer, DistributionUtility, etc.) along with a set of exceptions that can be used to communicate failures between server components. However, exceptions can be problematic in a decoupled environment like the server. See the [page on logging and exception handling](Logging-and-exception-handling) for details.

*Activation:* There are no active components in this plugin, although it may make sense to implement abstract versions of some types here. An example might be Customer. In this case, activation would be through the plugin that extends the abstract type.

## customers
Multiple customer plugins are supported, all of which must implement the Customer interface from server-interface. These are the customer models. In order for this to work, each must use a different package name for its implementation classes. 

Individual Customer implementations are of two types: individual customers (typically large industrial, institutional, or government entities), and customer populations that have some common characteristics, such as suburban families, or urban apartment-dwellers. Customers must participate in the timeslot cycle by generating their power production and consumption quantities, based on weather and tariff terms, and reporting production and consumption through the corresponding TariffSubscription instances (part of the common component). They participate in the tariff-market cycle by inspecting available tariffs, and potentially switching their subscriptions.

*Activation:* Customer plugins are activated by method calls, presumably originating as part of the per-timeslot activities of the competition-controller. They do not receive or originate messages directly; all their interactions are through the APIs of other plugins (such as the weather-service) and through Tariffs and TariffSubscriptions.

## accounting-service
Provides accounting services in support of other components. Cash accounting including customer billing and payments, tariff publication fees, market settlements, interest on debt, and credits and debits related to taxes and incentives. Market position accounting tracks the current commitments in the wholesale market for each broker. This is needed by the Distribution Utility to run the balancing process in the current timeslot.

*Activation:* Activated once/timeslot by the competition-controller, at which point it queries the database for unprocessed transactions -- these are transactions with timestamps newer than the last transactions it processed. Once processed, transactions related to specific brokers will be forwarded to brokers through the broker-proxy, along with a bank statement.

<strike>This is a message-driven component. All activation will be driven by incoming transaction messages.</strike>

## tariff-market
Receives, validates, and stores new tariffs, enforces tariff validity rules. Generates transactions to represent tariff publication and other fees. Broadcasts new tariff offerings to all brokers. Receives and processes rate updates for variable-rate tariffs.

*Activation:* Operates synchronously, driven by calls on its API, primarily from the broker proxy and customer models. Does not participate in either the timeslot or daily cycles. Serves the default tariff(s). API allows retrieval of the default tariff for a particular PowerType by other components, as well as standard queries needed by customers to retrieve relevant, non-expired tariffs for evaluation.

## tax-authority
Implements tax and incentive schemes. 

*Activation:* Participates in server activities only through its API.

## distribution-utility
Responsible for power distribution (which brokers must pay for) and for running the balancing process in the current timeslot. Most balancing schemes are expected to make use of a balancing-market.

*Activation:* This component is activated by the competition-controller as part of the per-timeslot activities.

## wholesale-market
Combines day-ahead and intra-day markets for trading power with wholesale providers and customers. Opens and closes timeslots for trading. 

*Activation:* This plugin is driven by incoming messages on its API, primarily from the broker-proxy. The resulting transactions are posted to accounting through its API. Timeslot open/close notifications are sent through the broker-proxy. Position update messages are generated by accounting and sent to the broker-proxy.

## balancing-market
Models the real-time or ancillary services markets for real-time balancing.

*Activation:* Depending on market structure and rules, may receive incoming bids from brokers. Market clearing is synchronous, driven by an API called by the distribution-utility. Resulting transactions are posted to the database, and balancing actions are posted to the database (where customers may retrieve them) and forwarded to brokers through the broker-proxy.

## market-data-service
Provides brokers with market data at the beginning of the game, and in each timeslot. At initialization, this includes:

* number and identities of brokers;
* historical consumption and production data;
* historical weather data;
* customer population data, including number of households and other customers of various types, amount of solar, wind, EV, etc.;
* simulation clock parameters

In each timeslot, this includes:

* overall consumption and production;
* weather reports;
* weather forecasts, once every 24 hours;
* published, expired, and withdrawn tariffs from other brokers;
* clearing prices for each open timeslot in wholesale market;
* uncleared bids for each open timeslot in wholesale market (optional?)
* clearing price for balancing market;
* final balancing accounting

*Activation:* triggered by Competition Controller once per timeslot.

## market-liquidity-service
Models external players in the wholesale market. In most cases this will be a proxy for an external data source that contains market bid history for some real-world market. 

*Activation:* Markets will access this information through an API, defined in server-interface.

## weather-service
Provides weather forecasts and current-hour weather conditions. Some customer models will use this information to influence energy consumption (temperature, for example), and production (wind speed, sky cover). Brokers who have subscribed customers that are weather-sensitive will also need this data to predict production and consumption. In most cases, this component will be a proxy for an external data source containing real-world weather and forecast history data.

*Activation:* Customer instances will retrieve weather reports and weather forecasts through the WeatherService API, defined in server-interface. The same data will be serialized and sent to Brokers as messages by the broker-proxy, in response to an API call from the competition-controller. Forecasts will make predictions for the following 48 hours. Updated forecasts will be sent (or available through the API) every 24 hours, at midnight.

## broker-proxy
Receives messages from brokers and forwards them to server elements through API calls. Receives messages from server elements through its API (sendToBroker and broadcast) and forwards them to brokers.

*Activation:* A thread receives incoming messages and forwards them into the server. Outgoing messages arrive by API calls, but the API need not block waiting for the messages to be sent.

## visualizer-proxy
Gathers data for the visualizer through database queries and API calls, forwards results to the visualizer.

*Activation:* TBD, possibly responds to REST calls from the visualizer.