# Network Management

In this lab, we configured SNMP services on fw01, web01 and ad01. We also configured a network monitoring system (nmon01) which will query our systems for SNMP properties.

**For this lab, we will be working on web01, fw01, ad01, and nmon01!**

> before starting, check that web01 is set up w/ 10.0.5.200/24; web01-laura; sudo user, etc. as well as this, check that AD is good and DNS names are resolving!

<img width="614" height="349" alt="image" src="https://github.com/user-attachments/assets/c8329741-41fa-481a-9094-33dc80861126" />

# Important Commands
* ****

# Lab Procedure

### FW01: SNMP Service

The first part of this lab is to enable SNMP services on pfSense. To do this, I filled out the SNMP Daemon settings, taking note of the community string. I bound SNMP to the LAN interface and used my name for the System Contact.

### Configure nmon01
Set IP to 10.0.5.11/24, add DNS IP, add the domain to the search suffix in the network, fix the hostname, PTR/A records, sudo user, disable root SSH, manage sudo account via PuTTY from mgmt01

## Final Testing/Deliverables

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I am stupid and didn't turn on my firewall while trying to ping out externally. Make sure to turn on your fw01!