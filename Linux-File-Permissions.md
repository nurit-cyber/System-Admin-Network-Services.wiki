### In order to add, edit, remove users and passwords, user needs root permissions  
    owner: owner of file/directory
    group: group that is assigned to file/directory
    all users: all other users on the system  
  
    r: read - able to read the file
    w: write - able to write/modify the file/directory
    x: execute - able to execute file/view directory  
To add a user: _useradd_ [user]  
To change/add password: _passwd_ [user]  
To view permissions: _ls -l_  
  
    _rwx-wx--x 1 owner:group
  
 - 1st set of 3: owner permissions (_rwx_)
 - 2nd set of 3: group permissions (_wx_) 
 - 3rd set of 3: all users' permissions (_x_)
  
 