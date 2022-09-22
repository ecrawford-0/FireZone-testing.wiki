## Introduction

Besides the admin user which is created when firezone is setup, all other users can be created and managed via the web gui. 

## Creating user

Creating a user is very easy. Simply select the `add user` button when signed in as the admin user

![image](https://user-images.githubusercontent.com/61421800/191529842-1c5207d4-87bf-4588-8965-8d12afba90df.png)


This will open a popup to enter an email address and password for this user.

![image](https://user-images.githubusercontent.com/61421800/191520884-256bcdbe-7a7e-416e-aba9-fa0fef9b7611.png)

The user will be successfully created. They will also be an unprivilaged user with no admin rights.

![image](https://user-images.githubusercontent.com/61421800/191528677-6d6a7473-4769-4ca5-a9a2-b9278ddd2f2f.png)

Devices for the user can be configured along with disabling or enabling a user, promoting them to an admin user, or deleting the user.

![image](https://user-images.githubusercontent.com/61421800/191529300-eb63286e-c723-4bd4-874e-f9b07f752242.png)

## Signing in as new user and adding a corresponding device

After the new user was created they can be used to sign in to the web gui.

![image](https://user-images.githubusercontent.com/61421800/191631973-d3f2aa8e-9d58-4469-9c47-c97b823e5517.png)

The first time after a new user signs in they will be prompted to add a corresponding device

![image](https://user-images.githubusercontent.com/61421800/191632006-3983934b-77f9-4158-b37b-83c3bb10558c.png)

When selecting the button `Add Device` it will create a popup with information to add a new device. Click `Generate Configuration` after checking that all the fields are appropriate 

![image](https://user-images.githubusercontent.com/61421800/191632297-92b64d3c-ccd5-41dd-b63e-7a03b83f3138.png)

The device will be added, and wireguard will need to be installed on the new user's device. The wireguard configuration for the user will also be generated at this time. Make sure to save the configuration file 

![image](https://user-images.githubusercontent.com/61421800/191632384-d7416039-f232-4ed1-9330-4e19830ce181.png)

![image](https://user-images.githubusercontent.com/61421800/191632600-9c5679ac-0cae-46d5-840c-a268bfff11d5.png)

## Connecting to FireZone's vpn as a client 

To connect to FireZone's client wireguard needs to be installed first. Follow the [instructions](https://docs.firezone.dev/user-guides/client-instructions) from FireZone's documentation.

For Debian/Ubuntu
```
sudo apt install wireguard
```

![image](https://user-images.githubusercontent.com/61421800/191633682-81e466ec-9098-4987-b545-edbb51724102.png)

Next use the following syntax to import the wireguard configuration file using `nmcli`

```
sudo nmcli connection import type wireguard file [/path/to/configuration.conf]
```
![image](https://user-images.githubusercontent.com/61421800/191634087-95464353-7e8c-4dc9-bae7-ebecdd441af3.png)

To connect to the vpn use the following syntax
```
nmcli connection up [name of vpn connection]
```

Use the following command to verify that the vpn connection is activated
```
ip a
```

![image](https://user-images.githubusercontent.com/61421800/191634324-55b8c0d4-8603-4cd7-bf3d-4bcbba9069c3.png)

