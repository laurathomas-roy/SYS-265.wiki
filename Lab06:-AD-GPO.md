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

Next, I used PowerShell on mgmt01 to create another OU called "Software Deploy", moving wks01 and my regular named account into it, and deleting the Test OU:

<img width="825" height="161" alt="image" src="https://github.com/user-attachments/assets/22e54512-2620-4759-a80e-73f8abeaf0dc" />

My GUI now looks like this:

<img width="511" height="247" alt="image" src="https://github.com/user-attachments/assets/1a1750aa-634d-4ca0-98ae-5b67a8d3715d" />

### Deploying Software via GPO
A popular GPO feature is deploying software across an AD domain. On mgmt01, I installed the current PuTTY x64-bit Windows Installer Package:

<img width="552" height="119" alt="image" src="https://github.com/user-attachments/assets/fcca1a06-8a5c-42b8-8dde-8ad5c3e7a039" />

On mgmt01, I added the following roles and features:

<img width="276" height="172" alt="image" src="https://github.com/user-attachments/assets/2856bf4b-569d-49f9-83e1-6e3fc6a8d383" />

I navigated to Server Manager > File and Storage Services > Shares and followed the Wizard to make a Share on mgmt01 named "Software":

<img width="453" height="251" alt="image" src="https://github.com/user-attachments/assets/cd1b5d3c-eaa5-42a9-8cff-8a0aa9efc061" />

I lastly placed PuTTY's .msi in it, so users and computers (via GPO) can access/install it shortly:

<img width="425" height="161" alt="image" src="https://github.com/user-attachments/assets/b2a8c3cd-244c-4698-bd7f-6b7c6bf587db" />

> I referenced [this lab](https://github.com/laurathomas-roy/SYS-255/wiki/Lab06) from SYS-255 for creating and testing shares!

I can now see that my regular named user accounts on wks01 has the Share on mgmt, showing PuTTY's .msi in it:

<img width="545" height="288" alt="image" src="https://github.com/user-attachments/assets/a5c5eb78-d835-4a32-869b-34b22b41657a" />

Via the Group Policy Management feature on mgmt (had to install), I created a new GPO called "Deploy SW" within the Software Deploy OU:

<img width="682" height="228" alt="image" src="https://github.com/user-attachments/assets/5be21caf-7451-40f2-a1a3-8e9899381c0e" />

I then edited the new GPO by creating a new Software installation, assigning PuTTY's .msi package to deploy.

<img width="571" height="282" alt="image" src="https://github.com/user-attachments/assets/f1ec3fe4-a50c-4c97-bb8f-50fd48847bd9" />

The completed assigned package looks like this:

<img width="642" height="191" alt="image" src="https://github.com/user-attachments/assets/027db1e6-c5e3-4ad5-9eab-c9b078785383" />

With the new GPO setting, I ran `gpupdate /force` on wks01, and then allowed the restart when prompted.

<img width="1010" height="382" alt="image" src="https://github.com/user-attachments/assets/e1770aa5-d427-4340-b35b-4936a24e95e6" />

I logged back into wks01 under my regular named account, and I can see that my GPO installed PuTTY!!

<img width="620" height="277" alt="image" src="https://github.com/user-attachments/assets/babfcd99-8482-44b7-ad84-7ed7efd7dd37" />

Below shows my Event Viewer, confirming the installation of PuTTY:

<img width="793" height="349" alt="image" src="https://github.com/user-attachments/assets/6bdc7d59-42b0-43e2-bebb-1a5f2c997e7f" />

<img width="871" height="537" alt="image" src="https://github.com/user-attachments/assets/49c2d3f7-b8d0-461e-81c9-15a3362a55e3" />

And here is PowerShell displaying the only system information event log from the source Application Management Group Policy!

<img width="820" height="132" alt="image" src="https://github.com/user-attachments/assets/11b88d0e-570d-40f1-855f-968b8a4c1c90" />

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 