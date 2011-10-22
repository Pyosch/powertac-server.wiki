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

## Load bootstrap data

## Log in brokers

## Start game