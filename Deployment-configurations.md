[_up_](Architecture)<br/>
To fulfill its research mission, the Power TAC server needs to be deployable in two different configurations: a Research configuration and a Tournament configuration. 

## Research deployment
The goal of the Research configuration is to support development of agents and server models (customers, markets, etc.) and to support empirical research. In this configuration, the server must be easily deployable on a desktop workstation, without requiring special privileges, and with minimal dependencies on other installed software, such as a database. In addition, this configuration must meet the following requirements:

* Single-simulation setup from a simple web interface.
* Optionally allow agent login without credentials.
* Visualizer support for at least one browser.

[[figures/system-research.png|alt=research configuration|align=center]]

## Tournament deployment
The tournament configuration is intended to support multi-round tournaments, with large numbers of visualizers.

[[figures/system-tournament.png|alt=tournament configuration|align=center]]