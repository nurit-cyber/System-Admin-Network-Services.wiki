## 10/26 - DHCP is Down!
#### Install DHCP on FS01
> Server Manager > All Servers > FS01 >> Add New Roles and Features > Server Roles > DHCP Server  
>> All Servers > AD02 >> Add New Roles and Features > Features > Remote Administration Tools > Remote Server Administration Tools > Role Administration Tools > DHCP Server Tools  

After these roles and features have been installed, it is still necessary to set the parameters and the scope for the new DHCP server. This can be done after finishing the set up process that should appear at the flag on the top right corner of the screen. 

> Server Manager > DHCP > FS01 >> DHCP Manager > Scope >> Add New Scope 

    IP Range: 10.0.5.150 - 10.0.5.200
    CIDR: 24
    Net Mask: 255.255.255.0
    Router: 10.0.5.2

Troubleshooting: 
 - Make sure that AD02 has DHCP Server Tools installed in its Features under Add Roles and Features
 - Double check within DHCP Manager if the assigned router is 10.0.5.2
 - Restart FS01
 - Restart AD02, WKS02
 - Uninstall DHCP Feature and reinstall it
 - Removed FS01 from Server Manager and re-enter it

***
#### Apache Lab
To set up web01 to the new the network, the class needs to set up the the internet connections. In order to do so, enter _nmtui_ and edit the connections. 

    IP address: 10.0.5.4/24
    Gateway: 10.0.5.2
    DNS Server: 10.0.5.6
    Domain: [name].local
    Host Name: web01-[name]

