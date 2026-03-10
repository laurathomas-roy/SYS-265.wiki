# AD-GPO

In this lab, we deployed GPO and set up an application!

## IP Addresses

| Name                            | IP             |
|---------------------------------|----------------|
| WAN IP                          | 10.0.17.166/24 |
| LAN IP                          | 10.0.5.2/24    |
| Upstream Gateway                | 10.0.17.2/24   |
| ad01 IP                         | 10.0.5.5/24    |
| mgmt01 IP                       | 10.0.5.10/24   |
| controller01 IP                 | 10.0.5.90/24   |
| ansible1 IP                     | 10.0.5.91/24   |
| ansible2 IP                     | 10.0.5.92/24   |
| wks01 IP                        | 10.0.5.100/24  |
| Default Gateway (wks, ad, mgmt) | 10.0.5.2/24    |


# Important Commands
* ****

# Lab Procedure
### Prepare an OU, user, and workstation
Prior to configuring a GPO within AD, we created a "Test OU" to deploy a software package. I navigated to AD Users and Computers:

-----------PIC------------

Next, I used PowerShell on mgmt01 to create another OU called "Software Deploy":

-----------PIC--------------

I then moved wks01 and my regular named accounts into it, deleting the Test OU:

-----------PIC-------------

My GUI now looks like this:

-----------PIC-------------

Below shows my PowerShell commands:

----------PIC-------------

### Deploying Software via GPO
A popular GPO feature is deploying 


**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 