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
Going to the Add Roles and Features Wizard, I was able to install the SNMP service on AD01:

<img width="735" height="390" alt="image" src="https://github.com/user-attachments/assets/df034168-bde2-4e3c-8a9f-1ad53e28a7ab" />


### Install SNMP Tools on MGMT01
I did the same thing as AD01, got this prompt and added the features!

<img width="765" height="382" alt="image" src="https://github.com/user-attachments/assets/d06fdb85-a615-4f77-8af1-ad21f21db38a" />

### Enable Remote Management on AD01
To allow remote management for AD01, I need to change the firewall rules. I invoked a remote PowerShell session with AD01 from MGMT01 and changed the firewall rules by enabling the "Remote Event Log Management" firewall group:

<img width="1141" height="137" alt="image" src="https://github.com/user-attachments/assets/176ba142-1973-448c-b1f8-b0fe59e46623" />

> to invoke a remote PowerShell session, right click AD01 on Server Manager > Windows Powershell!

I can now access Remote Computer Management with no problem!

<img width="511" height="240" alt="image" src="https://github.com/user-attachments/assets/b2e56f78-cd75-454d-b852-71734db6cea2" />

### SNMP Service Security Properties on AD01

I adjusted the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01 (restart the service after):

<img width="941" height="701" alt="image" src="https://github.com/user-attachments/assets/9d4729a5-ad9d-41ab-a4e5-38b424df0b83" />

### Query AD01 from NMON01

From nmon01, I queried ad01 using the following command, finding 12003 lines from the SNMP query:

<img width="774" height="110" alt="image" src="https://github.com/user-attachments/assets/31adab8a-e018-46a0-b07c-a5ccf09ccd78" />

I am able to see the SNMP system values on ad01 using the following command:

<img width="1308" height="258" alt="image" src="https://github.com/user-attachments/assets/13ee3757-0303-41d9-a7cf-8d8fc6250437" />

### Capturing snmp packets nmon01->web01
On web01, I ran tcpdump listening to my primary interface (port 161=tcp/udp), capturing 10 packets and dumping the packets in ASCII format.

> i had to install tcpdump using dnf install

On nmon01, I ran the system query against web01, which produced the results for the tcpdump session, showing the cleartext community string:

<img width="1288" height="474" alt="image" src="https://github.com/user-attachments/assets/d367bfba-8657-4f54-a957-c62dbca3cc18" />

**This concludes my work for this lab!**

# Further Research
* I know we talked about it in class, but I was still a little confused on what exactly SNMP was. This lab definitely helped with understanding, but I still did some outside research. SNMP is responsible for easy device identification, monitoring network performance, tracking general changes, and doing this all real-time. I am conceptualizing it the same way a SIEM works, with agents installed on endpoints and then logs coming into one centralized location. Helpful for me!

> https://www.auvik.com/franklyit/blog/network-basics-what-is-snmp/

* We used tcpdump for showing activity within the community string, but I was interested into what else this command is used for. I found that it's a network packet analyzer that captures and inspects traffic. From my understanding, it's similar to a CLI-based Wireshark. It's super easy to use and there's a lot of customization with tags/options!

> https://phoenixnap.com/kb/tcpdump

* I know that community strings are read-only public by default, and I was interested to see if there were any vulnerabilities that could arise from this. There of course are, including this guy's Nessus scan from the article listed below. Nessus labeled some vulnerabilities as "SNMP Reflection DDoS attack" and general information retrieval about the remote host/configuration. Utilizing SNMP provides the challenge of having information public if the community string is known with a simple snmpwalk. To combat this, you should have a very strong and hard to guess community string. It's just like a password, the easier it is to find/guess, the easier it is for unauthorized users to access information!

> https://medium.com/fmisec/securing-snmp-changing-default-community-strings-to-protect-your-network-9cae07377db3

# Important Notes/Troubleshooting
* I am stupid and didn't turn on my firewall while trying to ping out externally. Make sure to turn on your fw01!
* I forgot to configure my network adapter for nmon01 prior to configuration. Solution was to configure it!