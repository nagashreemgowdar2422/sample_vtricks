lab 7 instructions

EXPERIMENT 7 – CONFIGURATION MANAGEMENT USING ANSIBLE
DevOps Lab – BCSL657D

AIM:
To install and configure Ansible on a controller machine, establish passwordless SSH
communication with two client machines, and use an Ansible playbook to install Apache2
and deploy an HTML webpage on both clients.

REQUIREMENTS:
1. Three Ubuntu EC2 instances:
   - ansible-controller
   - ansible-client-1
   - ansible-client-2
2. Same AWS region and same key pair for all three instances.
3. Instance type: t3.micro (or the type specified by your lab setup).
4. Security group inbound rules:
   - SSH, TCP port 22, from your IP address.
   - HTTP, TCP port 80, from Anywhere IPv4.
5. MobaXterm and the downloaded .pem key.

Create the three EC2 instances. Wait until all are Running and status checks pass.
Connect to all three instances using MobaXterm.
Username: ubuntu

IMPORTANT:
Write down the PRIVATE IP addresses of Client 1 and Client 2 from the EC2 console.
Example IP addresses used in this lab:
Controller: 172.31.46.219
Client 1:   172.31.33.43
Client 2:   172.31.38.33

Use your own current private IP addresses if they are different.


------------------------------------------------------------
1. SET HOSTNAMES
------------------------------------------------------------

ON CONTROLLER:

sudo hostnamectl set-hostname ansible-controller
hostname


ON CLIENT 1:

sudo hostnamectl set-hostname ansible-client-1
hostname


ON CLIENT 2:

sudo hostnamectl set-hostname ansible-client-2
hostname


------------------------------------------------------------
2. INSTALL ANSIBLE
------------------------------------------------------------

ON CONTROLLER:

sudo apt update

sudo apt install ansible -y

ansible --version


------------------------------------------------------------
3. CONFIGURE ANSIBLE
------------------------------------------------------------

ON CONTROLLER:

ansible-config init --disabled > ansible.cfg

nano ansible.cfg

Inside nano:
1. Press Ctrl + W.
2. Search for: host_key_checking
3. Find the line:
   #host_key_checking=True
4. Change it to:
   host_key_checking=False

Save the file:
Ctrl + O
Press Enter
Ctrl + X

Create the Ansible configuration directory:

sudo mkdir -p /etc/ansible

Move the configuration file:

sudo mv ansible.cfg /etc/ansible/ansible.cfg

Verify the configuration:

ansible --version

Expected output should show:
config file = /etc/ansible/ansible.cfg


------------------------------------------------------------
4. CONFIGURE PASSWORDLESS SSH LOGIN
------------------------------------------------------------

ON CONTROLLER:

Generate an SSH key pair:

ssh-keygen -t rsa

At every prompt, press Enter.
Do not enter a passphrase.

Display the public key:

cat ~/.ssh/id_rsa.pub

Copy the COMPLETE public key line.
Copy only the public key. Never share the private key file named id_rsa.


ON CLIENT 1:

Create the SSH directory:

mkdir -p ~/.ssh

Set directory permission:

chmod 700 ~/.ssh

Open the authorized keys file:

nano ~/.ssh/authorized_keys

Paste the complete public key copied from the controller.

Save:
Ctrl + O
Press Enter
Ctrl + X

Set file permission:

chmod 600 ~/.ssh/authorized_keys


ON CLIENT 2:

Create the SSH directory:

mkdir -p ~/.ssh

Set directory permission:

chmod 700 ~/.ssh

Open the authorized keys file:

nano ~/.ssh/authorized_keys

Paste the SAME complete public key copied from the controller.

Save:
Ctrl + O
Press Enter
Ctrl + X

Set file permission:

chmod 600 ~/.ssh/authorized_keys


TEST SSH FROM THE CONTROLLER:

Connect to Client 1 using its private IP:

ssh ubuntu@172.31.33.43

If a message asks whether to continue connecting, type:

yes

It should connect without asking for the Ubuntu account password or PEM key.
Return to the controller:

exit

Connect to Client 2:

ssh ubuntu@172.31.38.33

If a message asks whether to continue connecting, type:

