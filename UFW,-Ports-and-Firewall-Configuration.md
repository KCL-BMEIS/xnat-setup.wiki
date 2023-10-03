The firewall of the server must be set. Linux uses *iptables* to configure the firewall. *UFW* is a tool to make configuring iptables a lot easier, with simple commands. By default, all ports are closed by UFW. 

The relavent ports for XNAT are:

```
http - port 80
https - port 443
ssh - port 22
DICOM protocol - ports 104 / 8104
```


If you are running XNAT inside a Docker container, install ufw on the host computer 

```
ubuntu/debian: sudo apt-get install ufw
redhat/centos: sudo yum install ufw
```

IMPORTANT - if you are connecting to your server by ssh, you MUST allow port 22 (ssh) before enabling UFW. 

```
ufw allow ssh
ufw allow https
ufw allow 8104
ufw allow 104
```

You may wish to limit access by ip address range (recommnded!). Replace the above with, for example:

`sudo ufw allow from 15.15.15.0/24  to any port 22`

replacing the ip address with your ip address or range. The docker service acts partially as a firewall for the container.

The default DICOM transmission port is 104. However this is a privildged port, and as the default XNAT receiver is on port 8104 (non-priveldged) you may have to redirect port 104 to port 8104 - so data sent from PACS on port 104 is received on port 8104.

**XNAT v1.8:** The *docker-compose-stack* contains sections:

```
       ports:
        - "8104:8104"
```

To recive DICOM on port 104, you can change it to:

```
       ports:
        - "104:8104"
```

DICOM images sent via port 104 from PACS will be redirected to port 8104 in the Docker container.

You can add or remap ports to an existing XNAT. When you build XNAT a copy of the docker-compose-stack.yml file is made and renamed *docker-compose.yml*. You can make changes to this new file on an existing XNAT and [restart XNAT as per the *maintenance* page](Maintenance-Docker). 


**XNAT 1.7:** The file *docker_setup.sh* shows the docker commands that are run. You can see the file contains the commands starting:


`docker run ...`


The ports of the host computer are mapped to the ports of the container using, for example, the command:

-p 443:443

Only the ports listed are open. 

Using Docker, the easiest method is to redirect ports by editing the *docker_setup.sh* script by changing:

-p 8104:8104

to 

-p 104:8104

Dicom images sent via port 104 from PACS will be redirected to port 8104 in the Docker container.