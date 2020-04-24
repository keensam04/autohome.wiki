# Setup *(One time only)*
- install [supervisor](http://supervisord.org/installing.html)
- configure supervisor to start at boot
```
systemctl enable supervisor
```
- add the below lines to the `supervisord.conf` file; default file location is (`/etc/supervisor/supervisord.conf`):
```
[program:autohome]
command=java -Dspring.datasource.password=${DB_PASSWORD} -Dspring.datasource.username=${DB_USER} -jar /opt/git/repo/autohome/target/autohome.jar
autostart=true
startsecs=10
startretries=5
autorestart=true
stopasgroup=true
killasgroup=true
user=root
redirect_stderr=true
stdout_logfile=/logs/autohome/supervisor.log
stdout_logfile_maxbytes=30MB
stderr_logfile=/logs/autohome/supervisor.log
stderr_logfile_maxbytes=30MB
environment=DB_USER="<user>",DB_PASSWORD="<password>"

[program:autohome_lt]
command=/bin/bash /opt/git/repo/autohome/deploy/localtunnel.sh
autostart=true
startsecs=5
startretries=5
autorestart=true
stopasgroup=true
killasgroup=true                                                         
user=root                               
redirect_stderr=true                     
stdout_logfile=/logs/autohome/supervisor.log                                                      
stdout_logfile_maxbytes=30MB                                                   
stderr_logfile=/logs/autohome/supervisor.log                                                      
stderr_logfile_maxbytes=30MB

[group:autohome]
programs=autohome,autohome_lt
```
- start supervisor service
```
systemctl start supervisor
```
# Deployment Steps
- cd to autohome repo
- checkout master
- pull latest changes from master
- do a clean install
- restart the autohome service
```
sudo cd /opt/git/repo/autohome
sudo git reset --hard
sudo git checkout master
sudo git pull
sudo mvn clean install
sudo supervisorctl restart autohome
```
# Debug deployment
- check deployment logs in the `/logs/autohome/supervisor.log`
```
tail -20f /logs/autohome/supervisor.log
```
- check access via public url by opening the [link](http://autohome.serverless.social/ping)
```
http://autohome.serverless.social/ping
```
- if any changes need to be done in the `/etc/supervisor/supervisord.conf` file, the changes will be affected only after running the below commands:
```
supervisorctl reread
supervisorctl update
```