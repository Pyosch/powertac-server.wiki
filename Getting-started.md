# Getting started with the Power TAC simulation server

The instructions on this page are for those who wish to operate the Power TAC server in a source environment, either because you wish to modify or add on to the server, or you intend to develop a broker in the server environment (more on that soon), or you simply want to have access to the source. Keep in mind, though, that the source is [linked into the online documentation](http://tac04.cs.umn.edu:8080/job/powertac-server/ws/target/site/api/html/index.html). This may be more convenient than viewing it in Eclipse.

If you do not need source, you can operate the server from a [binary release or snapshot distribution](http://www.powertac.org/wiki/index.php/Getting_Started).

## Prerequisites

* Required software
   * JDK 1.8 or higher
   * Maven 2 (maven 3.3.x or higher)
   * git (1.9.0.0 or later)
* Optional software
   * A decent IDE, preferably one that knows how to work with Spring, AspectJ, and Maven. Most of us use the [Springsource tool suite STS](http://www.springsource.com/developer/sts), a packaged version of Eclipse.

## Recommended reading material

* Walls, _Spring in Action_, 3rd edition, Manning, 2011.
* [Git book](http://book.git-scm.com/)
* [O'Brien et al., _Maven by Example_](http://www.sonatype.com/books/mvnex-book/reference/index.html)
* [Mockito documentation](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html)
* [Power TAC development standards and policies](Development-policies)

## Downloading the server
Note that this is for a development setup. The entire process is mostly automated with Maven and a shell script for a user setup. So far there is no Windows script for the final step.

There are 15 git modules that are needed to run the server, but you only need to actually pull down the server if you just want to run the server. You should need to pull down common only if you want to edit something in it (but see [issue #433](../issues/433)). Note that the default links are read-only URLs; if you have a github account and want a read-write URL, it is an easy translation. For each one, you can download the code with `git clone url`. Note that git urls come in (at least) three flavors, and the ones given here are the standard "read-only" urls, which simply means that you cannot use them to push changes back to github. You can also use a url of the form `http://github.com/powertac/module-name.git` to get a read-only clone, or `git@github.com:powertac/module-name.git` to get a read-write clone.

* common: `git clone git://github.com/powertac/common.git` - you don't need this unless you want to look at the code or you need to make changes. Maven will download the binary for you when you build the server, or when you compile an agent that depends on it. You can make the server use your local version of common by calling `mvn source:jar install` on it, which will place it in your local maven repo.
* powertac-server: `git clone --recursive git://github.com/powertac/powertac-server.git` - this is the server and all its modules other than common. Inside the directory, there is a "master" pom.xml that maven uses to resolve dependencies for all the server components. If you are doing development or using the latest development branch, you need to get this installed in your local maven repo. You can do this with `cd powertac-server/server-master; mvn install`.
* server-distribution: This is needed only if you want to run the server from the command-line rather than from STS. Get it with `git://github.com/powertac/server-distribution.git`. To use it with a server source environment, you have to do a local install of the server modules.

This process will give you read-only access to github for each module. Unless you are a committer in the project team, this is sufficient; you can still fork a repo, make changes, and request that your updates be pulled into the master branch. However, if you want full read-write access to github from the start, you can change the urls in .gitmodules before running the submodule-setup script, but it's probably easier to just blow away the individual component directories and replace them with read-write clones from github. 

_Note_ that the code loaded with the `git clone --recursive` call will not always be up-to-date. This happens because the powertac-server module contains not only the list of submodules, but also the exact MD5 git version id values for each module, and it frequently does not get updated when individual modules are updated. The cure for this is to manually update all the modules. First, check whether any of the modules have the "detached HEAD" status, with `git submodule foreach git status`. If you find one, then force each module to the "master" branch with `git submodule foreach git checkout master`. Finally, do `git submodule foreach git pull origin master` to get the latest version of each module. This should give you the HEAD version from the git repos, which is always the current development version.

Once you have downloaded the projects to a directory of your choice, you need to go into your ide and import the projects. In STS, it's simply `File->Import->Maven->Existing Maven Projects`. When you import the server, it will create a number of additional projects for you, one for each of the modules. After everything settles down, it seems to be necessary to select powertac-server and then do `right-button->Maven->UpdateProjectConfiguration`. Let it do all of them.

Other modules are automatically pulled down by the script. These are the (read-only) URLs if you need them.

* server-interface: `git clone git://github.com/powertac/server-interface.git`
* accounting: `git clone git://github.com/powertac/accounting.git`
* auctioneer: `git clone git://github.com/powertac/auctioneer.git`
* balancing-market: `git clone git://github.com/powertac/balancing-market.git`
* customer-models: `git clone git://github.com/powertac/customer-models.git`
* default-broker: `git://github.com/powertac/default-broker.git`
* distribution-utility: `git://github.com/powertac/distribution-utility.git`
* evcustomer: `git clone git://github.com/powertac/evcustomer.git`
* factored-customer: `git clone git://github.com/powertac/factored-customer.git`
* genco: `git://github.com/powertac/genco.git`
* household-customer: `git://github.com/powertac/household-customer.git`
* officecomplex-customer: `git://github.com/powertac/officecomplex-customer.git`
* server-main: `git clone git://github.com/powertac/server-main.git`
* visualizer: `git clone git://github.com/powertac/visualizer.git`

### If your git will not do a recursive clone
The powertac-server project is a git archive that contains submodules. Older versions of git do not process the clone --recursive command. In that case, you need to initialize the submodules manually. If you look in the accounting, auctioneer, etc. directories, you will see that they are empty. The git commands to populate them will pull in the exact versions that were in the development environment the last time someone saved them; they are not necessarily the most recent, and in fact might not even be consistent. If you run the script `src/main/scripts/submodule-setup.sh` (from the powertac-server directory) you will pull down the latest versions of each of the projects. For Windows developers, it may be helpful, but it's not necessary, to copy `powertac-server/src/main/scripts/submodule-setup.sh` to the powertac-server directory, and run it with the Windows git console. Please do not commit the script in the powertac-server directory.

### Updating the server
Once you have a source setup and have been using it, you may want to periodically pull down updates from github. You have to pull updates for common separately from the rest of the server. For the server, pull powertac-server, then run `git submodule foreach git pull origin master` to get updates to all the modules. If git complains about local changes, you may need to stash or revert those changes (use `git checkout -- filename` to revert an individual file) before git will pull down an update.

## Building the server
If you have "Build Automatically" set in STS, the server will already be built at this point, and can be run inside STS. If your IDE is not set up to build automatically, try `right-button->Run as->Maven build`.

If you want to be able to run the server outside STS, through the command-line for example, you can either use the currently-deployed version of the current snapshot, or you can do a local install. You do that with `mvn clean install` in both common and powertac-server.

*NOTE:* The server build depends on the `server-master` module. The source is packaged inside the powertac-server directory. The server build normally gets this from maven central (in the case of released versions) or from the Sonatype snapshot repository. If the version you are building depends on a version of `server-master` that is neither released (to maven central) nor deployed (to the Sonatype repo), then you will need to install server-master locally in order to build. You do that with `mvn clean install` in the `server-master` directory.

## Running the server
The server runs the Power TAC simulation in two modes:

1. In "bootstrap" mode, the model runs for a period of time with only the default broker, and collects data on customer power usage, market prices, and weather. This data is saved to a file at the end of the bootstrap period.
2. In "sim" mode, the model loads a bootstrap data file and restores the model to its state at the end of the bootstrap period, then allows brokers to log in and sends them the bootstrap data before starting a simulation. The simulation literally starts at the end of the bootstrap period, so for example the first timeslot is not number 0, but the number of timeslots in the bootstrap period. Note that not all of the timeslot-related data is carried over from the bootstrap sim - for example, you cannot see the orderbooks from timeslots that completed in the bootstrap period.

If you want to use a web-based gui to control the server, you can download one additional module, the [Visualizer](https://github.com/powertac/visualizer). Documentation for using it are included with the sources.

For most testing purposes, it makes more sense to run the server from the command line. The easiest way to do this is to use the [server-distribution](https://github.com/powertac/server-distribution) package, which contains a pom.xml that automates the process. Instructions are included in the package. Otherwise, the main class is `org.powertac.server.PowerTacServer` in the server-main project. Command-line arguments and other configuration details are described on the [[Server-configuration]] page.

### Setting up a run configuration in Eclipse/STS

Some folks have had trouble figuring this out. Here is the step-by-step:

* In STS, poke Run->Run Configurations.
* In the dialog, choose Aspect/Java application in the left-hand panel, then poke "new".
* Give the run configuration a name, like "server bootstrap".
* The project is server-main, the main class is org.powertac.server.PowerTacServer.
* Under the arguments tab, you need to specify the program arguments. For a bootstrap session, it would be `--boot bootstrap.xml` to write a bootstrap data file called "bootstrap.xml". For a sim session, the arguments are something like `--sim --boot-data=file:bootstrap.xml --brokers=Sample1,Sample2 --config=file:cfg.props` to load the bootstrap data file bootstrap.xml, override some system config properties from the file cfg.props (this is optional), and wait for brokers Sample1 and Sample2 to log in.
* Finally, under the Common tab, you can choose to have the new run configuration show up in the debug and run menus. It should also allocate a console and run in the background, but those should be the default settings. 

## Running the server outside of STS

If you want to run an agent in STS, it can be useful to run the server as a separate process or on a separate machine. You can do that with a [released version](http://www.powertac.org/wiki/index.php/Getting_Started) of the server, of course. but it is also very useful to be able to do it with a development version.

The server is run with maven, so maven can manage dependencies and build the classpath. To run a development version of the server using maven, you need to first install each of the server components. First, if you have local changes to the common module, do `mvn clean install` in common. Then you can install all the server modules in one step using maven, with `mvn clean install` in powertac-server. If you modify one of the module and need to re-install, you can do `mvn clean install`in the individual server modules, except for common and server-interface. If you change either of these modules, you will need to do a full re-install. Once all the pieces are installed, you can go to the server-distribution directory and run it. Instructions are in server-distribution/README.md. Note that if you need to change the pom.xml files in server-master or webapp-dependencies, you will need to install those before building the server.