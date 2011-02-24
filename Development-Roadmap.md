 This page is for building and managing a development schedule that hangs together and helps all of us know what the others are working on. Starting in January 2011, we will run a 2-week cycle, with specific features/issues assigned to each incremental release. For each item, there must be a ticket, linked to this page, and the issue must be assigned to someone by the beginning of a cycle; otherwise we need to re-plan. The assignments must be visible both on this page and on the individual tickets. To begin with, we'll schedule releases on Mondays, to give us weekends to catch up, and because the end of January 2011 falls on a Monday.

Because we will not always accomplish everything we plan, we should feel free to move items down the list as soon as it becomes clear they need to be moved. However, because we need to be able to evaluate and improve our planning, we should keep track of these changes. Is it enough to have the history in git, or should we include a "deferred items" section for each release?

***
## Version 0.9 (31 January 2011)
Server is feature complete to the outside world correctly accepting / rejecting incoming jms messages for brokers (create / update / delete shout; create / update / delete tariff). Internally, some functionality (e.g. balancing, taxing) might still consist of "Null" implementations that merely log action requests but do not much else. 

### Server

**Bugs:**

* <strike>[Ticket #57](https://github.com/powertac/powertac-server/issues#issue/57): _Tariff implementation does not match design_. Assigned to John Collins. Implement and test new Tariff representation, including builder and examiner. Replace/update existing commands that deal with Tariffs.</strike>
* <strike>[Ticket #77](https://github.com/powertac/powertac-server/issues/#issue/77): XML marshalling / unmarshalling of dates. Assigned to Carsten Block.</strike>
* <strike>[Ticket #75](https://github.com/powertac/powertac-server/issues/#issue/75): _TransactionLog validator requires buyer/seller property in case of trade_. Assigned to Daniel Schnurr / Carsten Block.</strike>

**Architecture:**

* <strike>[Ticket #72](https://github.com/powertac/powertac-server/issues/#issue/72): Timeslot start and end times are incorrect. Assigned to Carsten Block.</strike>
* <strike>[Ticket #73](https://github.com/powertac/powertac-server/issues/#issue/73): Implement Tariff Subscription. Assigned to Carsten Block/John Collins.</strike>
* <strike>[Ticket #12](https://github.com/powertac/powertac-server/issues/#issue/12): Update variable tariffs. Assigned to John Collins.</strike> (reassigned to Ribeiro, deferred to 0.10)
* <strike>[Ticket #84](https://github.com/powertac/powertac-server/issues/closed#issue/84): Change basic time representation from LocalDateTime to Instant. Assigned to John Collins.</strike>

**Features:**

* <strike>[Ticket #71](https://github.com/powertac/powertac-server/issues/#issue/71): _Design and implement simulation clock_. Assigned to John Collins.</strike>
* [Ticket #7](https://github.com/powertac/powertac-server/issues/#issue/7): Create new competition locally on a simulation server
* [Ticket #6](https://github.com/powertac/powertac-server/issues/#issue/6): Publish initial competition information to brokers
* [Ticket #78](https://github.com/powertac/powertac-server/issues/#issue/78): Schedule & execute competitions sequentially
* <strike>[Ticket #79](https://github.com/powertac/powertac-server/issues/#issue/79): Clarify and implement tariff-builder. Assigned to John Collins.</strike> Deferred indefinitely
* <strike>[Ticket #80](https://github.com/powertac/powertac-server/issues/#issue/80): Create tariff-examiner to ease the problem of billing against tariffs. Assigned to John Collins.</strike>
* [Ticket #81](https://github.com/powertac/powertac-server/issues/#issue/81): Create minimal tax authority plugin. Assigned to Carsten Block.
* [Ticket #82](https://github.com/powertac/powertac-server/issues/#issue/82): Create a minimal distribution utility plugin. Assigned to Carsten Block.
* <strike>[Ticket #83](https://github.com/powertac/powertac-server/issues/#issue/83): Migrate all command objects to become domain objects. Assigned to Carsten Block.</strike>

**PDA-Auctioneer-Plugin:**

* Update dependency on powertac-common to version that implements corrected TransactionLog validation.
* <strike>The pda plugin provides interfaces for the creation, deletion and update of incoming shout command objects. Assigned to Daniel Schnurr.</strike>
* <strike>[Ticket #45](https://github.com/powertac/powertac-server/issues#issue/45): Implement a matching algorithm that can be triggered by the server in order to clear the market. Assigned to Daniel Schnurr.</strike>
* <strike>[Ticket #46](https://github.com/powertac/powertac-server/issues#issue/46): Provide order settlement (creation of cash and positionUpdate commands) according to the market clearing. Assigned to Daniel Schnurr.</strike>
* <strike>[Ticket #74](https://github.com/powertac/powertac-server/issues#issue/74)Implement creation and update methods for TransactionLog and Orderbook objects in order to inform brokers about the current market status. Assigned to Daniel Schnurr.</strike>

### Broker demo/platform
tbd 

### Specification and other written assets
tbd

#### Not closed:

On 6 Feb, the following tickets were not closed or otherwise cleared: 6, 7, 72, 77, 78, 81, 82, 83.

***
## Version 0.10 (14 February 2011)
At least one demo broker is implemented and ready to use. Publicly available competition server is running and allows incoming connections from participants to test their brokers. First draft of game specification is written.

### Process

* [Ticket #90](https://github.com/powertac/powertac-server/issues#issue/90): Generate and link javadoc for all components in daily build. This is turning out to be much more difficult than anticipated.

### Server

* <strike>[Ticket #93](https://github.com/powertac/powertac-server/issues#issue/93): Resolve naming conflict between Customer interface and Customer domain type in powertac-common.</strike>
* <strike>[Ticket #95](https://github.com/powertac/powertac-server/issues#issue/95): Add descriptive javadoc headers to all undocumented code modules.</strike>
* <strike>[Ticket #96](https://github.com/powertac/powertac-server/issues#issue/96): Uses of LocalDate, LocalDateTime, needs to be changed to Date and DateTime in the UTC timezone.</strike>
* <strike>[Ticket #92](https://github.com/powertac/powertac-server/issues#issue/92): Use Competition references consistently. Assigned to John Collins.</strike> deferred.
* [Ticket #94](https://github.com/powertac/powertac-server/issues#issue/94): Customer Tariff processing. Assigned to Dauer.
* [Ticket #73](https://github.com/powertac/powertac-server/issues#issue/73): Implement Tariff Subscription. Assigned to John Collins.
* [Ticket #12](https://github.com/powertac/powertac-server/issues#issue/12): Update variable tariffs. Assigned to Phillipe Ribeiro.
* [Ticket #16](https://github.com/powertac/powertac-server/issues#issue/16): Default Broker implementation. Tentatively assigned to Chris Flath.
* [Ticket #89](https://github.com/powertac/powertac-server/issues#issue/89): Default Tariff functionality, depends on #16. Assigned to Chris Flath.
* [Ticket #91](https://github.com/powertac/powertac-server/issues#issue/91): Testing PDA-Auctioneer. Assigned to Schnurr.
* <strike>[Ticket #79](https://github.com/powertac/powertac-server/issues/#issue/79): Clarify and implement tariff-builder. Assigned to John Collins.</strike> - deferred indefinitely
* [Ticket #85](https://github.com/powertac/powertac-server/issues#issue/85): Update copyright notice headers on all finished code. Assigned to David Dauer, but everyone should do the modules they are working on.
* [Ticket #88](https://github.com/powertac/powertac-server/issues#issue/88): Tariff validation should check whether there are gaps in the weekly timeline. Assigned to John Collins
* [Ticket #14](https://github.com/powertac/powertac-server/issues#issue/14): Publishing tariffs. This ticket needs a much more detailed description. Unassigned.

**PDA-Auctioneer-Plugin:**

* Assure testing of matching logic for more complex scenarios.

### Broker demo/platform

### Specification and other written assets
First draft of game specification. Wolf.

***
## Version 0.11 (28 February 2011)

### Server

### Broker demo/platform

### Specification and other written assets
