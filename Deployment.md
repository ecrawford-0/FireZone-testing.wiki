
## Deployment Testing

For testing the deployment process I went through the process of installing firezone following the [deployment instructions found on firezone's website](https://docs.firezone.dev/deploy).

- [Using the automatic script](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment/#using-the-automatic-script)
- [Manually installing FireZone](https://github.com/ecrawford-0/FireZone-testing/wiki/Deployment/#manually-installing-firezone)


## Using the automatic script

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


## Manually installing Firezone 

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


The default config files in `/etc/firezone/firezone.rb` can be edited. [Here](https://docs.firezone.dev/reference/configuration-file) is FireZone's documentation of what each of the different variables are associated with. For this instance only the admins email was changed from the default 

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

