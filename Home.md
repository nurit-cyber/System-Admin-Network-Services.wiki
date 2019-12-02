## 12/2 - Blackbelt File Transfer
#### Windows Powershell (AD02) --> Linux
It is possible to push a file from one workstation/device to another utilizing _scp_. For example:

    tasklist > tasklist.txt
    scp .\tasklist.txt [username]@[computer-name]:
    ssh [username]@[computer-name]
    tail -n 5 tasklist.txt

There, you should be able to see the last 5 lines in _tasklist.txt_

#### Windows SCP <-- Linux
You can also pull files from Linux to another workstation/device by using _scp_ or _pscp_. On the workstation that you would like to transfer files to, enter the following:

    scp [username]@[computer-name]:/etc/passwd .
    cat ./passwd

After entering _cat_, you should be able to see all of the contents in the file you pulled from the remote workstation. 

#### FW01 --> Linux SCP
It is also possible to use SCP as a linux-to-linux transfer. As an example:

    ifconfig > fw1.ifconfig
    head -n 3 fw1.ifconfig
    scp fw1.ifconfig [username]@[computer-name]:/tmp
    ssh -t [username]@[computer-name] "tail -n 3 /tmp/fw1.ifconfig"

#### Windows or Linux <-- Windows or Linux/Python SimpleHTTPServer
Scripting languages (including python) can be used to enable an HTTP file transfer. First, it is important to set up firewall ports that will be used to access the files and setting up a simple HTTP server utilizing Python. 

    sudo firewall-cmd --add-port 8009/tcp --permanent
    sudo firewall-cmd --reload
    python -m SimpleHTTPServer 8009

Since I utilized a simple Python server on my blog01 computer, I can utilize another workstation to access files on the designated port: 8009. By doing so, I can access almost any file by entering the following URL:

![image](https://user-images.githubusercontent.com/54545478/69985006-69f7f180-1508-11ea-90fb-fdcb251c75b9.png)

Another way to access files easily from different computers is utilizing C$ if both workstations/devices are on the same network. 

![image](https://user-images.githubusercontent.com/54545478/69985128-9c095380-1508-11ea-96df-8f2cab3fae8b.png)

Using this, it is even possible to transfer files using C$

    Copy-Item -Path .\tasklist.txt -Destination \\FS01-[name]\C$
    Get-Content \\FS01-[name]\C$\tasklist.txt -Tail 5

And then the screen should show the last 5 lines of "tasklist.txt" which is now on FS01.

It is also possible to pull down files from the internet:

    curl -o test [website]
    more .\test

After pulling down the website, under "test", the website's HTML code should be visible.

## 11/18 - Cloning and Automation
#### OVA Import
In VMWare Workstation Home tab, select "Open VM" and then select the CentOS VM to create another.  

In order to create a linked clone:
> VMWare >> CentOS VM tab > Manage > Clone  

Then follow the prompts, and when asked what kind of clone to create, select "linked". Repeat those steps until 3 linked clones have been created. 

Turn on OpenSense Firewall, and modify the network connection on the three linked clones.Make sure that the connection is not on "Bridged" to "Custom" and select whatever network the servers are on. 

    nmtui
        IP Address: 10.0.6.70/24 (71) (72)
        Default Gateway: 10.0.6.2
        DNS: 10.0.6.2
    useradd [name]
    passwd [name]
    usermod -aG wheel [name]

Clone 1 is going to be the main clone that the assignment is going to be on. Therefore, this clone is going to need to be able to ssh to all of the other clones. To set this up, set up the following:

    nano /etc/hosts
         [add the other 2 clones as hosts]
         #.#.#.#   [name]

Test if this has worked without the appropriate DNS server by pinging. 

    ping -c1 clone2
    ping -c1 clone3

#### PSSH
For the next step, we need to install epel-release and PSSH:
    
    sudo yum install epel-release && sudo yum install pssh

Instead of a regular ssh logon, the goal is to create a RSA public and private key protected by a passphrase. This creates a more secure connection. Create a key and then copy them to the other clones so that ssh-ing will be successful.

    ssh-keygen
    ssh-copy-id [name]@clone2
    ssh-copy-id [name]@clone3

To double check:

    cat .ssh/authorized_keys

#### ssh-agent
While having the keys protected by a passphrase is a good step to security, it gets tedious to do multiple tasks between computers when ssh-ing into them. One way to overcome this is to allow a passwordless login after loading the ssh-agent for a set amount of time. 

Pay attention to the backward tick marks below. To set up the ssh-agent:

    eval `ssh-agent`
    ssh-add -t 1h

Voila! Now the user is able to ssh without having to enter a password every time for the next hour.  

#### /etc/sudoers  
To be a little more effective when running automations, it would be useful to run an automation without retyping the password again for elevated users. In order to do this:

    ssh clone2 (3)
    sudo nano /etc/sudoers

Once editing "sudoers", uncomment ![image](https://user-images.githubusercontent.com/54545478/69076569-c1bf3480-0a01-11ea-9c69-eaf972976957.png)

The next step is to fully set up pssh. Create a document for all of the desired hosts formatted like so:

    [user] [host]

To test:

    pssh -i -h [host file] uptime
    pssh -i -h [host file] uname -a
    pssh -i -h [host file] sudo yum -y install tree
    pssh -i -h [host file] tree /etc/yum.repos.d/

#### Ansible 
For easier automations, ansible is a comprehensive way to run and view the automations. 

    sudo yum install ansible
    pssh -i -h [host file] sudo yum install ansible

To test:

    ansible all -i [host file] -m ping
    ansible all -i [host file] -a "tail -n 1 /etc/passwd"
    ansible all -b -i [host file] -a "tail -n 1 /etc/shadow"
    ansible all -b -i [host file] -a "firewall-cmd --add-port=[#]/tcp --permanent
    ansible all -b -i [host file] -a "firewall-cmd --reload"
    ansible all -b -i [host file] -a "firewall-cmd --list-all"

#### Ansible Playbook
To familiarize with Ansible, create a playbook
    
    mkdir nginx
    cd nginx && wget https://gist.githubusercontent.com/icasimpan/803955c7d43e847ce12ff9422c1cbbc4/raw/c1753594e638590ac4d54e685dd3ae1ee1d9f40a/nginx-centos7.yml
    nano nginx-centos7-yml

Add below:  
![image](https://user-images.githubusercontent.com/54545478/69078071-11ebc600-0a05-11ea-90dc-4bfdef142ab9.png)  

   touch index.html
   nano index.html

Write whatever you want in index.html

   eval `ssh-agent`
   ssh-add
   ansible-playbook nginx-centos7.tml -i ../[host file]
   curl clone2
   curl clone3

You should be able to see what was written in index.html

## 11/11 - Linux Assessment
#### Tips
If after changing the remote computer's password disallows the user to ssh into the remote computer (incorrect password), double check that permitted passwords do not need a lifespan of "x". This usually has been set to 7 and can be found in /etc/login.defs

## 10/21 - DHCP is Down!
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
The class then worked on setting up their [Apache Server](https://github.com/nurit-cyber/sys255/wiki/Apache-Lab)
***
#### Apache Logging Assignment
To access Apache access logs

    tail -n 3 /var/log/httpd/access_log

The general breakdown of Apache access logs is the following:  
![image](https://user-images.githubusercontent.com/54545478/67628981-496fb400-f845-11e9-816c-a93e932ddba7.png)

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
 


