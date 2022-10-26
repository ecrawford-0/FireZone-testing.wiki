## Introduction

The following will test the different use cases Firezone promotes which include: Split Tunnel VPN, Reverse Tunnel, and NAT Gateway. 

- [Configuring Split Tunnel VPN](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-and-testing-split-tunnel-vpn)
- [Configuring Reverse Tunnel](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-reverse-tunnel)
- [Configuring NAT Gateway](https://github.com/ecrawford-0/FireZone-testing/wiki/Use-case-testing/#configuring-nat-gateway)

## Configuring and Testing Split Tunnel VPN
In this configuration it will allow only certain IPs to be accessible when connected to the VPN. 

To configure a split tunnel go to Defaults Section under Settings

![image](https://user-images.githubusercontent.com/61421800/197926293-3590b800-8732-42b2-aec9-737163c42a57.png)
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

In the following test 2 machines were used:
- machine A
  - related user: deviceA@A.com
  - related ip address: 192.168.10.13

- machine B
  - related user: deviceB@B.com

As an admin user `192.168.10.12/24` was allowed and saved.

![image](https://user-images.githubusercontent.com/61421800/197913956-6ddd5ba4-f473-4aee-b5ff-368877c31bd1.png)

On Machine A, logged in as deviceA@A.com, a new device was created. This would only allow 192.168.10.12 to connect to the firezone server.

![image](https://user-images.githubusercontent.com/61421800/197914110-f36e66ab-f3ba-49d6-8437-1e96b070bee6.png)


On Machine B, logged in as deviceB@B.com, a new device was created. This would only allow 192.168.10.12 to connect to the firezone server.

![image](https://user-images.githubusercontent.com/61421800/197905034-e496d7aa-b221-4c5d-a8ad-3d84d8f2b0ff.png)



## Configuring Reverse Tunnel

### General Case - node to node
In this configuration this will allow 2 peers connected to firezone to communicate with each other. 

 For this short tutorial/testing new users named `deviceA@A.com` and `deviceB@B.com` were created. Device A will have the ip address of `10.3.2.10/32` and Device B will have the ip address of `10.3.2.11/32`
![image](https://user-images.githubusercontent.com/61421800/197056359-0e7d0fc3-8628-4c8a-96ba-bf18d9e16564.png)

The wireguard connection for device A was created. The Allowed IP was set to be `10.3.2.11/32` which will be the IP address of device B.

![image](https://user-images.githubusercontent.com/61421800/197059214-974fb6d2-3d9f-458d-a445-41cb20d5ee75.png)

Persistent keepalive was set to be 25 

![image](https://user-images.githubusercontent.com/61421800/197057066-829a9f5f-7490-404d-adab-a03d828f991b.png)

Finally the Tunnel IPv4 Address was set to be `10.3.2.10`

![image](https://user-images.githubusercontent.com/61421800/197057864-1f246457-7aaf-4585-af96-6807ab055843.png)

Next device B needs to be configured. the Allowed IP  was set to be `10.3.2.10/32`

![image](https://user-images.githubusercontent.com/61421800/197058782-cbc47320-75b5-455e-b77a-a5d99f2fbfdf.png)

Persistent keepalive was to 25 and Tunnel IPv4 address was set to `10.3.2.11`

![image](https://user-images.githubusercontent.com/61421800/197059083-d434132f-6ec7-4998-98d0-71ad3044e24e.png)


Both of the wireguard connections were added and activated on both corresponding devices and could communicate with each other

![image](https://user-images.githubusercontent.com/61421800/197060650-01392117-439f-4fce-8b95-a581a8f95235.png)

![image](https://user-images.githubusercontent.com/61421800/197060821-a8c6a398-4a74-4048-8fad-e0217397442d.png)

Since firezone is being used as a tunnel, neither can interact with firezone's IP or other devices connected to firezone, instead there will be a TTL exceeded message.

![image](https://user-images.githubusercontent.com/61421800/197061540-362ea6ff-e23d-4ed1-8ac5-9fb1c787ed82.png)

![image](https://user-images.githubusercontent.com/61421800/197061586-165eaf08-985d-405a-91e7-1878bacffea5.png)

### Admin case - one to many nodes
In this configuration one node can access multiple nodes. In this case an admin can access machine A and machine B. The admin's machine tunneled IP address will be `10.3.2.15`, machine A's tunneled IP address will be `10.3.2.16`, and machine B's tunneled IP address will be `10.3.2.17`.

First a new device for the admin user is created. The Allowed IPs are set to be `10.3.2.16/32, 10.3.2.17/32`.  

![image](https://user-images.githubusercontent.com/61421800/197922810-01541e10-2497-40c4-84d2-0a7c4a86a2da.png)

The Tunnel IPv4 address is set to be `10.3.2.15`

![image](https://user-images.githubusercontent.com/61421800/197922526-24a4568c-10af-435d-a564-5166c2cbd708.png)

![image](https://user-images.githubusercontent.com/61421800/197924548-da6011e5-56f8-44fb-a8e4-ba3a76a98cd3.png)

Next on machine A a new device was created.

![image](https://user-images.githubusercontent.com/61421800/197924385-85167e9f-b55f-4782-9ed3-beecfed0c144.png)

![image](https://user-images.githubusercontent.com/61421800/197925260-c9bc6d74-157c-41aa-abea-bf835d1ec948.png)

Finally on machine B a new device was created

![image](https://user-images.githubusercontent.com/61421800/197923517-34b1d9fe-94b3-4139-ab21-3d113d186555.png)

![image](https://user-images.githubusercontent.com/61421800/197925304-3a5ac784-2993-447c-9043-5a950879a911.png)

Finally after all the devices were created, the admin device can ping both machine A and B.
![image](https://user-images.githubusercontent.com/61421800/197925208-3a3e2648-53c0-4674-a253-faaf123c2c37.png)

On machine A it can ping the admin machine, but can not ping machine B.

![image](https://user-images.githubusercontent.com/61421800/197925455-fdca13e7-277b-492e-9939-94110e4688d3.png)

On machine B it can ping the admin machine, but can not ping machine A.

![image](https://user-images.githubusercontent.com/61421800/197925612-7b6e714c-4ec1-4484-9066-a516782ec525.png)


## Configuring NAT Gateway

In the following example FireZone was setup on a google cloud vm, and was utilized as a NAT gateway so that all the machines connected to FireZone would have the public IP address of the firezone machine.

The IP address of the machine was `34.170.114.2`

![image](https://user-images.githubusercontent.com/61421800/197665337-f0fa0c26-3f8d-4b35-ad22-ba6a8dc3993e.png)

![image](https://user-images.githubusercontent.com/61421800/197665682-a32334da-d406-4853-bccd-ffdccde70c75.png)


Next a user was added created

![image](https://user-images.githubusercontent.com/61421800/197802904-4050f02c-ded5-45f1-8260-7481ced85258.png)

The device was created 

![image](https://user-images.githubusercontent.com/61421800/197803394-9d0c863d-1db9-4200-b5bf-a247b299beb3.png)

The wiregaurd VPN was enabled, but can not reach the VPN server.

![image](https://user-images.githubusercontent.com/61421800/197804036-e39b525a-d0ea-4b9c-93b3-4ea86fba61a2.png)



