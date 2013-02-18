# Welcome to the Power TAC Server Wiki

## Introduction
This space is for managing the development of the server for the Power TAC competitive simulation. Please feel free to add material to existing pages or to create new pages. 

This space is for discussing and communicating design and implementation details of the server. At the [[powertac.org|http://www.powertac.org]] site you will find an overview and public wiki that is primarily focused on the needs of potential participants. 

## Resources
* **Issues**: We use the [powertac-server issue-tracker](../issues) for tracking issues across all elements of the project. All other modules should have their issue-trackers disabled; if some do not, it's a mistake.
* **Discussions**: Please subscribe to the developers mailing list at [[http://power-tac-developers.975333.n3.nabble.com/]].
* **Papers**: Can be found at [[http://www.powertac.org]].
* **Data**: Ryan and Erik have written up info on accessing public [[weather data|Weather-Data-Instructions]] and [[wholesale price data|Energy-Price-Data-Instructions]].
* **Javadoc**: We are now using Doxygen to generate documentation on the Minnesota Jenkins CI server. Since the common module is built separately (so brokers can depend on it without sucking in server code), it's in two pieces, although the server also contains common to ease navigation.

    * [common](http://tac04.cs.umn.edu:8080/job/common/ws/target/site/api/html/index.html)
    * [server](http://tac04.cs.umn.edu:8080/job/powertac-server/ws/target/site/api/html/index.html)

* **Continuous integration** We use the [Jenkins CI platform at Minnesota](http://tac04.cs.umn.edu:8080/) to run a continuous integration process. Each time the master branch of a module is updated, it will be pulled into jenkins and rebuilt, and all tests run. This system also generates up-to-date javadocs using doxygen.

## [[Getting Started]]
Find out how to set up a development environment and hook up to the various tools that we use to share and coordinate our work.

## [[Development Policies]]
Coding/Documentation guidelines, issue tracking, testing and committing code.

## [[Game Design|http://www.powertac.org/wiki/index.php/Game_Design]]

## [[Architecture]]

## [[Models]]

## [[Roles and Tasks]]
Who is working on what?

## [[History]]
Older content, mostly obsolete

### [[Development Roadmap]]

### [[Server refactoring]]
Ideas and discussion, leading to policy and process, for refactoring the Power TAC server away from Grails toward a Java/Spring platform. The refactoring was completed in late 2011, so this material is primarily of historical interest.

### [[Team Meetings|Team-Meetings]]
Agendas and minutes from team meetings.
