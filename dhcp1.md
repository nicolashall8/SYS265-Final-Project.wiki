### Setting up and Configuring DHCP

CentOS7 x2 - DHCP1: 172.16.1.10 DHCP2: 172.16.1.11

* Install the DHCP service `sudo yum isntall DHCP`
* For ease of use, copy the sample config file to the main directory `cp /usr/share/doc/dhcp-4.2.5/dhcpd.conf.example /etc/dhcp/dhcpd.conf`
* Edit the file `vi /etc/dhcp/dhcp.conf`
* Make the necessary changes to the file, enter your network information ex: network 172.16.1.0 subnet 255.255.255.0 and other relevant network information such as the networks DNS servers and range.
* Run the service `systemctl start DHCP` or `systemctl restart DHCP`, then `systemctl status DHCP`