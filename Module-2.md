### LAN (Local Area Network) - Geographically small network not connected to outer network resources like the internet.
Ethernet standard - CSMA/CD LAN Collision Scene Multiple Area/Collision Detection - identifies when a collision has       occurred

Wireless standard - CSMA/CA LAN Collision Scene Multiple Area/Collision Avoidance - uses different frequencies and protocols to avoid having wireless data collide

### WAN (Wide Area Network) - Geographically large network comprised of smaller networks like LANs. The internet is a WAN.

### MAN (Metropolitan Area Network) - A group of networks that connect a city.
............................................................................................................................................................................................................................................
## Network Topologies (network architectures):

### Mesh
Multiple paths between connected devices, good for fault tolerance

### Bus
Devices connect to a central backbone and share its resources

### Star
Devices connect to a device, like a switch, hub, or router

### Ring
Devices connect to each other in a loop. Data typically travels in one direction. Good for P2P networks.
............................................................................................................................................................................................................................................
### Hexadecimal uses characters 0-9 and a-f. One hexadecimal digit is comprised of four bits.

### MAC addresses are on layer 2, the Data-link layer, of the OSI model.
Uses the hexadecimal encoding scheme and are comprised of 12 digits, 48 bits/6 bytes, and are grouped into bytes (two hex digits).

Switches use MAC addresses.

### IP addresses are on layer 3, the Network layer, of the OSI model.
Uses decimal encoding scheme and are comprised of 32 bits, grouped again into bytes. (Covers numbers 0 - 255).

Routers use IP addresses.

### Subnet masks determine which bits in an IP address are assigned to the network and which are assigned to hosts.
When there's a 1 for a bit in the subnet mask, that bit is assigned to the host. For example, 255.255.255.0 means the IP address uses the first 24 bits to designate the network and the final 8 for hosts on the network. CIDR notation shows the number of bits in the network. For example, with the above subnet, the CIDR notation would be /24.

192.168.1.5; Subnet 255.255.255.0 -> Network: 192.168.1; Host: .5; CIDR: /24

### Classes are determined also by subnet mask. Private addresses are reserved addresses to be used in LANs.
255.0.0.0/8 -> Class A. Their private addresses are 10.x.x.x

255.255.0.0/16 -> Class B. Their private addresses are 172.16.0.0 - 172.32.0.0

255.255.255.0/24 -> Class C. Their private addresses are 192.168.x.x

There are classes D and E, but are used for multicasting and research, respectively.
............................................................................................................................................................................................................................................
### Wireshark is a software for network capture
Collects all data that enters the NIC