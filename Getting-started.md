# Getting started with the Java/Spring server

Setup information is also available for the older [Grails version of the server](Getting-started-Grails).

## Prerequisites

* Required software
   * JDK 1.6 or higher
   * Maven 2
   * git
* Optional software
   * A decent IDE, preferably one that knows how to work with Spring, AspectJ, and Maven. Most of us use the [Springsource tool suite STS](http://www.springsource.com/developer/sts), a packaged version of Eclipse.

## Recommended reading material

* Walls, _Spring in Action_, 3rd edition, Manning, 2011.
* [Git book](http://book.git-scm.com/)
* [Mockito documentation](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html)
* [Power TAC development standards and policies](Development-policies)

## Downloading the server
Note that this is for a development setup. In the near future the entire process will be automated with Maven for a user setup.

There are n git modules that are needed to run the server. The read-only URLs listed in dependency order; if you have a github account and want a read-write URL, it is an easy translation. For each one, you can download the code with `git clone url`.

* common: `git clone git://github.com/powertac/common.git`
* server-interface: `git clone git://github.com/powertac/server-interface.git`
* accounting: `git clone git://github.com/powertac/accounting.git`
* auctioneer: `git clone git://github.com/powertac/auctioneer.git`
* default-broker: `git://github.com/powertac/default-broker.git`
* distribution-utility: `git://github.com/powertac/distribution-utility.git`
* genco: `git://github.com/powertac/genco.git`
* household-customer: `git://github.com/powertac/household-customer.git` - note that this is not available as of 2011-10-25.
* powertac-server: `git://github.com/powertac/powertac-server.git` - make sure you get the `spring-master` branch, not the `master` branch. The spring-master branch is set as the default on github, but your fancy git gui may try to retrieve the master branch anyway. You can tell which branch you are using with `git branch` on the command line.

Once you have downloaded them to a directory of your choice, you need to go into your ide and import the projects. In STS, it's simply File->import.

## Building the server
If you have "Build Automatically" set in your STS projects, the server will already be built at this point. Otherwise you just have to tell STS to do the build. Alternatively, you can use maven to do the build - just run mvn compile in the powertac-server directory.

There have been some problems recently (as of late October 2011) with AspectJ errors when building with STS. If that happens, try building common outside of STS, using maven -- cd to common, do `mvn compile`.

## Running the server
The server runs the Power TAC simulation in two modes:

1. In "bootstrap" mode, the model runs for a period of time with only the default broker, and collects data on customer power usage, market prices, and weather. This data is saved to a file at the end of the bootstrap period.
2. In "sim" mode, the model loads a bootstrap data file and restores the model to its state at the end of the bootstrap period, then allows brokers to log in and sends them the bootstrap data before starting a simulation. The simulation literally starts at the end of the bootstrap period, so for example the first timeslot is not number 0, but the number of timeslots in the bootstrap period. Note that not all of the timeslot-related data is carried over from the bootstrap sim - for example, you cannot see the orderbooks from timeslots that completed in the bootstrap period.

Until we have a web-based gui to control the server, you can run it from the command line. The main class is `org.powertac.server.PowerTacServer`. It takes one command line argument, the name of a file containing a sequence of simulation specifications. See the javadoc on PowerTacServer for details on the format of this file. Two example control files are included - `config/bootstrap.txt` runs a single bootstrap sim and saves the bootstrap dump in `boot-data.xml`, while `config/sim.txt` runs a normal sim using the data from `boot-data.xml`.