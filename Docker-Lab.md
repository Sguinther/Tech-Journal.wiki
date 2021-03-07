DOCKER LAB:
--------------------------------------------------------------------

Go to new docker vm, make sure adapter is set to LAN
Using netplan, set static IP by running:

- sudo vi /etc/netplan/00-installer-config.yaml

This will then bring up the config file, write the following lines out:

https://github.com/Sguinther/Tech-Journal/blob/master/netplan.pdf

Next add a sudo user:

- sudo adduser sam
- sudo usermod -aG adm sam
- sudo usermod -aG sudo sam

Next, edit the hostname:

- sudo hostnamectl set-hostname docker01-sam

update cloud.cfg 
(true -> false)

***REBOOT***

Then add A and PTR records. 

Disable root SSH as well.

Next we will ***INSTALL DOCKER***:

- sudo apt update
- sudo apt install apt-transport-https ca-certificates curl software-properties-common
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
- sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
- sudo apt update
- apt-cache policy docker-ce
- sudo apt install docker-ce
- sudo systemctl status docker

Next, add non sudo user to docker group to use docker command:

- sudo usermod -aG docker ${USER}
- su - ${USER}
- id -nG
- sudo usermod -aG docker username


Docker hello world:

- docker run hello-world

*** INSTALL DOCKER COMPOSE ***

- sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
- sudo chmod +x /usr/local/bin/docker-compose
- docker-compose --version
- docker run --rm archlinux:latest /bin/echo "hello sys265"
- docker images


Next deal with Arch Linux Container:

- cat /etc/lsb-release
- echo "Current Kernel is:$(uname -a)"
- docker run -it archlinux /bin/uname -a 
- docker run -d -P training/webapp python app.py
- docker ps

This downloads and runs these containers

Network the docker containers:

- Add {yourport} to the firewall 
- Then go to docker01-sam:{port} or whichever port is in docker ps
- docker ps 
- docker stop {container name}
- docker ps

***COMPOSE x WORDPRESS***
- mkdir wordpress
- cd into wordpress 
- create file docker-compose.yml

Try deep breathing techniques for this part and maybe use some CBD because you are not going to have fun with this next step. 

vi into your compose doc and write this out:

https://github.com/Sguinther/Tech-Journal/blob/master/compose.png





