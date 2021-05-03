### Docker Network Configuration

Ubuntu

docker-group4: 172.16.1.5

* Configure network settings: `sudo vi /etc/netplan/00-installer-config.yaml`
* Apply changes: `sudo netplan apply`
* Check network settings: `ip addr`

### Setting up Rocket Chat
* First create a directory for storing Rocket chat's YAML files (mkdir ./rocketchat)
* Once you have created and entered the new directory use the following command to pull the YAML files from the github repository: curl -L https://raw.githubusercontent.com/RocketChat/Rocket.Chat/develop/docker-compose.yml -o stack.yaml
* Next, allow port 3000 through the firewall (sudo ufw allow 3000/tcp)
* Next run the command 'docker-compose -f -d stack.yaml up', this may take a few minutes
* Finally access the link: http://docker1-group4:3000 on a computer on the same network to be brought to the configuration page for rocket chat.
![](https://cdn.discordapp.com/attachments/830139965886693440/835981915618017300/rocketchat.PNG)