## Introduction

Besides the admin user which is created when firezone is setup, all other users can be created and managed via the web gui. 

- [Creating a User]()
- [Signing in as new user and adding a corresponding device]()
- [Connecting to FireZone's VPN]()
## Creating a User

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

![image](https://user-images.githubusercontent.com/61421800/191635643-15d58ef4-bf86-40c8-a561-4fb0852a9ebb.png)

Make sure that the Server Endpoint which is the ip address of the firezone server is appropriate

![image](https://user-images.githubusercontent.com/61421800/191635581-ffb9107f-8cb2-49d1-b855-fcc6e9c9f9c5.png)

The device will be added, and wireguard will need to be installed on the new user's device. The wireguard configuration for the user will also be generated at this time. Make sure to click the button to save the configuration file 

![image](https://user-images.githubusercontent.com/61421800/191635760-df2dfe77-87ef-46d2-9a18-4a6c87d16db4.png)

![image](https://user-images.githubusercontent.com/61421800/191636241-0df28752-cb51-4934-8138-268c1f2d0f6b.png)

## Connecting to FireZone's VPN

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

![image](https://user-images.githubusercontent.com/61421800/191636276-b8c49ef2-2473-4007-9bd5-1a003af4c0fa.png)


To connect to the vpn use the following syntax
```
sudo nmcli connection up [name of vpn connection]
```

![image](https://user-images.githubusercontent.com/61421800/191636352-cac0ca3e-ba03-47b0-932a-e756cef97840.png)


Use the following command to verify that the vpn connection is activated
```
ip a
```

![image](https://user-images.githubusercontent.com/61421800/191636375-6456425e-7117-4f5a-b7e6-dcbdce211392.png)


## Adding a Device

As an admin user a device can be added for another pre-existing user. This will generate the same popup menu for configuring the wireguard file. 

![image](https://user-images.githubusercontent.com/61421800/191637786-ba2ed505-6d77-4717-a961-445ce9d1781e.png)

![image](https://user-images.githubusercontent.com/61421800/191637866-5b795e81-f3d3-4cda-92a3-9260c12368d7.png)

![image](https://user-images.githubusercontent.com/61421800/191637887-27f4e1e8-2b8c-41bd-966e-0d5a4276c6af.png)

![image](https://user-images.githubusercontent.com/61421800/191805607-cac3be76-4592-445a-ae01-df75773bbf43.png)

This configuration file should be saved and can then be moved to the corresponding client's machine and the setup can be finished later or via a deployment script.