Add web01 to AD DNS and [Turn off Root Level SSH](https://github.com/nurit-cyber/System-Admin-Network-Services/wiki/Secure-SSH)  
![image](https://user-images.githubusercontent.com/54545478/67627280-ed963280-f826-11e9-8575-0db8cd4a400d.png)  
Determine that this worked using PuTTY or PowerShell to remote into web01. 
Troubleshoot:
 - Make sure that it is connected to SYS-B-LAN-[name]


## 10/7 - Server Core / Remote Administrator Tools
#### FS01 Requirements
#### Use RSAT to manage Active Directory
#### Use RSAT to add File Services to FS01 and create a Sales Users share
I had an issue where my AD02 server was not connecting to the internet, not allowing me to set up the shared folder. I fixed this issue by going inside my FW02 VM and then resetting all of the settings and then resetting up my firewall from scratch. 

Setting up GPO
> Server Manager > Tools > Group Policy Management >> SYS255 > Create a GPO...  
>> Add > Sales-Users  
>>> Remove > All Authenticated Users  
>>>> Group Policy Management > [New GPO] >> Edit  
>>>>> User Configuration > Preferences > Windows Settings > Drive Maps  
>>>>>> Drive Maps >> New > Mapped Drive > General  

    Location: \\FS01-Nurit\Sales
    Label as: Sales
    Drive Letter: Use: S

> Common > Run in logged... > Item-level targeting > Targeting  
>> Targeting Editor > New Item > Organizational Unit > SYS255  
>>> Restart  

## 9/23 - ADDS and Group Policy (Create OU's and GPO's)  
#### OU Structure Creation
In learning ADDS, the class learned about creating OU (organizational units) and policies. To begin, sign in on AD01 and select the following:   
> Server Manager > Tools > Active Directory Users and Computers   
> > [name].local >> New > Organizational Unit  
  
In order to create another OU under that, just right click. In this case, under SYS255, create 3 sub-OU's (Accounts, Computers, Groups). The class then moved on to create more users in AD.   
#### Create Users and Groups
In order to create new users under "Accounts":   
> SYS255 > Accounts >> New > User  
  
When creating a new user, make sure to select ![image](https://user-images.githubusercontent.com/54545478/65454276-c6f17000-de12-11e9-9557-5480e892b77a.png). In this case, however, do not select the checkbox.    
  
In order to create a new user group and add users, select below:
> SYS255 >> New > Group  
[group name] >> Properties > Members
  
#### Group Policy - User & Creating a User Policy
In order to create a new policy, go back to Server Manager. 
> Server Manager > Tools > Group Policy Management  
> > SYS255 > Create a GPO...  
> > > [Policy Name] >> Edit > Security Filtering  
  
Under "Security Filtering", remove "Authentication Users" and add the new group that was just created. By doing this, not every authenticated user will be bound by this policy, just the new group. An error message will pop up after hitting "Remove"; just hit "OK". After that, select the following:
> Security Filtering > Properties > Delegation > Advanced  
> > Apply group policy: Deny  
> > > Apply > OK
  
The policy just created is going to be configured as a wallpaper policy. To modify the policy, select the following:
> User Configuration > Policies > Desktop > Desktop > Desktop Wallpaper > policy setting 
  
Once editing the policy setting, apply the wallpaper policy as:
  
    \\AD01-[NAME]\[Folder]\[File]  
    
_Make sure you have created a wallpaper folder and have shared it to the group who is affected by this policy before continuing._  
Create another GPO to hide last log-ins, now under SYS255 > Computers, and edit the GPO by selecting:  
> Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Interactive logon: Don't display last signed-in  
  
Then, select "Define this policy setting" and hit enable.

## 9/16 - DHCP (Create a Script for DHCP)  
In order to install PuTTY, which will be later used to remote into a device on the network, Internet Explorer Enhanced Security Configuration (IE ESC) needed to be turned off.  
> AD01 > Server Manager > Local Server > IE Enhanced Security Configuration > Off  
  
Once that security was turned off, PuTTY was successfully installed. After connecting with DHCP01 through PuTTY, the class created a script called dhcpd.conf  
![image](https://user-images.githubusercontent.com/54545478/65394797-e24f7300-dd5f-11e9-9337-4091e40131e9.png)    
Executing the script, options for network configurations will be automatically configured, including DNS for the lease time set above. This followed the DHCP requirements for the network. To execute type the following under root privileges. This will allow the script to run at boot and enable the firewall so that ICMP and SSH requests can enter.  
  
    systemctl start dhcpd
    systemctl enable dhcpd
    firewall-cmd --list-all
    firewall-cmd --add-service=dhcp --permanent
    firewall -cmd --reload  
    
The permanent flag is important. Without it, all firewall changes will be lost, and be sure to reload the firewall so that the changes are implemented.  
*** 
The class worked on [Linux file permissions](https://github.com/nurit-cyber/sys255/wiki/Linux-File-Permissions) by adding users and groups and modifying permissions for files and directories.  
***
The class also worked on [Securing SSH](https://github.com/nurit-cyber/sys255/wiki/Secure-SSH) by accessing our CentOS workstation.

## 9/9 - Linux (Setting up DHCP01)  
Having access to their CentOS box, the class moves to set up the network connection using _nmtui_. After entering _nmtui_ in the terminal, a prompt appears in order to set up the connection. Select and enter the following for the sake of the specific lab. Unless specified, do not change anything.
> Edit a connection > ens192  
> > IPv4 CONFIGURATION: MANUAL > Show  
  
    Addresses: 10.0.5.3/24
    Gateway: 10.0.5.2
    DNS Servers: 10.0.5.5
    Search domains: [name].local  

> OK > Back  

    Set system hostname: dhcp01-[name]  

> OK
  
After setting up the configuration, enter the _systemctl restart network_ into the terminal so that the changes will be implemented. 
  
The class then adds a user in CentOS, and then adds the user to a group:  
  
    useradd [name]
    passwd [name]
    usermod -aG wheel [name]
  
After setting up the new Linux box, the class moves to AD01 and SSH into the Linux box:
  
    ssh [name]@dhcp01-[name]
    history | head -n 10 
    ls -la
    cat .bash_history  

## 9/2 - ADDS (Using Server 2019, ADDS, and DNS)  
In order to access the Server Manager on AD01, the class edited the AD01 VM through vSphere.  
> Settings > Network adapter 1: SYS-B-LAN-[name].[name]  
  
Open AD01 VM, and in this ccase Server 2019 has already been installed. Select "Do this later" and enter a password following the prompts on the screen upon opening. Open Server Manager, but do not install Server Admin Center.  
#### Host and Network Configuration  
Enter the following. _FW01 must be running._  
> ![image](https://user-images.githubusercontent.com/54545478/65452184-aa533900-de0e-11e9-947a-272eda8128ea.png) > Network & Internet Settings > Change Connection Properties 
  
    IP address: 10.0.5.5
    Netmask: 255.255.255.0
    Gateway: 10.0.5.2
    DNS: 10.0.5.2
    Discoverable on network: Yes 
    
After the IP addresses are changed, set "Time: UTC-5:00 Eastern Time (US & Canada)" and the computer name:  
> Settings > System > System Info > Computer name, domain, and workgroup settings  
> > ad01-[name]  
> > > Reboot  
#### Installing the ADDS Role  
After the reboot, select:  
> Server Manager > Manage > Add Roles and Features > ADDS > Add Features  
> > Pick Active Directory Domain Services
  
![image](https://user-images.githubusercontent.com/54545478/65452999-492c6500-de10-11e9-9255-f097bc735aae.png)
> Restart destination server > yes
  
#### Promotion
After AD01 restarts once more, the class needs to promote the server to a domain controller, which can be done under Server Manager and selecting ![image](https://user-images.githubusercontent.com/54545478/65453322-f1422e00-de10-11e9-9b94-fead74692697.png). Follow the prompts as the following. _Make sure to remember the DSRM password, which is used if something went horribly wrong._   
> Deployment Configuration > Add a new forest  

    Root domain name: [name].local  

> Enter DSRM password  
> > Reboot
  
#### Adding a DNS Record  
The class will add a DNS Record to the Server Manager because AD01 cannot access FW01. By doing so, users on AD01 using it as a DNS server will resolve to the FW01 domain as 10.0.5.2. The following will establish a forward lookup zone and reverse lookup zone
> Server Manager > DNS > AD01-[name] >> DNS Manager  
> > Create associated pointer (PTR) record > Add Host  
> > > DNS Manager > DNS > ad01-[name].[name].local > Reverse Lookup Zones >> New Zone  

    Network ID: 10.0.5  

> Next
> > DNS Manager > DNS > ad01-[name].[name].local > Forward Lookup Zones > [name].local >> New Host  

    Name: fw01-[name]   
    IP address: 10.0.5.2
  
Upon a refresh ![image](https://user-images.githubusercontent.com/54545478/65450849-0ec0c900-de0c-11e9-8964-db73934b4f19.png), AD01 and FW01 should appear under Reverse Lookup Zones > 5.0.10.in-addr.arpa  
#### Create Named Domain Users on ad01  
In order to create a named domain administrator account and a named non-privileged user account, the class has to go back into Server Manager.
> Server Manager > AD DS > AD01-[name] >> Active Directory Users and Computers
> > Active Directory Users and Computers > [name].local > Users >> New > User  

    First name: [first name]  
    Last name: [last name]  
    Full name: [first name] [last name] (ADM)  
    User logon name: [first].[lastname]-adm  

> Next  

    User must change password at next login: No  
  
Add the new user to the Domain Admins group (User >> Add to a group > Domain Admins).  
Follow the previous steps to create a non-privileged accounts without adding them to the Domain Admins group.  
#### Preparing wks01 to join yourname.local  
Log into wks01 and follow the previous steps to modifying network & internet connections.  
  
    IP address: 10.0.5.100
    Subnet mask: 255.255.255.0
    Default gateway: 10.0.5.5
    DNS: 10.0.5.5
  
Change the computer name to wks01-nurit and the domain to [name] and [first].[lastname]-adm. Follow the prompt to create a new password. Restart the computer.
***  
The next lab, on the local admin account, the class installed Wireshark to understand more in depth how the DNS server works. By setting up Wireshark to listen in on the network.  
  
1. [ADDS](https://github.com/nurit-cyber/sys255/wiki/ADDS)
2. [TLD](https://github.com/nurit-cyber/sys255/wiki/TLD)
3. [Authoritative Name Server](https://github.com/nurit-cyber/sys255/wiki/Authoritative-Name-Server)

## 8/26 - Virtual Firewall and Windows 10 Configuration
In the first lab, the class created a network on a program called [vSphere](https://vcenter01.cyber.local), which is similar to a virtual machine. The network composed of a linux server that hosted a workstation and an OpnSense firewall. 
#### Assign Interfaces
The class began by setting up the firewall (fw01) through OpnSense and then setting the network mask through vSphere of both the firewall (fw01) and the workstation (wks01) so that the workstation (wks01) may connect to the internet. 
> fw01-sys255-[name] > Edit Settings > Network adapter 2 > SYS255-B-LAN-[name]  

Open the firewall on a VM. When the screen appears as so, select 1:  
![image](https://user-images.githubusercontent.com/54545478/65840136-1cca8a00-e2e3-11e9-9c95-170170d32aa8.png)  
> Do not configure VLANs  
> WAN should be changed to em0  
> LAN should be changed to em1  
> Optional interface: "Enter"  

Should appear as so:  
![image](https://user-images.githubusercontent.com/54545478/65840146-3e2b7600-e2e3-11e9-823e-0bac8fd319f4.png)

#### Set interface IP address
> Select option 2 > 2 > Not DHCP to configure WAN IPv4 > Enter assigned IP: 10.0.17.161 > /24 submask  
>> Upstream gateway for WAN is 10.0.17.2 > Gateway as IPv4 server name  
>>> No IPv6 > No DHCP > Enter > No to HTTP for GUI  

> Select option 2 > 1 > LAN IP: 10.0.5.2 > /24 > No upstream gateway  
> Enter > No DHCP > Enter > No LAN DHCP Server > No HTTP

#### Windows 10 - wks01
Edit IPv4 Properties:  
> ![image](https://user-images.githubusercontent.com/54545478/65452184-aa533900-de0e-11e9-947a-272eda8128ea.png) > Network & Internet Settings > Change Connection Properties  

    IP: 10.0.5.100
    Subnet Mask: 255.255.255.0
    Default Gateway: 10.0.5.2

> Use the following DNS server addresses 

    Preferred DNS server: 10.0.5.2

> Settings > System > About > System Info > Computer name, domain, and workgroup settings > Change

    wks01-[name]

#### fw01 gui configuration
Login to wks01 and search up fw01's IP address
> root/Ch@mpl@1n!19  
> System Wizard > General Information  

    Hostname: fw1-[name]
    Domain: [name].local

> System Wizard > Configure WAN Interface  
>> RFC1918 Networks > Uncheck "Block private networks from entering via WAN  
> System Wizard > Set Root Password

***
In the next lab, the class accessed an on-prem virtual machine and proved that we were able to access the appropriate software and vSphere remotely so that the class knows they are able to perform work at home.  
  
1. [LAN/WAN](https://github.com/nurit-cyber/sys255/wiki/LAN-WAN)
2. [Default Gateway](https://github.com/nurit-cyber/sys255/wiki/Default-Gateway)
3. [DHCP](https://github.com/nurit-cyber/sys255/wiki/DHCP) 
 