yes

Return to the controller:

exit

IMPORTANT:
Replace the example private IP addresses with your actual client private IP addresses.
Run these SSH tests FROM THE CONTROLLER, not from a client.


------------------------------------------------------------
5. CONFIGURE ANSIBLE INVENTORY
------------------------------------------------------------

ON CONTROLLER:

Open the inventory file:

sudo nano /etc/ansible/hosts

Add the following content.
Replace the example IP addresses with your actual client private IP addresses.

[clients]
172.31.33.43 ansible_user=ubuntu
172.31.38.33 ansible_user=ubuntu

Save:
Ctrl + O
Press Enter
Ctrl + X


------------------------------------------------------------
6. TEST ANSIBLE CONNECTION
------------------------------------------------------------

ON CONTROLLER:

ansible clients -m ping

EXPECTED RESULT:
Both client machines should return SUCCESS and "ping": "pong".
The output should show both client IP addresses.
A Python interpreter discovery warning may appear; if both clients return SUCCESS
and pong, continue.


------------------------------------------------------------
7. CREATE PROJECT DIRECTORY
------------------------------------------------------------

ON CONTROLLER:

mkdir -p ~/example1

cd ~/example1


------------------------------------------------------------
8. CREATE HTML FILE
------------------------------------------------------------

ON CONTROLLER, inside ~/example1:

nano index.html

Paste the COMPLETE HTML code below:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Learn Ansible</title>
    <meta name="description" content="This is an Index.html file">
</head>
<body>
    <h1>Welcome to Ansible Session</h1>
    <p>Test Ansible Success</p>
</body>
</html>

Save:
Ctrl + O
Press Enter
Ctrl + X

To check the file:

cat index.html


------------------------------------------------------------
9. CREATE ANSIBLE PLAYBOOK (YAML FILE)
------------------------------------------------------------

ON CONTROLLER, inside ~/example1:

nano apache2-install.yml

Paste the COMPLETE YAML code below.
IMPORTANT: Keep the indentation exactly as shown. Use spaces, not tab characters.

---
- name: Install Apache2 on client servers
  hosts: clients
  become: yes
  gather_facts: true

  tasks:
    - name: Update package cache
      apt:
        update_cache: yes

    - name: Install Apache2
      apt:
        name: apache2
        state: present

    - name: Copy HTML file
      copy:
        src: index.html
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: '0644'
      notify: Restart Apache2

  handlers:
    - name: Restart Apache2
      service:
        name: apache2
        state: restarted

Save:
Ctrl + O
Press Enter
Ctrl + X

To check the YAML file:

cat apache2-install.yml


------------------------------------------------------------
10. CHECK PLAYBOOK SYNTAX
------------------------------------------------------------

ON CONTROLLER, inside ~/example1:

ansible-playbook apache2-install.yml --syntax-check

EXPECTED RESULT:

playbook: apache2-install.yml

This confirms that the playbook syntax is valid.


------------------------------------------------------------
11. RUN PLAYBOOK IN CHECK MODE (DRY RUN)
------------------------------------------------------------

ON CONTROLLER:

ansible-playbook apache2-install.yml --check

This performs a dry run. It does not actually install Apache2.
If the handler reports "Could not find the requested service apache2",
this can happen because Apache2 has not actually been installed yet in check mode.

Continue with the actual playbook execution.


------------------------------------------------------------
12. EXECUTE THE PLAYBOOK
------------------------------------------------------------

ON CONTROLLER:

ansible-playbook apache2-install.yml

This playbook performs the following tasks on BOTH client machines:
1. Updates the package cache.
2. Installs Apache2.
3. Copies index.html to /var/www/html/index.html.
4. Restarts the Apache2 service.

EXPECTED RESULT:
The play recap should show both client IP addresses.
For both clients:
unreachable=0
failed=0


------------------------------------------------------------
13. VERIFY APACHE2 ON CLIENT 1
------------------------------------------------------------

ON CLIENT 1:

sudo systemctl status apache2

EXPECTED RESULT:

Active: active (running)

Press q to exit the status screen.


------------------------------------------------------------
14. VERIFY APACHE2 ON CLIENT 2
------------------------------------------------------------

