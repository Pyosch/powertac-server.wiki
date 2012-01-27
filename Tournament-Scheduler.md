[_up_](Backend-server-controller)

The idea behind tournament scheduler is to provide a simple, easy-to-use tool for creating tournaments and for running experiments on brokers. The tournament scheduler is a Java ServerFaces web application that provides a method for brokers to register for upcoming tournaments and communicate game specifics such as start time and logins to the brokers. The tournament scheduler also provides a way to run a series of experiments within controlled conditions to test brokers.

The tournament scheduler has various responsibities:

* Register brokers for upcoming tournaments
* Communicate authentication and start time information to brokers (via REST api)
* Set up groups of experiments with a high degree of control on game parameters (such as random seeds)
* Store locations of game logs from tournaments and experiments
* Provide easy to understand visualization of game winners for tournaments and experiments according to the game spec
* Provide visualization of games in-progress
* Communication with Jenkins to start the server, to clean up failed games, and to clean up successful games (via Jenkins REST api)


will work in coordination with the continuous integration server Jenkins 