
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


The default config files in `/etc/firezone/firezone.rb` need to be edited
 
The external URL was set to be the ip of the machine

![image](https://user-images.githubusercontent.com/61421800/189762575-6d1e55c7-84eb-4bde-8ecc-a13f5cd724c2.png)

The email address used for issued certs was set and acme renewal was enabled.

![image](https://user-images.githubusercontent.com/61421800/189763088-0d3a0f5f-24ee-405e-b6c3-a07c05197167.png)

Finally firezone was reconfigured by running the following command. This time it should not take as much time to reconfigure.  

```
sudo firezone-ctl reconfigure
```

Finally an admin user was created with the following command
```
sudo firezone-ctl create-or-reset-admin
```
![image](https://user-images.githubusercontent.com/61421800/189763991-085dda11-347f-43ea-b7b8-df30f1ba9920.png)

Finally log into firezone with the provided username and password 

![image](https://user-images.githubusercontent.com/61421800/189764181-87acfb22-6777-4ff9-87eb-dd27afe1f5ac.png)

![image](https://user-images.githubusercontent.com/61421800/189764100-d016c495-6a5b-4f14-b67c-696562ee710b.png)


