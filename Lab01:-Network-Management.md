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
Set IP to 10.0.5.11/24, add DNS IP, add the domain to the search suffix in the network, fix the hostname, PTR/A records, sudo user, disable root SSH, manage sudo account via PuTTY from mgmt01

## Final Testing/Deliverables

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I am stupid and didn't turn on my firewall while trying to ping out externally. Make sure to turn on your fw01!