# What is this for?

With SoftEtherVPN Client you can create Layer 2 (L2) connections between the client and server. Since SoftEther creates a "Virtual NIC" which emulates a physical NIC you can pass it through to a Virtual Machine like any other network adapter. This allows your VM to think it has an Ethernet Cable connected directly to the VPN server without having to install or configure a VPN client on the VM itself. This is a great solution for creating Virtual or even Mobile "clouds"

# How does it work?

Coming Soon...


# Recommended Server Configuration

Please refer to the VPN Server setup [here](https://github.com/SoftEtherVPN/SoftEtherVPN/wiki/Creating-your-own-VPNAzure-DynamicDNS-Like-Service-(In-Testing,-Needs-Testers))

# Linux + QEMU/KVM (Virt-Manager)

You will need sudo or root access
Compile SoftEtherVPN on your host. Start the VPN server and configure a client with a virtual NIC _(I call it `vps` for this article)_ and Account for the VPN server. Once the client is connected DO NOT obtain an IP Address for the NIC. Run `ip a` and copy the MAC address for the Virtual Adapter. Open up Virt-Manager and delete your current NAT network adapter. Add a new NIC and set the following settings

1. Set the adapter to Bridged Mode
2. Set the bridge adapter to `vpn_vps` or whatever it is called
3. Change the mode to passthrough
4. Set the MAC address to match the one you got from `ip a`
5. Set the type to `VirtIO` (needed for IPv6)
6. Boot the machine and test for network connection. Install VirtIO drivers if needed on Windows
6a. Disable Temporary IPv6 address on Windows Guests via command prompt. Some Linux Guests will require DCHPv6 to be disabled (such as Ubuntu) or IPv6 autoconfiguration to be disabled such as in CentOS/RHEL/Rocky/openSUSE

Windows 10 has been tested. Windows Server 2019 and 2022 have been tested. Ubuntu, Rocky, Debian, and openSUSE have been tested. Fedora has IPv6 issues.

# Windows + VMware Player

Download SoftEtherVPN Client Developer Edition Installer from our [Azure pipelines](https://dev.azure.com/SoftEther-VPN/SoftEther%20VPN/_build?definitionId=6) Click on the latest run, Windows_x64 -> 2 artifacts. Once there go to the installer on the list, click the menu button on the left of the item, click "Download Artifacts" Once downloaded unzip the file and run the Client installer for x64. The installer works the same as the Stable version.
You need Administrator Access to install and configure the software.

1. Create a NIC in SoftetherVPN

![image](https://user-images.githubusercontent.com/9620913/154114116-561411d2-b6ef-491a-86ac-f57840ea4471.png)

2. Set up an account in SoftEtherVPN and assign the VPN NIC to it

![image](https://user-images.githubusercontent.com/9620913/154114216-1f531eaa-6d03-492a-836c-90370619a95f.png)

3. In network and sharing center, change the Adapter settings and disable everything except for "VMware Bridge Protocol"

![image](https://user-images.githubusercontent.com/9620913/154113958-56399ca4-c9fe-45c5-b117-bfc17cafe3c4.png)

4. Configure your VM's network settings to look like the following.

![image](https://user-images.githubusercontent.com/9620913/154114493-ba7063ff-8c28-444f-b832-2ecd1dbda3e0.png)

5. Match the MAC address from the VPN adapter on the host to the VM's bridged NIC to create a network passthrough

![image](https://user-images.githubusercontent.com/9620913/154115550-f753370d-105d-49af-9639-ff0d9fa8da54.png)

6. Boot the VM and test as needed.
