# Dynamic Routing
Utilizes protocols to tell routers how to communicate and where to send data.

Extremely common, only time not used is in a single infrastructure with a few LANs at most.
### Routing Protocols
Tell routers to send info to one another about connected networks and how to access them.

This information allows each router to build their routing tables.
## IGP - Interior Gateway Protocol
Routing protocols inside an organization's infrastructure. 
### RIP - Routing Information Protocol
Distance-vector protocol.

Sends a broadcast roughly every 30 seconds allowing all routers to update their routing tables.

Better for smaller networks
### OSPF - Open Shortest Path First
Link-state IGP

More selective in messages sent and timings.

Less bandwidth required so better for larger infrastructures. 
## EGP - Exterior Gateway Protocol
Allows routers to communicate outside the organization (i.e. the World Wide Web)
### BGP - Border Gateway Protocol