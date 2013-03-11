For questions or problems : [Powertac Developer List](http://power-tac-developers.975333.n3.nabble.com/)

The use of the continuous integration tool Jenkins as a deployer and executer of Powertac games came as an idea within our group that turned out to be a great one. It saved a lot of time and simplified the problem greatly.

# Installing Jenkins
You need to have Apache Tomcat installed and working. These instructions were tested with 7.0.37.<br/>
Download the latest version of [Jenkins](http://mirrors.jenkins-ci.org/war/latest/jenkins.war), and deploy it in Tomcat.<br/>
You can deploy wars via Tomcats manager interface : http://localhost:8080/manager/html, under 'Deploy', 'WAR file to deploy'.<br/>
A script in the install-dir of powertac-tournament-scheduler, install-jenkins.sh, does the download and deploy from the command line.<br/><br/>
To learn more about Jenkins, visit its webpage: [Jenkins](http://jenkins-ci.org/)
# Installing all the plugins necessary to run a game simulation:
<ul>
 <li> Node and Label parameter plugin </li>
 <li> Throttle Concurrent Builds Plugin </li>



 <li> Jenkins Parameterized Trigger Plugin </li>
 <li> Jenkins Slave SetupPlugin </li>
 <li> Jenkins ssh plugin </li>
 <li> Jenkins Terminal Plugin </li>
 <li> Copy to Slave Plugin </li>
 <li> Extended Choice Parameter Plugin </li>
</ul>

# Why do I need a Jenkins' Slave?
   The reason of using Jenkins' slave is there is not the need of having a Jenkins master server (a Jenkins installation) for every machine we want to deploy a competition. A Jenkins' slave can be thought as a "thread", which takes its own configuration, and can be deployed to a machine in other to perform a job. Using slaves allow the remote deployment of jobs, which can be performed in a different machine other than the "main" one where the central Jenkins server is installed. Another advantage of slaves is its setup simplicity, and it also can stay "online", waiting for another job to be deployed. Finally, there is not the need to create a different job for each slave: The slave can be reconfigured, and redeployed to the target machine. 
  For example, in your group's simulation, we have a central Jenkins server that has multiple jobs. Each job has a competition configuration, so it allows us to run multiple competitions at the same time. Each job is assigned to a machine, and that job is deployed through a slave. 
# Setting up a Jenkins Slave:
   To set up a new Jenkins' slave (you need to log in if your Jenkins install requires a user/password):
  <ul>
     <li> In the main Jenkins tab go to "Manage Jenkins" (on the left) -> Manage Nodes -> New Node. </li>
     <li> Give the slave a name and select the option "Dumb Slave". </li>
     <li> "# of executors" must be set to 2. </li>
     <li> "Remote FS root" is the base directory for Jenkins files. </li>
     <li> "Labels" must be set to 'machine'. </li>
     <li> "Usage" must be set to 'Utilize this slave as much as possible'. </li>
     <li> "Launch method" must be set to 'Launch slave agents on Unix machines via SSH'. </li>
     <li> "Host" must be set the URL of the machine in which that slave will execute in. </li>
     <li> In order to configure, give it the private key file instead of your username / password for secure sake. </li>
     <li> "Availability" must be set to 'Keep this slave on-line as much as possible'. </li>
   </ul>

You are done, and you have a slave ready to run competitions.
# Creating a local repo:
   I advise you to create a local repo, different than ~/.m2 default repo that maven uses. It will simplify a lot of things latter, and make your simulations much more stable. Somewhere in your machine, create a directory that will be used by maven as the local repo for each competition. This location will be referenced to maven during the mvn exec phase, described in the next topic.
   I advice you to create a maven repository for each machine where the slave will run a job. The reason why is because each job may have a different configuration, so there may have different results. By doing so, you keep things separated and organized.
# Deploying it to a slave:
### To deploy the competition to a slave, in the slave go to "Configure".
<ul>
<li> Make sure you have bash, java and maven set up in your PATH. The example I provided below just describe that process, in which I am loading bash and maven from my environment's configuration.
<li> In "Restrict where this project can be run" give the label the same name as the slave, so it will run only on that particular machine. </li>
<li> In "Execute shell": </li>
 <p><code> mvn -Dmaven.repo.local=LOCATION_OF_YOUR_LOCAL_REPO exec:exec -Dexec.args="--boot bootstrap-data" </code></p>
If you want maven to use the default .m2 repo, so you don't need to specify the -Dmaven.repo.local option.
In my test machine, I did as following:
<br/>
<p>#loads the bash terminal</p>
<p><code> ./soft/rko-modules/tcl/init/bash </code></p>
<p>#loads maven into that session</p>
<p><code> module load java/maven/3.0.3 </code></p> 
<p>#executes the competition using maven</p>
<p><code> mvn -Dmaven.repo.local=/project/csbio/ribeiro/mvnrepo exec:exec -Dexec.args="--boot bootstrap-data" </code></p>

<h1>Executing a game simulation:</h1>
Simple: Click in "Build", from the job overview page, in Jenkins. Most of the configuration to so was described in the previous topic, so it will be simple like that. The mvn command should do it. Expect the simulation to take about 8 minutes for the bootstrap mode, but it may take up to 2 hours in the slim mode. The simulation may be performed faster if it is not the first time you execute a simulation. If it is, maven will download all the modules, and it should take some time.
<p> Another way to execute a game simulation is from a REST call, as long as you has given the url all the parameters needed to run a simulation, along the right url path to the job you want to run. For more information how to do so, please visit the Remote access API page: [Remote access API](https://wiki.jenkins-ci.org/display/JENKINS/Remote+access+API)
<h1> Analysing the data </h1>
After the mvn exec has been executed, the last step is to move the competition's result files back to where the job was deployed. The script [postcomp.sh](https://github.com/downloads/powertac/powertac-server/postcomp.sh) will do it for you. It will search, tar and scp the log files back to the original machine which deployed the job. postcomp.sh is just a bash script that will run after the competition has been executed, and it will tar and secure copy (scp) files back to the machine the user assigned in Tournament Scheduler. postcomp.sh will run just after the mvn exec command.