## Introduction
The following will include documentation and testing related to account security.
- [Setting up MFA](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#setting-up-mfa)
- [Testing MFA with multiple methods](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/#testing-mfa-with-multiple-mfa-methods)
- [Setting up authentication for VPN sessions](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/_edit#setting-up-account-timeout)
- [Testing authentication for VPN sessions](https://github.com/ecrawford-0/FireZone-testing/wiki/Account-Security/_edit#testing-account-timeout)
  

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

After turning this on, the `test3@test3.com` user was not prompted to enter their password again on the web gui, and the deny rule was still in effect.

