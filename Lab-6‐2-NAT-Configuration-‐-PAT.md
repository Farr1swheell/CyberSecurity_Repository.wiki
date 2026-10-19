### PAT (Port Address Translation)
**What it does:** PAT also known as NAT overload, translates multiple inside clients to an IP address (ex. 30.0.0.120). This keeps their sessions distinct using TCP/UDP ports or ICMP identifiers. PAT also lessens public address consumption as multiple devices are able to connect to one address simultaneously.

**Configuration** \
`R1(config)# interface fastethernet0/0` \
`R1(config-if)# ip nat inside` \
`R1(config-if)# exit`

`R1(config)# interface serial0/0/0` \
`R1(config-if)# ip nat outside` \
`R1(config-if)# exit` 

`R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255` \
`R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` \
`R1(config)# ip nat inside source list 1 pool test overload` 

### Simulation Mode & Protocol Filters

**Simulation**
* This mode is the stopwatch in the bottom-left corner of Packet Tracer and allows a user to slow down traffic, inspect packet, and see the particular path a packet went. This can also be accessed with Shift + L.
* There are multiple different controls in Simulation mode; Auto Capture / Play, Capture / Forward / and Play speed slider. These run the simulation, move the simulation one stop at a time, and increase the pace of the packet respectively. 
* Finally, this can also be used to view the PDU window which lets a user inspect all OSI model layers and encapsulation details.\

**Protocol Filters**
* These filters can help clear background noise by removing unwanted protocols such as STP, CDP, or DTOP so the application isn't so overwhelming.
* Additionally this can be used in reverse, as it can allow to only see a specific protocol such as ICMP, or ARP. 

**Takeaway** \
NAT defines which addresses are translated; PAT adds overload so many inside devices can use the lab’s single public address at the same time.