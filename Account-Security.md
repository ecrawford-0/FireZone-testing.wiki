## Introduction
The following will include documentation for MFA, unprivileged device configuration and management, and account timeouts.
- [Setting up MFA](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#setting-up-mfa)
- [Testing MFA with multiple methods](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-mfa-with-multiple-mfa-methods)
- [Allowing unprivileged device management and configuration](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#allowing-unprivileged-device-management-and-configuration)
- [Testing Unprivileged device management and configuration](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-unprivileged-device-management-and-configuration)
  - [Testing what happens when using a pre-existing user and device](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-what-happens-using-pre-existing-user-and-device)
  - [Testing what happens when a new user is created](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-what-happens-when-a-new-user-is-created)
- [Setting up authentication for VPN sessions](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#setting-up-account-timeout)
- [Testing authentication for VPN sessions](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-account-timeout)
  

## Setting up MFA

FireZone allows for any user to add an MFA method such as a Time-based One-Time Password. MFA can be added to any account, first sign in as a user. The `test3@test3.com` was used testing purposes.  

![image](https://user-images.githubusercontent.com/61421800/194079432-efbbd4f2-3c9e-4013-93de-64702a052d72.png)

Next click `My Account` and scroll to the bottom there will be a section for Multi Factor Authentication

![image](https://user-images.githubusercontent.com/61421800/194079909-63d44e9d-eb65-402c-8b7a-4556aeaadbd9.png)

Click the button that says `+ Add MFA Method` and select the only option `Time-Based One-Time Password`

![image](https://user-images.githubusercontent.com/61421800/194080697-64dc5f6a-fcc2-4992-b6f7-cfe06fa5ae12.png)

This will generate the QR code 

![image](https://user-images.githubusercontent.com/61421800/194080967-51942ccf-fdac-4efb-897f-40fa94d949d8.png)

Take a mobile device with an authenticator app and scan the code 

![image](https://user-images.githubusercontent.com/61421800/194081379-1a8e25d7-c9a6-4c85-b9e6-ae38aeb61b26.png)

Finally enter the generated code on the authenticator app and confirm to save the authentication method

![image](https://user-images.githubusercontent.com/61421800/194081688-f49f814e-398c-4429-9adb-c87f9dc82c40.png)

![image](https://user-images.githubusercontent.com/61421800/194081760-233f4a0e-bc6e-4ab9-8820-f2724731bb5f.png)

It should show the MFA method added 

![image](https://user-images.githubusercontent.com/61421800/194082140-66d53cd6-9b2b-4c4a-ba06-ad7a7226a345.png)

When signing back into the account it will prompt for the user to enter the code 

![image](https://user-images.githubusercontent.com/61421800/194082630-c4484e58-b451-4176-893b-8a85c2c34233.png)

![image](https://user-images.githubusercontent.com/61421800/194082668-4e44e9b1-ef89-461e-98c0-ee06a5ec36e1.png)

## Testing MFA with multiple MFA methods 

For the account there are options to add more MFA methods even after an MFA method was setup

![image](https://user-images.githubusercontent.com/61421800/194088362-662f8ab8-afa6-4268-83e3-3667ed955c06.png)

Another MFA method was added to be used with the lastpass authenticator 

![image](https://user-images.githubusercontent.com/61421800/194088537-b15ed98a-1d60-4900-8977-466d0afeaca7.png)

![image](https://user-images.githubusercontent.com/61421800/194088854-b2e4d351-24c9-4964-8dee-7ba02c0577cf.png)

![image](https://user-images.githubusercontent.com/61421800/194089195-81aed9e3-a54e-4606-8bab-8fb32a59c7c8.png)

When logging back in it will want to use the generated code from the most recently added MFA method. By clicking `Other authenticators` it allows the user to select which authenticator they want to use  

![image](https://user-images.githubusercontent.com/61421800/194090145-6c9632a2-fc5f-42ad-a2a4-3958d0a4e0d5.png)

## Allowing Unprivileged device management and configuration

By default unprivileged users are allowed to configure and manage devices. This may not be ideal depending on the company so it would be best to not allow users to configure and manage the wireguard devices. To stop this from happening simply turn the slider off for `Allow unprivileged device management` and `Allow unprivileged device configuration`


![image](https://user-images.githubusercontent.com/61421800/195222223-c688043f-85b5-4edd-a0df-361294d9ac7f.png)



## Testing Unprivileged device management and configuration

Two tests were conducted to see what happens after unprivileged device management and configuration is not allowed anymore. 

### Testing what happens using pre-existing user and device
In this test the user `test@demo.com`

Before unprivileged device management and configuration were turned off, users are able to delete devices and create new devices

![image](https://user-images.githubusercontent.com/61421800/195223695-2b9d1243-0029-430a-81d2-3d8ed4a28e9d.png)

![image](https://user-images.githubusercontent.com/61421800/195223805-1c46604d-e1ed-45de-b865-7dc2dab078ce.png)

After turning off unprivileged device management and configuration, users can't delete devices or create new ones. 

![image](https://user-images.githubusercontent.com/61421800/195224812-be814121-0b0a-4d29-a1b4-aba194875648.png)

![image](https://user-images.githubusercontent.com/61421800/195224761-49420912-6e6f-4a0e-a7c4-c41d154d9fd5.png)


However if the user adds `/new` to the URL the prompt to add a new device comes up, but the user can't enter the network configuration 

![image](https://user-images.githubusercontent.com/61421800/195225550-62875ed6-4d2e-4747-8a41-08f2f6ee5406.png)

If a user tries to go through and try create the device, the action will not go through and a banner saying unauthorized pops up 

![image](https://user-images.githubusercontent.com/61421800/195224716-9cdd16cd-56f7-4b2a-a131-e2d646ddecc2.png)


### Testing what happens when a new user is created

In the following test a new user was created via the admin panel called `unpri@account.com`. 

![image](https://user-images.githubusercontent.com/61421800/195364427-39a01a59-25bb-4f5e-b971-20f3f0834b8f.png)

Logging into as the new user they will not be prompted to create a new device and the screen is exactly the same as logging in with a pre-existing user

![image](https://user-images.githubusercontent.com/61421800/195365185-42b31e5f-3844-406a-97c6-7d5e39f9ce2c.png)


## Setting up Account Timeout 
One of the options is to require authentication for VPN sessions. By default this option is not turned on 

![image](https://user-images.githubusercontent.com/61421800/195219674-08170da0-b50c-430b-af96-838370d5ad25.png)

The options are to require authentication once, every hour, every day, every week, every 30 days, or every 90 days.

![image](https://user-images.githubusercontent.com/61421800/195219934-b194640e-58bc-43a2-859d-fc334d0e6000.png)

## Testing Account Timeout

For the following test, the user `test3@test3.com` was used with the corresponding VPN connection named `elementary-54DB` was used. 

![image](https://user-images.githubusercontent.com/61421800/195220577-06edca02-02f6-4ae4-9d83-4460f2a236e8.png)

A deny rule of `8.8.8.8` for the `test3@test3.com` user was created to also test how egress rules are impacted.

![image](https://user-images.githubusercontent.com/61421800/195221069-53659567-9188-484f-9dae-43ee8a975ee0.png)

![image](https://user-images.githubusercontent.com/61421800/195221473-bc59aeeb-3083-4980-ad20-5f46fa78f889.png)

The authentication timeout was set to 1 hour 

![image](https://user-images.githubusercontent.com/61421800/195221316-bee2732f-e580-40d3-b091-516846c0e79d.png)

After turning this on, the `test3@test3.com` user was not prompted to enter their password again on the web gui, and the deny rule was still in effect. After checking the `my account` section, it said the VPN session would expire 1 hour from when the user was signed in.

![image](https://user-images.githubusercontent.com/61421800/195223071-e1eaa8e2-717c-407c-ae57-7f46104c4ee0.png)

After waiting for the VPN session to expire, it will not log the user out of the session, but will say the session has expired.

Checking the device settings the time of last handshake matches up to when the session expired.

![image](https://user-images.githubusercontent.com/61421800/195360728-a79b6116-9822-46f1-8a4b-4ab8b74d4ec4.png)

On the admin panel it will also show if the VPN connections are expired or not 

![image](https://user-images.githubusercontent.com/61421800/195363818-84cbaa8b-ff61-4765-be59-845777f6f5bc.png)


Although the firewall rules will still apply regardless of if the VPN session expired or not.

![image](https://user-images.githubusercontent.com/61421800/195226304-0dc94c6b-3bc1-4593-93e1-e1988d8919ed.png)

