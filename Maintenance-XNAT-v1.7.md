

## Saving and Restarting Server:

To save: 

`sudo bash /server/docker/docker-stop.sh`

To restart:

`sudo bash /server/docker_setup.sh ubuntu 0 restart`

## Installing Plugins on an Existing XNAT

Place the new plugins in your [path-to]/xnat-setup/plugins folder of your install directory and run:

`[path-to]/xnat-setup/docker/restart_tomcat.sh`

New plugins will be copied to the Docker container when tomcat is restarted.

## Creating and Installing SSL certificates

You should be given 4 files:
* Private.key
* ca_bundle (intermediate)
* root.crt 
* signed cert (certificate.crt)

If you are given other formats (*pfx*  for example), you will need to convert these: 

[https://knowledge.digicert.com/solution/SO26449.html](https://knowledge.digicert.com/solution/SO26449.html)

You may need to concatenate some files:
```
cat certificate.crt ca_bundle.crt > bundle.pem
cat root.crt ca_bundle.crt > trust.pem
```

These correlate to the files in the xnat.cfg file:
```
ssl_bundle = bundle.pem
ssl_key = Private.key
ssl_trust = trust.pem
```
You may also need a dhparam files. These are generated ont he server itself by running:

`openssl dhparam -out dhparam.pem 4096`



This must be placed in the *certs* directory. 

If you are updating certifiicates within a runing XNAT docker container, then run:

```
docker exec -it docker-xnat /bin/bash cp /opt/install/certs/trust.pem /etc/ssl/
docker exec -it docker-xnat /bin/bash cp /opt/install/certs/bundle.pem /etc/ssl/
docker exec -it docker-xnat /bin/bash cp /opt/install/certs/Private.key /etc/ssl/
docker exec -it docker-xnat /bin/bash service nginx restart
```