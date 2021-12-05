# The Problem

There will be many cases where you cannot (or not want to) port forward your VPN server hosted behind a Firewall/NAT/CGNAT. SoftEtherVPN Project already has a solution for this problem called VPNAzure and DynamicDNS which routes your VPN connections over the internet to the service. The main issues with the current VPNAzure + DynamicDNS services is that 

1.) It's proprietary and cannot be self-hosted, 

2.) It's using the outdated and highly insecure TLS 1.0, 

3.) The speeds are at best around 2-4 Mbps which makes using VPNAzure in a business or multi-user setting difficult/impossible

4.) VPN Azure is located in the University of Tsukuba in the Ibaraki prefecture of Japan meaning for people in Europe/Africa/America will experience very high latency.

5.) VPNAzure servers have been unreliable as of late and are prone to blocking, throttling, hacking, and eventually will be shut down at some point.       

# The Solution

The solution is to create your own VPNAzure + DynamicDNS like service that can be hosted on any VPS service just as long as you have a dedicated IPv4 and a Domain Name. The major downside of doing this is that it's going to cost you money for the hosting, however there are many free trial and low-cost VPS services out there and you may be able to pay less than $5/mo in most cases. The most important part in selecting your VPS is to select a location that is closest to your VPN server.

# The Guide
## Terminology
**Server/VPN server-** The "VPNAzure" server you will be hosting.

**Vclients-** Your VPN Server hosted behind the firewall (such as your home server)

**Client(s)/Device(s)-** Client devices that will connect to the vclient through the server

## Initial Server Setup

The first thing you need to do is buy a VPS from a reliable provider that will give you a dedicated IPv4 address. Some of the best services to choose from being OVHCloud, DigitalOcean, Linode, Contabo, etc. If you can get a routeable /64 IPv6 address that would be a nice to have as well. I would suggest Debian 10 or 11 or Ubuntu 20.04 for the operating system. Feel free to purchase additional IPv4s if you want your vclients to have access to it's own IPv4.

If your VPS does not come with a routeable IPv6 /64 subnet, I would highly suggest creating a Tunnelbroker account with Hurricane Electric and getting a /64 subnet from them. It's Free to sign up and use and will allow your vclients to have their own, globally routable IPv6 address. Also IPv6 is the future so might as well get it set up now! 

Once you logged in as root and got situated (setting up IPv6, etc..) you will need to run updates to ensure your server is running the most recent versions of software available to ensure everything works. On Debian/Ubuntu systems (which is what I will be using throughout this guide), run `sudo apt update && sudo apt upgrade` if on Debian and `sudo` is not installed run `apt install sudo` as root. 

**NOTE:** Parts of the following guide is derived from [This Article](https://whattheserver.com/softether-vpnserver-with-port-forwarding/) If you have any further questions or issues beyond this Wiki guide please refer to it.

## Compiling and Installing the Software
The software that we will be using is as follows

1. SoftEtherVPN for connecting the vclients to the VPS

2. DNSmasq for managing and distributing IPv4 and IPv6 addresses

3. IPtables (netfilter), and IProute2 for port-forwarding 

4. SSLH for hosting multiple SoftEther/SSTP servers as well as HTTPS websites

### SoftEtherVPN

As root or the user of your choice -

**NOTE:** It is up to you to resolve any missing dependencies if you are using a light or cloud version of Debian/Ubuntu or any other Distro. Please refer to src/BUILD_UNIX.md for more information.  

`sudo apt -y install cmake gcc g++ make libncurses5-dev libssl-dev libsodium-dev libreadline-dev zlib1g-dev git`

```
git clone https://github.com/SoftEtherVPN/SoftEtherVPN.git
cd SoftEtherVPN
git submodule init && git submodule update
./configure
make -C build
```
I **do not** suggest installing it with `make install` unless you have a reason to.

### SSLH
Follow [This Guide](https://github.com/SoftEtherVPN/SoftEtherVPN/wiki/Running-a-HTTPS-Website-and-SoftEtherVPN-along-side-each-other.) from our Wiki to get SSLH installed and configured. If you have any dependency issues you will need to resolve them on your own.

### DNSMasq

