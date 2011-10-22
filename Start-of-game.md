[_up_](Scenarios)

From a Broker's standpoint, a game starts when it has its [bootstrap data](Bootstrap-data) and [clock parameters](Time-management). This discussion describes a plan to get to that point.

## Overview
There are a number of things that have to happen before a game can start. The server process needs to configured and started. Bootstrap data for a game has to be generated. Brokers must log in. Bootstrap data must be distributed to brokers. Finally, a game can start. Multiple games can be run one after the other in a single process.

## Configure server
Server configuration is done with the Spring xml config file, and specifies the set of modules included in the server (such as the complement and configuration of customer models) along with potentially a number of parameters.

## Configure game
Once a server has started, or after the completion of a previous game, a new game can be configured. Given a web interface as on the Grails prototype, this configuration can be done by setting parameters in the Competition instance (the length of a game, for example) as well as in the PluginConfig instances for the various services (the tariff publication fee, for example).

## Generate bootstrap data
The need for and format of bootstrap data has been discussed several times, including [a discussion of load profiles](Load profiles), a [Nabble discussion on initial conditions](http://power-tac-developers.975333.n3.nabble.com/Initial-conditions-for-Power-TAC-simulation-td3396641.html), and a [more detailed writeup on initial conditions on the participant wiki](http://www.powertac.org/wiki/index.php/Game_Design). The primary complication is the need to generate bootstrap data once, offline, and then run multiple games with that same initialization. This initialization data would presumably include the random number generators as well as the load profiles, market prices, and weather data. Also, if it is being generated in a different process context from the actual game, the server configuration must be the same. We will assume that the bootstrap data is stored in a file.

Assuming we generate bootstrap data by running the simulator with the default broker as the only broker, there remain several subproblems:

* How does the simulator know that it is starting a bootstrap-generation process rather than a real simulation? It seems that this distinction must be made in CompetitionControlService, since that is where simulations are started.
* What, exactly, needs to be collected and stored as part of the bootstrap process?
* How is this data collected? 
* How is the data stored between the bootstrap simulation and the start of a game?
* Given a collection of several bootstrap datasets, how do we identify them?

### Content of a bootstrap dataset
There are several kinds of data needed in a bootstrap dataset. For Brokers, we need

* List of Customer models, with population, capabilities (consumption, production, electric vehicles, parameters for controllable loads/sources).
* For each model, production/consumption history for each timeslot in the bootstrap period.
* Weather reports for the bootstrap period, since weather may affect both production and consumption.
* Wholesale market prices for the net power supplied to the customers in each timeslot.

To enable the server to start a game that is a credible continuation of the bootstrap period, the CompetitionController will need

* The Competition instance, which includes the number of timeslots in the bootstrap period, and clock parameters including the simulation time at which the bootstrap period started.
* Some way to confirm that specific aspects of the current configuration are identical to the configuration that generated the bootstrap data. At a minimum, this includes the customer model configuration, the weather dataset being used, and the configuration of the gencos supplying the wholesale market. If all of this is determined by the content of PluginConfig instances, then that would be enough, as long as the PluginConfig instances of the various customer models that might be installed in the server are distinguishable.

## Load bootstrap data
We assume for the sake of simplicity that the complete set of bootstrap data can be loaded from a single file, or perhaps as the content of a single http PUT. It seems large for a single JMS message. So either the server needs to be given a reference to a file that it can find in its process environment, or it needs to be given the complete dataset as some sort of control message from the web-app.

Given the data, the server must first confirm that the current configuration is identical to the bootstrap config. This cannot be done simply by instantiating all the PluginConfig instances, because this will not guarantee that the server config is the same as the one that generated the bootstrap. Instead, it must first run the initialization process on all the InitializationService instances, and ensure that the set of PluginConfigs in the repo matches the set in the bootstrap data. The match must determine that the set of customer models and gencos in the repo is identical to the set in the bootstrap data. Once that determination is made, the instances in the repo can be replaced by the instances in the bootstrap data.

## Log in brokers
Once the server environment has been validated, brokers can be allowed to log in. In a tournament environment, it may make sense to do a simple handshake with the web-app after validation. The response from the web-app would then be the credentials of the brokers who are to be included in the upcoming simulation.

Given a set of broker credentials, or alternatively given the promiscuous login flag, brokers can be allowed to log in. But how do brokers know it's time?

## Start game