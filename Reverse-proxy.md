# Route traffic to the microservices
I use [Nginx](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/).\
You may also want to use an administration portal like [Webmin](https://webmin.com/).\
And to put the portal [behind](https://webmin.com/faq/#can-i-run-webmin-or-usermin-behind-reverse-proxy) the proxy.\
\
An example of Nginx config:
```
http {
        server {
                listen 80 default_server;
                listen [::]:80 default_server;

                server_name _;

                return 301 https://$host$request_uri;
        }

        server {
                listen [::]:443 ssl ipv6only=on; # managed by Certbot
                listen 443 ssl; # managed by Certbot
                ssl_certificate <route to certificate>; # managed by Certbot
                ssl_certificate_key <route to private key>; # managed by Certbot
                include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
                ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

                proxy_headers_hash_max_size 2048;
                proxy_headers_hash_bucket_size 256;

                location / {
                        proxy_pass http://10.110.37.83:30002/;
                }

                location /login {
                        proxy_pass http://10.105.27.246:30001/login;
                }

                location /profile {
                        proxy_pass http://10.107.107.97:30003/profile;
                }

                location /user {
                        proxy_pass http://10.107.107.97:30003/user;
                }

                location /inventory {
                        proxy_pass http://10.103.64.87:30004/inventory;
                }

                location /invtemplate {
                        proxy_pass http://10.97.121.49:30005/invtemplate;
                }

                location /webmin/ {
                        proxy_pass https://localhost:10000/;
                        proxy_http_version 1.1;
                        proxy_set_header Upgrade $http_upgrade;
                        proxy_set_header Connection Upgrade;
                        proxy_set_header Host $host;

                        # Disable buffering to make progressive
                        # output work as expected
                        proxy_buffering off;
                        proxy_request_buffering off;

                        # Enable large file uploads
                        client_max_body_size 64g;
                }
        }

        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # Logging Settings
        ##

        access_log /var/log/nginx/access.log;
}
```