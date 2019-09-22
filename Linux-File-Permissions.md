**In order to add, edit, remove other users and passwords, user needs admin permissions**  
  
    u: owner - owner of file/directory
    g: group - group that is assigned to file/directory
    a: all users - all other users on the system  
  
    r: read (4) - able to read the file
    w: write (2) - able to write/modify the file/directory
    x: execute (1) - able to execute file/view directory
  
__rwx-wx--x 1 owner:group_  
 - 1st set of 3: owner permissions (_rwx_)  
 - 2nd set of 3: group permissions (_wx_)  
 - 3rd set of 3: all users' permissions (_x_)    
### Basics on Linux File Permissions  
To add a user: _useradd_ [user]  
To add a group: _groupadd_ [group]   
To change/add password: _passwd_ [user]
To change group associated file/directory: _chgrp_  
To view permissions: _ls -l_  
  
Groups are normally attached to a folder  
  
    useradd bob
    mkdir SOC  
    groupadd SOC
    chgrp SOC ./SOC
    
_SOC_ is now associated with _./SOC_   
#### _chmod_ (change mode) to Modify User Permissions  
Ex: _chmod a-rw file1_ - remove (-) read (r) and write (w) permissions from all users (a) for _file1_  
Ex: _chmod a+rw file1_ - add (+) read (r) and write (w) permissions from all users (a) for _file1_  
Ex: _chmod 764 file1_ - owner can rwx, group can rw, all users can r  
#### _usermod_ (user mode) to Modify Users  
Ex: _usermod -aG SOC bob_ - append (a) _bob_ to _SOC_ Group (G)  
Ex: _usermod -e 1 bob_ - sets _bob_'s expiration date (e) to _1_, which also disables the account  
Ex: _usermod -f 50 bob_ - sets _50_ days after a password expire (f) before _bob_'s account is permanently disabled  
#### _su_ (switch user) to Test User Account  
**Must have admin permissions**  
Ex: _su - bob_ - switch current user (su) to _bob_'s account  