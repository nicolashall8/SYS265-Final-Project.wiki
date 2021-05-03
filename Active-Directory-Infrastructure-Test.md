### Active Directory Infrastructure Test

This test is a fairly easy ones, especially for the Windows systems.

For DC1, DC2, DFS1, and DFS2:
* After booting up the system, type in sconfig to get to the configuration page.
* Once on this page, if the system is already part of the domain, you will see something similar to the following:

DC1:
![](https://user-images.githubusercontent.com/70605672/115625716-78e06f00-a2ca-11eb-9ee7-1fe5c039b492.png)

DC2:
![](https://user-images.githubusercontent.com/70605672/115626068-f7d5a780-a2ca-11eb-9268-2c002c1b76ca.png)

DFS1:
![](https://user-images.githubusercontent.com/70605672/115626319-569b2100-a2cb-11eb-9757-49ec8ed105f6.png)

DFS2:
![](https://user-images.githubusercontent.com/70605672/115626433-7e8a8480-a2cb-11eb-89b7-4288ae838822.png)


For a Linux Machine (in this case dhcp1-group4)

Similarly to the Windows Server Core machines, linux machines are fairly simple to test for this.
* Once logged in, type the command nmtui to bring up the GUI connection editor.
* Edit the first connection (named something like ens192)
* When looking at the Search domains section (highlighted in this screenshot for clarity), the domain should be listed
![](https://user-images.githubusercontent.com/70605672/115627113-73842400-a2cc-11eb-9c1a-96d58b685295.png)

Video Demo: https://drive.google.com/file/d/1AEEXi1JNCRbmNnygeYJ--Tqy63PzOOqo/view?usp=sharing