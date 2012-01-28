[_up_](Architecture)

_Content is out of date as of 2011-08_

## Logging vs. Exception handling

In general logging is for recording interesting or unusual circumstances, including errors. Exceptions are useful when an error is detected that prevents further progress in some section of code, _and_ either it makes sense to abort the server at this point, or the current stack context is prepared to intercept an exception and recover somehow (in other words, there is a catch block on the stack that will intercept and deal appropriately with the exception you intend to raise). 

## Logging

Grails includes the log4j library, which allows logging at multiple levels of "importance" with standardized formats. If used effectively, it can serve as a trace of server activity, and can record interesting and unusual circumstances for later inspection without interrupting server operation. See the [Grails manual](http://grails.org/doc/1.3.x/guide/3.%20Configuration.html#3.1.2%20Logging) for details on configuration.

## Exception handling

An exception should never be raised unless you know how it is going to be handled. Because Groovy does not insist on throws clauses in method signatures, it is up to the developer to ensure that thrown exceptions are going to be handled correctly, and to ensure that all potentially recoverable but unhandled exception conditions in your code are listed in the method header. 

Many exception types are defined for processes that are likely to be invoked by messages, which means that they will in generally not show up in a catch clause in the caller. [Exceptions can be thrown](http://static.springsource.org/spring-integration/reference/htmlsingle/#namespace-errorhandler) in these cases, but because they cannot be caught, they must be routed as messages and handled somewhere. As a result, every exception raised in message-handling code requires four documented and coordinated elements:

* The exception type itself, and its content.
* Code that detects the exceptional condition and raises the exception.
* Configuration of the error channel.
* Code that sits at the endpoint of the error channel and deals somehow with the exception.

Because of this complexity, and because these four elements are likely to be widely dispersed across plugins in code and configuration files, we need to clearly [document each exception type](Exception-types) that crosses plugin boundaries, whether implemented as a Java exception type or not. Whenever possible, cross-plugin and broker-server exceptional conditions should be handled with error logging and appropriate notifications to brokers, without using Java exceptions and error channels.

### Exceptions and transactions
One of the side effects of throwing an exception is to cause a transaction to abort. If we do not throw exceptions, then we need another way to roll back the current transaction. One possible answer is to simply throw a _local_ exception to trigger the rollback, and then do the error logging and send the outgoing notification (if needed) in the catch clause.

_See [the implementation ticket](../issues/110)_.