## Introduction

As a FireZone admin user egress rules can be created to control which IP addresses are allowed and which IPs are denied. 

- [ Adding an IP to a list]()
- [ Rule Priority]()

## Adding an IP to a list

Navigate to the Rules page located on the left sidebar

![image](https://user-images.githubusercontent.com/61421800/191800811-389689d1-b25c-4fdc-8fda-f7414c5ee54f.png)

There are two options, add an IP address to either the Allowlist or Denylist. Only IPs can be specified and website names are not supported. 

![image](https://user-images.githubusercontent.com/61421800/191801333-f6102c3b-4243-491b-9eff-304ddaebd601.png)

Rules can be set for specific users. The following rule will deny all traffic for the `test@test.com` user 

![image](https://user-images.githubusercontent.com/61421800/191801517-99cf39cc-8218-4eec-bad1-236f520b780b.png)

When the test@test.com user tries to make any outbound connections they will be blocked. 

![image](https://user-images.githubusercontent.com/61421800/191801983-e732277c-20d5-437e-b8e8-d134801b1b8c.png)

## Rule Priority

IPs on the Allowlist are applied after IPs on the Denylist. The `test@test.com` user is denied from everything, but since there a rule to allow that user to access 8.8.8.8, it will be allowed to access that ip address.

![image](https://user-images.githubusercontent.com/61421800/191802780-3bd4aa35-1702-4b25-a27a-e496f53771e7.png)

![image](https://user-images.githubusercontent.com/61421800/191802935-e678c93b-6786-4b68-a2ef-b703e1ed69ab.png)



 