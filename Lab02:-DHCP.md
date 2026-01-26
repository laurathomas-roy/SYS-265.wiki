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

For this lab, I decided to configure DHCP services via Windows on my mgmt01's Server Manager. I started by navigating to Add Roles and Features under ad01. 

**For Server Roles**: Select DHCP Server

<img width="688" height="329" alt="image" src="https://github.com/user-attachments/assets/715bf70d-7320-43fb-8284-6ca0e2a51158" />

**For Features**: Select DHCP Server Tools (RSAT > Role Admin Tools > select)

<img width="707" height="409" alt="image" src="https://github.com/user-attachments/assets/06b38452-ec5f-4015-acba-6854d18cd485" />

Install the roles and features on ad01, and then click "Complete DHCP configuration." On the wizard, authorize using your -adm user, or the domain admin.

<img width="602" height="182" alt="image" src="https://github.com/user-attachments/assets/9b0c1fdd-bb40-463f-985a-c7f68e9fc8ea" />




**This concludes my work for this lab!**


# Important Notes/Troubleshooting
* 