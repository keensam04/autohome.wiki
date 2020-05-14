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
- Create mysql database
- Replace the standalone config file with the [modified version](https://github.com/keensam04/autohome/blob/master/auth/keycloak_standalone.xml). Changes included are
  - mysql integration
  - port change of admin panel from default `8080` to `8110`
  - enable remote access to admin panel

Supervisor program is used to manage the server
Following sections needs to be added to the `/etc/supervisor/supervisord.conf` file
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
Supervisor can then be updated to read the new config
```
supervisorctl reread
supervisorctl update
```