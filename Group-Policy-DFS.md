First, go to group policy management and create a new OU, and then right-click the OU and create a new GPO  
![final1](https://user-images.githubusercontent.com/70866756/116833425-19fedd80-ab87-11eb-9e80-8fa29da73eae.PNG)  
Right-click the GPO, go to user configuration, policies, windows settings, then folder redirection.  
For each folder in the list set it to the following:  
* Setting: Basic - Redirect everyone's folder to the same location  
* Target folder location: Create a folder for each user under the root path  
* Root path: Set the path to the desired dfs folder, in my case it was \\dfs1-group4\dfs1  
![final2](https://user-images.githubusercontent.com/70866756/116833664-7f070300-ab88-11eb-8828-edabbfda75f6.PNG)  
Then click apply and ok, then repeat this process for each of the other folders  
  
Go to the Security filtering on the GPO and click add  
In this add domain users and whichever workstations you wish to add, in my case I added w1 and w2
Then right-click on the group policy under the links section and click enforce  
![final3](https://user-images.githubusercontent.com/70866756/116833853-7b27b080-ab89-11eb-9933-af63bf2e4c1b.PNG)  
To test this log onto both of the designated machines in the GPO and go to cmd and type in gpupdate /enforce, this will apply the group policy  
To show that it works log on again and go to the dfs directory and find the account's folder  
![final4](https://user-images.githubusercontent.com/70866756/116834001-30f2ff00-ab8a-11eb-905f-d975c2e7fd0c.PNG)  
Go into the folder and then a subfolder and create a text document, if it works then the text document will appear on two separate machines  
![final5](https://user-images.githubusercontent.com/70866756/116834056-6ef02300-ab8a-11eb-957e-a15cea8a839f.PNG)  
![final6](https://user-images.githubusercontent.com/70866756/116834118-a19a1b80-ab8a-11eb-88fe-bb68f6edb99c.PNG)

Video Demo (Timestamp 4:10): https://drive.google.com/file/d/1sFnT2k4xJxva0j4UBTNaXQl-8sGCxUr5/view?usp=sharing