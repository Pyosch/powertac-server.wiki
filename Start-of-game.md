[_up_](Scenarios)
From a Broker's standpoint, a game starts when it has its [bootstrap data](Bootstrap-data) and [clock parameters](Time-management). This discussion describes a plan to get to that point.

## Overview
There are a number of things that have to happen before a game can start. The server process needs to configured and started. Bootstrap data for a game has to be generated. Brokers must log in. Bootstrap data must be distributed to brokers. Finally, a game can start.

### Server configuration
Server configuration is done with the Spring xml config file, and specifies the set of modules included in the server (such as the complement of customer models) along with potentially a number of parameters.