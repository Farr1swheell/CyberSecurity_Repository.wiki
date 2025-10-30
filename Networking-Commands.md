### Helpful Networking Commands for troubleshooting

### `arp -a`

* Helps determine which IP address is connected to what MAC address within the machine. Very useful for troubleshooting as it can allow an in-depth look into the relationship between the machine's IP address and MAC address. If this IP address isn't working? Check if its connected to the MAC address properly.
<img width="520" height="1165" alt="image" src="https://github.com/user-attachments/assets/633b94c8-b689-4938-acd5-07f9c511edd9" />

*** 

### `netstat -rn`

* Displays the routing table of the machine allowing use to tell where packets are being send over the network based off of IP address. 
* Tells in depth of network statistics as it allows the user to see the gateway, IP, subnet, destination of the network packets. In addition, it is useful for troubleshooting as it can tell a user if the machine has a default route configured or not.
<img width="745" height="1258" alt="image" src="https://github.com/user-attachments/assets/5ebee484-6904-46f5-8ae0-93425d460d09" />


