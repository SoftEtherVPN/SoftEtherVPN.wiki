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
