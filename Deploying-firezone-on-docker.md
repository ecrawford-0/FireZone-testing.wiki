## Introduction

The following will demonstrate how to install firezone on docker. 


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
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

![image](https://user-images.githubusercontent.com/61421800/198902879-19330fda-66fd-45dd-8bd7-dd01eba3609c.png)

## Install FireZone automatically

Download the script make it execuatable and run the script 
```
wget https://github.com/firezone/firezone/raw/master/scripts/install.sh; chmod +x install.sh ; sudo bash install.sh
```

Several questions will be asked before the installation process begins

![image](https://user-images.githubusercontent.com/61421800/198903067-69213297-0f8f-400d-af56-157700bc06d6.png)

## Installing FireZone manually