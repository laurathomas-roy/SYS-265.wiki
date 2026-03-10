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

<img width="649" height="240" alt="image" src="https://github.com/user-attachments/assets/16c0704f-bdd5-4de6-8c3e-4611d1dc7d50" />

Next, I used PowerShell on mgmt01 to create another OU called "Software Deploy":

-----------PIC--------------

I then moved wks01 and my regular named accounts into it, deleting the Test OU:

-----------PIC-------------

My GUI now looks like this:

-----------PIC-------------

Below shows my PowerShell commands:

----------PIC-------------

### Deploying Software via GPO
A popular GPO feature is deploying software across an AD domain. On mgmt01, I installed the current PuTTY x64-bit Windows Installer Package:

----------PIC--------------

Next, I created a Share on mgmt01 named "Software" and placed PuTTY's .msi in it, so users and computers (via GPO) can access/install it shortly:

-----------PIC-------------

> I referenced THIS LAB from SYS-255 for creating and testing shares!

I can now see that my regular named user accounts on wks01 has the Share on mgmt, showing PuTTY's .msi in it:

----------PIC--------------

Via the Group Policy Management feature on mgmt (INSTALL????), I created a new GPO called "Deploy SW" within the Software Deploy OU:

------------PIC------------

I then edited the new GPO by creating a new Software installation, assigning PuTTY's .msi package to deploy.

----------PIC--------------

The completed assigned package looks like this:

----------PIC-------------

With the new GPO setting, I ran `gpupdate /force` on wks01, and then allowed the restart when prompted.

-----------PIC------------

I logged back into wks01 under my regular named account, and I can see that my GPO installed PuTTY!!

----------PIC------------



**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 