### NAT (Network Address Translation)
**Overview:**  Dynamic NAT assigns an available address from a public pool to an eligible inisde host. Without overload, an assigned public address is used by one inside host at a time. In this lab, there is only **one** public addresss in its pool, thus it cannot provide simultaneous access for multiple PCs. However, in actuality, if the pool is set before-hand to have large amounts of public IPs, it can host as many that are contained within the adress pool.

**Configuration**
1. Mark Router 1's LAN interface as an _inside_ and its serial interface as _outside_.
2. Create an Access Control List (ACL) identifying the inside addresses to translate.
3. Create a public-address pool.
4. Bind the ACL to the pool **Without** overload.

**Commands** \
`R1(config)# interface fastethernet0/0`
`R1(config-if)# ip nat inside` \
`R1(config-if)# exit` 

`R1(config)# interface serial0/0/0` \
`R1(config-if)# ip nat outside` \
`R1(config-if)# exit`

`R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255` \
`R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` \
`R1(config)# ip nat inside source list 1 pool test`

**Takeaway** \
NAT defines which addresses are translated; PAT adds overload so many inside devices can use the lab’s single public address at the same time.