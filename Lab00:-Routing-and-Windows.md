# Terms/things to learn more about

* How exactly does the MGMT vm work? What is the importance of this vm compared to the previously used AD for Server Core?
* I want to learn more about pfSense advanced configurations
* What are the other folder on the DNS Manager (Trust Points and Conditional Forwarders)? What are these used for?

# Routing and Windows

In this lab, we built a simple network that will serve as the foundation for future labs. This is comprised of a firewall (pfsense), workstation, AD (Server Core), and management for server core systems.

**Here is my current set of VMs for this course, I will be working on all except nmon01 and web01 for this lab:**

<img width="366" height="196" alt="image" src="https://github.com/user-attachments/assets/b7a40869-e0c5-4acd-bcc7-9ce051927a3a" />

# Important Commands
* **Install-WindowsFeature AD-Domain-Services -IncludeManagementTools**: install AD on PowerShell
* **Install-ADDSForest -DomainName laura.local**: create a forest on PowerShell

# Lab Procedure

### FW01

The first part of this lab is to configure the firewall in order to route the traffic between my private and public network. I want to ensure that the virtual networking is configured with adapter1 with WAN and adapter2 with my LAN. After checking/changing this, I can begin configuring pfSense.

I utilized [this lab from SYS-255](https://github.com/laurathomas-roy/SYS-255/wiki/Lab01) for configuring the firewall. I will reiterate my process for this lab below, however. 

![pfsense](https://github.com/user-attachments/assets/7e2306e7-2792-459a-b79f-2bbc3e72c760)

Once pfSense boots, I have a list of options to choose from in the menu. To begin configuration, I navigated to **(1) Assign Interfaces** to config WAN and LAN. I said no to config VLANs, set WAN as vtnet0 and LAN as vtnet1, and proceeded. 

Now, I will select **(2) Set interface(s) IP address** to config WAN and LAN IP. Configuring the WAN interface (without DHCP) first, I set it to 10.0.17.166/2 with an upstream gateway of 10.0.17.2. Same process is done for LAN, using 10.0.5.2/24. I tested a ping to google from the shell and it is operational.

Config is done and looks like this:

![fw config](https://github.com/user-attachments/assets/dd5759ca-50c9-472a-af71-8ebf0880ba9d)

## WKS01

Now, I can configure WKS-01. I first need to add a virtual network adapter set to my LAN. Next, I need to make a Local Named Admin Account and change the WKS name. I used the same tech journal for this step.

> File Explorer > This PC > Properties > Rename this PC > wks01-laura

For a new admin account, I navigated to lusrmgr.msc > Users > New User > laura.thomas-roy-loc (pw never expires). I also enumerated it to the Administrators group.

Now, I needed to configure the IPv4 settings. Navigating to **View network connections > Ethernet > Properties > IPv4 Properties**, I set the following configuration:

<img width="387" height="281" alt="image" src="https://github.com/user-attachments/assets/1071f413-314c-4b71-bf9e-3f4deaf11923" />

Now I can navigate to my pfSense dashboard via https://10.0.5.2! I logged in using admin/pfsense. I did the following config in the wizard:

    host name: fw01-laura
    domain: laura.local
    primary DNS: 8.8.8.8
    Uncheck block RFC1918 Private Networks (Step 4)
    If you change the password, take steps to remember it

I can ping 10.0.5.2 AKA fw so it looks good so far! Can also ping champlain.edu:)

## AD-01

Again, want to first check AD is on the LAN network on the virtual adapters. Next, after changing passwords, I configured the network settings (option 8) like so:

<img width="455" height="148" alt="image" src="https://github.com/user-attachments/assets/df523870-19d8-4ee8-9f7a-df87cc4f4257" />

<img width="469" height="109" alt="image" src="https://github.com/user-attachments/assets/2b626f25-6f38-4657-ad84-ae593ba25d46" />

I also changed the PC name to ad01-laura and ensured Windows updates were manual.

Now, PowerShell. I used the following commands to install Active Directory and create a new Forest with a Domain Name of laura.local:

> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

> Install-ADDSForest -DomainName laura.local

Now, I am able to see that I am the Domain Admin account of laura.local!

## MGMT-01

Starting off with MGMT-01, I configure the network adapter with my LAN. I then run sconfig to make the following changes:

    make updates manual
    MGMT01 should have the IP address of 10.0.5.10
    gateway of 10.0.5.2
    DNS should be set to the IP of the new DNS server (10.0.5.5)
    Hostname should be mgmt01-firstname
    Join it to your domain

Yayyyyyyy

<img width="460" height="459" alt="image" src="https://github.com/user-attachments/assets/d3787652-0acc-4528-8119-dfb48e11a2ca" />


After a restart and a login with **Administrator@LAURA**, I implemented the following features from the Add Roles and Features Wizard:

<img width="395" height="282" alt="image" src="https://github.com/user-attachments/assets/347c5a2f-be8a-4879-9e47-b833e96dfa2b" />

I then added ad01-laura to the list of managed servers by going to Manage > Add Servers. 

<img width="775" height="379" alt="image" src="https://github.com/user-attachments/assets/224f9836-a944-4036-b4bb-3223abd369a2" />

### Domain Users

Navigating to Active Directory Users and Computers, I added two domain-named users and added the second to the Domain Admins group:
    laura.thomas-roy (domain named user)
    laura.thomas-roy-adm (domain named admin)

<img width="470" height="57" alt="image" src="https://github.com/user-attachments/assets/f8f134e9-fe7d-4b40-8953-a2176cc5556c" />

### DNS

Moving to the DNS Manager, I created a Reverse Lookup Zone for the 10.0.5 network. In the Forward Lookup Zone, I created an A record and PTR record for fw01-laura. **It wouldn't let me make a PTR record so I will have to look into this more later**. I then manually added PTR records for ad01, mgmt01, and wks01! I followed the screenshot in the lab directions for this, not sure if I needed to create one for wks01.

<img width="922" height="227" alt="image" src="https://github.com/user-attachments/assets/c9c66c1b-f951-4c91-afb8-d939a13224ac" />

### Joining WKS01 to the domain

To join WKS01 to the domain, I need to set the DNS to ad01-laura's IP address (10.0.5.5). Then I can join wks01 the same way I did for mgmt01. Woohoo!

<img width="436" height="453" alt="image" src="https://github.com/user-attachments/assets/99d255a6-6279-4bb2-a966-66796e0085c2" />

## Final Testing/Deliverables



**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I accidentally used directions from my previous lab and set the secondary DNS to 1.1.1.1 on pfSense. That apparently broke absolutely everything and wouldn't let me connect anywhere, so... don't do that?