ON CLIENT 2:

sudo systemctl status apache2

EXPECTED RESULT:

Active: active (running)

Press q to exit the status screen.


------------------------------------------------------------
15. VERIFY WEBPAGE ON CLIENT 1
------------------------------------------------------------

ON CLIENT 1:

curl http://localhost

EXPECTED OUTPUT SHOULD CONTAIN:

Welcome to Ansible Session
Test Ansible Success


------------------------------------------------------------
16. VERIFY WEBPAGE ON CLIENT 2
------------------------------------------------------------

ON CLIENT 2:

curl http://localhost

EXPECTED OUTPUT SHOULD CONTAIN:

Welcome to Ansible Session
Test Ansible Success

The same webpage should be available on both client machines.


------------------------------------------------------------
17. COMMON ERRORS AND FIXES
------------------------------------------------------------

1. CONNECTION TIMED OUT

Check:
- EC2 instance is Running.
- EC2 status checks have passed.
- Security group allows SSH TCP port 22 from your IP address.
- Correct public IP is used in MobaXterm.
- MobaXterm username is ubuntu.
- Correct PEM key is selected.


2. PERMISSION DENIED (PUBLICKEY)

Check:
- Username is ubuntu.
- Correct PEM key is selected in MobaXterm.
- The controller's complete public key is present in the client's authorized_keys file.

ON THE AFFECTED CLIENT:

mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

Test SSH FROM CONTROLLER:

ssh ubuntu@CLIENT_PRIVATE_IP


3. /etc/ansible DIRECTORY DOES NOT EXIST

Run on controller:

sudo mkdir -p /etc/ansible

Then move the configuration file:

sudo mv ansible.cfg /etc/ansible/ansible.cfg


4. ANSIBLE PING FAILS OR CLIENT IS UNREACHABLE

Check that both client instances are Running.
Check the private IP addresses in the inventory:

sudo nano /etc/ansible/hosts

Test SSH from controller:

ssh ubuntu@CLIENT_PRIVATE_IP

Then retry:

ansible clients -m ping


5. PYTHON INTERPRETER WARNING

This is normally an informational warning.
If Ansible returns SUCCESS and pong for both clients, continue.


6. APACHE SERVICE NOT FOUND DURING CHECK MODE

Check mode does not actually install Apache2.
Run the actual playbook:

ansible-playbook apache2-install.yml


7. PLAYBOOK YAML OR SYNTAX ERROR

Open the YAML file:

nano apache2-install.yml

Check that:
- Indentation is correct.
- Spaces are used instead of tabs.
- The complete YAML code has been pasted.

Run:

ansible-playbook apache2-install.yml --syntax-check


8. APACHE2 IS INACTIVE

ON THE AFFECTED CLIENT:

sudo systemctl start apache2

sudo systemctl enable apache2

sudo systemctl status apache2


9. WEBPAGE IS NOT DISPLAYED

Check Apache2:

sudo systemctl status apache2

Check the webpage directory:

ls -l /var/www/html/

Check the webpage locally:

curl http://localhost

If the index.html file is missing, run on controller:

cd ~/example1

ansible-playbook apache2-install.yml


10. XAUTH WARNING

Example message:

/usr/bin/xauth: file /home/ubuntu/.Xauthority does not exist

This is normally harmless for terminal-only SSH sessions.
Continue with the lab.


------------------------------------------------------------
18. RESTART AND REBOOT INSTRUCTIONS
------------------------------------------------------------

RESTART APACHE2 SERVICE ONLY (ON CLIENT):

sudo systemctl restart apache2

sudo systemctl status apache2


REBOOT UBUNTU SERVER FROM ITS TERMINAL:

sudo reboot

SSH will disconnect.
Wait for the EC2 instance to restart, then reconnect using MobaXterm.


REBOOT FROM AWS CONSOLE:

1. Open EC2 and select Instances.
2. Select the required instance.
3. Click Instance state.
4. Select Reboot instance.
5. Confirm the action.
6. Wait for status checks to pass.
7. Reconnect using MobaXterm.


START A STOPPED INSTANCE:

