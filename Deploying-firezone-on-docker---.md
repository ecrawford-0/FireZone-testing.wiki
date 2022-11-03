## Introduction

The following will demonstrate how to install firezone on docker. 

**Note installing via docker was having issues for Firezone version 0.6 and was not successfully installed. It is possible that firezone will be updated and docker installation will run smoother.**

## Pre-Installation

First make sure the server is supported

![image](https://user-images.githubusercontent.com/61421800/198898204-4c31db5e-ffb9-4bd6-816e-d95737f37206.png)

To check if the linux distribution is supported use the following commands to check the architecture and kernel version 

```
uname -a
dpkg --print architecture
```

![image](https://user-images.githubusercontent.com/61421800/198898678-6d78431d-eff5-4535-adac-fff9214b552d.png)

setup the docker repo and add the docker official GPG key
```
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg


echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install docker and the necessary plugins, make sure the docker compose is newer than 2.0

```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

![image](https://user-images.githubusercontent.com/61421800/198902879-19330fda-66fd-45dd-8bd7-dd01eba3609c.png)

## Install FireZone automatically
_make sure that docker and docker composer are installed before proceeding._
 
Download the script make it executable and run the script 
```
wget https://github.com/firezone/firezone/raw/master/scripts/install.sh; chmod +x install.sh ; sudo bash install.sh
```

Several questions will be asked before the installation process begins

![image](https://user-images.githubusercontent.com/61421800/198909157-bd818212-be4e-4f4e-ab1c-1ef6f6b10be1.png)

If everything works out then the firezone logo will be displayed and it will generate the admin credentials

![image](https://user-images.githubusercontent.com/61421800/198909186-af5ab983-0edd-4b56-ab95-f5b336b95bc7.png)


## Installing FireZone manually

_make sure that docker and docker composer are installed before proceeding._

Download the docker template 
```
curl -fsSL https://raw.githubusercontent.com/firezone/firezone/master/docker-compose.prod.yml -o docker-compose.yml
```

Next generate the secrets 
```
sudo docker run --rm firezone/firezone bin/gen-env > .env
```
Edit the secrets file, change the `EXTERNAL_URL` and `DEFAULT_ADMIN_PASSWORD`

![image](https://user-images.githubusercontent.com/61421800/198910385-f7e88c0b-2269-420c-bf79-c1f79a5787bf.png)

bring the docker container back up 
```
sudo docker compose up -d
```

finally 