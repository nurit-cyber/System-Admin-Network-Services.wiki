### 9/23  

### 9/16  
In order to install PuTTY, which will be later used to remote into a device on the network, Internet Explorer Enhanced Security Configuration (IE ESC) needed to be turned off. This was found on the Server Manager page of the AD01 device. Then, once that security was turned off, PuTTY was successfully installed. After connecting with DHCP01, the class created a script called dhcpd.conf  
![image](https://user-images.githubusercontent.com/54545478/65394797-e24f7300-dd5f-11e9-9337-4091e40131e9.png)    
Executing the script, options for network configurations will be automatically configured, including DNS for the lease time set above. This followed the DHCP requirements for the network.  
  
After setting up an automation for the network requirements, the class worked on [Linux file permissions](https://github.com/nurit-cyber/sys255/wiki/Linux-File-Permissions) by adding users and groups and modifying permissions for files and directories.  
  
### 9/9  
Beginning to move into Linux terminals, the class set up CentOS, a basic beginner introduction OS to Linux. In order to set up Linux in the server the class set up in the previous classes, the class modified their CentOS VM connection using nmtui. After the proper instructed connections stood in place, the class added a wheel group member. After double checking that the new Linux workstation is connected to the server, the class modified DNS modification on the admin workstation to establish an Address (A) and a reverse DNS (PTR) record.  
  
Inside of the admin account, the class used SSH to remote inside of the CentOS VM and checked command history, hidden files, and the bash history.  
  
### 9/2  
The class moved to configure their admin domain and server to the network and internet. After setting up the server and a reboot, the class adds the adds role and services to the server from server manager. Once the installation has completed, the class needs to configure the server to be the primary domain controller for the ".local" domain. In order to do so, the class promotes the system and creates a new forest. The class does not change the local domain name since it is internal. The class then tested if the users (local admin and regular user) were able to access the DNS server.  
  
The next lab, on the local admin account, the class installed Wireshark to understand more in depth how the DNS server works. By setting up Wireshark to listen in on the network.  
  
1. [ADDS](https://github.com/nurit-cyber/sys255/wiki/ADDS)
2. [TLD](https://github.com/nurit-cyber/sys255/wiki/TLD)
3. [Authoritative Name Server](https://github.com/nurit-cyber/sys255/wiki/Authoritative-Name-Server)
  
### 8/26  
In the first lab, the class created a network on a program called [vSphere](https://vcenter01.cyber.local), which is similar to a virtual machine. The network composed of a linux server that hosted a workstation and an OpnSense firewall. The class began by setting up the firewall through OpnSense and then setting the network mask through vSphere of both the firewall and the workstation so that the workstation may connect to the internet. Then, the class proved that they were able to access the internet through this virtual machine.  
  
In the next lab, the class accessed an on-prem virtual machine and proved that we were able to access the appropriate software and vSphere remotely so that the class knows they are able to perform work at home.  
  
1. [LAN/WAN](https://github.com/nurit-cyber/sys255/wiki/LAN-WAN)
2. [Default Gateway](https://github.com/nurit-cyber/sys255/wiki/Default-Gateway)
3. [DHCP](https://github.com/nurit-cyber/sys255/wiki/DHCP)

