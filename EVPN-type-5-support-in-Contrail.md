# Introduction:

EVPN type 5 route that is proposed [here](https://tools.ietf.org/html/draft-ietf-bess-evpn-prefix-advertisement-08) is a way to carry IP prefixes in BGP EVPN based control plane. Regular type 2 EVPN carries MAC addresses along with it's associated IP addresses. In use cases like Data-center Interconnect (DCI), this would not be scalable. What is needed is a way to advertise just IP prefixes without bothering about the MAC addresses. EVPN type 5 achieves this. Another advantage of this is that it also facilitates inter-subnet routing using EVPN when networks need it.

# Problem Statement:

Support and handle EVPN type 5 messages in contrail. Traditionally, contrail controller used to support EVPN for L2 routes only through VXLAN encap. So it cannot be used for use-cases like DCI and inter-subnet routing. Also, QFX switches started supporting EVPN type 5 routes in junos 17.1 software. Hence we need to support this feature in contrail.

# Type 5 NLRI

    +---------------------------------------+
    |      RD   (8 octets)                  |
    +---------------------------------------+
    |Ethernet Segment Identifier (10 octets)|
    +---------------------------------------+
    |  Ethernet Tag ID (4 octets)           |
    +---------------------------------------+
    |  IP Prefix Length (1 octet)           |
    +---------------------------------------+
    |  IP Prefix (4 or 16 octets)           |
    +---------------------------------------+
    |  GW IP Address (4 or 16 octets)       |
    +---------------------------------------+
    |  MPLS Label (3 octets)                |
    +---------------------------------------+

# Work items

## Agent

1) It is assumed that the VNI cannot be changed when a Logical Router is configured
2) Create a L3VRF which has links to the child VN's VRFs' when a Logical router is created
3) Any route add/delete to the child VN's result in the route being propagated to the L3VRF
4) One way to achieve this is by having a default route pointing to the L3VRF
5) This L3VRF is internal to the system 
6) We have 2 choices for sending IP prefixes in EVPN routes to the control node
6.1) Agent copies the routes in inet.0 and inet6.0 tables to the evpn.0 table of the VN. Control node would just import these routes and encodes it in the BGP message and send it out.
6.2) Agent does not copy routes in evpn.0 table. Here control node has to copy these in evpn.0 table and advertise it everywhere (including the agent)

## vRouter

1) When a remote VxLAN packet comes in the tunnel to the vRouter, it has to re-write the inner Dest MAC as the proper VM's MAC and then forward to the VM. This is needed since the remote side does not know the VM's MAC address since only the IP address is advertised. It would only know the vhost0 MAC address

# Proposed solution
TBD

# API schema changes
TBD

# User workflow impact
TBD

# UI changes
TBD

# Testing
TBD
