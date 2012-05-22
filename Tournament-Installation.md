# Tournament Scheduler Installation
[_up_](Tournament-Scheduler)

### Requirements:

* Tournament Scheduler JSF Web Application
* Apache Tomacat 7 
* Apache Maven 3.X.X 
* MySQL or equivalent dbms

### Step 1: Clone the Tournament Scheduler Repository

1. First clone the repo with this command: 

git clone git://github.com/powertac/powertac-tournament-scheduler.git

2. Open src/main/resources/tournament.properties and modify your database connection parameters to fit your local configuration. (Ignore the fileUploadLocation, weatherServerLocation, and destination parameters for now). Currently the only dbms officially supported is MySQL.

3. Open your pom.xml and navigate to this portion:

...
<groupId>org.codehaus.mojo</groupId>
 <artifactId>tomcat-maven-plugin</artifactId>
   <configuration>
	<url>http://localhost:8080/manager/text</url>
	<username>admin</username>
	<password>admin</password>
	<path>/TournamentScheduler</path>
   </configuration>
...

Note that this is your tomcat script username and password, change these to something more secure. Leave the path element alone.

### Step 2: Install the Powertac Tournament Scheduler Database

1. In the top-level directory of the Tournament Scheduler there is file called make-powertac-db.sql, this file contains all of the table definitions used by the Tournament Scheduler.

2. You can import the database and table definitions with the following command:

mysql -u _yourdbusername_ -h _yourdbhostname_ -p < make-powertac-db.sql

This command will prompt you for your database password for this particular user. Type your password and press enter, if no errors occur the tables have been successfully defined.

### Step 3: Set up Tomcat

1. Download Apache Tomcat 7 [here](http://tomcat.apache.org/download-70.cgi)

2. Replace the {Tomcat}/bin/startup.sh with {Tournament-Scheduler}/install/startup.sh. The default Tomcat startup script does not start with enough heap space to function properly, so we must replace it.

3. Once you have replaced the script run the following command:

chmod 770 startup.sh

4. Navigate to {Tomcat}/conf/tomcat-users.xml and replace it with {Tournament-Scheduler}/install/tomcat-users.xml.

5. Once you have replaced the xml file run the following command:

chmod 670 tomcat-users.xml

6. Open up tomcat-users.xml, set your username and password the same as the username and password values located in your pom.xml file.

<user username="admin" password="admin" roles="admin-gui,manager-gui,manager-script"/>

7. Now you may start tomcat, navigate to {Tomcat}/bin/startup.sh and run it. To test if you have succeed navigate to http://localhost:8080/ to see the tomcat splash page.

### Step 4: Deploy the Tournament Scheduler WebApp

1. If you have set everything up correctly the command to deploy the Tournament Scheduler is very easy. Simple type the following command:

mvn tomcat:redeploy

This will deploy the Tournament Scheduler to http://localhost:8080/TournamentScheduler/

2. Ensure that you can navigate to the User Login screen in the Tournament Scheduler.

### Step 5: Install Jenkins 

1. Run the script called "install-jenkins.sh" located in the {Tournament-Scheduler}/install directory. Note you must have an instance of Apache Tomcat 7 running for this script to succeed. This script takes three command line arguments ./install-jenkins.sh {apache-tomcat-turl:8080} {apache-username} {apache-password}.

2. Once Jenkins is up and running navigate to the following url:

http://localhost:8080/jenkins/

3. Click on the "Manage Jenkins" link 

4. Click on "Manage Plugins"

5. Search Available Plugins for the "NodeLabel Parameter Plugin" and install it without restart.

6. Click on "Manage Jenkins" again.

7. Click on "Manage Nodes", and click "New Node"

8. We want to create "dumb nodes" which are remote machines to run sims and bootstraps on, we suggest that you don't use password authentication but ssh keys.

9. We recommend that you use /export/scratch/jenkins-node as your "Remote FS Root" especially if you are running on a network filesystem as this is very slow.

10. Create a node for every machine you want to run a sim or a bootstrap.

### Step 6: Configure Jenkins

1. Located the {Tournament-Scheduler}/install/configure-jenkins.sh script and run it. This script takes one command line argument ./configure-jenkins.sh {apache-url:8080} (Usually localhost:8080)

2. Navigate to http://localhost:8080/jenkins/ and ensure that a new job was created called "start-server-instance"

### Step 7: Tournament Scheduler Set Up

