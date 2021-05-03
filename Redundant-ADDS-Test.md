### Redundant ADDS Test

Note: This works across all systems but documented tests took place only on w1-group4.

* On w1, log in using the domain admin created earlier.
* Open Powershell and run the following commands with both dc servers online.
```
Clear-DnsClientCache
Get-DnsClinetCache
hostname
Write-Host $env:LOGONSERVER
Test-Connection fw-group4
Get-DnsClientCache
```
* The output should look similar to the below screenshot:
![](https://user-images.githubusercontent.com/70605672/114789081-8d63bb00-9d50-11eb-8b76-d62b3789aca8.png)

* Now, turn off one of the dc machines, restart w1, and log back in using the domain admin.
* Run the same commands as above, and your output for Write-Host $env:LOGONSERVER should now output the name of the other dc machine, as shown below.
![](https://user-images.githubusercontent.com/70605672/114789365-03682200-9d51-11eb-8c8d-bbecf364b18f.png)
* The DNS services will still operate, as will AD services.

Video Demo:
https://drive.google.com/file/d/1AEEXi1JNCRbmNnygeYJ--Tqy63PzOOqo/view?usp=sharing