1. Select the instance in EC2.
2. Choose Instance state, then Start instance.
3. Wait until the instance is Running.
4. Check the current public and private IP addresses.
5. Update MobaXterm connection details if the public IP has changed.

Reboot only the server that needs it. Do not reboot all three unnecessarily.


------------------------------------------------------------
19. IMPORTANT COMMANDS – QUICK REFERENCE
------------------------------------------------------------

INSTALL ANSIBLE:

sudo apt update
sudo apt install ansible -y
ansible --version


CONFIGURE ANSIBLE:

ansible-config init --disabled > ansible.cfg
nano ansible.cfg
sudo mkdir -p /etc/ansible
sudo mv ansible.cfg /etc/ansible/ansible.cfg


GENERATE SSH KEY:

ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub


SSH TO CLIENTS FROM CONTROLLER:

ssh ubuntu@CLIENT_1_PRIVATE_IP
ssh ubuntu@CLIENT_2_PRIVATE_IP


INVENTORY:

sudo nano /etc/ansible/hosts


TEST CONNECTION:

ansible clients -m ping


CREATE PROJECT AND FILES:

mkdir -p ~/example1
cd ~/example1
nano index.html
nano apache2-install.yml


PLAYBOOK COMMANDS:

ansible-playbook apache2-install.yml --syntax-check
ansible-playbook apache2-install.yml --check
ansible-playbook apache2-install.yml


VERIFY APACHE AND WEBPAGE:

sudo systemctl status apache2
sudo systemctl restart apache2
curl http://localhost


REBOOT:

sudo reboot


------------------------------------------------------------
RESULT
------------------------------------------------------------

Thus, Ansible was installed and configured on the controller machine.
Passwordless SSH communication was established with two client machines.
Both clients were added to the Ansible inventory and connectivity was verified using
the Ansible ping module.

An HTML file and an Ansible YAML playbook were created on the controller.
The playbook was successfully executed to install Apache2 and deploy the HTML webpage
on both client servers. The Apache2 service and deployed webpage were verified
successfully on both clients.


------------------------------------------------------------
END OF EXPERIMENT 7
------------------------------------------------------------

NOTE:
After taking the required screenshots, stop the EC2 instances if they are no longer
needed. Stopping instances may not remove all charges because EBS storage and other
resources can still incur costs. Do not terminate instances unless you no longer
need them.



EXPERIMENT 8 – COMPLETE PRACTICAL PROCEDURE
Jenkins CI Pipeline for a Maven Project and Ansible-Based Artifact Deployment
Implementation used: GitHub → Jenkins/Maven → Ansible → Apache Tomcat
Artifact: ROOT.war
Servers: Jenkins-Server, Ansible-Server, Tomcat-Server

IMPORTANT
---------
1. This procedure is for THREE NEW Ubuntu EC2 instances.
2. The IP addresses below are examples from the previous practice. TOMORROW, replace
   them with the NEW private/public IP addresses shown in your EC2 console.
3. Do not copy old private keys. Generate fresh SSH keys for the new setup.
4. Never paste a private key, .pem file, password, or token into GitHub or this document.
5. Use the same GitHub repository:
   https://github.com/nagashreemgowdar2422/sample_vtricks.git
6. The VTU manual's example uses a JAR. Our completed practical is a web application,
   so Maven generates ROOT.war and Ansible deploys it to Tomcat. This is a valid
   implementation of the same build-and-deploy objective, but it is not the exact
   JAR-to-/opt/deployment example printed in the manual.

AIM (VTU-ALIGNED)
-----------------
To set up a Jenkins Continuous Integration (CI) pipeline for a Maven project,
archive the build artifact generated by Jenkins, and use Ansible to automate
deployment of the artifact to a target machine.

OVERVIEW
--------
GitHub → Jenkins (Maven build) → WAR artifact → Ansible Server → Tomcat Server
The deployed web application is verified using a browser.

PART 1 – CREATE THREE AWS EC2 INSTANCES
---------------------------------------
In AWS Console → EC2 → Launch instances, create:

1. Jenkins-Server
2. Ansible-Server
3. Tomcat-Server

