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
If your module needs to have access to third-party libraries, please consider the following approaches in their respective order:

1. Use the [[SpringSource Enterprise Bundle Repository|https://ebr.springsource.com/repository/app/]] to download an OSGi-ready version of the library. Place the library in `virgo-server/repository/usr/` and include the library in `powertac.plan`.
2. With your module project, copy the library to /src/main/resources/ and add the library to a `Bundle-ClassPath` entry within your project's `template.mf` file.

We will provide a separate package with commonly used libraries, including Repast Simphony, so you will not have to include these libraries within your module.

## Issue Tracking
Use GitHub's issue tracking system

## Testing
Always use unit testing.

## Committing Code
* Get familiar with [[Git|http://gitref.org/inspect/]] and [[GitHub|http://help.github.com/]]
    * Especially make sure you understand how **submodules** work (Submodules on [[Pro Git|http://progit.org/book/ch6-6.html]], [[Git Book|http://book.git-scm.com/5_submodules.html]] or some recent blog posts like [[http://longair.net/blog/2010/06/02/git-submodules-explained/]] or [[http://pacific.mpi-cbg.de/wiki/index.php/Git_submodule_tutorial]])
* In order to commit code, you should be a collaborator on the repository you are working on. In order to become a collaborator, create an issue and ask for collaboration rights.
* Be sure you know what you are doing and completely understand the consequences of pushing changes to the server.
