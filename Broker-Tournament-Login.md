## Brokers and the Tournament Scheduler 

The latest version of the PowerTac Sample Broker contains the BrokerTournamentService which will handle all of the communication to login to a simulation via the Tournament Scheduler. Essentially this service will attempt to login to the tournament scheduler and one of three things can happen:

1. The Tournament Scheduler has not yet started your next game, this will cause the BrokerTournamentService to spin for a certain amount of time before it automatically tries to login again.

2. The Tournament Scheduler has started your next game, this will cause the BrokerTournamentService to return the jmsUrl that you should connect to join the game.

3. The Tournament Scheduler does not have you registered for any tournaments or games, this will cause the BrokerTournamentService to shutdown the broker. (Make sure that you are registered)


## To Set Up Your Broker for a Competition

1. Create a login in the Tournament Scheduler 

2. Navigate to your account page.

[[ts-installation/brokerlogin/AccountPage.png|align=center|width=600]]

3. Create a broker name authorization token pair.

[[ts-installation/brokerlogin/AddBroker.png|align=center|width=600]]

[[ts-installation/brokerlogin/AddedBroker.png|align=center|width=600]]

3. Modify local broker properties file.

[[ts-installation/brokerlogin/SampleProperties.png|align=center|width=600]]


## Running your broker

If the properties options are set, the broker will automatically attempt to login. Type the following command:

mvn exec:exec
