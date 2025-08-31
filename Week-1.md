In this week's lab, I configured two of my four VMs on Proxmox. I configured LAN and WAN network interfaces for fw01 using pfsense, created a user account on wks01, and tested connectivity and correct configuration using whoami, hostname, ipconfig, ping, tracert, and chrome.

**To configure these systems, the following steps must be completed:**

Network interfaces must be assigned on fw01. Complete the steps as follows:

* _Do not configure VLANs now_
* _The WAN interface name should be changed _
* _The LAN interface name should be changed _
* _If prompted for an optional interface, just select <ENTER>_


Next, the interfaces must be assigned IP addresses. Select option 2, and complete the steps as follows:

* _Select 1 to pick the WAN interface_
* _Do not use DHCP for the WAN IPv4 address_
* _Enter the Assigned WAN IP_
* _WAN upstream gateway is 10.0.17.2_
* _Use the gateway as the IPv4 name server as well_
* _respond no when asked about DHCP._
* _Press <ENTER> to bypass IPv6 configuration_
* _Do not enable DHCP server on WAN_
* _When asked about HTTP for the GUI, respond no_
* _Do the same for the other interface, but use the LAN IP address of 10.0.5.2 instead, with no upstream LAN gateway._

After these steps, add wks01 to your LAN segment.




I've never used Proxmox before, so there's a learning curve there, but it seems much more intuitive than vmware.

[Lab 01 deliverables](https://docs.google.com/document/d/1nBXcuKqRCr2JgrDviUSaZYOrmZX-tIgDm5g83JDHs-Y/edit?usp=sharing)