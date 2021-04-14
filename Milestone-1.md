### FW1 Configuration Setup

PFSense

fw1-group4:
* LAN: 172.16.1.2
* WAN: 10.0.17.13

### DC1 & DC2 Configuration Setup

Windows Server Core 2019

dc1-group4: 172.16.1.12

dc2-group4: 172.16.1.13

* Setup Administrator password
* Run: `sconfig`
* Configure network settings: Select `8) Network Settings`
* Install Active Directory on powershell: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* Install Forest: `Install-ADDSForest -DomainName group4.local`
* Join Domain: Select `1) Domain/Workgroup` and enter Domain Administrator credentials and the domain name, group4. Change the system hostname and restart. 

### DFS1 & DFS2 Configuration Setup

Windows Server Core 2019 

dfs1-group4: 172.16.1.162

dfs2-group4: 172.16.1.161

* Setup Administrator password
* Run: `sconfig`
* Configure network settings: Select `8) Network Settings`
* Join Domain: Select `1) Domain/Workgroup` and enter Domain Administrator credentials and the domain name, group4. Change the system hostname and restart. 

### Docker and Mgmt2 Configuration Setup

Ubuntu

docker-group4: 172.16.1.5

mgmt2-group4: 172.16.1.160

* Configure network settings: `sudo vi /etc/netplan/00-installer-config.yaml`
* Apply changes: `sudo netplan apply`
* Check network settings: `ip addr`

### DHCP1, DHCP2, & Util Configuration Setup

CentOS 7

dhcp1-group4: 172.16.1.10

dhcp2-group4: 172.16.1.11

util-group4: 172.16.1.15

* Configure network settings & change hostname: `nmtui`
* 

### Mgmt1, W1 & W2 Configuration Setup

Windows 10 

mgmt1-group4: 172.16.1.14

w1-group4: 172.16.1.100

w2-group4: 172.16.1.150

* Configure network settings: Change adapter options -> Right click adapter -> Properties -> Click IPv4 -> Type in IP, subnet mask, default gateway, and DNS address
* Join the domain: Control Panel -> System and Security -> Click System -> Under Computer name, domain, and workgroup settings, click Change Settings -> Under Member of, click Domain -> Type in domain name and credentials



