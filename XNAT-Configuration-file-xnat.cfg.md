## XNAT 1.8

The xnat.cfg file is in 4 separate sections. XNAT, NGINX, TOMCAT and POSTGRESQL. 


**Optimise:**

The xnat.cfg file contains all the parameters to optimise for memory and CPU cores allocated to XNAT and each of it's components. If you are running processes on the server, you must leave sufficient resources for these. To determine your system resources:

```
    lscpu - cpus x Threads per Core = Number of CPU cores
    lsmem - total online memory
```

For Postgresql, you can use this calculator to optimise for your system:

https://pgtune.leopard.in.ua/#/

Select *postgresql V12*, *Linux*, *Web Application* and click on the *Generate* button. Select at least 100 *max connections*. Copy and paste the contents of *postgresql.conf* tab into xnat.cfg, replacing the default values.

You may want to increase Tomcat resource, for example *Xms=1024, Xmx=4096*. You can do this in the *xnat.cfg* files.

Currently, *docker-compose-stack.yml* needs to be manually edited to set the limits for the separate docker-containers. Each container (tomcat server, postgresql database, nginx) has the following entry:

```
          resources:
            limits:
              cpus: '2'
              memory: 4000M
```

There should be sufficient resources allocated to cover the tomcat and Postgresql settings. The default is for 8GB Ram, 6cpu cores. 

When you build XNAT a copy of the docker-compsoe-stack.yml is made and renamed *docker-compose.yml*. You can make changes to this new file on an existing XNAT and [restart XNAT as per the *maintenance* page](Maintenance-Docker).

**Large Batch Processing:**

If you are running large batch processing, you will need to ensure the postgresql *max*connections* setting is sufficiently high for the maximum number number of parallel processes (>100?). XNAT will run in *swarm* mode, as is the XNAT docker container service. This means that any *memory-resource* limits set in the XNAT containers will work along with XNAT. 

In addition, each container generates a new unique connection. If running many hundreds of containers per hour, you will need to adjust the *Maximum Concurrent Sessions* allowed in the XNAT Administer Menu (Site Administration/Security).

If docker containers are running on the same server, you will have to ensure to constrain the resources used by the containers. The batch launcher will attempt to launch all the containers at once unless you put in place a constraint - for example, ensure that *command.json* contains:

"reserve-memory": "XXXX",

Where XXXX is the memory in MB required to launch the container - if there is insufficient free memory, the Batch launcher will wait.


## XNAT.cfg file:




*site_name =*  Name of the XNAT Instance. No spaces, no underscores or other special characters.

*xnat_host =* URL or IP Address of XNAT instance. 

*xnat_admin_user* = The XNAT Administrator user that will be created during installation. 

*xnat_admin_email* = XNAT Administrator Email configuration

*xnat_smtp_server* = Required for XNAT to send emails (default localhost)

*psql_pwd =* The password for the postgresql database. This needs to be complex.

**SSL CONFIG:**

*ssl* = Whether SSL certificates will be used.

*ssl_crt_file* = Name of the crt file - no paths, just filename

*ssl_key_file* = Name of the key file - no paths, just filename

*ssl_trust_file* = Name of the key file - no paths, just filename

*ssl_dhparam_file* = dhparam.pem - - this is generated on the server. To generate run *openssl dhparam -out dhparam.pem 4096*

**RESOURCE SETTINGS:**

These settings are not currently used.

*memory* = 

*cpu_cores* =

**TOMCAT:**

JVM Heap settings:

*Xms*  = Initial heap size.

*Xmx* = Max heap size. For deployment minimum recommended 4096m (4GB)


**POSTGRESQL:**
These change the postgresql settings. The website https://pgtune.leopard.in.ua/#/ is useful in determining the optimum settings for your system


**XNAT VERSION:**

*xnat_version*=1.8.5.1

**XNAT PLUGINS:**

Install plugins - set as true/false

*ohif_viewer*=true

*container_service*=true

*batch_launch*=true

*xsync* =true

*ldap*=true

*dqr*=true

**plugin_versions:**

Which versions of the XNAT plugins to install. See the [XNAT Website](https://www.xnat.org/download/) for the lastest versions. You can copy directly the settings generated.

*ohif_viewer_version*=3.3.0

*container_service_version*=3.2.1

*batch_launch_version*=0.6.0

*xsync_version*=1.4.0.1

*ldap_version*=1.1.0

*dqr_version*=1.0.2


## XNAT 1.7

**[xnat]**

*xnat_name =*  Name of the XNAT Instance. No spaces, no underscores or other special characters.

*xnat_host =* URL or IP Address of XNAT instance. 

*xnat_admin_email* = XNAT Administrator Email configuration

*xnat_smtp_server* = (default localhost)

*xnat_storage* = Where the XNAT archive and cache folders are located. Default: /data/xnat/. 

**If running inside a docker container, this is the location within the container, not the host server. Leave it as the default! If you wish to change the location of the shared storage on the host, edit the file *docker_setup.sh* and specify the shared storage location variable at the top of the file. (default: /xnat-setup-shared-volume)**

*tomcat_user =* Tomcat user who runs the xnat instance. Leave as default *xnat*.

*tomcat_pwd =* Password for Tomcat User

*psql_user* = Postgresql Configuration - username and password. Leave as default *xnat*.

*psql_pwd =* 

**[nginx]**

*ssl_state* = [on/off] - if SSL is on, the crt, key, trust files are required, and names given below. The trust certificate is optional. (examples given). You may have to [concatenate or convert some files](Maintenance-Docker) you are given to generate the files below.

*ssl_crt*
 = nginx-selfsigned.crt

*ssl_key* = nginx-selfsigned.key

*ssl_trust* = nginx-selfsigned.crt

*ssl_dhparem* = dhparam.pem - this is generated on the server. To generate run *openssl dhparam -out dhparam.pem 4096*