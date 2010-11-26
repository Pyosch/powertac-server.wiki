## [[Role Concept]]
Core entities of the Power TAC environement

## [[Server Communication]]
Inter- and intra-communication of the server is conducted by exchanging command objects between the entities. The posibble actions of broker agents are defined by the accessible command objects.

## [[Domain model]]
Only the accounting service is permitted to write domain class entries to the database. All other entities should preferably be provided with command objects.

##[[Time management]]
The CompetitionController issues [[TimeslotCommands|TimeslotCommand]] that serve as the basis for any time scheduling in the competition.

##[[Tariffs and Contracts]]
Tariffs are published, revoked and updated by the brokers. Customers can subscribe or negotiate a published tariff. A subscribed tariff is a contract and lasts one or more days. As the accounting service is responsible for storing tariffs and logging contract relationships it acts as an intermediary entity between brokers and customers.