Suggested settings used in the practice:
- Ubuntu Server
- t3.micro (if available)
- 8 GiB storage
- Same VPC and same security group
- Create/download a NEW EC2 key pair and keep its .pem file secure

Security group inbound rules:
- SSH TCP 22 from your current public IP
- SSH TCP 22 from the same security group (server-to-server SSH)
- Custom TCP 8080 from your current public IP (Jenkins)
- Custom TCP 9090 from your current public IP (Tomcat)

Record the NEW addresses:
Jenkins public IP: __________________________
Jenkins private IP: _________________________
Ansible public IP: __________________________
Ansible private IP: _________________________
Tomcat public IP: ___________________________
Tomcat private IP: __________________________

In the commands below, replace:
JENKINS_PRIVATE_IP with the new Jenkins private IP
ANSIBLE_PRIVATE_IP with the new Ansible private IP
TOMCAT_PRIVATE_IP with the new Tomcat private IP
JENKINS_PUBLIC_IP with the new Jenkins public IP
TOMCAT_PUBLIC_IP with the new Tomcat public IP

PART 2 – CONNECT TO THE SERVERS
-------------------------------
Use MobaXterm → Session → SSH.
- Remote host: server's PUBLIC IP
- Username: ubuntu
- Advanced SSH settings: select the downloaded EC2 .pem private key

Open separate SSH sessions/tabs for all three servers.
Run the commands in the correct server terminal as indicated below.

PART 3 – JENKINS SERVER: INSTALL JAVA AND JENKINS
------------------------------------------------
Run on JENKINS-SERVER:

sudo apt update
sudo apt install -y fontconfig openjdk-21-jre curl wget git
java -version

Add the Jenkins repository and install Jenkins:

sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins

Get the initial Jenkins password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Open in your browser:
http://JENKINS_PUBLIC_IP:8080

Complete the Jenkins setup wizard:
- Unlock Jenkins using the initial password
- Install suggested plugins
- Create the administrator account
- Finish setup

If the Jenkins service is not active:

sudo systemctl restart jenkins
sudo systemctl status jenkins

PART 4 – JENKINS SERVER: INSTALL MAVEN
--------------------------------------
Run on JENKINS-SERVER:

sudo apt update
sudo apt install -y maven
mvn -version

Jenkins will also be configured to use its own Maven installation in the Jenkins
Tools page (see Part 11). The tool name used in this procedure is Maven3.

PART 5 – ANSIBLE SERVER: INSTALL ANSIBLE
----------------------------------------
Run on ANSIBLE-SERVER:

sudo apt update
sudo apt install -y software-properties-common
sudo apt install -y ansible
ansible --version

Create the Lab 8 working directory:

mkdir -p ~/lab8
cd ~/lab8

PART 6 – TOMCAT SERVER: INSTALL JAVA 17 AND APACHE TOMCAT
---------------------------------------------------------
Run on TOMCAT-SERVER:

sudo apt update
sudo apt install -y openjdk-17-jdk wget curl
java -version

Set JAVA_HOME:

echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' | sudo tee /etc/profile.d/java.sh
source /etc/profile.d/java.sh
echo $JAVA_HOME

Download and extract the complete Tomcat 10.1.36 archive:

cd /tmp
wget https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.36/bin/apache-tomcat-10.1.36.tar.gz
tar -tzf apache-tomcat-10.1.36.tar.gz | head

If an incomplete folder from an earlier attempt exists, remove it first:

sudo rm -rf /opt/apache-tomcat-10.1.36

Extract the full archive into /opt:

