### DHCP: Dynamic Host Configuration Protocol
When a server assigns IP addresses and network parameters (e.g. subnets) for each device on a network.  
#### Steps
1. Discover: Client that is in need of an address broadcasts a request for a DHCP server  
2. Offer: DHCP server broadcasts back a potential address  
3. Request: Client receives the potential address and requests to lease the address from the offering DHCP server  
4. Pack: DHCP server acknowledges the lease request, assigns the client any configured DHCP option, and updates its database. Client initializes and binds TCP/IP stack so that it may begin network communication. 

![image](https://user-images.githubusercontent.com/54545478/65394459-7a4b5d80-dd5c-11e9-8e3d-6547b38028aa.png)