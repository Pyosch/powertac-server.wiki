[_up_](Development-policies)

Maven is designed to work with a specific project/directory setup, which is fairly different from the scheme we pulled over from the grails prototype. The first step is to convert all our projects to the maven format, and get STS to see them as maven projects.

## Project structure

Maven expects multi-module `.jar` projects to "nest" into a master `pom` project. That could be quite convenient, actually, except that the `common` module should probably be separate because it's needed by broker projects as well. So here's an idea:

* `common` is its own project, packaged as `jar`, hosted on our jenkins-based repo at cs.umn.edu.
* `server` is a single project, packaged as `pom`, composed of the rest of the modules.

We'll still have to figure out how to get git to do the right thing with the nested project. It's important to keep the various modules separate for a variety of reasons, including testability and ability to replace them in a server config.

## Observations

I'm not sure it works to not include .project and .classpath, or perhaps Eclipse is not using maven to build server-interface. It did not correctly infer the classpath.