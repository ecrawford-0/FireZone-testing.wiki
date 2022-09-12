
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