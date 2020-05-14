We use [nginx](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/?_ga=2.41083242.970505180.1589437964-1494879771.1589280495) for reverse proxy

# Setup instructions [here](https://www.keycdn.com/support/nginx-reverse-proxy)
- Install nginx
```
apt-get install nginx
```
- disable the default virtual host
```
unlink /etc/nginx/sites-enabled/default
```
- create file `/etc/nginx/sites-available/reverse-proxy.conf` that contains the reverse proxy information; see [content to put in file](https://github.com/keensam04/autohome/wiki/Reverse-proxy#content-of-the-etcnginxsites-availablereverse-proxyconf-file)
```
touch `/etc/nginx/sites-available/reverse-proxy.conf`
```
- activate the `.conf` file by linking to `/sites-enabled/`
```
ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/reverse-proxy.conf
```
- run an Nginx configuration test and restart Nginx.
```
service nginx configtest
service nginx restart
```
# Content of the `/etc/nginx/sites-available/reverse-proxy.conf` file
```
server {
    listen 80;
    location /autohome/ {
        proxy_pass http://127.0.0.1:8111/;
    }
    location /auth {
        proxy_pass http://127.0.0.1:8110;
        proxy_set_header Host               $host;
        proxy_set_header X-Real-IP          $remote_addr;        
        proxy_set_header X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto  $scheme;
    }
}
```
# Reload nginx when conf is changes
```
nginx -s reload
```