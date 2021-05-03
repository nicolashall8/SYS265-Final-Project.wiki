### Ansible Controller and Nodes Setup

Controller: mgmt2 (172.16.1.160)

Nodes: dhcp1 (172.16.1.10) & dhcp2 (172.16.1.11)

Create privileged deployer accounts on controller and nodes: 
* Ubuntu: `adduser deployer` & `usermod -aG sudo deployer`
* CentOS: `adduser deployer` , `passwd deployer` , `usermod -aG wheel deployer`

* Install ansible on controller: `sudo apt install ansible sshpass python3-paramiko`

Passwordless SSH file: 
* vi /etc/sudoers.d/sys265
* `deployer      ALL=(ALL)     NOPASSWD: ALL`

* Create RSA key pair: `ssh-keygen` (make sure it's on deployer and create a passphrase)
* Copy the public key to nodes: `ssh-copy-id deployer@172.16.1.10` `ssh-copy-id deployer@172.16.1.11`

Add the key and enable passwordless SSH: 
* `eval $(ssh-agent)`
* `ssh-add`

Test Ansible:
* Create ansible directory: `mkdir -p ansible/roles`
* In ansible directory: `echo 172.16.1.10 >> inventory.txt` & `echo 172.16.1.11 >> inventory.txt`
* `ansible all -m ping -i inventory.txt`

### Milestone 3: Install APT Package with Ansible

The process for installing an APT package with Ansible is a fairly simple one. Below is a screenshot showing the .yml file used to install the apt package, in this case that package is apache2. The package can be edited to be a different package if desired, although for this, the ease of testing apache2 is what led to its utilization.

Below is a screenshot of the playbook used:

![](https://user-images.githubusercontent.com/70605672/116009279-a12bde80-a5e6-11eb-8e9c-60484b4cab45.png)

Below is a screenshot of that playbook being run:

![](https://user-images.githubusercontent.com/70605672/116009253-75105d80-a5e6-11eb-9f7e-41eb64092e99.png)

Below is a screenshot of aptinventory.txt which contains the IP address of docker-group4, the Ubuntu system which we installed Apache on:

![](https://user-images.githubusercontent.com/70605672/116009307-d59f9a80-a5e6-11eb-958c-b930b241f3b0.png)

### Milestone 3: Ansible Windows User

The process for making a Windows User with ansible is a similar one to installing an APT package. To begin, you will want to run ` ansible-galaxy collection install community.windows ` to install win_domain_user. Win_domain_user is what will be used in the playbook to create a domain user as opposed to a normal system user. The playbook we used for our installation can be seen below:

![](https://user-images.githubusercontent.com/70605672/116831813-a4dbda00-ab7f-11eb-9570-216997587b80.png)

If run successfully on a domain controller (dc1 in our case), you will have created a new windows user and be able to log in on any windows machine on the domain.