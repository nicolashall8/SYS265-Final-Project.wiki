### Redundant DHCP Test

Note: This works across all systems but documented tests took place only on w1-group4.

* On w1, log in using the domain admin created earlier.
* Open Powershell and run the  `ipconfig /all` command to verify that the system's IP address.
* The output should look similar to the below screenshot. The highlighted portion shows the current IP addresss:
![](https://user-images.githubusercontent.com/70605672/115159001-0455c800-a05f-11eb-8572-cac2ddaff475.PNG)
* Now, turn off one of the DHCP machines and run `ipconfig /release` to release the IP address.
* Run the command `ipconfig /renew` to renew the IP address with the running DHCP machine.
* The output for both above commands should look something like the below screenshot.
![](https://user-images.githubusercontent.com/70605672/115159130-ae355480-a05f-11eb-9f6c-0f15996deff1.png)

Video Demo (Timestamp 1:45): https://drive.google.com/file/d/1T4kJ8p5yIOuguI1LF0IIBE-1P_bOxrTX/view?usp=sharing