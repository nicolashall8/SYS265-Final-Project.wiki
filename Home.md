Welcome to the SYS265-Final-Project wiki!

### Network Diagram

![Group_4_Network_Diagram](https://user-images.githubusercontent.com/70605672/116009873-d5ed6500-a5e9-11eb-883e-14afd91a8ec6.png)

### Final Project VMs

| VM Name | LAN IP | Description|
| --------| -------|  --------- |
| [[fw1]] | 172.16.1.2 | pfSense Firewall |
| [[dc1]] | 172.16.1.12 | Server Core Domain Controller |
| [[dc2]] | 172.16.1.13 | Server Core Domain Controller |
| [[dfs1]] | 172.16.1.162 | Server Core File Server |
| [[dfs2]] | 172.16.1.161 | Server Core File Server |
| [[dhcp1]] | 172.16.1.10 | CentOS 7 DHCP |
| [[dhcp2]] | 172.16.1.11 | CentOS 7 DHCP |
| [[util]] | 172.16.1.104 | CentOS 7 Application Server |
| [[mgmt1]] | 172.16.1.14 | Server GUI Domain Administration |
| [[mgmt2]] | 172.16.1.160 | Ubuntu Ansible Controller |
| [[w1]] | 172.16.1.102 | Windows 10 Workstation |
| [[w2]] | 172.16.1.101 | Windows 10 Workstation |
| [[docker]] | 172.16.1.5 | Ubuntu Docker Server |

[[Milestone 1]]

[[Milestone 2]]

[[Milestone 3]]

RVTM
| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1 | [[Redundant ADDS Test]] |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [[Redundant DHCP Test]] |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook. | [[Ansible Service Test]] |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems | [[Active Directory Infrastructure Test]] |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [[AD Security Group Test]] |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [[Docker Test]] |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [[Group Policy: Remote Test]] |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1 | [[Group Policy: Wallpaper Test]] |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share | [[Group Policy: DFS Test]] |
| 11 | Use Ansible to install an apt-package. | [[ Ansible APT Test ]] |
| 12 | Use Ansible to install a yum package | [[Ansible Service Test]] |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [[Ansible Linux User Test]] |
| 14 | Use Ansible to add a new Windows domain user. | [[ Ansible Windows User Test ]] |
| 15 | Create a Project Management Solution and document it | [[Project Management]] |