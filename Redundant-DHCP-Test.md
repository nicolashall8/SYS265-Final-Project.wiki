### Redundant DHCP Test

Note: This works across all systems but documented tests took place only on w1-group4.

* On w1, log in using the domain admin created earlier.
* Open Powershell and run the 'ipconfig /all' command to verify that the system's IP address.
* The output should look similar to the below screenshot. The highlighted portion shows the current IP addresss:
![](https://user-images.githubusercontent.com/70605672/115159001-0455c800-a05f-11eb-8572-cac2ddaff475.PNG)

* Now, turn off one of the dc machines, restart w1, and log back in using the domain admin.
* Run the same commands as above, and your output for Write-Host $env:LOGONSERVER should now output the name of the other dc machine, as shown below.
![](https://user-images.githubusercontent.com/70605672/114789365-03682200-9d51-11eb-8c8d-bbecf364b18f.png)
* The DNS services will still operate, as will AD services.