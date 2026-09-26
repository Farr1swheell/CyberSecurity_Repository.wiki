### Console access to Cisco MLS
For this lab, I used console access to perform the initial configuration of the Cisco multilayer switch (MLS) and the Catalyst edge switches. Console access is the direct, out-of-band management connection between a PC and the switch’s console port. It is especially important at the beginning of a lab because the switches do not yet have management IP addresses, remote-access settings, or a working network connection. Using the console, I could enter privileged EXEC mode and global configuration mode to assign hostnames, create VLANs, configure switchports, enable IP routing on the multilayer switch, and save the configuration.
### Clear configuration from Cisco Catalyst
To clear the Configuration from a Cisco Catalyst Switch the following Commands are needed within the Console:

`enable` \
`erase startup-config`\
`delete flash:vlan.dat` \
`reload` 
	

