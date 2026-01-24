# Network Management

In this lab, we configured SNMP services on fw01, web01 and ad01. We also configured a network monitoring system (nmon01) which will query our systems for SNMP properties.

**For this lab, we will be working on web01, fw01, ad01, and nmon01!**

> before starting, check that web01 is set up w/ 10.0.5.200/24; web01-laura; sudo user, etc. as well as this, check that AD is good and DNS names are resolving!

<img width="614" height="349" alt="image" src="https://github.com/user-attachments/assets/c8329741-41fa-481a-9094-33dc80861126" />

<img width="980" height="151" alt="image" src="https://github.com/user-attachments/assets/aeaacd44-27e9-4a76-8f31-aab96eeb0005" />

# Important Commands
* ****

# Lab Procedure

### FW01: SNMP Service

The first part of this lab is to enable SNMP services on pfSense. To do this, I filled out the SNMP Daemon settings from wks01 (navigated to 10.0.5.2). This was located in Services > SNMP. I made sure to take note of the community string. I bound SNMP to the LAN interface and used my name for the System Contact. Below are changes made:

<img width="682" height="870" alt="image" src="https://github.com/user-attachments/assets/1d59b0cd-7a3a-4b93-ac9e-b74c20226dba" />

To restart the service, I clicked the restart button on the heading:

<img width="1182" height="74" alt="image" src="https://github.com/user-attachments/assets/9b83f69a-3d48-4e76-a8f1-905983ea0dbb" />

### Configure nmon01
Set IP to 10.0.5.11/24 + add DNS IP + add the domain to the search suffix in the network + fix the hostname (nmtui), PTR/A records (AD), sudo user (useradd/passwd/usermod), **disable root SSH**, **manage sudo account via PuTTY from mgmt01**

<img width="611" height="185" alt="image" src="https://github.com/user-attachments/assets/8a3303da-672c-4867-9da9-b8704e42a572" />

To disable root SSH, `vi /etc/ssh/sshd_config` and change **PermitRootLogin** from _prohibit-password_ to _no_.

<img width="222" height="167" alt="image" src="https://github.com/user-attachments/assets/d167cb93-3bb5-4dff-8723-08fa9237d3a7" />

### Install and Test SNMP Client on nmon01

`sudo dnf install net-snmp-utils`

With this installed, I can now see SNMP values! Here is an example from fw01:

<img width="1002" height="308" alt="image" src="https://github.com/user-attachments/assets/2c57e9db-a631-43f3-97fe-67cd97a3528a" />

### Install SNMPD (a SNMP Server) on web01

On mgmt01, SSH into web01 and install the following packages:

`sudo dnf install net-snmp-utils net-snmp`

I need to make a new snmp configuration, since the one provided doesn't suit our purpose. I first moved the old file to a backupsnmpd.conf file, and then created a new configuration file using vim:

<img width="878" height="33" alt="image" src="https://github.com/user-attachments/assets/d6354bba-e35a-4523-9259-51e22e0183a8" />

<img width="544" height="89" alt="image" src="https://github.com/user-attachments/assets/71b819ee-1966-4bf5-9f9e-42c701e3747a" />

I enabled/started/checked the status of snmpd service, and then allowed port 161/udp through the firewall permanently via firewall-cmd. Lastly, I queried web01 from nmon01:

<img width="769" height="357" alt="image" src="https://github.com/user-attachments/assets/3a2e21aa-e892-4259-b9b0-d76cc0c9ff45" />

### Install SNMP Service on AD01


### Install SNMP Tools on MGMT01


-------------------------------------------------------------------
## Final Testing/Deliverables

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I am stupid and didn't turn on my firewall while trying to ping out externally. Make sure to turn on your fw01!
* I forgot to configure my network adapter for nmon01 prior to configuration. Solution was to configure it!