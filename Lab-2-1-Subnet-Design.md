# Review

### Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in  
You can identify which mode you are in via the device prompt like switch> or switch#, etc.\

_**Useful Commands:**_
* enable  
* configure terminal / configure t  
* interface [`ethernet port`]
* exit  

### Commands to create VLANS on switch    
* Switch(config)# -- vlan `number` ie. 10
* Switch(config)# -- name <department> (needs to be inside the vlan from above)
* Switch# -- show vlan brief 

### Setting access and trunk ports on switch  
**_Trunk_**
1. configure terminal
2. interface [`ethernet port`] 
3. switchport mode trunk
4. switchport trunk allowed vlan [`values`]
5. no shutdown
6. end

**_Access_**
1. configure terminal
2. interface [`ethernet port`] 
3. switchport mode access
4. switchport access allowed vlan [`values`]
5. no shutdown
6. end
### Configure interfaces in "ranges"  
To configure interfaces in ranges, one needs to use the `interface range` command.

_**Example**_
* configure terminal
* interface range fasterEthernet 0/1 - 12
