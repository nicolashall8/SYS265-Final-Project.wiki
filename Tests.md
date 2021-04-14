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