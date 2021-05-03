### Ansible Service Test

Using Ansible, we deployed the mySQL service known as MariaDB to Util through the use of a yum install.  
  
First, you create a yml file in the ansible directory  
Below is the YAML file used in this process:
![](https://user-images.githubusercontent.com/70605672/115630019-59007980-a2d1-11eb-9ea2-da76fda25156.png)

When run, the file outputs the following:
![](https://user-images.githubusercontent.com/70605672/115630143-80efdd00-a2d1-11eb-92ab-c98004915976.png)

The file yumansible.txt contains the IP address of the machine on which the service was installed. As cat of the file shows the following:
![](https://user-images.githubusercontent.com/70605672/115630358-e5ab3780-a2d1-11eb-9ecb-336d8005cc87.png)
The IP address returned by that cat matches the IP address of util-group4.

To check that mariadb is up and running on util-group4, you can execute the command ` systemctl status mariadb.service `, which should return something akin to the following screenshot:
![](https://user-images.githubusercontent.com/70605672/115630953-ed1f1080-a2d2-11eb-9d10-d90eccbe95bf.png)

Video Demo (Timestamp 3:10): https://drive.google.com/file/d/1sFnT2k4xJxva0j4UBTNaXQl-8sGCxUr5/view?usp=sharing