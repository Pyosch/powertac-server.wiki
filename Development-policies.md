# Development Policies

## Writing Code

### License
Project code is licensed under the Apache License, version 2.0. All modules, as well as other code-like artifacts, need to contain a license notice at the top in appropriate comment format. For Java/Groovy modules, the notice shall read as follows:

```java
/*
 * Copyright (c) <current-year> by the original author or authors.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

**NOTE:** This may not be correct for work done under grant sponsorship in the U.S. because of University copyright policies. Please check to make sure you can claim copyright personally; otherwise you will need to claim copyright for your institution instead of yourself.

In IntelliJ Idea, go to Settings > Copyright > Copyright Profiles and create a new profile with the copyright text that is **not** wrapped into a Java comment. In Settings > Copyright add a new entry with the scope *All* and save. This will automatically add the copyright information to files you create or are working on.

### Version Control
After cloning the git repository, *always* start a new local branch before you start working. When you're done with your work you may pull the latest changes from the server into your master branch, then merge your working branch with the master branch and finally commit and push the master branch.

### Coding Guidelines

* Please follow our [[Coding Guidelines]].
* Consistency and readability are at least as important as performance, except in very unusual circumstances. If you find yourself in one of those circumstances, please include commentary that explains why you felt a need to diverge from project standards.
* For small standalone tools (shell scripts, Python programs), include a header that explains how to use your code.
* For all other code, include a header comment that explains what the code is, what role it plays, and how to use it. 

### Package (namespace) usage
The top-level package name for all Power TAC code will be `org.powertac`. Because of the large number of institutions involved in development, it makes no sense to use the names of individual institutions to name packages.

## Third-Party packages
Third-party Grails plugins may be used after careful testing, as long as they are automatically resolvable with the Grails dependency resolution process. If a plugin is going to be used by multiple Power TAC plugins, be sure you test with all of them, and that dependency versions are kept in sync.

We will provide a separate package with commonly used libraries, including Repast Simphony, so you will not have to include these libraries within your module. (JEC - I don't know what this means.)

## Issue Tracking
Use [GitHub's issue tracking system](https://github.com/powertac/powertac-server/issues).

## Testing
Grails is a dynamic language that does little compile-time code analysis. As a result, careful unit and integration testing is the first line of defense against nasty surprises at the system level.

## Committing Code
* Get familiar with [[Git|http://gitref.org/inspect/]] and [[GitHub|http://help.github.com/]]
    * Especially make sure you understand how **submodules** work (Submodules on [[Pro Git|http://progit.org/book/ch6-6.html]], [[Git Book|http://book.git-scm.com/5_submodules.html]] or some recent blog posts like [[http://longair.net/blog/2010/06/02/git-submodules-explained/]] or [[http://pacific.mpi-cbg.de/wiki/index.php/Git_submodule_tutorial]])
* All substantial work should be done on a branch or fork (forks are generally easier), and preferably merged by someone else, for two reasons: (1) it allows you to commit partially-completed work and share development with a colleague before the work is complete, and (2) it forces someone else to look at your code and run your tests before it becomes generally available.
* When new work or bugfixes are ready for general consumption, issue a pull request on the fork, and one of the "owner group" will do the inspection, merge, and testing, and commit your changes to the master branch (the development trunk).
* In order to commit code, you should be a collaborator on the repository you are working on. You can always commit code to your own fork. In order to become a collaborator on one of the shared archives, ask for collaboration rights.
* If you intend to push changes to a shared master branch rather than your own fork, be sure you know what you are doing and completely understand the consequences.
