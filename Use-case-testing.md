## Introduction

The following will test the different use cases Firezone promotes which include: Split Tunnel VPN, Reverse Tunnel, and NAT Gateway. 

- [Configuring Split Tunnel VPN](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-and-testing-split-tunnel-vpn)
- [Configuring Reverse Tunnel](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-reverse-tunnel)
- [Configuring NAT Gateway](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-nat-gateway)

## Configuring and Testing Split Tunnel VPN
In this configuration certain IPs can be routed through the VPN server while other IPS won't be routed through the VPN.

To configure a split tunnel go to Defaults Section under Settings

![image](https://user-images.githubusercontent.com/61421800/196826817-22d2d8e9-2712-4be9-93ed-89c2d0e60719.png)

Then scroll to the bottom and save the changes

![image](https://user-images.githubusercontent.com/61421800/196826751-baaa3ad1-78c5-4593-9aa4-e27b52aa5b88.png)

All Wireguard configurations will need to be regenerated for the split tunnel configuration to go into effect or the users/a system administrator can update the wireguard connection to have the updated allowed IPs. 

![image](https://user-images.githubusercontent.com/61421800/196990099-ffcca6c2-9758-4687-8f78-c87f50bdc5cb.png)

The machine with the ip address of 192.168.10.12 was on the allowed list, and the corresponding wireguard connection was updated. 

![image](https://user-images.githubusercontent.com/61421800/196990194-cd74ed22-e754-4d04-b212-2a4a968d4251.png)

For the other machine that wasn't added to the Allowlist (192.168.10.13), it could not connect to anything while connected to the wireguard VPN even after the 

![image](https://user-images.githubusercontent.com/61421800/196992412-af0f3f84-376f-40b0-a719-73c12e145562.png)


If the `192.168.10.13` machine was added to the allow list on the as an admin

![image](https://user-images.githubusercontent.com/61421800/196993862-a4729322-aa8a-434d-a003-72a574814c68.png)

And then the wireguard connection was updated on the `192.168.10.13` machine

![image](https://user-images.githubusercontent.com/61421800/196993802-ef6c2243-3f1f-49bd-a1dc-c395e6be12c8.png)

Then the `192.168.10.13` machine will still not be able to connect

![image](https://user-images.githubusercontent.com/61421800/196995706-382811dd-f241-4c5a-bb15-41c66211ea62.png)

_From further testing conducted it appears that trying to update pre-existing wireguard connections yields inconsistent results...More testing will be done to determine if the best course of action would be to create completely new wireguard connections after the split-tunnel has been setup._
## Configuring Reverse Tunnel
In this configuration 

## Configuring NAT Gateway