by Philippe G S M Ribeiro -
questions? problems? please email me at ribei017@umn.edu

The use of the continuous integration tool Jenkins as a deployer and executer of Powertac games came as an idea within our group that turned out to be a great one. It saved a lot of time and simplified the problem greatly.

# Installing Jenkins:
<hr />
<p>I wrote a python script called installJenkins.py (download it here: [installJenkins.py](https://github.com/downloads/powertac/powertac-server/installJenkins.py)). As python is a cross platform, you can use any python version 2.6+. Place the script where you've like to have your Jenkin's home directory. The script will download the latest version of Jenkins and tomcat (which is needed to have a Jenkins server running locally). After the script finishes its work, you have a Jenkins server running at your local machine at localhost:8080.
To learn more about Jenkins, visit its webpage: [Jenkins](http://jenkins-ci.org/)
</p>
# Installing all the plugins necessary to run a game simulation:
## Necessary:
<ul>
 <li> Maven Integration Plugin </li>
 <li> Jenkins M2 extra Steps Plugin </li>
 <li> Jenkins Parameterized Trigger Plugin </li>
 <li> Jenkins Slave SetupPlugin </li>
 <li> Jenkins ssh plugin </li>
 <li> Jenkins Terminal Plugin </li>
 <li> Copy to Slave Plugin </li>
 <li> Extended Choice Parameter Plugin </li>
</ul>

## Optional:
 GitHub Plugin
 Jenkins Maven Repository Server
 Git Plugin

You are not limited to only those. In fact, you can install any plugin that you want, and you are welcome to create your own or suggest other plugins that may enhance our job.

# Setting a Jenkins Slave:
   To set up a new Jenkins' slave (you need to log in if Jenkins requires a user/password):
* In the main Jenkins tab go to "Manage Jenkins" (on the left) -> Manage Nodes -> New Node.\n
* Give the slave a name and select the option "Dumb Slave".\n
* Fill out the form. Some places need to be correct configured. For "# of executors" give the value 1, "launch method" you should give the url of the machine in which that slave will execute in. In other to configure, give it the private key file instead of your username / password for secure sake. In "Availability" let as it is: "Keep this slave offline as much as possible"\n
* You are done, and you have a slave ready to run competitions.\n 
# Creating a local repo:
   I advise you to create a local repo, different than .m2 default repo that maven uses. It will simplify things latter, and make your simulations much more stable. Somewhere in your machine, create a directory that will be used by maven as the local repo for each competition. This location will be referenced to maven during the mvn exec phase, described in the next topic.
# Deploying it to a slave:
### To deploy the competition to a slave, in the slave go to "Configure".
* In "Restrict where this project can be run" give the label the same name as the slave, so it will run only on that particular machine.
* Jenkins runs in bash, so make sure you have your bash terminal and maven setup before deploying a job on a slave machine.
If you have all configured, you just need the following command in "Execute shell":
mvn -Dmaven.repo.local=LOCATION_OF_YOUR_LOCAL_REPO exec:exec -Dexec.args="--boot bootstrap-data"
If you want maven to use the default .m2 repo, so you don't need to specify the -Dmaven.repo.local option.
In my test machine, I did as following:
<br/>
<p>#loads the bash terminal</p>
<p><code> ./soft/rko-modules/tcl/init/bash </code></p>
<p>#loads maven into that session</p>
<p><code> module load java/maven/3.0.3 </code></p> 
<p>#executes the terminal</p>
<p><code> mvn -Dmaven.repo.local=/project/csbio/ribeiro/mvnrepo exec:exec -Dexec.args="--boot bootstrap-data" </code></p>

<h1>Executing a game simulation:</h1>
It was described in the previous topic. The mvn command should do it. Expect the simulation to take about 8 minutes, but it may be performed faster if it is not the first time you execute a simulation. If it is, maven will download all the modules, and it should take some time.
<h1> Analysing the data </h1>
After the mvn exec has been executed, the last step is to move the competition's result files back to where the job was deployed. The script [postcomp.sh](https://github.com/downloads/powertac/powertac-server/postcomp.sh) will do it for you. It will search, tar and scp the log files back to the original machine which deployed the job.