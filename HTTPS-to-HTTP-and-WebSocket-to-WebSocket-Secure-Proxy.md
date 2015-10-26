* nginx version > 1.5 required
* create self signed certificates
* the following config redirects Port 443 HTTPS traffic to Port 3000 HTTP
* Port 10061 WSS traffic to WS 192.168.178.250:10060
* enable the ssl site with `ln -s /etc/nginx/sites-available/ssl /etc/nginx/sites-enabled/ssl`
* reload nginx: `sudo service nginx force-reload`

`/etc/nginx/sites-available/ssl`
```
# WebSocketSecure SSL Endpoint
#
# The proxy is also an SSL endpoint for WSS and HTTPS connections.
# So the clients can use wss:// connections 
# (e.g. from pages served via HTTPS) which work better with broken 
# proxy servers, etc.

server {
    listen 443;

    # host name to respond to
    # server_name ws.example.com;

    # your SSL configuration
    ssl on;
    ssl_certificate /etc/ssl/certs/apache.crt;
    ssl_certificate_key /etc/ssl/private/apache.key;

    location / {
        # switch off logging
        access_log off;

        # redirect all HTTP traffic to localhost:3000
        proxy_pass http://localhost:3000;


    }
}

server {
    listen 10061;
    
    ssl on;
    ssl_certificate /etc/ssl/certs/apache.crt;
    ssl_certificate_key /etc/ssl/private/apache.key;
    location /{
        # WebSocket support (nginx 1.4)
        
        proxy_pass http://192.168.178.250:10060;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_read_timeout 86400;
    }
}
```