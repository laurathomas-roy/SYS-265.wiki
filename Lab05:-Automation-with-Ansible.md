# Automation with Ansible

In this lab, we 

## IP Addresses

| Name                            | IP             |
|---------------------------------|----------------|
| WAN IP                          | 10.0.17.166/24 |
| LAN IP                          | 10.0.5.2/24    |
| Upstream Gateway                | 10.0.17.2/24   |
| ad01 IP                         | 10.0.5.5/24    |
| mgmt01 IP                       | 10.0.5.10/24   |
| ansible2 IP                     | 10.0.5.92/24   |
| ansible1 IP                     | 10.0.5.91/24   |
| controller01 IP                 | 10.0.5.90/24   |
| wks01 IP                        | 10.0.5.100/24  |
| Default Gateway (wks, ad, mgmt) | 10.0.5.2/24    |

> we said goodbye to web, docker, and nmon! we introduced controller, ansible1, and ansible2!

# Important Commands
* ****

# Lab Procedure
### My Proxmox Environment
As mentioned, nmon, web, and docker are going away. We are keeping ad, wks, fw, and mgmt and introducing controller, ansible1, and ansible2.

## Networking
First, I ensured the correct network adapters were being utilized in Proxmox!

I configured networking for my three new VMs with the IP configurations in the table above. I also changed the hostnames during this configuration.

-----------PIC------------------

## Linux Accounts
On controller, I created a named sudo user (laura) and another sudo user named 'deployer'.

On ansible1 and ansible2, I just created a sudo user named 'deployer', using the same passwords across all.

## DNS
Lastly for setup, I configured A and PTR records for the boxes via mgmt01.

--------------PIC-----------------------

I am now able to demonstrate connectivity with SSH, DNS lookup, and pinging.


---------------PIC----------------------

I can also switch from my named sudo user to the deployer user within my SSH session!

--------------------------PIC-----------

## Installing Ansible
To install ansible on controller, I ran the following command:

`sudo apt install ansible sshpass python3-paramiko`

Below shows the ansible version, indicating a successful installation!

---------PIC---------------------------



**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 