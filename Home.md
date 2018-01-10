# Welcome to the Power TAC Server Wiki

## Introduction
This space is for managing the development of the server for the Power TAC competitive simulation. Please feel free to add material to existing pages or to create new pages. 

This space is for discussing and communicating design and implementation details of the server. At the [[powertac.org|http://www.powertac.org]] site you will find an overview and public wiki that is primarily focused on the needs of potential participants. 

## Resources
* **Specification**: [2016 Power TAC game specification](http://papers.ssrn.com/sol3/papers.cfm?abstract_id=2714236).
* **Issues**: We use the [powertac-server issue-tracker](../issues) for tracking issues across all elements of the project. All other modules should have their issue-trackers disabled; if some do not, it's a mistake.
* **Discussions**: Please subscribe to the developers mailing list at [[http://power-tac-developers.975333.n3.nabble.com/]].
* **Papers**: Can be found at [[http://www.powertac.org]].
* **Data**: Ryan and Erik have written up info on accessing public [[weather data|Weather-Data-Instructions]] and [[wholesale price data|Energy-Price-Data-Instructions]].
* **Javadoc**: We generate documentation on the Minnesota Jenkins CI server. Both the sample broker use the server use the core module. Note that the common package has a bit more content in the server version, because the server-interface module adds some server-specific content to the that package.

    * [Core](https://tac-ci.cs.umn.edu/job/powertac-core/ws/target/site/apidocs/index.html)
    * [Sample Broker](https://tac-ci.cs.umn.edu/job/sample-broker/ws/target/site/apidocs/index.html)
    * [Server](https://tac-ci.cs.umn.edu/job/powertac-server/ws/target/site/apidocs/index.html)

* **Continuous integration** We use the [Jenkins CI platform at Minnesota](https://tac-ci.cs.umn.edu/) to run a continuous integration process. Each time the master branch of a module is updated, it will be pulled into jenkins and rebuilt, and all tests run. This system also generates up-to-date javadocs.

## [[Getting Started]]
Find out how to set up a development environment and hook up to the various tools that we use to share and coordinate our work.

## [[Development Policies]]
Coding/Documentation guidelines, issue tracking, testing and committing code.

## [[Game Design|http://www.powertac.org/wiki/index.php/Game_Design]]
Discussion of game design on the participant's wiki. Mostly older material.

## [[Architecture]]
Details on the structure of the Power TAC software system.

## [[Models]]
Information about the various models that are part of the Power TAC simulation

## [[Tournaments and Experiments]]
What is a tournament, what is an experiment, what's needed to run them, and how do you set them up?

## [[Roles and Tasks]]
Who is working on what?

## [[History]]
Older content, mostly obsolete