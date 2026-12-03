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
