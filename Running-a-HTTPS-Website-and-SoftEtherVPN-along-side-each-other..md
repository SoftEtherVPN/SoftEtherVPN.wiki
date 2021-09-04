Running Webserver (or other HTTPS application) along with SoftEtherVPN can be difficult. The reason? Well it's because SoftEther and HTTPS both use port 443. Port 443 is only required for the SSTP protocol, however port 443 may be your only option if for example you are trying to connect in a restrictive network. So if you only have one VPS (or one IP address like in a home network) you may need share or "multiplex" port 443 with other services. To multiplex port 443 we will be using SSLH since it's the easiest and quickest to get up and running. 

# Specifications for this guide:
* All services are hosted on the same machine, running Ubuntu 20.04
* SoftEtherVPN is installed with TCP Listener Port 443 disabled (`ListenerDisable 443` in `vpncmd`)
* SSLH is compiled (using below instructions)
* Apache2 is the websever, running on port 4434. 
* UFW is used to control open and closed ports.
* Let's Encrypt for SSL.
* The domain `mydomain.tld` will be used in the examples.

# Apache2 and Let's Encrypt 
## Install
`sudo apt update && sudo apt upgrade` If necessary.
`sudo apt install apache2`
`sudo apt-get install certbot python3-certbot-apache` 

## Configure Your First Subdomain
`sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/www.conf`  
`sudo nano /etc/apache2/sites-available/www.conf` and uncomment `ServerName www.example.com` around line 8. Set `www.example.com` to    `www.yourdomain.tld` (replace yourdomain.tld with your real domain)
`sudo a2ensite www.conf`
`sudo systemctl restart apache2`

## Get your first SSL certificate
 