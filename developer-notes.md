* [XNAT Overview](XNAT-Installation-Overview)
* [Configuring XNAT - xnat.cfg file](XNAT-Configuration-file-xnat.cfg)
* [How to optimise XNAT](Optimise)
* [Docker - Maintenance](Maintenace-Docker)
* [Docker - Migrating an XNAT server](Migrating-a-Docker-XNAT)



## v1.8:

Docker stack was chosen rather than docker-compose. As XNAT uses docker containers running in swarm mode (recommended), then the XNAT, if on the same host, also should run as a service in swarm mode to prevent any memory issues. In addition *docker secrets* are used to store passwords - this is not compatible with docker-compose.




 



