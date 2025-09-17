

## Overview:

The xnat-setup script creates an XNAT Docker stack and all the necessary software, maintenance scripts and file structures required for an XNAT server. A docker container is similar to a Virtual Machine, therefore it does not affect the host computer and agnostic to the operating system of the host computer. 

XNAT setup contains many scripts and tools to ensure an easily maintainable XNAT server, with many maintenance scripts included and designed for large-scale XNAT servers. Everything is designed for automatic cleaning, backup, updates of software and monitoring of the server.


An overview of software installed and the file structure can be found [here](XNAT-Installation-Overview)

## Requirements:

* OS: Linux - recommend Ubuntu 24.04. Mac is possible using Docker. 
* Docker: [Docker Installation Instructions](https://docs.docker.com/install/)

## Definitions:

**XNAT**: an extensible open-source imaging informatics software platform dedicated to imaging-based research. XNAT is a Tomcat web application with a Postgresql database backend. Users interact with XNAT via a web user interface. 

**Docker:** Docker is a technology that enables software and servers to be packaged into lightweight virtual machines - the software, operating system and dependencies are packaged into '*images*' and these images can be run in '*containers*'. 

## Important notes - Firewall Configuration:

The script installs the firewall configuration tool UFW, however it is disabled by default. If running XNAT within a Docker container, follow the [guide](UFW,-Ports-and-Firewall-Configuration) to install UFW on the host server and configure the firewall. If installing XNAT directly on the server, configure the firewall following the [guide](UFW,-Ports-and-Firewall-Configuration).

More on firewalls, firewall configuration and mapping ports on Docker can be found [here](UFW,-Ports-and-Firewall-Configuration)

Some important [developer notes...](developer-notes)


## Installation

For installation of XNAT see [XNAT Installation](XNAT-1.8-Installation) 


**Next step:** [XNAT-Setup Overview](XNAT-Installation-Overview)