### How to create pools
Pools can be found within a server that has had its DHCP service turned on. These pools need various pred-defined settings for the DHCP service to send out offered IP addresses, default gateways, and subnet masks.
* Pool name
* Default gateway address
* DNS server address (if needed)
* Start IP address
* Subnet Mask
* maximum number of hosts 

A seperate pool is required for each and every subnet / VLAN as each have their own gateway, subnet, and starting IP address.
### Working with serverPool
`serverpool` was the default DHCP tool that packet tracer created for the server (VLAN 1). Rather than relying on the default configurations, it is best to ensure everything is configured for the task at hand. In the labs, I had to modify the default gateway, maximum number of hosts and the starting IP address for my purposes.
### Assigning ip helper addresses
Router's do not forward DHCP broadcast messages by default, thus a DHCP relay is required, and in this case it was through the use of `ip helper-address`. Similar to the serverpool, it is necessary to create an entry for each subnet / vlan so this had to be done multiple times. However each `ip helper-address` commmand is the same since it refers to the static DHCP server IP. \
Commands (Ex. vlan 100):
* `enable`
* `configure terminal`
* `interface vlan 100`
* `ip helper-address <vlan 100 router ip>`
* `no shutdown`
* `exit`
 
### Any issues you encountered
I did not run into any big issues whilst configuring DHCP, but I did find it annoying and tedious to turn on DHCP one-by-one for each workstation. I plan to learn how that can be easily automated.