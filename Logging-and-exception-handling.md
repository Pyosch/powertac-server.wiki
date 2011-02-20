[_up_](Architecture)
## Logging vs. Exception handling

In general logging is for recording interesting or unusual circumstances, including errors. Exceptions are useful when an error is detected that prevents further progress in some section of code, _and_ either it makes sense to abort the server at this point, or the current stack context is prepared to intercept an exception and recover somehow (in other words, there is a catch block on the stack that will intercept and deal appropriately with the exception you intend to raise). 

## Logging

Grails includes the log4j library, which allows logging at multiple levels of "importance" with standardized formats. If used effectively, it can serve as a trace of server activity, and can record interesting and unusual circumstances for later inspection without interrupting server operation. See the [Grails manual](http://grails.org/doc/1.3.x/guide/3.%20Configuration.html#3.1.2%20Logging) for details on configuration.

## Exception handling

An exception should never be raised unless you know how it is going to be handled. Because Groovy does not insist on throws clauses in method signatures, it is up to the developer to ensure that thrown exceptions are going to be handled correctly, and to ensure that all potentially recoverable but unhandled exception conditions in your code are listed in the method header. 

### Principles

_See [the implementation ticket](../issues/110)_.