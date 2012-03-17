by Philippe G S M Ribeiro -
questions? problems? please email me at ribei017@umn.edu

The use of the continuous integration tool Jenkins as a deployer and executer of Powertac games came as an idea within our group that turned out to be a great one. It saved a lot of time and simplified the problem greatly.

# Installing Jenkins:

I wrote a python script called installJenkins.py (download it here: [installJenkins.py](https://github.com/downloads/powertac/powertac-server/installJenkins.py)). As python is a cross platform, you can use any python version 2.6+. Place the script where you've like to have your Jenkin's home directory. The script will download the latest version of Jenkins and tomcat (which is needed to have a Jenkins server running locally). After the script finishes its work, you have a Jenkins server running at your local machine at localhost:8080.
To learn more about Jenkins, visit its webpage: [Jenkins](http://jenkins-ci.org/)

# Installing all the plugins necessary to run a game simulation:
## Necessary:
 Javadoc
 Maven Integration Plugin
 ant
 Jenkins M2 extra Steps Plugin
 Jenkins Parameterized Trigger Plugin
 Jenkins Slave SetupPlugin
 Jenkins ssh plugin
 Jenkins Terminal Plugin
 Copy to Slave Plugin
 Jenkins Cleanup workspace Plugin
 Extended Choice Parameter Plugin

## Optional:
 GitHub Plugin
 Jenkins Maven Repository Server
 Git Plugin

You are not limited to only those. In fact, you can install any plugin that you want, and you are welcome to create your own or suggest other plugins that may enhance our job.

# Setting a Jenkins Slave:
   To set up a new Jenkins' slave (you need to log in if Jenkins requires a user/password):
   1. In the main Jenkins tab go to "Manage Jenkins" (on the left) -> Manage Nodes -> New Node.
   2. Give the slave a name and select the option "Dumb Slave".
   3. Fill out the form. Some places need to be correct configured. For "# of executors" give the value 1, "launch method" 
      you should give the url of the machine in which that slave will execute in. In other to configure, give it the private
      key file instead of your username / password for secure sake. In "Availability" let as it is: "Keep this slave offline 
      as much as possible"
   4. You are done, and you have a slave ready to run competitions. 
# Creating a local repo:

# Deploying it to a slave:

# Executing a game simulation:

# Analysing the data: