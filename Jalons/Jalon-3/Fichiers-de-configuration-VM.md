# http.conf :

```
server {
    listen       80;
    listen [::]:80;
    server_name  localhost;
    return 308 https://$host$request_uri;
}
```

# https.conf :

```
server {
    listen       443 ssl;
    listen       [::]:443 ssl;
    server_name  localhost;

    ssl_certificate     /etc/ssl/certs/server.cert;
    ssl_certificate_key /etc/ssl/private/server.key;

    #######################################################
    ### From Mozilla Modern SSL configuration for nginx ###
    ###       (https://ssl-config.mozilla.org/)         ###
    #######################################################

    ssl_session_timeout  10m;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;

    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers off;

    # HSTS (ngx_http_headers_module is required) (63072000 seconds)
    add_header Strict-Transport-Security "max-age=63072000" always;

    ########################################
    ### From default (HTTP) nginx config ###
    ########################################

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/default;
        index  index.html index.htm;
    }

    location /images/ {
	alias /usr/share/nginx/images/;
    }

    location /manager/ {
        proxy_pass http://localhost:8080/manager/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        client_max_body_size 10m;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect http://localhost:8080/ /api/;        
        proxy_cookie_path / /api/;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/default;
    }

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    location ~ /\.ht {
        deny  all;
    }
}
```