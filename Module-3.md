### Physical address - MAC address assigned to the NIC card
### Logical address - IP address assigned by the user, DHCP server, or APIPA server.
Static IP - Manually entered, never changes (routers, switches, maybe a server) Harder to keep track of.

Dynamic IP - Determined by the DHCP server, automatically assigned. Be wary of conflicts between dynamic and static.
##3 Broadcast Messages
Sent to every computer on the local network

Highlighted by FF:FF:FF:FF:FF:FF or by each host bit being turned on in an IP address. (e.g. 192.168.1.0 network with 255.255.255.0 subnet is 192.168.1.255)

DOES NOT cross LAN
