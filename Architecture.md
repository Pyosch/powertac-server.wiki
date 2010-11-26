## [[Server Communication]]
Overview of existing command objects that specify the posibble actions of the broker agents and the inter- and intra-communication of the server. 

##[[Time management]]
The CompetitionController triggers TimeslotStatusCommands that represent the current point in time and are sent to all respective entities.

##[[Tariffs and Contracts]]
Tariffs are published, revoked and updated by the brokers. Customers can subscribe or negotiate a published tariff. A subscribed tariff is a contract and lasts one or more days. The accounting service is responsible for storing tariffs and logging contract relationships.