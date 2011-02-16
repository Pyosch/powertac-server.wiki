![Visualizer update architecture](http://i.imgur.com/qrAHS.png)

Whenever a **relevant action** is done by the broker, the visualizer should be updated. A relevant action in this case is everything that changes a property tracked by the visualizer.

### Examples of actions to be tracked and their visualizer equivalence:
* New broker transaction -> Broker graph update