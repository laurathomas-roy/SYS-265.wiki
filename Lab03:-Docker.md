# Docker

In this lab, we 

> before starting, make sure docker01 is on the LAN bridge!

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
I started by logging in and configuring changing passwords, adding sudo account, and changing hostname. Then, I configured netplan accordingly (**/etc/netplan/50-cloud-init.yaml**):

<img width="628" height="328" alt="image" src="https://github.com/user-attachments/assets/f6d3d46f-fd1a-4cef-8a75-ffc802f43258" />

I ran `sudo netplan apply` to apply the changes. Going to **/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg**, I added the line `network: {config: disabled}` to save my changes following reboot (and another netplan apply to be safe).

> for hostname, I went into /etc/hosts and added my hostname (I also changed it w/ hostnamectl):

<img width="636" height="200" alt="image" src="https://github.com/user-attachments/assets/2292608e-da6a-4bba-b76f-2a1546a3fc8b" />

### Disabling root SSH
I navigated to **/etc/ssh/sshd_config** and changed the following line:

<img width="210" height="113" alt="image" src="https://github.com/user-attachments/assets/b2005fa2-f08f-4d92-bc4d-01aec59be801" />

### Joining to domain
> I used my 255 notes for help with this step!

`sudo apt-get update`

<img width="1227" height="81" alt="image" src="https://github.com/user-attachments/assets/bd8b9784-b45c-4744-8e51-4bc97faa7a75" />

`sudo realm discover laura.local`<br>
`sudo realm join laura.local`<br>
`realm list` (checking)

On mgmt01:

<img width="896" height="822" alt="image" src="https://github.com/user-attachments/assets/4cf972d7-eef7-44ac-a347-f17acd448e2f" />

## Installing Docker
I followed the instructions from [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) for the installation of Docker.

First, update!

`sudo apt update`<br>
`sudo apt upgrade`

Next, install! (Here, we are installing a few prerequisite pkgs that allow apt to use packages over https!)

`sudo apt install ca-certificates curl gnupg`

I then added the GPG for the official Docker repo to my system:

`sudo install -m 0755 -d /etc/apt/keyrings`<br>
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`<br>
`sudo chmod a+r /etc/apt/keyrings/docker.gpg`

I added the Docker repo to APT sources (auto-detect my Ubuntu version!)

`echo \`
  `"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \`
  `$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \`
  `sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

Running another update for the Docker packages from the newly added repo:

`sudo apt update`

Verification that I am installing from the Docker repo:

`apt-cache policy docker-ce`

Now, to actually install Docker!!

`sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

To check that it is installed with the daemon started/enabled, I ran a systemctl status:

`sudo systemctl status docker`

## Execute Docker Command Without Sudo


**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I'm so annoyed and set my nameserver as 10.0.5.5 in my netplan as I was configuring it because I was following my SEC-350 notes... took me so long to figure out why my realm wasn't joining. UGH
* 