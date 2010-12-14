# Getting Started

## Prerequisites
* Required Software
  * [[JDK|http://www.oracle.com/technetwork/java/javase/downloads/index.html]]
  * [[Git|http://git-scm.com]]
  * [[Maven|http://maven.apache.org]]
* Optional Software
  * [[Groovy|http://groovy.codehaus.org]]
  * Integrated Development Environment (e.g. [[IntelliJ IDEA|http://www.jetbrains.com/idea/index.html]] or [[Eclipse|http://eclipse.org]])

## Recommended Setup
For development we recommend using either [[IntelliJ IDEA v10|http://www.jetbrains.com/idea/nextversion/index.html]] or [[SpringSource ToolSuite|http://www.springsource.com/developer/sts]] (a customized eclipse version with default support for Spring IoC container, and Groovy). Both also provide excellent and easy-to-use Git & Maven integration.

## Reading Material
In order to get familiar with the frameworks we're using and to fully understand the development/deployment process, we recommend you get familiar with:

* Spring
    * [[Spring in Action, Third Edition|http://www.manning.com/walls2/]]
    * [[Reference Documentation|http://static.springsource.org/spring/docs/3.0.5.RELEASE/spring-framework-reference/htmlsingle/spring-framework-reference.html]]
    * [[Website|http://www.springsource.org/about]]
* Spring Roo
    * [[Spring Roo in Action|http://www.manning.com/dickens/]]
    * [[Website|http://www.springsource.org/roo]]
* Spring Integration
    * [[Spring Integration in Action|http://www.manning.com/fisher/]]
    * [[Reference Documentation |http://static.springsource.org/spring-integration/reference/htmlsingle/]]
    * [[Enterprise Integration Patters|http://www.eaipatterns.com/toc.html]]
    * [[Website|http://www.springsource.org/spring-integration]] with link to Webinar and forums
    * [[Message-Driven Architecture with Spring Integration 2.0|http://www1.springsource.com/files/mda-with-spring%2011-18-10.pdf]] slides
* Gemini Blueprint
    * used to be [[Spring Dynamic Modules|http://www.springsource.org/osgi]]
    * Spring Dynamic Modules 2.0.0.M1 (=Gemini Blueprint) [[Reference Documentation|http://static.springsource.org/osgi/docs/2.0.0.M1/reference/html-single/]]
    * [[Spring Dynamic Modules in Action|http://www.manning.com/cogoluegnes/]] still applies.
    * [[Website|http://www.eclipse.org/gemini/blueprint/]]

## Source code
* If you do not plan to contribute to PowerTAC, you can checkout the source code from this project's repository ([[https://github.com/powertac/server]]). 
* If you plan to contribute, read up on http://help.github.com/forking/, fork the project's repository ([[https://github.com/powertac/server]]) and use your own URL.

Note that the project contains a reference to the domain-data repository. In both cases, checkout the code using either

1. `git clone --recursive git@github.com:powertac/server.git` (recommended), or
2. `git clone git@github.com:powertac/server.git; cd server; git submodule init; git submodule update;`

If you're contributing, please read and follow our [[Development Policies]] completely.

## Initial Eclipse Virgo Setup
The PowerTAC server and it's modules run within the [[Eclipse Virgo|http://www.eclipse.org/virgo/]] application server. Modules within this server are OSGi based. To setup Virgo, follow these instructions:

1. Download and expand **Virgo Kernel** 2.1.0.RELEASE from [[http://www.eclipse.org/virgo/download/]]
2. Remove all files matching `org.springframework.*-3.0.0.RELEASE.jar` from `/virgo-kernel-2.1.0.RELEASE/repository/ext`
3. Download and expand **Spring Framework** 3.0.5.RELEASE from [[http://www.springsource.org/download]]. This is necessary as Spring Integration 2.0.0 requires Spring Framework 3.0.5 while Virgo only ships with Spring Framework 3.0.0.
4. Copy all files from `/spring-framework-3.0.5.RELEASE/dist/` to `/virgo-kernel-2.1.0.RELEASE/repository/ext`
5. Download and expand **Spring Integration** 2.0.0.RELEASE from [[http://www.springsource.org/download]]
6. Copy `/spring-integration-2.0.0.RELEASE/bin/spring-integration-{core, jms, xml}-2.0.0.RELEASE.jar` to `/virgo-kernel-2.1.0.RELEASE/repository/usr`
7. Download and expand **Spring-WS** 1.5.9-minimal from [[http://static.springsource.org/spring-ws/sites/1.5/downloads/releases.html]]
8. Copy `/spring-ws-1.5.9/dist/modules/spring-xml-1.5.9.jar` to `/virgo-kernel-2.1.0.RELEASE/repository/usr`
9. From the [[SpringSource Enterprise Bundle Repository|https://ebr.springsource.com/repository/app/]], search, download and copy the following files to `/virgo-kernel-2.1.0.RELEASE/repository/usr`:
    1. `com.springsource.javax.jms-1.1.0.jar` 
    2. `com.springsource.org.joda.time-1.6.0.jar`
10. From the server source code, copy `/virgo-config/pickup/powertac.plan` to `/virgo-kernel-2.1.0.RELEASE/pickup/`

## Optional Eclipse Virgo Setup
* To gain access to the OSGi console, uncomment `#osgi.console=2401` in `/config/org.eclipse.virgo.kernel.userregion.properties`.
* The default logging level is `INFO` (see `/config/serviceability.xml`). If you want you module to be able to use a different log level, add the following code to `/config/serviceability.xml`:
```xml
<logger level="DEBUG" additivity="false" name="org.powertac">
   <appender-ref ref="SIFTED_LOG_FILE" />
</logger>
```
This will set the logging level to `DEBUG` for all org.powertac.* classes.
* **not recommended **`System.out` and `System.err` statements in your code are only logged to log files in `/serviceability/logs/`. To print `System.out` statements into the console where you might have started the server from, add the following code to `/config/serviceability.xml`:
```xml
<logger level="DEBUG" additivity="false" name="System.out">
   <appender-ref ref="EVENT_LOG_STDOUT" />
</logger>
```

## Building the Server
The server is made up of separate modules. The build process will build all modules defined in the `/server/pom.xml` file.

1. `cd server`
2. `mvn package` creates a OSGi-based .jar file for every project in `/server/<project>/target/`

## Deploying and Running the Server
1. Automatic deployment
    1. Edit the `powertac.virgo.path` property in `/server/pom.xml` to reflect the top-level directory of your Eclipse Virgo installation
    2. `cd server; mvn install;` As a temporary solution, the .jar files will be automatically copied to `/{powertac.virgo.path}/repository/usr`
2. Manual deployment
    1. Copy all .jar files from the target directories (e.g., `/server/core/target/core-0.0.1.jar`) to `/virgo-kernel-2.1.0.RELEASE/repository/usr`

Start the server using `cd /virgo-kernel-2.1.0.RELEASE/; ./bin/startup.sh -clean;`. All required models are defined in `powertac.plan` and loaded at server startup. You can edit this file to add more modules.

## Future
Deploying is limited in several ways at the moment.

1. The powertac.plan file is static and needs to be manually edited to reflect changes to module version changes or module additions
2. Automatic .jar deployment is only supported after the `mvn install` build phase at the moment. This build phase however is not intended to show this behavior but merely push the .jar files into the local maven repository. A separate installation script that deploys the .jar files into the Virgo application server and (re)starts it may be more appropriate.
3. We will likely provide a completely packaged version of the server with a set of default modules installed, so that a default server installation is merely limited to unpacking an archive file and starting the server.  
