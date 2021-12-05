
# **THIS IS HERE FOR LEGACY PURPOSES! PLEASE REFER TO [This Wiki Article](https://github.com/SoftEtherVPN/SoftEtherVPN/wiki/Running-a-HTTPS-Website-and-SoftEtherVPN-along-side-each-other.) FOR RUNNING MULTIPLE SERVICES ON PORT 443.**

If you are running SoftEther and a Webserver (or other SSL service on port 443) on the same machine, I highly recommend following [This Guide](https://github.com/SoftEtherVPN/SoftEtherVPN/wiki/Running-a-HTTPS-Website-and-SoftEtherVPN-along-side-each-other.) instead. It is easier to use and maintain.   

HAProxy is a Free and Open Source reverse proxy program that is used to run multiple services on a single port. This guide will assume you are running the Apache HTTP server on Debian/Ubuntu. Please refer to your Operating System's and Web Server's documentation for specific guides for installation and configuration.

## Installation

`sudo apt install haproxy`

You will need to edit your Apache ports configuration `/etc/apache2/ports.conf` and change the http port and the ssl port(s). You will also need to update your virtual host files (located in `/etc/apache2/sites-available` to reflect that.

## Disadvantages

SoftEther will log only 127.0.0.1 IP address instead the clients IP addresses. Also, you may need to disable the DOS prevention (bool DisableDosProction true), otherwise all the connections possible be banned because they have the one IP.

## Configuration

`sudo nano /etc/haproxy/haproxy.cfg`

```
global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
        stats timeout 30s
        user haproxy
        group haproxy
        daemon

        # Default SSL material locations
        #ca-base /etc/letsencrypt/live/yourdomain.tld/
        #crt-base /etc/letsencrypt/live/yourdomain.tld/

        # See: https://ssl-config.mozilla.org/#server=haproxy&server-version=2.0.3&config=intermediate
       # ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
       # ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
       # ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
#        timeout connect 5000
#        timeout client  50000
#        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http

# Setting timeouts
timeout connect 45s
timeout client 2m
timeout server 2m
retries 5

timeout http-request 2m # Slowloris protection
timeout tarpit 2m # tarpit hold time
timeout queue 2m
backlog 10000

frontend ft_http
bind :80
mode http
option httpclose
default_backend bk_http
acl to_http hdr(host) -i yourdomain.tld
#acl to_http hdr(host) -i subdomain4.yourdomain.tld //redundant configuration with apache's virtual hosts
#acl trans hdr(host) -i subdomain3.yourdomain.tld //redundant configuration with apache's virtual hosts/proxy pass
use_backend bk_http if to_http

frontend ft_https
bind :443
mode tcp
tcp-request inspect-delay 1s
tcp-request content accept if HTTP
acl to_https req_ssl_sni -i yourdomain.tld
#acl to_https req_ssl_sni -i subdomain1.yourdomain.tld
acl to_softether req_ssl_sni -i vpn.yourdomain.tld
#acl to_softether req_ssl_sni -i yourdomain.tld/tcp
#acl to_softether req_ssl_sni -i 5x.x.x.x7

use_backend bk_softether if to_softether
#use_backend bk_openvpn if to_openvpn
use_backend bk_https if to_https
default_backend bk_softether

backend bk_softether
mode tcp
server softether 127.0.0.1:5555

backend bk_http
mode http
server apache 127.0.0.1:81 send-proxy-v2

backend bk_https
mode tcp
server apache 127.0.0.1:7443 send-proxy-v2
```  