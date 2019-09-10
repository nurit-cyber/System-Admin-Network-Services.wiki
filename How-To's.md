**8/26**

Accessing Internet Protocol Properties
 - Right click ethernet/wifi icon on bottom right corner
 - Select “Open Network & Internet Settings”
 - Select on which network/internet settings to access
 - Select “Properties”

**9/2**

Changing Host Name
 - Right click on windows icon
 - Select “Settings”
 - Click “Rename” under “Computer”

**9/9**

Find Domain IP and Host Name
 - ipconfig /all
 - nslookup

Modify Connections in CentOS
 - Enter _nmtui_
 - Select to "Edit Connection" and select which connection
 - Click "OK" then "Back" then "Quit" when finished

Add Privileged User (Local Admin)
 - _adduser_ [name]
 - _passwd_ [name]
 - _usermod -aG wheel_ [name]