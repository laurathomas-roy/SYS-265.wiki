# AI with DevOps

In this lab, we 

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
## Creating Ideas via Prompting
To begin, I submitted the prompt to Perplexity to generate me ansible groupings to try out. I chose to configure it with separate .yml files rather than just one:

<img width="956" height="541" alt="image" src="https://github.com/user-attachments/assets/1c2c6e95-2b41-4ed6-a5e7-9fd2efca9ae2" />

> I saved them all to Notepad++ and then sent them over to deployer@controller-laura via scp (ignore how it says laura, i did it to the wrong person and had to change ownership)

<img width="1272" height="654" alt="image" src="https://github.com/user-attachments/assets/4ff6f3ab-0434-4630-9da1-e13e2e56e162" />


    winrm quickconfig -q
    winrm set winrm/config/service '@{AllowUnencrypted="true"}'
    winrm set winrm/config/service/auth '@{Basic="true"}'




**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 