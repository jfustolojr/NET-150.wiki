# VLANs
A group of multiple devices on different LANs but are configured to communicate as of they were part of the same LAN.

Broadcast locked to their own VLAN (cannot communicate outside of VLAN without a router, even if attached to the same switch).

Switch is set up using two different port configurations:
### Access
Used for end devices. Can contain only one VLAN.
### Trunk
Used to connect switches. Contains multiple VLANs.

This is how devices on separate LANs can communicate directly.

