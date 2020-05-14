Authentication and authorization is done through [keycloak](https://www.keycloak.org/)

### Setup
- Download the zip file from [here](https://www.keycloak.org//archive/downloads-10.0.0.html)
- Extract the zip file to `/opt` folder
```
cd /opt
sudo unzip ~/Downloads/keycloak-10.0.0.zip 
```
- Create admin credentials
```
/opt/keycloak-10.0.0/bin/add-user-keycloak.sh -r master -u <username> -p <password>
```
- Create mysql database with utf8 character set
```
mysql -h <host> -u <user> -p
CREATE DATABASE `keycloak` /*!40100 DEFAULT CHARACTER SET utf8 */;
```
- Replace the standalone config file with the [modified version](https://github.com/keensam04/autohome/blob/master/auth/keycloak_standalone.xml). Changes included are
  - mysql integration
  - port change of admin panel from default `8080` to `8110`
  - enable remote access to admin panel
- Start the keycloak server manually for first time to set up db tables
```
/opt/keycloak-10.0.0/bin/standalone.sh
```
- Setup supervisor to manage keycloak by adding the foolowing section to `/etc/supervisor/supervisord.conf` file
```
[program:keycloak]
command=/bin/bash /opt/keycloak-10.0.0/bin/standalone.sh
autostart=true
startsecs=30
startretries=3
autorestart=true
stopasgroup=true
killasgroup=true
user=root
redirect_stderr=true
stdout_logfile=/logs/keycloak/supervisor.log
stdout_logfile_maxbytes=30MB
stderr_logfile=/logs/keycloak/supervisor.log
stderr_logfile_maxbytes=30MB
```
- Update supervisor to read the new config
```
supervisorctl reread
supervisorctl update
```