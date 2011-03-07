[_up_](Architecture)<br/>
As of 2011-02016, this area is under discussion and subject to change. Please see the [Nabble discussion on this topic](http://power-tac-developers.975333.n3.nabble.com/Communication-and-coordination-within-the-server-tp2512173p2512173.html) for an updated view.

The Power TAC competition is designed as a clock driven, competitive simulation. Two kinds of events drive activity:

* One is the passage of time -- the simulation clock (org.powertac.common.TimeService) maintains a queue of "actions" that will be triggered at specific times. Any object can post an action to be triggered in the future, and actions can re-enter themselves in the queue for later times, leading to repeating events. This type of activity is, of course, restricted to a single process context.
* The other is message arrival, where the activity of one actor (say Broker Bob) results in a message being created and sent, which may be received by other entities (say a response of one of Broker Bob's customers) who may then act on the received message. This is the mechanism by which distributed portions of the system interact (Brokers and the Server, for example).

---
Here is the [original server communication scheme](Original-server-communication), now obsolete.
