### Mgmt1 Configuration Setup

Windows 10 

mgmt1-group4: 172.16.1.14

w1-group4: 172.16.1.102

w2-group4: 172.16.1.101

* Configure network settings: `Change adapter options -> Right click adapter -> Properties -> Click IPv4 -> Type in IP, subnet mask, default gateway, and DNS address`
* Join the domain: `Control Panel -> System and Security -> Click System -> Under Computer name, domain, and workgroup settings, click Change Settings -> Under Member of, click Domain -> Type in domain name and credentials`
* Remote Management tools for MGMT1: `Through server manger, install ADDS and ADLDS tools, DHCP Server Tools, DNS Server Tools, and File Service Tools`

### Joining the DC servers to MGMT1 and setting up redundant ADDS

On MGMT1:
* On Server Manager, go to Manage, Add Servers, and add both DC1 and DC2 to the by clicking on them and clicking on the arrow in the middle. It is recommended you add DC1 first and then DC2 to make sure at least one is working properly before adding a second.

For Redundant ADDS:
* This is fairly simple. Make sure both servers are available under AD DS and DNS. since they are both operating on the same domain, the information they share should be the same.
* To check this, check Active Directory Users and Computers for both under AD DS and check their DNS records through the DNS Manager under DNS.

### Domain Group Policy: Wallpaper

* Create a shared folder under the domain: `Server Manager -> File and Storage Services -> Shares ->  Right click & New Share -> \\\dc1-group4.group4.local\Wallpaper`
* Add the wallpaper jpg file to the folder
* In Active Directory: `Create a new OU called Wallpaper Deploy -> Add mgmt1, w1, w2, and Group Four user to Wallpaper Deploy`
* In Group Policy Management: `Navigate to Wallpaper Deploy and create a new group policy called Deploy WP -> Edit the GP -> User Configuration -> Administrative Templates -> Desktop -> Open Desktop Wallpaper -> Specify the location of the wallpaper jpg file -> Apply`
* On w1, w2, and mgmt1: `gpupdate /force` & `gpresult /Scope Computer /v`

### Milestone 3: linux-admins Security Group

To log in as a domain user on a linux machine, you will need to install a few packages, the most important of which is realmd. To install the required packages, run the following command on a linus machine (we ran ours on util)

` # yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python `

Once these packages are installed, use the following command format to join realmd on the machine to the domain to allow access.

` realm join --user=[domain user account] [domain name] `

The command we used was ` realm join --user=group4-adm group4.local `

When prompted, enter the password for the domain user. You shouldn't be met with much output, which is a good thing! The next step is to edit the sssd.conf file found in /etc/sssd. Edit the file so it looks like the following.

![](https://user-images.githubusercontent.com/70605672/116838170-710ead80-ab9b-11eb-92e8-5bfbdeb7fa51.png)

To finalize these configurations, restart the sssd service with ` systemctl restart sssd `.

This configuration will allow you to log on to the machine with a domain user account.

To allow for a specific group to sudo on this linux machine, you will need to complete a few more steps. First of all, create a new security group on one of your domain controllers through server manager (in this case that group is linux-admins). We also created a user, linadtest, to belong solely to this group to test things.

To add this security group to your allowed group of admins for sudoing, you will need to edit the sudoers file found in /etc. Edit /etc/sudoers to look add a section like the one in yellow below.

![](https://user-images.githubusercontent.com/70605672/116838648-1c6c3200-ab9d-11eb-8db1-0bc18f745d31.png)

After adding this line, you will be able to log in and sudo with any users in the declared group.