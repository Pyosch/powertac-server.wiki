The latest version of the PowerTac Sample Broker contains the BrokerTournamentService which will handle all of the communication to login to a simulation via the Tournament Scheduler. See below for instructions to modify an existing broker to work in this environment.

Essentially this service will attempt to login to the tournament scheduler and one of three things can happen:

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

If the properties options are set correctly, the broker will automatically attempt to login. Details on the use of the broker's command-line arguments are included in the README file that comes with the sample-broker package. For a tournament login, you need to specify either a duration or a repeat-count so the broker will play in repeated games without manual intervention. To get the broker to play 50 games before stopping, the command is

```
mvn exec:exec -Dexec.args="--repeat-count 50"
```

## Modifying an existing broker to work with the Tournament Scheduler
As of 21 May 2012, the sample broker contains the necessary code to log in as described above. You can [pull it from github](../../sample-broker), or you can [grab the source bundle](https://github.com/downloads/powertac/powertac-server/sample-broker-0.6.0-SNAPSHOT.tgz). The changes from an earlier sample broker are in four places:

* There is a new module `org.powertac.samplebroker.core.BrokerTournamentService`.
* There is a new `pom.xml` file. If you have not modified `pom.xml`, you can use the one in the source bundle, otherwise you can [see what was changed](https://github.com/powertac/sample-broker/commit/1db34cd3fed185f219dc576e772694d3063f622c).
* There are four additional properties settings in the `broker.properties` file. Three of these will need to be set up for the specific competition.
* There are a few changes to `org.powertac.samplebroker.core.PowerTacBroker`. Assuming you have not changed this file in your broker, you can use the one in the source package; otherwise you can [see what changed](https://github.com/powertac/sample-broker/commit/c85dbfa4b8271e0bc377c59c0faa1e86e62e6a76#diff-2). There is also a [second change](https://github.com/powertac/sample-broker/commit/5ce5f31fe77a97b39aa6caf207ea7afd96e9964a).