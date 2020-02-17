# Subnetting
## Subnet mask
Defines network ID and host ID.
### Borrow host bits to form subnets
Each borrowed bit doubles the number of available sub networks.

Will also reduce the number of available hosts by half per bit.

.................................................................................................................................................................................
### Following uses 255.255.255.x notation
.0 = 00000000 = 1 subnet with 256 hosts, 254 usable

.128 = 10000000 = 2 subnets with 128 hosts, 126 usable

.192 = 11000000 = 4 subnets with 64 hosts, 62 usable

.224 = 11100000 = 8 subnets with 32 hosts, 30 usable

.240 = 11110000 = 16 subnets with 16 hosts, 14 usable

.248 = 11111000 = 32 subnets with 8 hosts, 6 usable

.252 = 11111100 = 64 subnets with 4 hosts, 2 usable

.254 = 11111110 = 128 subnets with 2 hosts, none usable. (Never occurs)

.255 = 11111111 = 256 subnets with 1 host, none usable. (Never occurs)

.................................................................................................................................................................................
### Example CIDR to IP addresses:
/8 = 255.0.0.0

/12 = 255.240.0.0

/16 = 255.255.0.0

/20 = 255.255.240.0

/23 = 255.255.254.0

.................................................................................................................................................................................
### When given number of required subnets:
2^x = (at least 2 larger than the number of required subnets) X is the number of bits you would need to borrow from the host bits.

2^y hosts where y is the remaining bits left over for the hosts.
### Work backward when given number of hosts.