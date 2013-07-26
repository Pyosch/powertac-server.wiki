# Tournament Scheduler Installation
[_up_](Tournament-Scheduler)

### Requirements:

* Tournament Scheduler JSF Web Application
* Apache Tomcat 7 
* Apache Maven 3.X.X 
* MySQL or equivalent dbms

### Step 1: Clone the Tournament Scheduler Repository

1. First clone the repo with this command: 

    $ git clone git://github.com/powertac/powertac-tournament-scheduler.git

2. Create a directory where all TS-related files will stored (each type in their own sub-dir).<br/>
The TS needs directories for storing logs, boots, and poms. It's convenient to put those in the same parent dir. In this parent, create 'boot', 'log' and 'pom'. It might be helpful to create another dir for the TS-log files (see 3, log4j.properties).

3. Duplicate all 3 files in src/main/resources/ without the .template extension.
    - In hibernate.cfg.xml change the hibernate.connection.username and -password, and change the hibernate.connection.url if needed. Currently the only dbms officially supported is MySQL.<br/>
    - In log4j.properties, change the locations for log4j.appender.File.File and log4j.appender.Hibernate.File.<br/>
    - In tournament.properties, set the parameters for your Jenkins install, leave user/token empty if your install doesn't require authentication.<br/>
If you want notifications when boots or sims are stuck, you have to enter the recipients email address in 'scheduler.mailRecipient'. In order for the TS to be able to send mail, fill in the user/pass of Gmail account (best to create a new account).<br/>
Change the boot/log/pom locations to the locations defined under 2.<br/>
The rest of the settings probably don't need editing.<br/><br/>

4. Open your pom.xml and navigate to this portion:

    ```<groupId>org.apache.tomcat.maven</groupId>
      <artifactId>tomcat7-maven-plugin</artifactId>
      <version>2.0</version>
      <configuration>
        <url>http://localhost:8080/manager/text</url>
        <username>admin</username>
        <password>admin</password>
        <path>/TournamentScheduler</path>
        <update>true</update>
      </configuration>

Note that this is your tomcat script username and password, change these to something more secure. Leave the path element alone.

### Step 2: Install the Powertac Tournament Scheduler Database

1. Create a db 'tourney', or the name that's in hibernate.cfg.xml.<br/>
Don't forget to give the required privileges to the user as defined in hibernate.cfg.xml.

    $ mysqladmin create tourney -u _yourdbusername_ -p

2. In the top-level directory of the Tournament Scheduler there is file called make-tournament-db.sql, this file contains all of the table definitions used by the Tournament Scheduler. You can import the database and table definitions with the following command:

    $ mysql -u _yourdbusername_ -p < make-tournament-db.sql

### Step 3: Set up Tomcat

1. Download Apache Tomcat 7 [here](http://tomcat.apache.org/download-70.cgi)

2. Replace the {Tomcat}/bin/startup.sh with {Tournament-Scheduler}/install/startup.sh. The default Tomcat startup script does not start with enough heap space to function properly, so we must replace it.

3. Once you have replaced the script run the following command:

    $ chmod 770 startup.sh

4. Navigate to {Tomcat}/conf/tomcat-users.xml and replace it with {Tournament-Scheduler}/install/tomcat-users.xml.

5. Once you have replaced the xml file run the following command:

    $ chmod 670 tomcat-users.xml

6. Open up tomcat-users.xml, set your username and password the same as the username and password values located in your pom.xml file.

    ```<user username="admin" password="admin" roles="admin-gui,manager-gui,manager-script"/>```

7. Now you may start tomcat, navigate to {Tomcat}/bin/startup.sh and run it. To test if you have succeed navigate to http://localhost:8080/ to see the tomcat splash page.

### Step 4: Deploy the Tournament Scheduler WebApp

1. If you have set everything up correctly the command to deploy the Tournament Scheduler is very easy. The following command will deploy the Tournament Scheduler to http://localhost:8080/TournamentScheduler/ :

    $ mvn tomcat7:deploy

2. Register your admin user on the register page. Set the permissions of this user to 'admin' in the database.

### Step 5: Install Jenkins 

More detailed directions can be found [here](https://github.com/powertac/powertac-server/wiki/Setting-a-Jenkins-Server-up-to-run-game-simulations).

1. Run the script called "install-jenkins.sh" located in the {Tournament-Scheduler}/install directory. Note you must have an instance of Apache Tomcat 7 running for this script to succeed. This script optionally takes three command line arguments. Without arguments localhost:8080 without authentication will be used.

    $ ./install-jenkins.sh {apache-tomcat-url:8080} {apache-username} {apache-password}.

2. Once Jenkins is up and running navigate to the following url:

    http://localhost:8080/jenkins/

3. Click on the "Manage Jenkins" link 

4. Click on "Manage Plugins"

5. Search Available Plugins for the "NodeLabel Parameter Plugin" and the "Throttle Concurrent Builds Plugin". Install it without restart.

6. Click on "Manage Jenkins", "Configure System".
Then under "Throttle Concurrent Builds", add :
<ul>
  <li>Category Name = game-server</li>
  <li>Maximum Total Concurrent Builds = 0</li>
  <li>Maximum Concurrent Builds Per Node = 1</li>
</ul><br/>

7. Click on "Manage Jenkins" again, click on "Manage Nodes", and click "New Node"

8. We want to create "dumb nodes" which are remote machines to run sims and bootstraps on, we suggest that you don't use password authentication but ssh keys.

9. We recommend that you use /export/scratch/jenkins-node as your "Remote FS Root" especially if you are running on a network filesystem as this is very slow.

10. Create a node for every machine you want to run a sim or a bootstrap.

### Step 6: Configure Jenkins

1. Located the {Tournament-Scheduler}/install/configure-jenkins.sh script and run it. This script takes one command line argument ./configure-jenkins.sh {apache-url:8080} (Usually localhost:8080)

2. Navigate to http://localhost:8080/jenkins/ and ensure that 4 new jobs were created, called "start-sim-server", "start-boot-server", "abort-server-instance" and "kill-server-instance".