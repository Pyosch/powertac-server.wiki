[_up_](Refactoring-decisions)

This is a place to develop and share a process for converting code from Groovy/Grails to Spring/Java.

## Basic process

* semicolons terminate each statement.
* `def` replaced by type name.
* classes and non-private methods are `public`.
* virtually all instance variables are `private`.
* `BigDecimal` types are `double`.
* `Integer` and `Double` are `int` and `double` respectively.
* Groovy allows strings to be delimited by double-quotes, single-quotes, or slashes. Java allows only double-quotes.
* Groovy allows variable substitution in strings with the `$var` notation. Java does not.
* Groovy does run-time type discrimination for method dispatch; Java does not. Consider using the Visitor pattern (See `AccountingService.processTransaction()` for an example).
* ID values are long, and are filled in with `IdGenerator.createId()`. All domain types should have ID values to simplify state logging.
* There are many places that need template specifications (such as `List<Rate>` rather than just `List` or []), and occasional places where casts must be added. Collection types need to be initialized in constructors in many cases.
* Explicit constructors need to be written for most types, and Groovy constructor calls that use `attribute: value` notation need to be changed to match the constructors. For some types (most transaction types, for example), the constructor can take all attributes as arguments. Other types (`Rate` is a good example), need a simple constructor combined with a set of "builder-style" setters that return `this` rather than void. See common/test/../RateTests.java for a good example of how these work.
* Groovy auto-generates getters and setters. These need to be explicit in Java. Eclipse will generate them for you if you ask. Some tests access private fields that should not have public setters, or even public getters. Consider using `ReflectionTestUtils.setField(thing, "field", value)` to set thing.field to value in these cases, rather than exposing features that should be private.
* Direct field access code in Groovy needs to be replaced with calls to getters and setters.
* Groovy closures need to be replaced with valid Java. In many cases this can be done with a simple for loop; in other cases, it will take some restructuring.
* Groovy allows method calls without the parentheses around the arguments. This needs to be fixed. There are lots of examples in `log.info` calls.
* We are using log4j explicitly instead of the Groovy logger; each class that uses a logger needs a declaration at the top like<br>
`  static private Logger log = Logger.getLogger(ClassName.class.getName());`
* `@XStreamConverter` types are `ClassName.class`, not just `ClassName`, and they are now in the common.xml package.

## Documentation
Each class needs a copyright statementat the top, and a class header comment just above the class declaration as a minimum. We will be generating and publishing Javadoc -- please make sure it's readable and helpful.

## Data queries

## State recording

## Testing
* XML serialization testing is moved to individual domain type tests.