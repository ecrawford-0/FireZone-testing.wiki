
## Deployment Testing

The following shows the steps taken for deploying FireZone. For testing the deployment process I went through the process of installing firezone following the [deployment instructions found on firezone's website](https://docs.firezone.dev/deploy).

- [Installing FireZone with automatic script](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment-Testing-Documentation#installing-firezone-with-automatic-script)
- [Installing FireZone from Debian or RedHat Repo](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment-Testing-Documentation#installing-firezone-from-debian-or-redhat-repo)
- [Installing FireZone Manually](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment-Testing-Documentation#installing-firezone-manually)

Check out video tutorials [here](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment-Vidoes)

## Installing FireZone with automatic script

The process for installing FireZone was very easy with the use of the deployment [script](https://docs.firezone.dev/deploy).

![image](https://user-images.githubusercontent.com/61421800/189189271-31ddbbcd-e285-4bcc-be55-90ef4ed3b1d7.png)

The script seemed to work as intended and there were no errors or bugs that were encountered.

At the end of installation an admin user was created  


![189190590-5c021213-3346-4aee-81ad-6bcd53a29c0c](https://user-images.githubusercontent.com/61421800/189199598-162cd44a-94f9-4eb8-9c0d-7a0ddc6e26f2.png)

There was an ip address to login to the web gui. Although I setup NAT on my firewall so it wouldn't work so I would need to connect via my private ip address.

![image](https://user-images.githubusercontent.com/61421800/189192955-d62abd59-4ee9-4497-b32f-7eaab55a3e36.png)

Signing in worked as expected. 

![image](https://user-images.githubusercontent.com/61421800/189195753-10313c82-f2c6-4e07-a750-4aab7c7c0e80.png)

Finally the dashboard can be accessed 
![image](https://user-images.githubusercontent.com/61421800/189196325-91ec6c14-da65-441a-b554-7f653ece7088.png)

## Installing FireZone from Debian or RedHat Repo

I followed the installation guide according to FireZone's [documentation](https://docs.firezone.dev/deploy/install-server#install-from-our-debian-or-redhat-repositories)

Wireguard is installed first with the following command
```
sudo apt install wireguard
```

![image](https://user-images.githubusercontent.com/61421800/190023645-2646bc72-ba5e-4dbf-b876-9c989c101441.png)

The debian package repository was installed next with the following command
```
curl -1sLf \
  'https://dl.cloudsmith.io/public/firezone/firezone/setup.deb.sh' \
  | sudo -E bash
```

![image](https://user-images.githubusercontent.com/61421800/190023826-7a65f1a7-70f6-4f66-af3c-be100587d1de.png)


FireZone installed from repo with the following command
```
sudo apt install firezone
```
![image](https://user-images.githubusercontent.com/61421800/190023939-f229a228-7ea4-4ad6-810f-313f11fe6253.png)


Application was bootstrapped with the following command. This will take a few minutes to complete 
```
sudo firezone-clt reconfigure
```

![image](https://user-images.githubusercontent.com/61421800/190024144-f7f36d2f-8e41-4e07-9fe6-0b23d3f5574a.png)


The default config files in `/etc/firezone/firezone.rb` was edited. [Here](https://docs.firezone.dev/reference/configuration-file) is FireZone's documentation of what each of the different variables are associated with. For this instance only the admins email was changed from the default 

![image](https://user-images.githubusercontent.com/61421800/190024258-8d2cad1e-1eb5-4b14-bbb8-b582a944feaf.png)

After changes are made the application was reconfigured to express the new change with the same following command. This time the command should finish much quicker.
```
sudo firezone-clt reconfigure
```

![image](https://user-images.githubusercontent.com/61421800/190024409-f43efe6e-a708-4eba-bccd-a795b3baff74.png)


The admin user was created. The script will also display the password for the user.
```
sudo firezone-ctl create-or-reset-admin
```

![image](https://user-images.githubusercontent.com/61421800/190024546-1fd19b60-dce6-47fb-862e-ace055b69b90.png)


Finally sign into web interface

![image](https://user-images.githubusercontent.com/61421800/190024652-09497ced-4f3f-45d4-a658-af2f3a6d1ff0.png)

![image](https://user-images.githubusercontent.com/61421800/190024679-747df6ff-e2d0-40c9-8021-ac017b13bca6.png)


## Installing FireZone Manually

I followed the manual installation guide according to FireZone's [documentation](https://docs.firezone.dev/deploy/install-server#manual-install)

wireguard needs to be installed first
```
sudo apt install wireguard
``` 

![image](https://user-images.githubusercontent.com/61421800/189751138-de3ec59f-50e3-4c07-a376-eee84d943c91.png)

Next I downloaded the relevant distribution of firezone for my machine. 

```
wget https://github.com/firezone/firezone/releases/download/0.5.7/firezone_0.5.7-ubuntu2004-x64.deb

sudo dpkg -i
```
![image](https://user-images.githubusercontent.com/61421800/189752595-5819964a-a56a-4ebb-b530-7af8d8f37a53.png)


The config files are next initialized. This could take a few minutes to finish running 
```
sudo firezone-ctl reconfigure
``` 

![image](https://user-images.githubusercontent.com/61421800/189753322-8c8ee6a6-7c70-4cd4-98d4-6ecb06dcd464.png)


The default config files in `/etc/firezone/firezone.rb` was edited. [Here](https://docs.firezone.dev/reference/configuration-file) is FireZone's documentation of what each of the different variables are associated with. For this instance only the admins email was changed from the default 

![image](https://user-images.githubusercontent.com/61421800/189970111-3facddae-ffb9-431a-84bb-33db7b6217c4.png)



After any changes are made to the config file, firezone will need to be reconfigured with the following command. Since only a small change was made the command should run much faster than during initial installation

```
sudo firezone-ctl reconfigure
```

An admin user was created with the following command
```
sudo firezone-ctl create-or-reset-admin
```
![image](https://user-images.githubusercontent.com/61421800/189783141-208c9ffa-d788-4206-af82-2aaadaa5e753.png)

Finally log into firezone with the provided username and password 

![image](https://user-images.githubusercontent.com/61421800/189783285-468c691c-a8dd-4a2e-9f66-b2af9f443a74.png)

![image](https://user-images.githubusercontent.com/61421800/189970886-492197f1-d917-4049-a8ff-26f468c6e53c.png)


[Home 🏠 ](https://github.com/ecrawford-0/FireZone-testing/wiki/)