sudo tar -xzf /tmp/apache-tomcat-10.1.36.tar.gz -C /opt
sudo chmod +x /opt/apache-tomcat-10.1.36/bin/*.sh

Verify that the required folders exist:

ls /opt/apache-tomcat-10.1.36
ls /opt/apache-tomcat-10.1.36/bin

Change Tomcat's HTTP port from 8080 to 9090:

sudo nano /opt/apache-tomcat-10.1.36/conf/server.xml

Inside the file, find the HTTP Connector line containing port="8080".
Change only that port value to port="9090".
Save: Ctrl+O, Enter. Exit: Ctrl+X.

Start Tomcat:

sudo env JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 /opt/apache-tomcat-10.1.36/bin/startup.sh

Verify that Tomcat is listening:

sudo ss -tlnp | grep 9090
curl -I http://localhost:9090

Open in browser:
http://TOMCAT_PUBLIC_IP:9090

The Tomcat welcome page should appear.

PART 7 – CONFIGURE JENKINS-TO-ANSIBLE SSH
-----------------------------------------
Purpose: Jenkins Server must be able to transfer the WAR file to Ansible Server
without asking for a password.

7A. Run on JENKINS-SERVER – generate a new SSH key pair for the Jenkins user:

sudo -u jenkins mkdir -p /var/lib/jenkins/.ssh
sudo -u jenkins chmod 700 /var/lib/jenkins/.ssh
sudo -u jenkins ssh-keygen -t rsa -b 4096 -N "" -f /var/lib/jenkins/.ssh/id_rsa

Display ONLY the public key:

sudo cat /var/lib/jenkins/.ssh/id_rsa.pub

Copy the complete displayed public-key line.

7B. Run on ANSIBLE-SERVER:

mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys

Paste the Jenkins PUBLIC key as one complete line.
Save: Ctrl+O, Enter. Exit: Ctrl+X.

Then run:

chmod 600 ~/.ssh/authorized_keys

7C. Test from JENKINS-SERVER:

sudo -u jenkins ssh -i /var/lib/jenkins/.ssh/id_rsa -o StrictHostKeyChecking=accept-new ubuntu@ANSIBLE_PRIVATE_IP

If connected, type:

exit

The SSH connection should work without asking for the Ansible user's password.

PART 8 – CONFIGURE ANSIBLE-TO-TOMCAT SSH
----------------------------------------
Purpose: Ansible Server must be able to connect to Tomcat Server.

8A. Run on ANSIBLE-SERVER – generate a new SSH key pair:

ssh-keygen -t rsa -b 4096

When asked for the file location, press Enter to accept:
 /home/ubuntu/.ssh/id_rsa

When asked for a passphrase, press Enter twice to leave it empty.

Display the PUBLIC key:

cat ~/.ssh/id_rsa.pub

Copy the complete public-key line.

8B. Run on TOMCAT-SERVER:

mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys

Paste the Ansible PUBLIC key as one complete line.
Save: Ctrl+O, Enter. Exit: Ctrl+X.

Then run:

chmod 600 ~/.ssh/authorized_keys

8C. Run on ANSIBLE-SERVER – add the Tomcat host key and test SSH:

ssh-keyscan -H TOMCAT_PRIVATE_IP >> ~/.ssh/known_hosts
chmod 600 ~/.ssh/known_hosts
ssh ubuntu@TOMCAT_PRIVATE_IP

If connected, type:

exit

PART 9 – CREATE THE MAVEN WEB PROJECT IN GITHUB
-----------------------------------------------
Use the existing public repository:
https://github.com/nagashreemgowdar2422/sample_vtricks

The repository must contain this structure:

sample_vtricks/
  pom.xml
  src/
    main/
      webapp/
        index.jsp

The following pom.xml is the working Maven WAR configuration.
In GitHub, open pom.xml → Edit → replace its contents with:

----- BEGIN pom.xml -----

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>sample_vtricks</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>
    <build>
        <finalName>ROOT</finalName>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.5.1</version>
                <configuration>
                    <failOnMissingWebXml>false</failOnMissingWebXml>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

----- END pom.xml -----

Create the file src/main/webapp/index.jsp in GitHub.
If the folders do not exist, create them in this order:
src → main → webapp → index.jsp

Paste:

----- BEGIN index.jsp -----

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Lab Program 8</title>
</head>
<body>
    <h1>Jenkins CI/CD Pipeline Successful!</h1>
    <h2>Welcome to the Maven Web Application</h2>
    <p>Deployed automatically using Jenkins, Ansible and Apache Tomcat.</p>
    <p>Lab Program 8 - DevOps</p>
</body>
</html>

----- END index.jsp -----

Commit the changes to the main branch.
Do not upload any .pem files, private keys, passwords, or credentials.

PART 10 – INSTALL JENKINS PLUGIN
-------------------------------
Open Jenkins:
http://JENKINS_PUBLIC_IP:8080

Go to:
Manage Jenkins → Plugins → Available plugins

Search for and install:
Publish Over SSH

Restart Jenkins if the plugin page asks you to.

PART 11 – CONFIGURE MAVEN IN JENKINS
------------------------------------
Go to:
Manage Jenkins → Tools → Maven installations → Add Maven

Set:
Name: Maven3
Install automatically: checked
Version: choose an available stable Maven version

Click Save.

PART 12 – CONFIGURE PUBLISH OVER SSH IN JENKINS
-----------------------------------------------
Go to:
Manage Jenkins → System → Publish over SSH

Under SSH Servers, click Add.

Set:
Name: ansible-server
Hostname: ANSIBLE_PRIVATE_IP
Username: ubuntu
Remote Directory: /home/ubuntu

Under Advanced:
Path to key: /var/lib/jenkins/.ssh/id_rsa
Passphrase: leave blank

Use the Test Configuration button if shown.
Save the configuration.

IMPORTANT:
The global Remote Directory is /home/ubuntu.
In the Jenkins job's SSH transfer settings, leave the job-level Remote Directory
BLANK. This ensures the file is transferred to /home/ubuntu/ROOT.war and avoids
an accidental target/target folder.

PART 13 – CREATE AND CONFIGURE THE JENKINS FREESTYLE JOB
-------------------------------------------------------
Open Jenkins Dashboard → New Item.

Enter:
Item name: SpendWise-Maven-Build
Select: Freestyle project
Click OK.

A. Source Code Management:
- Select Git.
- Repository URL:
  https://github.com/nagashreemgowdar2422/sample_vtricks.git
- Credentials: None (the repository is public).
- Branch Specifier: */main

