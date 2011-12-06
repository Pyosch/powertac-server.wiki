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

In Eclipse, simply load powerac-server/powertac-style.xml.

### Version Control
After cloning the git repository, it's a good idea to start a new local branch before you start working. When you're done with your work you may pull the latest changes from the server into your master branch, then merge your working branch with the master branch and finally commit and push the master branch.

### Coding Guidelines

* Please follow our [[Coding Guidelines]].
* Consistency and readability are at least as important as performance, except in very unusual circumstances. If you find yourself in one of those circumstances, please include commentary that explains why you felt a need to diverge from project standards.
* For small standalone tools (shell scripts, Python programs), include a header that explains how to use your code.
* For all other code, include a header comment that explains what the code is, what role it plays, and how to use it. 

### Package (namespace) usage
The top-level package name for all Power TAC code will be `org.powertac`. Because of the large number of institutions involved in development, it makes no sense to use the names of individual institutions to name packages, and the project owns the powertac.org url.

### Dependency management
We are using [Apache Maven](http://maven.apache.org/) for dependency management and build automation. One place to start learning it is [Maven by Example](http://www.sonatype.com/books/mvnex-book/reference/public-book.html). Specific tips and procedures for its use are at [[Using Maven]].

## Third-Party packages
Third-party components may be used after careful testing and after consideration of architectural impact, as long as they are automatically resolvable with the maven dependency resolution process. If a component is going to be used by multiple Power TAC components, be sure you test with all of them, and that dependency versions are kept in sync.

## Issue Tracking
We use [GitHub's issue tracking system](https://github.com/powertac/powertac-server/issues).

### Raising an issue
If you see something that does not work, something that needs to be done, or something that seems incorrect or confusing, and there is not already an issue that describes the problem, please create a new issue. Describe the problem as clearly as you can, and include relevant error messages and details on how you can re-create the problem. If you suspect the problem is due to your own configuration or lack of preparation (it's a complex system, so that applies to all of us on occasion), then you may of course ask for clarification on the [developers Nabble list](http://power-tac-developers.975333.n3.nabble.com/) first.

When you raise an issue, do your best to classify it by attaching the appropriate green and red labels. If you think you need a label that's not there, then you may add a label, but it's also important to keep the number of labels under control.

### Clarifying and refining an issue
If you see an issue for which you have ideas or information to contribute, please feel free to add comments to the issue. Just make sure that you poke the "comment" button and not the "comment and close" button when you are finished. Note that you can link wiki pages from issue comments as ../wiki/PageName.

### Assigning issues
If you see an issue that you would like to work on, feel free to assign it to yourself, by attaching the label with your name. If there is no label with your name, then create one if you have the necessary authority, or ask to have it added.

Project leadership will assign many of the issues, and will communicate those assignments to assignees.

### Working an issue
Generally, this involves a series of steps, many of which should result in comments added to the issue so we can see your status.

* Understand and confirm the issue. There can be several outcomes to this process:
  * It's not really an issue, but a misunderstanding or miscommunication. In this case, it may make sense to treat it as a documentation issue, or simply to close it after clearing up the miscommunication and adding an appropriate comment to the issue.
  * It's a duplicate of some other issue. Add a comment with the other issue number, and close it.
  * There is some other issue that must be understood and resolved before progress can be made. If this issue is already posted, then add a comment about the dependency, otherwise raise the new issue and note the dependency in the original issue. It may make sense at this point to remove the assignment.
  * It's one that you understand and can start work on. If appropriate, add a comment that describes your plan for resolving the issue, and gives an estimate of when you expect to complete the work.
* Develop the fix. This may involve software changes as well as documentation changes. In almost all cases, your work should be done on your own fork, which you will need to [update](http://support.github.com/discussions/repos/56-howto-update-a-fork-from-its-parent) before starting work. The only exception is when the fix is very simple, you are confident that it can be fixed in a single short step, you test carefully before committing, and you have commit access to the associated repository.
* Once your fix is complete, add a comment to the issue describing what you did and the outcome of your testing. Also make sure any relevant documentation has been updated to reflect the changes you have made.
* Issue a pull request to get your changes incorporated into the trunk.
* The module gatekeeper will inspect your work and run tests, before merging your work into the trunk, and will then close the issue.

### Dealing with unexpected problems
If you have made a completion estimate and are unable to meet it, please add a comment that either gives a new completion estimate, or explains why you are unable to make progress. Please do this _before_ the expected completion date if possible. If necessary, we can defer (lower the priority) or reassign the issue in these cases.

### Resolving an issue
For all but the most trivial issues, the fix should be confirmed by a second person before the issue is closed. If the fix is the subject of a pull request, then the second person is the one responding to the pull request. In any case, the issue should be closed with a comment describing how the fix was confirmed.

## Testing
Thoughtful design and careful implementation is the first line of defense against defects. Next is attention to compiler errors and warnings. Careful unit and integration testing is also a strong defense against nasty surprises at the system level.

## Committing Code
* Get familiar with [[Git|http://gitref.org/inspect/]] and [[GitHub|http://help.github.com/]]
    * For now, we are not using submodules, but if you want to know how **submodules** work, see (Submodules on [[Pro Git|http://progit.org/book/ch6-6.html]], [[Git Book|http://book.git-scm.com/5_submodules.html]] or some recent blog posts like [[http://longair.net/blog/2010/06/02/git-submodules-explained/]] or [[http://pacific.mpi-cbg.de/wiki/index.php/Git_submodule_tutorial]])
* All substantial work should be done on a branch or fork (forks are generally easier), and preferably merged by someone else, for two reasons: (1) it allows you to commit partially-completed work and share development with a colleague before the work is complete, and (2) it forces someone else to look at your code and run your tests before it becomes generally available.
* When new work or bugfixes are ready for general consumption, issue a pull request on the fork, and one of the "owner group" will do the inspection, merge, and testing, and commit your changes to the master branch (the development trunk).
* In order to commit code, you should be a collaborator on the repository you are working on. You can always commit code to your own fork. In order to become a collaborator on one of the shared archives, ask for collaboration rights.
* If you intend to push changes to a shared master branch rather than your own fork, be sure you know what you are doing and completely understand the consequences.

## Creating a release package
A release package contains packaged versions of the server with its components, the broker framework, and the common package, along with descriptive documentation in the form of release notes that describe the capabilities of the release and list known outstanding issues.

We use the Sonatype maven repo for snapshot artifacts, and Maven Central for release artifacts. The process of posting snapshots and releases is [described in detail on the Sonatype site](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide). If you need access to post snapshots and release packages, please contact John.