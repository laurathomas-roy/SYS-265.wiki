# Git and Linux SSH Script

In this lab, we 

## IP Addresses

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
| docker01 IP                     | 10.0.5.12/24   |
| Default Gateway (wks, ad, mgmt) | 10.0.5.2/24    |

# Important Commands
* ****

# Lab Procedure
### Install git on docker01
`sudo apt install git` (I already had git installed)

### Clone my Repo!
`git clone https://github.com/laurathomas-roy/SYS-265`

### Create directory structure
`mkdir /SYS-265/docker01`<br>
`sudo cp /etc/netplan/50-cloud-init.yaml ~/SYS-265/docker01/`<br>
`sudo cp /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg ~/SYS-265/docker01/`<br>
`sudo cp ~/plex-laura/docker-compose.yml ~/SYS-265/docker01/`<br>

<img width="302" height="160" alt="image" src="https://github.com/user-attachments/assets/ada30dec-b89a-421a-9a02-507eaf5f1c42" />

### Add, commit, and push

<img width="774" height="434" alt="image" src="https://github.com/user-attachments/assets/ec18fd33-c494-4c6c-8fde-66e8b9fad873" />

### Adding a personal access token
Github Settings -> Developer Settings -> Tokens -> Generate new token (classic)

    Name: SYS-265
    Exp: 90 days
    Permissions: Administration (read and write)



**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 