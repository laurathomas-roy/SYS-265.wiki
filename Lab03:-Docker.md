# Docker

In this lab, we configured Docker on our docker01 VM and tried out utilizing Docker images!1. 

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
> by default, the `docker` command can only be run the root user or by a user in the **docker** group, which is automatically created during Docker’s installation process!

To avoid having to type sudo whenever the docker command is run, I added my username to the **docker** group:

`sudo usermod -aG docker laura`

I logged out and back in for the changes to take effect. Running groups, I am able to see that I am added to the **docker** group:

<img width="247" height="56" alt="image" src="https://github.com/user-attachments/assets/1c1c31ee-dc62-46bc-b73d-e400acdc6d39" />

## Using the Docker Command
> using the `docker` command consists of passing it a chain of options and commands followed by arguments. The syntax takes this form:

`docker [option] [command] [arguments]`

To view all subcommands:

`docker`

## Install Docker-Compose
For this step, I followed the instructions from [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) again. First, I downloaded the release and saved the executable to **/usr/local/bin/docker-compose**:

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Next, I set the executable permissions for the **docker-compose** command:

`sudo chmod +x /usr/local/bin/docker-compose`

I verified the installation:

`docker-compose --version`

Everything looked good!

<img width="394" height="87" alt="image" src="https://github.com/user-attachments/assets/fa26205a-11fa-4082-a04f-01ef64207b5c" />

## Hello SYS-265!
I ran a command that pulled an Arch Linux-based docker image, invoked it in a container, and ran /bin/echo "HELLO SYS-265 SNOWY DAYS," which then deleted the container:

<img width="1005" height="292" alt="image" src="https://github.com/user-attachments/assets/08648ef3-3512-4672-8d16-0bbb37ec94d7" />

To view the downloaded images on docker01, I can run `docker images`:

<img width="770" height="204" alt="image" src="https://github.com/user-attachments/assets/64af1100-a63b-478d-88ea-7b14e2ebdf1f" />

## Docker Arch Linux Container
The following commands:

    Print out the current version of Ubuntu on docker01
    Print out the current version of docker01's linux kernel
    Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt
    Print out the kernel being used by the Ubuntu container

<img width="1311" height="490" alt="image" src="https://github.com/user-attachments/assets/94586fbb-bf11-4db5-a744-e0103833a670" />

## Docker Web Application
The command below pulls down the image, app, and dependencies associated with a simple python web application:

<img width="864" height="402" alt="image" src="https://github.com/user-attachments/assets/33dfa199-7ef4-496e-82a8-e023b780836e" />

> The docker run command is utilized to run a process in a new container. The -d tag, detach, runs the container in the background and prints the container ID. The -P tag, publish-all, publishes all of the exposed ports to random ports on the host interfaces!

## Docker Networking
Running `docker ps`, I am able to see a data element, which we are calling PortX. Docker has configured packet forwarding onto my base OS. The traffic destined to host PortX/tcp is sent to the containerized application listening on 80/tcp. To allow this, I need to allow the PortX through my firewalld. 

<img width="1329" height="204" alt="image" src="https://github.com/user-attachments/assets/bae2e529-1650-459c-8e95-21e23907d4d8" />

On docker:

`sudo ufw enable`<br>
`sudo ufw allow 32768/tcp`

Yay I can connect on mgmt01!

<img width="640" height="374" alt="image" src="https://github.com/user-attachments/assets/97acd46d-6cfd-41e7-861f-e3da4287cc1a" />

After testing, I stopped the testapp:

`docker stop hardcore_kalam`

<img width="1298" height="217" alt="image" src="https://github.com/user-attachments/assets/805d83f8-2424-42e1-b0e5-35de4a8228ab" />

## Dockerized Wordpress
We lastly used a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the OS, software, and data dependencies. To do this, I used docker-compose to bring up the container.

TO create a new wordpress image, I used [this Github guide](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql):

I first made a new directory for the image, `wordpress-laura`. Withing the directory, I made `compose.yaml` with the following config:

<img width="821" height="722" alt="image" src="https://github.com/user-attachments/assets/a61a4b80-d1a8-4f33-be67-409b98705a86" />

Running `docker compose up -d`, I am able to deploy!

<img width="1109" height="579" alt="image" src="https://github.com/user-attachments/assets/dda1bd69-162f-46e5-915d-70fceff52f42" />

I can easily configure my wordpress site from here!

<img width="1349" height="810" alt="image" src="https://github.com/user-attachments/assets/3c17bf6b-d5c2-4e9c-96bc-d071913df0da" />

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* I'm so annoyed and set my nameserver as 10.0.5.5 in my netplan as I was configuring it because I was following my SEC-350 notes... took me so long to figure out why my realm wasn't joining. UGH
* The rest of this lab was honestly super easy! Docker is kind of awesome