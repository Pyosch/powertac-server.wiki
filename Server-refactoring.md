# Background

At the time of the pilot competition in July 2011, there is a very strong interest in transitioning the server away from Grails/Groovy to Spring/Java, and in developing an agent platform in straight Java. The reasons for this are many:

* *Architectural quality* -- Grails is a web-app framework, optimized for webserver interaction patterns. For example, the breakdown into domain, services, controllers, and views has not been particularly useful for much of what we are doing. Power TAC is a long-running simulation with a simple web front-end, and a (conceptually) separate visualizer. It's a poor match, and many Grails features have been a clear hindrance to achieving our goals.
* *Robustness* -- The Power TAC server is not a prototype at this point, and it needs to become a rock-solid simulation platform that can run for months at a time without getting into trouble. The qualities that make Grails/Groovy a good platform for quick-response Web programming seem to be antithetical to this kind of robustness.
* *Accessibility* -- Student developers need to be productive on specific problems with a relatively low learning curve. Most students know Java and can learn a component API, but do not know Groovy or Grails, both of which have significant learning curves, especially on the debugging side. Even experienced Grails developers are often mystified by the error messages they see.
* *Performance* -- Groovy's casual programming style comes at the cost of a very significant performance penalty. This has already been an issue, and will be a bigger issue as models become more complex.

# Goal

The goal of this phase of the project, then, is to migrate the existing Power TAC server away from Grails toward a pure Java platform. Ideally this can be done incrementally so the server will remain usable during the transition, we can use the existing server as an integration-testing framework, and the project will not be in jeapordy if some portions are not refactored by some deadline date.