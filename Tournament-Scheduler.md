[_up_](Deployment-configurations)

The idea behind Tournament Scheduler is to provide a simple, easy-to-use tool for creating tournaments and for running experiments on brokers. The Tournament Scheduler is a Java ServerFaces web application that provides a method for brokers to register for upcoming tournaments and communicate game specifics such as start time and logins to the brokers. The Tournament Scheduler also provides a way to run a series of experiments within controlled conditions to test brokers.

The Tournament Scheduler has various responsibities:

* Register brokers for upcoming tournaments
* Communicate authentication and start time information to brokers (via REST api)
* Set up groups of experiments with a high degree of control on game parameters (such as random seeds)
* Store locations of game logs from tournaments and experiments
* Provide easy to understand visualization of game winners for tournaments and experiments according to the game spec
* Provide visualization of games in-progress
* Communication with Jenkins as a [[Backend server controller]] to start the server, to clean up failed games, and to clean up successful games (via Jenkins REST api)

# Tournament Scheduler Installation

A complete guide to installing your own instance of the Tournament Scheduler is provided [here](Tournament-Installation). This guide provide specific step by step instructions for installation include tomcat 7 configuration and jenkins configuration.

# Broker Registration

In order for a broker to participate in a competition, the group wishing to submit a broker must register with the Tournament Scheduler. The registration process is a simple web form to provide basic information about your group and broker. Once registered with the Tournament Scheduler you will be provided with an authentication token that your broker will use to communicate with the Tournament Scheduler. A common REST api will be provided soon that details the broker to Tournament Scheduler communication details.

In the context of a tournament a broker will connect to the Tournament Scheduler via the common REST api and receive the information relevant to its next game such as:

* The URI of the server
* The start time of the game
* The timeout information to connect to the game
* The authorization token to use will connecting to the server for this game

Experiment communications are still being evaluated.

# Game Visualization

Once a game has begun, the Tournament Scheduler will provide a graphical visualization of the ongoing games to watched live. The visualization aspect will allow insight into the performance of the brokers relative to each other. The visualization will include all relevant game information.

Since there are potentially multiple servers running on a set of specific machines, the cleanest way to hook up visualizers to them is to load one visualizer for each machine that could run a game. Each visualizer must be configured with the URL of its server and the name of its queue (queue names must be hidden from brokers so they are not tempted to "listen in"), and the corresponding server must be configured to use a remote visualizer.

### Configuring the visualizer
Because the visualizer runs in a servlet context and cannot read a properties file (and because all the visualizers will be running the same war file), you configure the individual visualizers from the maven command line. To create a war, it's `mvn clean compile -DvisualizerService.serverUrl='server-url' -DvisualizerService.queueName='name-of-visualizer-queue' war:war`

### Configuring the server
There are two configuration options that must be set on the server to talk to a remote visualizer:

    server.visualizerProxyService.remoteVisualizer = true
    server.visualizerProxyService.visualizerQueueName = name-of-visualizer-queue

Note that it does not work to set remoteVisualizer = true for a bootstrap session, unless there's a visualizer waiting to suck up the data. In fact, this setting does not work in general without an active visualizer subscribed to the queue.

# Post Game 

After each game, the Tournament Scheduler will provide public temporary links to the game logs for analysis. The Tournament Scheduler will also indicate the scores and winning broker of the game.

# Post Tournament

The Tournament Scheduler will post the finishing places of all brokers on a tournament results page.

# Interaction with server and brokers

Here's a simple timing diagram that shows how a broker talks to the TS and server, and how the TS uses the backend controller to interface with the server

# Broker Login Page REST Api

To participate in tournaments, brokers will communicate with the Tournament Scheduler via a RESTful api. This page contains the specification for the api.


**REST Specification**

To make REST calls on the Tournament Scheduler, you will use the brokerLogin.jsp page, as the example below: 

> http://url.to.tournament.scheduler:8080/TournamentScheduler/faces/brokerLogin.jsp?authToken=asdf&requestJoin=2012Competition&type=json

**Required Parameters:**

* **authToken={your-broker's-authorization-token}** - This allows your broker to authenticate with the tournament scheduler and verify its identity. Keep this secret.
* **requestJoin={name-of-tournament-you-wish-to-join}** - When you sign up for a tournament you will be given an official name to place here. The tournament scheduler will keep track of a broker's games automatically.

**Optional Parameters:**

* **type={json|xml}** - Specify the format you wish the response from the tournament scheduler for this REST call.

![TS interaction](figures/server-control.png)
