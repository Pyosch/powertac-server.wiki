# Getting Started

## Prerequisites
* Required Software
 * [[JDK|http://www.oracle.com/technetwork/java/javase/downloads/index.html]]
 * [[Grails 1.3.6|http://grails.org/Download]]
* Optional Software                                                          
 * [[Git|http://git-scm.com]] 
 * Integrated Development Environment (e.g. [[IntelliJ IDEA|http://www.jetbrains.com/idea/index.html]] or [[Eclipse|http://eclipse.org]])

## Recommended Setup
For development we recommend using either [[IntelliJ IDEA v10|http://www.jetbrains.com/idea/nextversion/index.html]], [[NetBeans|http://netbeans.org/]], or [[SpringSource ToolSuite|http://www.springsource.com/developer/sts]] (a customized eclipse version with default support for Groovy and Grails). Both also provide excellent and easy-to-use Git integration.

## Reading Material
In order to get familiar with the grails framework we're using and to fully understand the development/deployment process, we recommend you get familiar with:

* Grails
 * [[Grails reference documentation|http://www.grails.org/doc/latest/]]
 * [[Getting started with Grails, Second Edition|http://www.infoq.com/minibooks/grails-getting-started]]
* Git (optional)
 * [[Git|http://gitref.org/]]
 * [[Github usage|http://help.github.com/]]

If you're contributing, please read and follow our [[Development Policies|https://github.com/powertac/server/wiki/Development-policies]] completely.
            
## Downloading and running the PowerTAC Server
                                                                         
1. `cd /your/target/checkout/directory`
2a. `git clone --recursive https://github.com/powertac/powertac-server.git`           
2b. Alternatively you may [[download the latest source code snapshot|http://ibwhudson.iw.uni-karlsruhe.de/job/powertac-server/]].
3. `cd powertac-server`
4. `grails run-app`

After downloading additional dependencies and plugins the server will initialize itself and start locally on your computer:
`Server running. Browse to http://localhost:8080/powertac-server`

Browse to [[http://localhost:8080/powertac-server]] to check that your server is up and running correctly. Here you can set up local competitions in order to test your own PowerTAC client. 

A PowerTAC Client getting started tutorial will be posted here soon.                                       

## Developing Customer PowerTAC Plugins                                       
Please refer to the [[plugin development getting started guide|Plugin-development-getting-started]].                      
