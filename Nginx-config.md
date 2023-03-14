```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name takserver.example.com;

    root /var/www/html;

    location / {
        try_files $uri @redirect;
    }

    location @redirect {
        return 301 https://$host$request_uri;
    }
}

server {
    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    include snippets/certbot.conf;

    root /var/www/html;

    server_name takserver.example.com;

    location / {
        try_files $uri =404;
    }
}

server {
    listen 8443 ssl http2;
    server_name takserver.example.com;

    include snippets/certbot.conf;

    location /Marti/ {
        access_log /var/log/nginx/atak.log;
        proxy_pass http://127.0.0.1:8889;
    }
}

server {
    listen 8444 ssl http2;
    server_name takserver.example.com;

    include snippets/certbot.conf;

    auth_basic "Restricted";
    auth_basic_user_file  /etc/nginx/htpasswd;

    location / {
        access_log /var/log/nginx/atak-adm.log;
        proxy_pass http://127.0.0.1:8080;
    }
}

server {
    listen 8446 ssl http2;
    server_name takserver.example.com;

    include snippets/certbot.conf;

    location / {
        access_log /var/log/nginx/atak-cert.log;
        proxy_pass http://127.0.0.1:8447;
    }
}
```