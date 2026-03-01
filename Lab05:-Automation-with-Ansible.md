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
| controller01 IP                 | 10.0.5.90/24   |
| ansible1 IP                     | 10.0.5.91/24   |
| ansible2 IP                     | 10.0.5.92/24   |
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

## controller-laura:

### /etc/netplan/50-cloud-init.yaml

<img width="627" height="327" alt="image" src="https://github.com/user-attachments/assets/075ef07d-86da-40de-a801-caf51cf7b0b4" />

> sudo netplan apply

### /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg 

`network: {config: disabled}`

### /etc/hosts

<img width="467" height="158" alt="image" src="https://github.com/user-attachments/assets/280571c0-2fd6-4e74-9839-778c7fc9e729" />

### Hostname

`sudo hostnamectl set-hostname controller-laura`

### Users

`sudo useradd -m laura && sudo passwd laura && sudo usermod -aG sudo laura`<br>
`sudo useradd -m deployer && sudo passwd deployer && sudo usermod -aG sudo deployer`<br>
`sudo passwd champuser`

### /etc/ssh/sshd_config

<img width="156" height="84" alt="image" src="https://github.com/user-attachments/assets/1c693284-8070-44bf-aeb9-7538639f2b29" />

### Joining to domain

`sudo apt-get update`<br>
`sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`<br>
`sudo realm discover laura.local`<br>
`sudo realm join laura.local`<br>
`realm list`

<img width="322" height="256" alt="image" src="https://github.com/user-attachments/assets/41a271bd-d628-4fcd-b963-18cab681f35b" />

## ansible1/ansible2

### nmtui

<img width="457" height="140" alt="image" src="https://github.com/user-attachments/assets/4285656a-ffa8-482c-9fbf-7e204e6e7d0c" />

<img width="337" height="176" alt="image" src="https://github.com/user-attachments/assets/7fee9ea4-ee6a-4ab8-aedf-21d7b81ea7a2" />

### Users

`sudo passwd deployer && sudo usermod -aG wheel deployer`<br>
`sudo passwd champuser`

> make sure the deployer passwords are all the same!!

### /etc/ssh/sshd_config

<img width="148" height="82" alt="image" src="https://github.com/user-attachments/assets/c60f25c1-d90d-42cd-8e5e-8273e9bf4b0b" />

### Joining to domain

`sudo dnf update`<br>
`sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`<br>
`sudo realm discover laura.local`<br>
`sudo realm join laura.local`<br>
`realm list`

## DNS
Lastly for setup, I configured A and PTR records for the boxes via mgmt01.

<img width="388" height="60" alt="image" src="https://github.com/user-attachments/assets/3bd6ca5f-5826-4adf-9a52-c6847703a3a1" />

I am now able to demonstrate connectivity with SSH, DNS lookup, and pinging.

<img width="665" height="532" alt="image" src="https://github.com/user-attachments/assets/6a1bb8b6-da8a-4092-86ac-8742e30a59fe" />

I can also switch from my named sudo user to the deployer user within my SSH session!

<img width="568" height="153" alt="image" src="https://github.com/user-attachments/assets/6ceb2e6d-6d25-474b-848a-5408b84bb535" />

--------

## Installing Ansible
To install ansible on controller, I ran the following command:

`sudo apt install ansible sshpass python3-paramiko`

Below shows the ansible version, indicating a successful installation!

<img width="857" height="220" alt="image" src="https://github.com/user-attachments/assets/6f25054f-093b-40e5-9989-975c2ac33214" />

Next, I created a /etc/sudoers.d/sys265 on all of my Linux systems (ansible1, ansible2, controller):

<img width="376" height="77" alt="image" src="https://github.com/user-attachments/assets/87e2b15b-b285-429e-96b7-8634ac8a1531" />

> this line allows the deployer sudo user to elevate without using a password!

As the deployer on controller, I created an RSA keypair WITH a passphrase protected private key.

`ssh-keygen -t rsa -C SYS265`

<img width="714" height="347" alt="image" src="https://github.com/user-attachments/assets/da3d5474-16bc-4807-97b3-459e6f3898be" />

After this, I added deployer@controller's public key to the deployer accounts on ansible1 and ansible2 via `ssh-copy-id`.

`ssh-copy-id deployer@ansible01-laura`<br>
`ssh-copy-id deployer@ansible02-laura`

<img width="864" height="497" alt="image" src="https://github.com/user-attachments/assets/6790a025-c6d4-4e74-868a-1b6a802a5471" />

> same done with ansible02!

> ssh-agent allows for me to decrypt my private key (for 4 hours in this case) so that I only have to type my passphrase once every four hours. The eval command will test to see if ssh-agent is running, and if it isn't, it will run it!

I am now able to demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller!

<img width="576" height="414" alt="image" src="https://github.com/user-attachments/assets/1f0139f8-3bb1-4e79-9b8c-b0dcce91bc29" />

## First Run
I first set up a directory and inventory file on controller. 

<img width="806" height="560" alt="image" src="https://github.com/user-attachments/assets/a9a7cd79-9962-49cc-8b8e-a92a4ba574b7" />

> it is assumed that ansible1 and ansible2 resolve via DNS!

I ran some ad-hoc operating system commands:

<img width="866" height="216" alt="image" src="https://github.com/user-attachments/assets/4a42fb88-a71c-454e-a1f8-b700d57db30d" />

I then updated my inventory to categorize my ansible02 host by type (webmin):

<img width="830" height="328" alt="image" src="https://github.com/user-attachments/assets/55b08ee9-a547-42d6-9ab9-e1c212f46ccb" />

## webmin Playbook Installation
Ansible Galaxy is similar to Docker Hub, but instead contains Ansible scripts. I used a simple script to install an administration tool on a Rocky server:

<img width="867" height="285" alt="image" src="https://github.com/user-attachments/assets/8d9dfce3-2024-4a37-9c97-c5476a048ac8" />

I previously configured the inventory so ansible02 was in the webmin group. I created a playbook called webmin.yml within the roles directory:

----------gtjiovjeov================-

I then ran executed the playbook:

<img width="894" height="787" alt="image" src="https://github.com/user-attachments/assets/2fab0295-721b-4f25-9237-55926d0682bc" />

<img width="1242" height="56" alt="image" src="https://github.com/user-attachments/assets/7882bb63-a6e7-4abc-910f-11204b932ec1" />

## Login to webmin as root@ansible02
After the successful playbook execution, I logged into webmin as root@ansible02!

`https://ansible02-laura.laura.local:10000`

<img width="927" height="645" alt="image" src="https://github.com/user-attachments/assets/c049baa3-5958-434c-aa93-d3b70b5cd191" />

I can now see webmin's interface!

<img width="1343" height="731" alt="image" src="https://github.com/user-attachments/assets/c31ca441-8b80-421f-8ca0-d1f5fca5351c" />

## Ansible Galaxy
I navigated to `galaxy.ansible.com` and looked around for some roles built for my OS family. I chose `https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/apache/`!

I changed my inventory.txt file to include ansible01 with the `apache` role.

<img width="303" height="138" alt="image" src="https://github.com/user-attachments/assets/4aa55ce8-e965-4897-9300-eafe8fe87b1c" />

I then installed the role!

<img width="774" height="119" alt="image" src="https://github.com/user-attachments/assets/5ed7edcc-6b27-433c-b333-0785d99b3cc2" />

Lastly, I created a roles/apache.yml file:

<img width="380" height="395" alt="image" src="https://github.com/user-attachments/assets/2eddf3eb-71a6-4cd9-a077-29dab6e8307a" />

And deploy!



**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 