As of November 2011, javadoc is generated on the [Minnesota Jenkins CI server](http://tac04.cs.umn.edu:8080/). Since the common module is built separately (so brokers can depend on it without sucking in server code), it's in two pieces.

* [common](http://tac04.cs.umn.edu:8080/job/common/ws/target/site/apidocs/index.html)
* [server](http://tac04.cs.umn.edu:8080/job/powertac-server/ws/target/site/apidocs/index.html)
