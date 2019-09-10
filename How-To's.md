Accessing Internet Protocol Properties
 - Right click ethernet/wifi icon on bottom right corner
 - Select “Open Network & Internet Settings”
 - Select on which network/internet settings to access
 - Select “Properties”

Add Privileged User in Linux (Local Admin)
 - _adduser_ [name]
 - _passwd_ [name]
 - _usermod -aG wheel_ [name]

Changing Host Name
 - Right click on windows icon
 - Select “Settings”
 - Click “Rename” under “Computer”

Check Commands History
 - _history | head_ (optional: _-n_ for amount)

Check Hidden Files
 - _ls -la_ (_ls_ is to list all of the files in the current directory, _-a_ is to list all, and _-l_ is to show the hidden files)

Find Domain IP and Host Name
 - ipconfig /all
 - nslookup

Modify Connections in CentOS
 - Enter _nmtui_
 - Select to "Edit Connection" and select which connection
 - Click "OK" then "Back" then "Quit" when finished

View and Erase Bash History
 - _cat .bash_history_ (_cat_ is to read files)
 - _echo > ~/.bash_history_ (_echo_ is to echo/repeat whatever was said, _>_ is used to copy/send something to following destination)