[_up_](Development-policies)

Maven is designed to work with a specific project/directory setup, which is fairly different from the scheme we pulled over from the grails prototype. The first step is to convert all our projects to the maven format, and get STS to see them as maven projects.

## Project structure

Maven expects multi-module `.jar` projects to "nest" into a master `pom` project. That could be quite convenient, actually, except that the `common` module should probably be separate because it's needed by broker projects as well. So here's an idea:

* `common` is its own project, packaged as `jar`, hosted on our jenkins-based repo at cs.umn.edu.
* `server` is a single project, packaged as `pom`, composed of the rest of the modules.

We'll still have to figure out how to get git to do the right thing with the nested project. It's important to keep the various modules separate for a variety of reasons, including testability and ability to replace them in a server config.

## Converting an existing server module to a maven module

I'll write this as I convert accounting

1. Fork (or update) the project into your personal repo.
1. git checkout the fork (git remote add, git checkout -b, git pull repo branch).
1. Close and delete the existing accounting project in STS. Don't delete the files.
1. Create a new maven module by the same name (accounting) in STS under the server. This creates a pom.xml that's a child of the server pom.xml. The project shows up as a separate project in STS, but the directory is under server. At this point we have two accounting directories, one of which has all the code, the other is in the right place and has the skeleton of the correct pom.xml.
1. Now we need to combine the two and have the result be the original github clone of accounting.
   * rename the new directory as new-accounting
   * move the original accounting directory in beside it.
   * in accounting, remove everything that's not needed in a new project, including target, log, .project, .classpath, .settings.
   * rename accounting/pom.xml to accouting/pom.dot.xml
   * move new-accounting/pom.xml to accounting/pom.xml
   * we don't have a directory accounting/src, so we can just move new-accounting/src to accounting.
   * move all the existing code into place in the new structure, under src/main/java and src/test/java. You can use git mv for convenience, but it's not necessary.
   * move the config files from test to src/test/resources.
   * update resource reference in test code from test/... to src/test/resources/...
   * remove the services and test directories
   * update pom.xml with dependencies from pom.dot.xml that are not already covered by the dependencies in server/pom.xml. In most case the only new one is the one on server-interface. 
   * make sure the module works by running mvn test in server
   * do a refresh and clean in STS. It should be good. If the classpath is wrong (the source folders should be src/main/java and src/test/java) then update that.
   * commit everything to the branch.

## Observations

I'm not sure it works to not include .project and .classpath, or perhaps Eclipse is not using maven to build server-interface. It did not correctly infer the classpath.