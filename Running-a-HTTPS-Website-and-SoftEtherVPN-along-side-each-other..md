Running Webserver (or other HTTPS application) along with SoftEtherVPN can be difficult. The reason? Well it's because SoftEther and HTTPS both use port 443. Port 443 is only required for the SSTP protocol, however port 443 may be your only option if for example you are trying to connect in a restrictive network. So if you only have one VPS (or one IP address like in a home network) you may need share or "multiplex" port 443 with other services. To multiplex port 443 we will be using SSLH since it's the easiest and quickest to get up and running. 

# Specifications for this guide:
* All services are hosted on the same machine, running Ubuntu 20.04
* SoftEtherVPN is installed with TCP Listener Port 443 disabled (`ListenerDisable 443` in `vpncmd`)
* SSLH is compiled (using below instructions)
* Apache2 is the websever, running on port 4434. 
* UFW is used to control open and closed ports.
* Let's Encrypt for SSL.
* The domain `mydomain.tld` will be used in the examples. YOU NEED A DOMAIN NAME!

# Apache2 and Let's Encrypt 
## Install
* `sudo apt update && sudo apt upgrade` If necessary.
* `sudo systemctl stop softether-vpnserver` OR `vpnserver stop` based on your configuration (just make sure SE is stopped)
* `sudo apt install apache2`
* `sudo apt-get install certbot python3-certbot-apache` 

## Configure Your First Subdomain
* `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/www.conf`  
* `sudo nano /etc/apache2/sites-available/www.conf` and uncomment `ServerName www.example.com` around line 8. Set `www.example.com` to `www.yourdomain.tld` (replace yourdomain.tld with your real domain)
* `sudo a2ensite www.conf`
* `sudo systemctl restart apache2`

## Get your first SSL certificate
* `sudo certbot --apache` 
* Follow the instructions, Select the number with `www.yourdomain.tld`. It is most likely `1`.
Once that is complete We can now change the ports.
* `sudo nano /etc/apache2/ports.conf` Change all instances of port `443` to something else such as `4434`.
* `nano /etc/apache2/sites-available/www-le-ssl.conf` and change the `:443` to `:4434` or whatever you changed 443 in the ports file to.

## Second and Later Sites.
**WHEN YOU NEED TO CREATE A SECOND SITE OR SSL CERTIFCATE, REFER TO THIS-** (Chnage sitex to your new subdomain of choice)
* `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/sitex.conf`  
* `sudo nano /etc/apache2/sites-available/sitex.conf` and uncomment `ServerName www.example.com` around line 8. Set `www.example.com` to `sitex.yourdomain.tld` (replace yourdomain.tld with your real domain)
* `sudo a2ensite sitex.conf`
* `sudo systemctl restart apache2`

## Get your second or newer SSL Certificate 
* `sudo certbot certonly --apache` **This will ONLY generate certifcates. Not configure Apache!**
Follow the instructions, Select the number with `sitex.yourdomain.tld`. Look for which number corresponds with it.
Once that is complete, we can create the apache file.
* `sudo cp /etc/apache2/sites-available/www-le-ssl.conf /etc/apache2/sites-available/sitex-le-ssl.conf`
* `sudo nano /etc/apache2/sites-available/sitex-le-ssl.conf`around line 8. Set `www.yourdomain.tld` to `sitex.yourdomain.tld` (replace yourdomain.tld with your real domain). 
* At the bottom where you see `/etc/letsencrypt/live/www.yourdomain.tld/X.pem` change the `www` to `sitex` for both the `fullchain.pem` and `privkey.pem` lines. 

# SoftEther configuration
## Disable Port 443
Start SoftEther with `systemctl start softether-vpnserver` or `vpnserver start` based on your configuration.
Just run `ListenerDisable 443` in `vpncmd` as the Administrator and you should be fine.

## Get an SSL certificate.
* `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/vpn.conf`  
* `sudo nano /etc/apache2/sites-available/vpn.conf` and uncomment `ServerName www.example.com` around line 8. Set `www.example.com` to `vpn.yourdomain.tld` (replace yourdomain.tld with your real domain)
* `sudo a2ensite vpn.conf`
* `sudo systemctl restart apache2` 
* `sudo certbot certonly --apache`
* Once that is done, you can disable the Apache site using 
* `sudo a2dissite vpn.conf`
* `sudo systemctl restart apache2`
* Run *sudo vpncmd* on the server (be sure to use `vpncmd` as root).
* `ServerCertSet /LOADCERT:/etc/letsencrypt/live/vpn.yourdomain.tld/fullchain.pem /LOADKEY:/etc/letsencrypt/live/vpn.yourdomain.tld/privkey.pem` Replace `yourdomain.tld` with your domain.  
