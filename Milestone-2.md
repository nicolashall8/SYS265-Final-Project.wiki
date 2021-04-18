### Setting up Ansible Controller and Nodes

Controller - mgmt2 (172.16.1.160)
Nodes - dhcp1 (172.16.1.10) & dhcp2 (172.16.1.11)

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