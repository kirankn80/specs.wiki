Introduction:

EVPN type 5 routes that is proposed [here](https://tools.ietf.org/html/draft-ietf-bess-evpn-prefix-advertisement-08) is a way to carry IP prefixes in BGP EVPN based control plane. Regular type 2 EVPN carries MAC addresses along with it's associated IP addresses. In use cases like Data-center Interconnect (DCI), this would not be scalable. What is needed is a way to advertise just IP prefixes without bothering about the MAC addresses. EVPN type 5 achieves this.

Problem Statement:

Handle EVPN type 5 messages in contrail. Traditionally, contrail controller used to support EVPN for L2 only through VXLAN. So it cannot be used for use-cases like DCI. Also, QFX switches started supporting EVPN type 5 routes in junos 17.1 software. Hence we are supporting this feature in contrail.



