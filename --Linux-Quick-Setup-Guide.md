### The Guide
The guide is created to help people like me who is first time using this software and spent a lot of time search a working configuration. ( The Linux Documentation is not great!!!)

- Download the code and make/install to `/usr/local/vpnserver`
- Enable it using systemd unit by creating `/lib/systemd/system/vpnserver.service`

```bash
 [Unit]
 Description=SoftEther VPN Server
 After=network.target

 [Service]
 Type=forking
 ExecStart=/usr/local/vpnserver/vpnserver start
 ExecStop=/usr/local/vpnserver/vpnserver stop

 [Install]
 WantedBy=multi-user.target
  ```

- ```bash
   systemctl enable vpnserver
   systemctl start vpnserver
  ```

- run the vpn command `/usr/local/vpnserver/vpnserver`
- set up the vpn server using follow commands in sequence

```bash
1 #select server configuration mode
ServerPasswordSet
Hub Default #select the virtual hub 
UserCreate
UserPasswordSet
IPsecEnable #keep hitting yes and setup shared key for LT2P

#Optional enable openvpn protocol
ServerCertRegenerate <your_server_IP OR domain>
ServerCertGet ~/cert.cer
SstpEnable yes
OpenVpnEnable yes /PORTS:1194

```

- test the functionality in client like iOS/Andriod 
