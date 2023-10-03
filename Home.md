* [XNAT Installation](XNAT-Installation-Overview)
* [UFW, Ports and Firewall Configuration](UFW,-Ports-and-Firewall-Configuration)
* [Configuring XNAT - xnat.cfg file](XNAT-Configuration-file-xnat.cfg)
* [How to optimise XNAT](Optimise)
* [Post-Install Steps](Configure-XNAT-Post-Install)
* [Docker - Maintenance](Maintenance-Docker)
* [Docker - Migrating an XNAT server](Migrating-a-Docker-XNAT)
* [Developer Notes](developer-notes)
* [Troubleshooting - Installation](Troubleshooting)
* [Troubleshooting - Post Install](Troubleshooting-Common-Issues)




## Overview:

The xnat-setup scripts installs all the necessary software and file structures required for an XNAT server. It can install it on either directly on a computer/server or within Docker containers. A docker container is similar to a Virtual Machine, therefore it does not affect the host computer and agnostic to the operating system of the host computer. 

An overview of software installed and the file structure can be found [here](XNAT-Installation-Overview)


## Requirements:

* OS: Linux - recommend Ubuntu 20.04. Mac is possible using Docker. 
* Docker: [Docker Installation Instructions](https://docs.docker.com/install/)
* Static IP address. 

## Definitions:

**XNAT**: an extensible open-source imaging informatics software platform dedicated to imaging-based research. XNAT is a Tomcat web application with a Postgresql database backend. Users interact with XNAT via a web user interface. 

**Docker:** Docker is a technology that enables software and servers to be packaged into lightweight virtual machines - the software, operating system and dependencies are packaged into '*images*' and these images can be run in '*containers*'. 

## Important notes - Firewall Configuration:

The script installs the firewall configuration tool UFW, however it is disabled by default. If running XNAT within a Docker container, follow the [guide](UFW,-Ports-and-Firewall-Configuration) to install UFW on the host server and configure the firewall. If installing XNAT directly on the server, configure the firewall following the [guide](UFW,-Ports-and-Firewall-Configuration).

More on firewalls, firewall configuration and mapping ports on Docker can be found [here](UFW,-Ports-and-Firewall-Configuration)

Some important [developer notes...](developer-notes)

## 


## Installation - XNAT 1.8

For installation of XNAT 1.8 see [XNAT 1.8 Installation](XNAT-1.8-Installation) 

## XNAT 1.7:

For installation of XNAT 1.7.6 or earlier, see [XNAT 1.7 Installation](XNAT-1.7-Installation) 





* [XNAT Overview](XNAT-Installation-Overview)
* [Configuring XNAT - xnat.cfg file](XNAT-Configuration-file-xnat.cfg)
* [How to optimise XNAT](Optimise)
* [Post-Install Steps](Configure-XNAT-Post-Install)
* [Docker - Maintenance](Maintenance-Docker)
* [Docker - Migrating an XNAT server](Migrating-a-Docker-XNAT)
* [Developer Notes](developer-notes)
* [Troubleshooting - Installation](Troubleshooting)
* [Troubleshooting - Post Install](Troubleshooting-Common-Issues)