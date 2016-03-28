[_up_](Architecture)

There is considerable interest in a Power TAC broker that can be programmed in the R language. R is an interpreted language implemented in C++ and Fortran. It can be integrated with Java through a "native interface," but Java classes are quite different in structure than the data types available in R. This page intends to outline some basic goals and principles, and explore possible approaches.

## Architectural goals

* The R programmer should see incoming data as vectors, lists, and data frames, and not have to pick apart java structures element-by-element.
* The R programmer should be able to develop a working broker using a standard interactive IDE. This means that during development, the messages for a timeslot should arrive, and the server should pause while the developer inspects the data, analyzes it, and implements/modifies the R code. The developer should then be able to formulate and send responses back to the server and allow the next timeslot to proceed.
* A sample R broker should handle all the message types, and should perform at least as well as the existing sample Java broker.

## Possible approaches

### rJava/JRI

This is a low-level R-to-Java interface, and a callback interface from Java to R. The rJava package is used to implement an interactive graphing system for R using the Java awt GUI library. R code can call arbitrary methods as long as the correct arg types can be constructed, but the set of types usable in the interface seems quite limited. So if you have a few hundred TariffTransaction instances to analyze, you would have to read off individual fields from the Java objects and construct R lists or some other structure before you could use the information. It seems that R code would have to be written to translate each Java message type into something R can work with. This will be a major effort.

### XML stream

All the incoming and outgoing data from a Power TAC broker is serialized as XML messages by the XStream package. The translation between XML and Java objects is the responsibility of XStream, as directed by annotations in the code. But there appears to be a very decent XML library for R, called "XML". If the raw XML messages are handed directly to the R process, they could be sorted by type and directly turned into a data frame for each message type. In turn, the R process can compose frames that can be turned into XML and passed back to the Java back end. One challenge might be formatting the outgoing messages correctly.

If we are to use this approach, we need a way to pass individual XML messages to the R process. This might be done using rJava, but that might require some very large character arrays. Two other approaches that might be tried:

* Run R and Java in separate processes, connected by a pair of fifos (named pipes).
* Use the Redis key-value database (through the rredis library) as an interchange buffer.

Ultimately, it may be important to keep R and Java in the same process because otherwise the features of broker-core are lost to the broker, such as the time service.