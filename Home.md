

## Overview:



**9April26: Expecting XNAT 1.10 major update soon (testing dev version). Wait....**


**Please read bug in XNAT forum, edit tomcat Dockerfile before running:**

https://groups.google.com/g/xnat_discussion/c/AsSStQnyYm8

**FROM tomcat:9.0-jdk8-temurin-noble**

**To this:**

**FROM tomcat:9.0.115-jdk8-temurin-noble**



The xnat-setup script creates an XNAT Docker stack and all the necessary software, maintenance scripts and file structures required for an XNAT server. A docker container is similar to a Virtual Machine, therefore it does not affect the host computer and agnostic to the operating system of the host computer. 

XNAT setup contains many scripts and tools to ensure an easily maintainable XNAT server, with many maintenance scripts included and designed for large-scale XNAT servers. Everything is designed for automatic cleaning, backup, updates of software and monitoring of the server. 

An overview of software installed and the file structure can be found [here](XNAT-Installation-Overview)

Full documentation and details about XNAT can be found here: https://www.xnat.org

This originated for the [DASHER](https://github.com/KCL-BMEIS/DASHER) project but has since taken some guidance from the official xnat docker compose project: https://github.com/NrgXnat/xnat-docker-compose. 





## Requirements:

* OS: Linux. Mac is possible with adjustments but not regularly tested. It might be possible to run via WSL on windows, but untested
* Docker: [[Docker Installation Instructions](https://docs.docker.com/engine/install/ubuntu/)

## Definitions:

**XNAT**: an extensible open-source imaging informatics software platform dedicated to imaging-based research. XNAT is a Tomcat web application with a Postgresql database backend. Users interact with XNAT via a web user interface. 

**Docker:** Docker is a technology that enables software and servers to be packaged into lightweight virtual machines - the software, operating system and dependencies are packaged into '*images*' and these images can be run in '*containers*'. 

Some important [developer notes...](developer-notes)


## Installation

For installation of XNAT see [XNAT Installation](XNAT-Installation) 


**Next step:** [XNAT-Setup Overview](XNAT-Installation-Overview)