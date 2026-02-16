# Docker Project: Plex


# Important Commands
* ****

# Resources Used
* [ComputingForGeeks: Running Plex Server in Docker](https://computingforgeeks.com/how-to-run-plex-media-server-in-docker-containers/)
* [Nginx Proxy Manager Guide](https://nginxproxymanager.com/guide/)
* [Docker Docs: Networks](https://docs.docker.com/reference/compose-file/networks/)
* [Linuxserver's Plex for Docker](https://github.com/linuxserver/docker-plex?tab=readme-ov-file)
* [YAML Checker](https://www.easyyaml.com/)

# Lab Procedure
## Prereqs
I first ensured everything was up to date and running, including Docker. I checked curl and vim were installed by just running the commands.

`sudo apt update/upgrade`<br>
`sudo systemctl status docker`

Lastly, I made my new directory for my Docker configurations:

`sudo mkdir plex-laura`

## Creating a Volume for Plex
I need to create and mount volumes onto my system for Plex to operate on my server. I created these directories and gave proper ownership to my user:

`sudo mkdir -p /opt/plex/{config,transcode,media/movies,media/tv}`<br>
`chown -R 1000:1000 /opt/plex`

## Create the docker-compose file
After the server itself is configured to properly run Plex, I created my docker-compose file for the Plex Server and Nginx Proxy Manager, which would handle port forwarding. First, ssh to docker01 from mgmt01:

`ssh laura@docker01-laura`<br>
`sudo vi plex-laura/docker-compose.yml`

Below is a link to my configured file:

NCCNUIRHMZLREHVLKESNVKLXEVJMERIBHREW<XHRELWBMHTIWLEJFIROQXFMJEIOQNCCJRQIO

Once saved, I can run `docker compose up -d` in the /plex-laura directory and start my services!

<img width="600" height="170" alt="image" src="https://github.com/user-attachments/assets/4ebe4c0e-a04e-4199-86ad-774738c18e09" />

Checking `docker ps`, I can see my active services:

<img width="1768" height="158" alt="image" src="https://github.com/user-attachments/assets/8ae3a37f-4a74-4195-9361-2ea1aaa7dce1" />

## Adding an A record for Plex
For connectivity to work properly, I needed to add an A record for Plex on mgmt01. I navigated to the DNS records and added the record like so:

<img width="711" height="456" alt="image" src="https://github.com/user-attachments/assets/be7ffcbb-f547-43fe-af95-5f3931d201e9" />

## Access Nginx Proxy Manager
On wks01, I navigated to http://docker01-laura:81 (81 is the default port for nginx). I made an account with my credentials:

<img width="745" height="583" alt="image" src="https://github.com/user-attachments/assets/dde3cf1d-7da5-4e9a-8bab-f5e92843a8a1" />

I then navigated to Proxy Hosts and created a new Proxy Host with the following configuration to forward traffic for my server to plex.laura.local:

<img width="807" height="555" alt="image" src="https://github.com/user-attachments/assets/598249a2-2de8-4cc6-898c-c0ddb4fc35f7" />

## Access Plex Web UI
On wks01, I navigated to http://plex.laura.local.

<img width="803" height="563" alt="image" src="https://github.com/user-attachments/assets/6797f531-c347-46bb-8cfa-e77759fe3a33" />

I made my own account with credentials, as I did with Nginx Proxy Manager:

<img width="504" height="335" alt="image" src="https://github.com/user-attachments/assets/967ff53c-8307-4645-8f73-d7edf7eebac5" />

After verifying my account and logging in, I can begin streaming some shows! (I would not recommend doing this from a VM, it is so slow lol)

<img width="858" height="585" alt="image" src="https://github.com/user-attachments/assets/5e4f270c-35fc-499f-a0fb-2623c8d7ba0d" />


**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* One of the only problems I ran into during this was misconfigurations of my docker-compose file. I did a lot of researching and referenced the Docker Hub and Docker Documentation for how to properly format my file. Other than that, this was pretty straightforward and boiled down to making sure port forwarding and network configurations were done properly.
* One thing that I did not do for this project that I would like to do in the future is secure my site with a self-signed cert. There are ways to do this within Nginx Proxy Manager, but it needed to not be a local domain, like the one I have. I will definitely try to configure it if I have time!