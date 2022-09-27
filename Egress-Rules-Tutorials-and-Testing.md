## Introduction

As a FireZone admin user egress rules can be created to control which IP addresses are allowed and which IPs are denied. The following demonstrates how to add egress rules and varies testing to figure how the egress rules function in relation to the users and devices connected. 

[Tutorials]()
- [ Adding an IP to a list]()

[Testing]()
- [Rule Priority]()
- [having multiple wireguard VPN connections active at once]()
- [Behaviour between Users, Devices, and egress rules]()
  - [Staying connected to wireguard VPN and signed out of FireZone web gui]()
  - [Disconnecting from wireguard VPN and staying signed into FireZone web gui ]()
# Tutorials
## Adding an IP to a list

Navigate to the Rules page located on the left sidebar

![image](https://user-images.githubusercontent.com/61421800/191800811-389689d1-b25c-4fdc-8fda-f7414c5ee54f.png)

There are two options, add an IP address to either the Allowlist or Denylist. Only IPs can be specified and website names are not supported. 

![image](https://user-images.githubusercontent.com/61421800/191801333-f6102c3b-4243-491b-9eff-304ddaebd601.png)

Rules can be set for specific users. The following rule will deny all traffic for the `test@test.com` user 

![image](https://user-images.githubusercontent.com/61421800/191801517-99cf39cc-8218-4eec-bad1-236f520b780b.png)

When the test@test.com user tries to make any outbound connections they will be blocked. 

![image](https://user-images.githubusercontent.com/61421800/191801983-e732277c-20d5-437e-b8e8-d134801b1b8c.png)
# Testing
## Rule Priority

The following tests were conducted with the `test@test.com user`. This user's wireguard connection is called `normal-context`

![image](https://user-images.githubusercontent.com/61421800/192551960-5bf9a39b-9aaa-44bd-94f3-5931c1875e92.png)

IPs on the Allowlist are applied after IPs on the Denylist. The `test@test.com` user is denied from everything, but since there a rule to allow that user to access 8.8.8.8, it will be allowed to access that ip address.

![image](https://user-images.githubusercontent.com/61421800/191802780-3bd4aa35-1702-4b25-a27a-e496f53771e7.png)

![image](https://user-images.githubusercontent.com/61421800/191802935-e678c93b-6786-4b68-a2ef-b703e1ed69ab.png)

Test 2 has everything allowed, but the 8.8.8.8 is denied for `test@test.com` user 

![image](https://user-images.githubusercontent.com/61421800/192552468-6f99fcd8-e7f5-49d9-a088-ad2d01208c40.png)

![image](https://user-images.githubusercontent.com/61421800/192553187-b9fb2eaa-6f4d-47a7-aa0a-c016a7e62c03.png)

Test #3 - having the same IP in the Allow and Deny lists

![image](https://user-images.githubusercontent.com/61421800/192553986-942c209b-60b5-42ed-aaf4-97d37e6c1457.png)

![image](https://user-images.githubusercontent.com/61421800/192554103-e83fb00c-6017-4dba-8b23-501f71f2c76a.png)


## Having multiple connections on a single machine

The following tests are conducted with the user `test3@test3.com` with the corresponding wireguard connection named `elementary-54DB`.

![image](https://user-images.githubusercontent.com/61421800/192644930-997224fa-d989-4db2-857c-3a6a57fdcafa.png)

And the user `test2@demo.com` with the corresponding wireguard connection named `spherical-dad`.

![image](https://user-images.githubusercontent.com/61421800/192645306-80852a84-d4db-4189-8b87-435af5ef7fef.png)


It is possible to have multiple wireguard VPN connections to the FireZone server.

![image](https://user-images.githubusercontent.com/61421800/192388014-e5d83d5a-eb95-415f-bfd1-bf73208809a6.png)

It's also possible to be logged into both users from the same machine at the same time via the web gui.

![image](https://user-images.githubusercontent.com/61421800/192646257-a04b8f79-0b9a-44a5-bfd3-6fcf022ff823.png)

The next test the `test2@demo.com` user was allowed access to `8.8.8.8` whereas the `test3@test3.com` was denied access to `8.8.8.8`

![image](https://user-images.githubusercontent.com/61421800/192647665-d911b44a-16a9-4a4a-a69a-7f96961d77b9.png)

This will result in the machine not being able to ping 8.8.8.8

![image](https://user-images.githubusercontent.com/61421800/192647787-774668bc-db0a-45fe-945c-a0cfe78ac744.png)

The next test the `test2@demo.com` user was denied access to `8.8.8.8` whereas the `test3@test3.com` was allowed access to `8.8.8.8`

![image](https://user-images.githubusercontent.com/61421800/192650745-62260dca-8875-42fa-b1bc-a3ead06d984f.png)

This will result in the machine being able to ping 8.8.8.8

![image](https://user-images.githubusercontent.com/61421800/192650776-e920f046-e339-4e5f-bedf-6e51f196c596.png)

These two tests suggests that the `test3@test3.com` account has a higher priority than the `demo2@demo.com`. The `test3@test3.com` account was created before the `demo2@demo.com` account. Or that the wireguard connection `elementary-54DB` has a higher priority than the `spherical-dad` connection.

![image](https://user-images.githubusercontent.com/61421800/192651865-36059829-d3a7-45dc-a099-a2cdf8a3efc7.png)

Using `nmcli` to view the wireguard connections, the `elementary-54DB` connection which is associated with the `test3@test3.com` account comes before the `spherical-dad` connection which is associated with the `demo2@demo.com` account.

![image](https://user-images.githubusercontent.com/61421800/192652685-63e347b3-0fd9-4ad4-8e4b-7fb748a94e4f.png)


# Behaviour between Users and Devices

### logging out of the user while having the wireguard connection active

All devices need to have a corresponding user associated with them during creation. Although after the wireguard connection is setup and activated the VPN session will be still activated regardless of if the user is signed in. 

The screenshot below shows the account information for `test2@demo.com`. This account was not signed in prior,the VPN connection was created and active prior to account sign in.

![image](https://user-images.githubusercontent.com/61421800/192389765-98bb19a5-decb-432b-98d5-1655a2d7f882.png)

Even after signing out of account, VPN remains active

![image](https://user-images.githubusercontent.com/61421800/192391383-03e068b4-7b32-474a-9c73-64ce4d3eebaf.png)

This was confirmed by testing to see if the egress rules would still apply.

![image](https://user-images.githubusercontent.com/61421800/192391421-622dc30f-36bd-47e2-8c9b-1e8205e0e97e.png)

### disconnecting from the VPN, but staying signed into the gui

In the event that the corresponding wireguard VPN is turned off, but the user is still signed in, it will track when the user signs into the web gui.

![image](https://user-images.githubusercontent.com/61421800/192393421-2c5768d6-2969-41d4-8399-5c93ac2cfa71.png)

Interestingly for the device information the Latest Handshake will tell right when the user turned off the VPN and the bytes transferred will remain stagnant, but the Updated field will receive updates even after the wireguard connection was turned off. 

![image](https://user-images.githubusercontent.com/61421800/192393636-c37a24b4-2628-47f4-addf-266980bf5630.png)

Any firewall rules will also not be applied because the wireguard connection to the FireZone firewall is not active anymore.

![image](https://user-images.githubusercontent.com/61421800/192394010-97964eba-5ed5-4ae6-94e9-2deb75150c67.png)

![image](https://user-images.githubusercontent.com/61421800/192394143-05b93433-e98d-498b-8944-ee7842ac01f3.png)