B. Build:
- Click Add build step.
- Select Invoke top-level Maven targets.
- Maven Version: Maven3
- Goals: clean package
- POM File: leave blank (pom.xml is in the repository root).

C. Post-build Actions – archive the artifact:
- Click Add post-build action.
- Select Archive the artifacts.
- Files to archive:
  target/*.war

D. Post-build Actions – transfer the WAR:
- Add the Send build artifacts over SSH action.
- SSH Server: ansible-server
- Source files:
  target/ROOT.war
- Remove prefix: leave blank
- Remote directory: leave BLANK
- Exec command: leave blank

Click Save.

PART 14 – CREATE ANSIBLE INVENTORY
----------------------------------
Run on ANSIBLE-SERVER:

mkdir -p ~/lab8
cd ~/lab8
nano inventory

Enter the following, replacing the example IP with the NEW Tomcat private IP:

[tomcat]
TOMCAT_PRIVATE_IP ansible_user=ubuntu

Save: Ctrl+O, Enter. Exit: Ctrl+X.

Test Ansible connectivity:

ansible -i ~/lab8/inventory tomcat -m ping

Expected successful result contains:

SUCCESS
"ping": "pong"

PART 15 – CREATE THE ANSIBLE DEPLOYMENT PLAYBOOK
------------------------------------------------
Run on ANSIBLE-SERVER:

cd ~/lab8
nano deploy.yml

Enter this complete YAML:

----- BEGIN deploy.yml -----

---
- name: Deploy Maven WAR artifact to Tomcat
  hosts: tomcat
  gather_facts: true
  become: yes

  tasks:
    - name: Copy the WAR artifact to Tomcat webapps
      ansible.builtin.copy:
        src: /home/ubuntu/ROOT.war
        dest: /opt/apache-tomcat-10.1.36/webapps/ROOT.war
        mode: '0644'

----- END deploy.yml -----

Save: Ctrl+O, Enter. Exit: Ctrl+X.

Check that the WAR file has arrived from Jenkins before running the playbook:

ls -l /home/ubuntu/ROOT.war

If the file is not present, go to Jenkins and run the build first.
Do not run the playbook until ROOT.war exists at this path.

PART 16 – RUN THE JENKINS BUILD
-------------------------------
Open Jenkins Dashboard → SpendWise-Maven-Build → Build Now.

Click the running build number → Console Output.

Look for:
- Git checkout completed
- Maven build completed successfully
- BUILD SUCCESS
- Artifact archived
- Publish Over SSH transferred 1 file(s)
- Finished: SUCCESS

Check on ANSIBLE-SERVER:

ls -lh /home/ubuntu/ROOT.war

The file should be present.

PART 17 – RUN THE ANSIBLE DEPLOYMENT
------------------------------------
Run on ANSIBLE-SERVER:

ansible-playbook -i ~/lab8/inventory ~/lab8/deploy.yml

Expected successful recap should show:
- unreachable=0
- failed=0
- changed=1 on the first deployment (or changed=0 if already identical)

PART 18 – VERIFY THE DEPLOYMENT
-------------------------------
Run on TOMCAT-SERVER:

ls -lh /opt/apache-tomcat-10.1.36/webapps/ROOT.war
ls -ld /opt/apache-tomcat-10.1.36/webapps/ROOT

Check Tomcat is listening:

sudo ss -tlnp | grep 9090

If the WAR has been copied but the application has not appeared, wait briefly
for Tomcat's automatic deployment and check again.

Open in browser:

http://TOMCAT_PUBLIC_IP:9090/

Expected page text:

Jenkins CI/CD Pipeline Successful!
Welcome to the Maven Web Application
Deployed automatically using Jenkins, Ansible and Apache Tomcat.
Lab Program 8 - DevOps

PART 19 – RESULT
----------------
The Jenkins CI pipeline successfully retrieved the Maven project from GitHub,
built and packaged the web application, archived and transferred the generated
WAR artifact, and Ansible deployed it to the Apache Tomcat server. The deployed
application was verified successfully through a web browser.

IMPORTANT TROUBLESHOOTING
-------------------------
1. Jenkins page does not open:
   - Check Jenkins service:
     sudo systemctl status jenkins
   - Check EC2 security group inbound TCP 8080.
   - Restart if required:
     sudo systemctl restart jenkins

2. Tomcat page does not open:
   - On Tomcat Server:
     sudo ss -tlnp | grep 9090
     curl -I http://localhost:9090
   - Check EC2 security group inbound TCP 9090.
   - Check Tomcat startup:
     sudo env JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 /opt/apache-tomcat-10.1.36/bin/startup.sh

3. Ansible ping fails:
   - Confirm inventory contains the NEW Tomcat private IP.
   - Confirm Ansible public key is in Tomcat's ~/.ssh/authorized_keys.
   - Check permissions:
     chmod 700 ~/.ssh
     chmod 600 ~/.ssh/authorized_keys

4. Jenkins cannot transfer the artifact:
   - Confirm Jenkins public key is in Ansible's ~/.ssh/authorized_keys.
   - Confirm Publish Over SSH Hostname is the NEW Ansible private IP.
   - Confirm the global Remote Directory is /home/ubuntu.
   - Confirm the job-level Remote Directory is BLANK.
   - Check the Jenkins console output.

5. Ansible says source file does not exist:
   - On Ansible Server:
     ls -lh /home/ubuntu/ROOT.war
   - If missing, run the Jenkins build again and check the SSH transfer result.

6. Tomcat installation says startup.sh does not exist:
   - Verify:
     ls /opt/apache-tomcat-10.1.36/bin
   - The complete archive must be extracted into /opt. Do not create an empty
     Tomcat directory and assume the installation is complete.

7. Ansible reports permission or connection errors:
   - Verify server-to-server SSH connectivity.
   - Verify the private IPs are from the same VPC/network.
   - Verify security group allows TCP 22 from the same security group.

AFTER THE PRACTICAL
-------------------
- Take screenshots of Jenkins job configuration, Jenkins Console Output,
  Ansible successful play recap, and the deployed Tomcat webpage.
- Stop the three EC2 instances if you need to preserve them for later.
- Do not terminate them if you intend to reuse them.
- Public IP addresses can change after Stop/Start. Recheck IP addresses before
  reconnecting. Update Jenkins and Ansible configurations if private IPs change.
- Keep the EC2 .pem file and SSH private keys secure. Never upload them to GitHub.

END OF EXPERIMENT 8
