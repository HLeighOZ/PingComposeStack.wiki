# TLDR  

Simple listing of instructions to get this Solution Docker compose stack deployed

## VM / LXC Setup
I deployed an [Ubuntu Server 26.04](https://ubuntu.com/download/server) - in my case I downloaded the ISO and created the VM on my Proxmox host - pick your poison - VM / Windows WSL 2 / LXC - doesn't really matter - as long as the Docker Host is attached to your Homelab network - and directly reachable.

## Network / DNS
You may choose to either make a Static IP DHCP Assignment on your Router / DHCP Server - or assign a static IP Address on the Ubuntu VM / LXC - either way - you will require a static IP address to be assigned to the Ubuntu VM

With the static IP assigned - it's DNS Time:- 
1. Do you have a registered DNS Domain ?  Time to setup the API Token for Let's Encrypt challenge to use.
2. Decide on the Subdomain that will be used for this Solution deployment
3. Register this subdomain wildcard resolution on your Home Router / PiHole / OPNSense / AdGuard Home - key is that it should resolve to your Ubuntu VM IP Address

### Validate DNS and IP Address Assignment
On your Ubuntu VM 
```shell
$ hostname -I
192.168.20.141 172.18.0.1 172.17.0.1 172.19.0.1 fdb5:1048:3039:0:250:56ff:fe20:6ff1

$ nslookup something.ping.hml-lab.com
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   something.ping.hml-lab.com
Address: 192.168.20.141

$ getent ahosts something.ping.hml-lab.com
192.168.20.141  STREAM something.ping.hml-lab.com
192.168.20.141  DGRAM  
192.168.20.141  RAW    

$ getent ahosts somethingelse.ping.hml-lab.com
192.168.20.141  STREAM somethingelse.ping.hml-lab.com
192.168.20.141  DGRAM  
192.168.20.141  RAW    

```


## Install Docker - and additional applications required on VM

 Now the plumbing is installed - let's move on to getting Docker setup - together with other tooling that we need.

reference: [Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

```shell
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Install Docker packages - and additional tools
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
#
sudo apt install apache2-utils  # htpasswd for generating Dashboard Credentials
sudo apt install ldap-utils  # ldapsearch for testing PD LDAPS
sudo apt install tree 
```

## Clone this Repo for to Ubuntu VM
Create the Solution Project Directory - and clone this repo into it

```shell
cd ~
mkdir project
git clone https://github.com/HLeighOZ/PingComposeStack.git project

```
### Validate Project directory contents:
```shell
$ > cd project
$ > tree -L2
.
├── docker-compose.yaml
├── LICENSE
├── ping
│   └── devops-crds.env
├── profiles
│   ├── pingaccess
│   ├── pingdirectory
│   └── pingfederate
├── README.md
└── traefik
    ├── acme.json
    ├── cf_api_token.txt
    └── traefik.yml
```



docker stats --no-stream   --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"