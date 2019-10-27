## SSH Security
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

## Running Apache

    sudo yum install httpd
    sudo firewall-cmd --permanent --add-port=80/tcp
    sudo firewall-cmd --permanent --add-port=443/tcp
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all
    sudo systemctl start httpd
    sudo systemctl enable httpd
    sudo systemctl status https

In order to test if the Apache server went live, open a webpage in AD02 or WKS02 and enter in the host name of the apache server (web01-[name]/). To modify the page, perform the following:

    rm /etc/httpd/conf.d/welcome.conf
    cd /var/www/html
    touch index.html
    nano index.html

A sample modification of the webpage is below:

    <!DOCTYPE html>
    <html>
    <head>
    <title>Title of Tab Here</title>
    </head>
    <body>
    <h1>Heading of Your Webpage Here</h1>
    </body>
    </html>

To apply these changes:

    systemctl restart httpd