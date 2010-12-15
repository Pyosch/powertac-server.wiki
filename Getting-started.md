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

## Building and Running the Server
The server is made up of separate modules. The build process will build all modules defined in the `/server/pom.xml` file.

1. `cd server`
2. `mvn install`
3. `./powertac.sh`

## Future
Deploying is limited in several ways at the moment.

1. The powertac.plan file is static and needs to be manually edited to reflect changes to module version changes or module additions
2. Automatic .jar deployment is only supported after the `mvn install` build phase at the moment. This build phase however is not intended to show this behavior but merely push the .jar files into the local maven repository. A separate installation script that deploys the .jar files into the Virgo application server and (re)starts it may be more appropriate.
3. We will likely provide a completely packaged version of the server with a set of default modules installed, so that a default server installation is merely limited to unpacking an archive file and starting the server.  
