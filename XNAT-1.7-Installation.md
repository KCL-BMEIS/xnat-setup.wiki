* [XNAT Installation](XNAT-Installation-Overview)
* [UFW, Ports and Firewall Configuration](UFW,-Ports-and-Firewall-Configuration)
* [Configuring XNAT - xnat.cfg file](XNAT-Configuration-file-xnat.cfg)
* [How to optimise XNAT](Optimise)
* [Post-Install Steps](Configure-XNAT-Post-Install)
* [Docker - Maintenance](Maintenace-Docker)
* [Docker - Migrating an XNAT server](Migrating-a-Docker-XNAT)
* [Developer Notes](developer-notes)
* [Troubleshooting](Troubleshooting)



**XNAT 1.7: 15th May 2020:**

Postgresql 10

Tomcat 7.0.91

Openjdk v8.191

Built assuming 8GB/8cpu server. [Change settings](Optimise) if different. 

## Overview:

The xnat-setup scripts installs all the necessary software and file structures required for an XNAT server. It can install it on either directly on a computer/server or within a Docker container. A docker container is similar to a Virtual Machine, therefore it does not affect the host computer and agnostic to the operating system of the host computer. 

An overview of software installed and the file structure can be found [here](XNAT-Installation-Overview)


## Requirements:

* OS: Linux - recommend Ubuntu 18.04. Mac is possible using Docker. 
* Docker CE (optional) - [Docker Installation Instructions](https://docs.docker.com/install/)
* Static IP address. 

## Definitions:

**XNAT**: an extensible open-source imaging informatics software platform dedicated to imaging-based research. XNAT is a Tomcat web application with a Postgresql database backend. Users interact with XNAT via a web user interface. 

**Docker:** Docker is a technology that enables software and servers to be packaged into lightweight virtual machines - the software, operating system and dependencies are packaged into '*images*' and these images can be run in '*containers*'. 

## Important notes - Firewall Configuration:

The script installs the firewall configuration tool UFW, however it is disabled by default. If running XNAT within a Docker container, follow the [guide](UFW,-Ports-and-Firewall-Configuration) to install UFW on the host server and configure the firewall. If installing XNAT directly on the server, configure the firewall following the [guide](UFW,-Ports-and-Firewall-Configuration).

More on firewalls, firewall configuration and mapping ports on Docker can be found [here](UFW,-Ports-and-Firewall-Configuration)

Some important [developer notes...](developer-notes)

## Installation:
* Get xnat-setup:
          
         git clone -t XNATv1.7.6 git@gitlab.com:KCL-BMEIS/Data-Analytics/xnat-setup.git

         cd xnat-setup

In the xnat-setup folder are a series of scripts and folders, including the *plugins* folder and *cert* folder.

* (optional) Copy any XNAT plugins from the directory */optional_plugins* (or from another source, ensuring the plugin is compatible with the version of XNAT) to the  */plugins* directory. More plugins can be found from the [xnat website](https://download.xnat.org/) and the [xnat marketplace](https://marketplace.xnat.org/)
 
* (optional) Copy ssl certificates to *cert* directory (if you are using SSL). You may need to concatenate some files, see the [Maintenance Page](Maintenace-Docker) on how to prepare certificates for Nginx.

* (optional) [Optimise](Optimise) - Postgresql and Tomcat can be optimised for better performance. The default assumes 8GB of RAM and 8 cpu cores.

* Fill in xnat.cfg- see [Guide](XNAT-Configuration-file-xnat.cfg)

## To install v1.8:

Follow [these instructions.](XNAT-1.8-Installation) 

## To Install on the server directly:

Run the command: 

            sudo python3 setup_xnat.py -i all

This installs a standard XNAT, with the user: *admin*, password: *admin*. See the [XNAT documentation](https://wiki.xnat.org/documentation) for more information.


## Install in a Docker container:

To create a full XNAT installation running in a Docker container, you must choose the operating system of the container. You can choose Ubuntu with No SSL, Ubuntu with SSL certificate and CentOS6 and Centos7 (*centos*). This is created with the intention of being able to test XNAT on many platforms, however it can be used to create a server.

Run the command, choosing the options (OS, whether remapped ports) in []: 

             sudo ./docker_setup.sh [ubuntu/ubuntuSSL/centos]   [remap]

For example, to create an XNAT server without SSL certificates in a Ubuntu docker container:

             sudo ./docker_setup.sh ubuntu


You may have a server or other software that is already utilizing Port 8080 and 443. Therefore you can us the optional parameter *remap* will remap port 8080 (or 443 if using SSL) to different ports - 
    
* ubuntu to 8083 - http://[xnat_host]:8083
 
* ubuntuSSL to 445 - https://[xnat_host]:445

For example, to create an XNAT server in a Ubuntu docker container with remapped ports::

             sudo ./docker_setup.sh ubuntu remap

If choosing ubuntuSSL, ensure that you have certificates and filles int he *xnat.cfg* configuration file [correctly](XNAT-Configuration-file-xnat.cfg). 

The DICOM Port 8104 is open and directly mapped, allowing the XNAT server to receive images via DICOM Push. In addition port 8105 is open to allow for an additional DICOM receiver.For more on ports, redirecting ports, and firewalls read [this](UFW,-Ports-and-Firewall-Configuration)

The script creates a directory:

             /xnat-setup-shared-volume

This is mapped to the */data* folder within the container. This contains the XNAT home directory and archive. The xnat-setup directory is also mounted in the container to */opt/install*.


During the installation process, all the log contents are printed. You will know it is complete when you see:

```
Database initialization complete.
===========================
Oct 10, 2019 11:35:08 AM org.apache.catalina.startup.HostConfig deployWAR
INFO: Deployment of web application archive /opt/apache-tomcat-7.0.91/webapps/ROOT.war has finished in 45,928 ms
Oct 10, 2019 11:35:08 AM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["http-bio-8080"]
Oct 10, 2019 11:35:08 AM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["ajp-bio-8009"]
Oct 10, 2019 11:35:08 AM org.apache.catalina.startup.Catalina start
INFO: Server startup in 45989 ms
```

The times and dates will differ. This is from the contents of the Tomcat server log file (*/opt/tomcat7/logs/catalina.out*). It will not stop as long as the server is running. This is only for information. You can stop viewing this (*Ctrl+c*) and the server will continue to run.  

You may wish to backup your image and save on a regular interval. After setting up your XNAT (creating users, installing pipelines etc), run:

```
cd docker
sudo ./docker-stop.sh
```

Then:

```
cd ..
sudo ./docker_setup.sh ubuntu 0 restart

or

cd ..
sudo ./docker_setup.sh ubuntuSSL 0 restart
```

This will create a docker image *docker-xnat-saved* and restart the container using this image. 

When XNAT is running, perform [post-install steps](Configure-XNAT-Post-Install).


**Installing on a Mac:**

The *docker_setup* script works, however you must remove any instances of "*-v /xnat-setup-shared-volume:/data*" from the script beforehand.  This is because of some MacOS folder permissions error, preventing the folder being mounted (shared between the Host computer and the Docker container).

You could try changing all instances of *'/xnat-setup-shared-volume'* to *'~/xnat-setup-shared-volume'*. This will mount */data* in a subdirectory of your home drive. This has not been tested.



**Adding Postgresql Access:**

The Postgresql Port 5432 is closed by default. The *docker_setup* can be edited. In the *'docker run...'* commands, adding:

           -p 5432:5432

will give direct access to the Postgresql database on Port 5432. You may already have Postgresql running on the host computer and this will create a conflict. Therefore you may want o *remap* the ports, for example port 5432 within the container will map to port 5000 on the host computer in this example:

           -p 5000:5432



## Accessing the container:

    sudo docker exec -it docker-xnat /bin/bash

or

    sudo ./docker/docker-bash.sh


## Installing extras:

The following will install DicomBrowser in the container (under /opt/DicomBrowser). It also install a cron jobs, for example clean_logs.sh and pg_backup.sh

    sudo docker exec -it docker-xnat /bin/bash /opt/install/addons/install_addons.sh


## Saving and Restarting Docker containers

To save the docker-xnat container:
    
            cd docker
            sudo ./docker-stop.sh

To restore, run the original command but with *restart* as the 3rd argument, for example:


            sudo ./docker_setup.sh ubuntu remap restart

it must be the third argument, therefore if not remapping ports put a dummy argument:

             sudo ./docker_setup.sh ubuntu 0 restart
            






* [XNAT Overview](XNAT-Installation-Overview)
* [Configuring XNAT - xnat.cfg file](XNAT-Configuration-file-xnat.cfg)
* [How to optimise XNAT](Optimise)
* [Post-Install Steps](Configure-XNAT-Post-Install)
* [Docker - Maintenance](Maintenace-Docker)
* [Docker - Migrating an XNAT server](Migrating-a-Docker-XNAT)
* [Developer Notes](developer-notes)