## XNAT 1.8:

The xnat.cfg file contains all the parameters to optimise for memory and CPU cores allocated to XNAT and each of it's components. If you are running processes on the server, you must leave sufficient resources for these. To determine your system resources:

```
    lscpu - cpus x Threads per Core = Number of CPU cores
    lsmem - total online memory
```

For Postgresql, you can use this calculator to optimise for your system:

https://pgtune.leopard.in.ua/#/

Select *postgresql V12*, *Linux*, *Web Application* and click ont he *Generate* button. Copy and paste the contents of *postegresl.conf* tab into xnat.cfg, replacing the default values.

You may want to increase Tomcat resource, for example *Xms=1024, Xmx=3072*. You can do this in the *xnat.cfg* files.

Currently, *docker-compose-stack.yml* needs to be manually edited to set the limits for the separate docker-containers. Each container (tomcat server, postgresql database, nginx) has the following entry:

```
          resources:
            limits:
              cpus: '2'
              memory: 4000M
```

There should be sufficient resources allocated to cover the tomcat and Postgresql settings. The default is for 8GB Ram, 6cpu cores. 

## XNAT 1.7:
The XNAT Setup script has been optimised for a server with 8Gb ram and 8cpu cores, very roughly. This is split between all services. You can edit the Postgresql Settings in this file:

`./install_scripts/set_postgres_db.sh`

You can use this calculator to optimise for your systemusing Postgresql 10:

https://pgtune.leopard.in.ua/#/

For Tomcat, you can change the settings in this file:

`./resources/setenv.sh`