### Disable Root SSH on DHCP01  
1. _ls /etc/ssh_  
2. _vim /etc/ssh/sshd_config_  
3. Delete the _#_ in front of PermitRootLogin and replace _yes_ with _no_  
4. Escape and enter _:wq_ (write and quit)  

### Test  
1. Log into AD01    
2. SSH into DHCP01 (login as "root")  
3. Access should be denied  
  
4. Log into DHCP01  
5. Logs should appear in the terminal that "root" was not able to remote into the computer
