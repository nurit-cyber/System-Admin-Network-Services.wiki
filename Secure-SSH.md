### Disable on DHCP01  
1. _ls /etc/ssh_  
2. _vim /etc/ssh/sshd_config_  
3. Delete the _#_ in front of PermitRootLogin and replace _yes_ with _no_  
4. Escape and enter _:wq_ (write and quit)  
