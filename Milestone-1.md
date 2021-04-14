### DC1 & DC2 Configuration Setup

dc1-group4: 172.16.1.12

dc2-group4: 172.16.1.13

* Setup Administrator password
* Since it's Server Core, run: `sconfig`
* Configure network settings: Select `8) Network Settings`
* Install Active Directory on powershell: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* Install Forest: `Install-ADDSForest -DomainName group4.local`
* Join Domain: Select `1) Domain/Workgroup` and enter Domain Administrator credentials and the domain name, group4. Change the system hostname and restart. 

### DFS1 & DFS2 Configuration Setup

dfs1-group4: 172.16.1.162

dfs2-group4: 172.16.1.161

* Setup Administrator password
* Since it's Server Core, run: `sconfig`
* Configure network settings: Select `8) Network Settings`
* Join Domain: Select `1) Domain/Workgroup` and enter Domain Administrator credentials and the domain name, group4. Change the system hostname and restart. 

### Docker and Mgmt2 Configuration Setup

docker-group4: 172.16.1.5

mgmt2-group4: 172.16.1.160

* Configure network settings: `sudo vi /etc/netplan/00-installer-config.yaml`
* Apply changes: `sudo netplan apply`
* Check network settings: `ip addr`



