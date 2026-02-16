# Git and Linux SSH Script

In this lab, we configured git onto docker01, mgmt01, and web01. We organized our directories to best suit our uses for this class, as well as wrote a script to make a user with passwordless ssh!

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
## GIT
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

### Git Clone x2
Once I have pushed, I can recover locally deleted files using Git checkout. I deleted the README.md file from my local repo on docker01:

<img width="669" height="520" alt="image" src="https://github.com/user-attachments/assets/60b90a01-9346-4052-aa51-0f494cf8c613" />

### Git on Windows
On mgmt01, I installed the 64-bit version of Git:

<img width="519" height="369" alt="image" src="https://github.com/user-attachments/assets/8d52cdbc-fd45-40c4-90ec-3bd9a423b5c6" />

### Clone repo onto mgmt01
From git bash, `git clone https://github.com/laurathomas-roy/SYS-265`

<img width="502" height="231" alt="image" src="https://github.com/user-attachments/assets/080f5fce-8014-4583-96d2-666567a6bcc1" />

### Modify repo
I created a mgmt01 directory with a random README.md, adding, committing, and pushing:

`mkdir /SYS-265/mgmt01`<br>

> I had to authenticate via browser, much easier than token setup!

<img width="1201" height="394" alt="image" src="https://github.com/user-attachments/assets/9b5d467b-e4c9-4a6b-b3bd-1a8e72bc6ed3" />

To actually write our hostname to the readme file, I have to write, "echo \`hostname\` > README.md". Fixed!

<img width="696" height="390" alt="image" src="https://github.com/user-attachments/assets/e5fe384b-b34d-41a7-91e2-1899aecb97bc" />

### Git Pull
The repo on docker01 is now out of sync with the online version due to mgmt01. To change this, I `git pull`!

<img width="561" height="340" alt="image" src="https://github.com/user-attachments/assets/0f1a0683-d7bb-4e23-8307-52adff78d0a8" />

## Hardening SSH
### Git on web01
Time to install git on web01 and organize the local repo!

`sudo dnf install git`<br>
`git clone https://github.com/laurathomas-roy/SYS-265'<br>
(in SYS-265) `mkdir -p linux/{public-keys,rocky}`<br>
`sudo vi linux/rocky/secure-ssh.sh` (add in comments for now)<br>
`sudo chmod +x linux/rocky/secure-ssh.sh`<br>
`git add .`<br>
`sudo git config user.email <email>`<br>
`sudo git config user.name laurathomas-roy`<br>
`git commit -m "secure ssh"`<br>
`git push` (user=user.name and pw=created key)

<img width="603" height="304" alt="image" src="https://github.com/user-attachments/assets/4fa7ca25-a8df-4aa9-9e73-c8aca4c690b8" />

### RSA Keypair
On web01, we created an RSA keypair with no passphrase required. I copied the PUBLIC key to the local repo:

`ssh-keygen -t rsa -C "sys265"` (no pw)<br>
(in public-keys directory) `cp ~/.ssh/id_rsa.pub .`<br>
`git add ./commit/push`

<img width="658" height="249" alt="image" src="https://github.com/user-attachments/assets/d4d884af-b4c4-489f-bbab-8be7b4d5fb7b" />

### Hardening Script
Going back to docker01, I pulled my repo using git pull. We are first going to manually create a new user:

`sudo useradd -m -d /home/sys265 -s /bin/bash sys265`<br>
`sudo mkdir /home/sys265/.ssh`<br>
`sudo cp SYS-265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys'<br>
`sudo chmod 700 /home/sys265/.ssh`<br>
`sudo chmod 600 /home/sys265/.ssh/authorized_keys`<br>
`sudo chown -R sys265:sys265 /home/sys265/.ssh`

Going from web01 -> docker01 via ssh, I was able to test login:

<img width="896" height="852" alt="image" src="https://github.com/user-attachments/assets/c17e1ad7-b524-45b0-8e1d-fe4fc5fbbcfc" />

Now, I am going to implement this into my secure-ssh.sh script, as well as disable root login! 

Sources used:<br>
https://gist.github.com/nihilok/47dad2f364ca4cba8b456fd209dcfede<br>
https://www.baeldung.com/linux/use-command-line-arguments-in-bash-script

<img width="632" height="500" alt="image" src="https://github.com/user-attachments/assets/c97e1248-d442-4505-9b47-d86fa967f8b6" />

<img width="1226" height="586" alt="image" src="https://github.com/user-attachments/assets/c14e5984-663d-48e9-aa6e-f00e876cebab" />

Last step is to add/commit/push my script to Github!

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I did not run into any major issues in this lab! One thing I had a little bit of trouble with was figuring out how to use the token creation in Github to be able to push changes, but this wasn't too bad! It was very good to have a refresher on git and utilization/collaboration with VMs and the GUI.