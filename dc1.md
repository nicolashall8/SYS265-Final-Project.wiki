### DC1 Configuration Setup

Windows Server Core 2019

dc1-group4: 172.16.1.12

dc2-group4: 172.16.1.13

* Setup Administrator password
* Run: `sconfig`
* Configure network settings: Select `8) Network Settings`
* Install Active Directory on powershell: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* Install Forest: `Install-ADDSForest -DomainName group4.local`
* Join Domain: Select `1) Domain/Workgroup` and enter Domain Administrator credentials and the domain name, group4. Change the system hostname and restart. 