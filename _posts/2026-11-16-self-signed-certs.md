---
title: "How to issue self-signed certificates for nginx for the default server"
date: 2026-11-16
description: "A guide on replacing nginx's default server block page and configuring self-signed SSL/TLS certificates for the default server block."
categories: [hosting, server, nginx, security]
tags: [hosting, server, nginx, security, infrastructure]
image:
  path: /assets/img/2026-11-16-self-signed-certs/header.jpg
  width: 1200
  height: 630
  alt: "A blurred closeup photo of fast ethernet ports on a Cisco 1811 router"
---

![A blurred closeup photo of fast ethernet ports on a Cisco 1811 router](/assets/img/2026-11-16-self-signed-certs/header.jpg "header")

I run several containers and virtual machines around the world that host different websites.
Most of these nodes have public IPv4 and IPv6 addresses and use nginx to serve content.

Instead of leaving the generic default landing page provided by distribution maintainers, I prefer to name each node and replace the default page with my own template to give it a cleaner look.
I also configure HTTPS for all of these nodes to prevent man-in-the-middle attacks.

For example, the blog you are reading right now uses GeoDNS to route traffic across some of these servers.
You can see more information about these nodes [here](https://savalione.com/server/).

## Setting everything up
Choose a directory in which `index.html` will be stored for the default server.
By default, it's `/var/www/html`.
I don't like the default landing page provided by Debian, so I delete it:
```sh
rm /var/www/html/index.nginx-debian.html
```

Create `index.html`:
```sh
touch /var/www/html/index.html
```

I've created the following template, but you may design your page in any way you want:
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Welcome to example.com!</title>
        <style>
            body {
                width: 35em;
                margin: 0 auto;
                font-family: Tahoma, Verdana, Arial, sans-serif;
            }
        </style>
    </head>
    <body>
        <h1>Welcome to example.com!</h1>
        <p>This is example.com server. Check example.com for more information.</p>
    </body>
</html>
```

For my servers, it usually looks like this:
![Editing the default server index.html](/assets/img/2026-11-16-self-signed-certs/02-index.png "Editing the default server index.html")

Create a directory for certificates:
```sh
mkdir -p /etc/nginx/ssl/default
```

Issue self-signed certificates:
```sh
openssl req -x509 -nodes -days 1825 -newkey rsa:2048 -keyout /etc/nginx/ssl/default/default.key -out /etc/nginx/ssl/default/default.crt
```
Here, `1825` specifies the number of days the certificate will be valid.

You will be prompted with the following questions:
```
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:
Email Address []:
```

You may enter any information you see fit:
![Issuing a self-signed certificate](/assets/img/2026-11-16-self-signed-certs/03-openssl.png "Issuing a self-signed certificate")

To configure the certificates for the default server, include the following lines in the server block:
```nginx
listen 443 ssl default_server;
listen [::]:443 ssl default_server;
ssl_certificate /etc/nginx/ssl/default/default.crt;
ssl_certificate_key /etc/nginx/ssl/default/default.key;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers HIGH:!aNULL:!MD5;
```

Usually, I completely wipe the default configuration:
```sh
rm /etc/nginx/sites-available/default
touch /etc/nginx/sites-available/default
```
And add the following:
```nginx
# default server
server {
    listen 80 default_server;
    listen 443 ssl default_server;
    listen [::]:80 default_server;
    listen [::]:443 ssl default_server;

    server_name _;

    ssl_certificate /etc/nginx/ssl/default/default.crt;
    ssl_certificate_key /etc/nginx/ssl/default/default.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Alternatively, you may want to redirect HTTP to HTTPS.
In this case, your configuration may look like this:
```nginx
# default server
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    server_name _;

    ssl_certificate /etc/nginx/ssl/default/default.crt;
    ssl_certificate_key /etc/nginx/ssl/default/default.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    return 301 https://$host$request_uri;
}
```

Test that the nginx configuration is correct:
```sh
nginx -t
```

If everything is fine, restart nginx:
```
systemctl restart nginx.service
```

## Showcase
If you used the provided html template, this is what the HTTP server will look like:
![HTTP default server look](/assets/img/2026-11-16-self-signed-certs/04-http.png "HTTP default server look")

This is what the HTTPS server will look like:
![HTTPS default server look](/assets/img/2026-11-16-self-signed-certs/05-https-not-safe.png "HTTPS default server look")

Here is the certificate information displayed in the browser:
![Google Chrome - information about self-signed certificates](/assets/img/2026-11-16-self-signed-certs/06-cert.png "Google Chrome - information about self-signed certificates")
![Google Chrome - information about self-signed certificates](/assets/img/2026-11-16-self-signed-certs/07-cert-details.png "Google Chrome - information about self-signed certificates")
