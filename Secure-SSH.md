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
5. _cat /var/log/secure | grep "not met"_  
6. Failed login should appear  
![image](https://user-images.githubusercontent.com/54545478/65431152-0013eb00-dde7-11e9-8d86-824b7d315443.png)

