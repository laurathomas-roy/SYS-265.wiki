# DHCP

In this lab, we established DHCP services with the following requirements:

    Scope: .150 - .175
    CIDR: /24
    GW: FW’s LAN
    Use your DNS 


| Name                            | IP             |
|---------------------------------|----------------|
| WAN IP                          | 10.0.17.166/24 |
| LAN IP                          | 10.0.5.2/24    |
| Upstream Gateway                | 10.0.17.2/24   |
| wks01 IP                        | 10.0.5.100/24  |
| ad01 IP                         | 10.0.5.5/24    |
| mgmt01 IP                       | 10.0.5.10/24   |
| web01 IP                        | 10.0.5.200/24  |
| nmon01 IP                       | 10.0.5.11/24   |
| Default Gateway (wks, ad, mgmt) | 10.0.5.2/24    |

## Add DHCP Server to AD01

For this lab, I decided to configure DHCP services via Windows on my mgmt01's Server Manager. I started by navigating to Add Roles and Features under ad01. 

**For Server Roles**: Select DHCP Server

<img width="688" height="329" alt="image" src="https://github.com/user-attachments/assets/715bf70d-7320-43fb-8284-6ca0e2a51158" />

**For Features**: Select DHCP Server Tools (RSAT > Role Admin Tools > select)

<img width="707" height="409" alt="image" src="https://github.com/user-attachments/assets/06b38452-ec5f-4015-acba-6854d18cd485" />

Install the roles and features on ad01, and then click "Complete DHCP configuration." On the wizard, authorize using your -adm user, or the domain admin.

<img width="602" height="182" alt="image" src="https://github.com/user-attachments/assets/9b0c1fdd-bb40-463f-985a-c7f68e9fc8ea" />

## Install DHCP Features on AD01.

First, invoke a remote PowerShell session from mgmt01 into ad01:

    Enter-PSSession ad01-laura

Then, install the DHCP tools. This will install the DHCP server role onto the server:

    Install-WindowsFeature DHCP -IncludeManagementTools

After this step, I need to authorize the DHCP server in AD. To check if the DHCP server in authorized in AD, I ran the following command:

    Get-DhcpServerInDC

I am able to see that it is authorized in my AD.

<img width="831" height="122" alt="image" src="https://github.com/user-attachments/assets/d0e3feec-9b07-4415-ba47-9ec03474f4fc" />

## Configure IPv4 DHCP Scope

Now that my DHCP server is authorized, I can make a new DHCP scope. For this lab, our scope is .150-.175. This step can be done either via GUI or PowerShell, I chose GUI because this allowed me to set the default gateway, whereas the default PowerShell command did not.

Navigating to Tools > DHCP on Server Manager, and click into ad01 > IPv4 until a new scope can be added. Click More Actions and add a new scope.

In the Scope Wizard, set the following configuration:

    Name: Laura's Network Scope
    Start IP address: 10.0.5.150
    End IP address: 10.0.5.175
    Length: 24
    Subnet Mask: 255.255.255.0

<img width="602" height="395" alt="image" src="https://github.com/user-attachments/assets/bd0d3eac-6723-44ef-b941-099a665cf4e7" />

No exclusions, leave default duration. For options, list **10.0.5.2** as the Default Gateway. Next, ensure that DNS is set to 10.0.5.5 and resolves. No need for a WINS Server. Lastly, activate the scope and finish!

To check that the scope is active, I can resume my remote PowerShell session and run the following command:

    Get-DhcpServerv4Scope -ComputerName "ad01-laura"

<img width="1156" height="128" alt="image" src="https://github.com/user-attachments/assets/61417524-211f-429a-ab4a-da04e75a366f" />

## Configure wks01

Logging onto wks01 as the domain admin, I opened the Ethernet0 properties (IPv4) and made it so the IP address is obtained automatically:

<img width="529" height="346" alt="image" src="https://github.com/user-attachments/assets/ad6c3b11-9ce9-449c-ab4c-df3c2e6c8aac" />

After waiting a few minutes for it to update, I could now see that it was updating automatically using my DHCP scope!

<img width="975" height="781" alt="image" src="https://github.com/user-attachments/assets/d97f2301-d61c-4a3d-ab02-e30849d873f3" />

## DHCP PowerShell Script

We were tasked with writing a PowerShell script to provide the below relevant data elements:

    Named Domain User
    IPv4 Address
    DHCP Server's IP
    Gateway's IP
    DNS's IP

First, to use the Get-ADUser cmdlet for the named domain user, I needed to install the AD module for PowerShell using the command below: 

    Import-Module ActiveDirectory

> I also found that if there were cmdlets I wanted to use that were not imported, I could just click "Show Details" and it would automatically import them for me!

Below is the script I wrote with the help of Stack Overflow, Stack Exchange, and Microsoft Learn:

<img width="1018" height="795" alt="image" src="https://github.com/user-attachments/assets/50b4348d-92e6-4040-a858-b80fbfb1be88" />

<img width="871" height="267" alt="image" src="https://github.com/user-attachments/assets/eb6d92a7-5dd2-42df-82d0-d50015a965c6" />

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* For my script, I wanted to use "Get-ADUser" to retrieve the named domain user. However, it was not imported as the ActiveDirectory module was not. To mitigate this, I did some research on how to import this module and was then able to use the cmdlet!
* One challenge I ran into when writing my script was trying to find the proper cmdlets to use. To combat this, I cross-referenced a few different resources (Stack Overflow, Microsoft Learn, etc.) and found the solution which made the most sense for me!