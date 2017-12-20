# Entry point
In ubuntu, supervisord starts the DPDK vrouter process aka agent. 
Supervisord reads configuration from a .ini file. In case of vrouter, this file can be found at -
/etc/contrail/supervisord_vrouter_files/contrail-vrouter-dpdk.ini

<pre>
Example:
root@cs-scale-07:~# cat /etc/contrail/supervisord_vrouter_files/contrail-vrouter-dpdk.ini
[program:contrail-vrouter-dpdk]
command=taskset 0x180601806 /usr/bin/contrail-vrouter-dpdk --no-daemon --vr_flow_entries=2000000 --vdev "eth_bond_bond0,mode=4,xmit_policy=l34,socket_id=1,mac=90:e2:ba:4c:63:f0,slave=0000:81:00.0,slave=0000:81:00.1" --vlan_tci "141" --vlan_fwd_intf_name "bond0" --socket-mem 1024,1024
priority=410
autostart=true
killasgroup=true
stdout_capture_maxbytes=1MB
redirect_stderr=true
stdout_logfile=/var/log/contrail/contrail-vrouter-dpdk-stdout.log
stderr_logfile=/var/log/contrail/contrail-vrouter-dpdk-stderr.log
exitcodes=0                   ; 'expected' exit codes for process (default 0,2)
</pre>

# Config knobs to contrail-vrouter-dpdk binary
<pre>
/* vRouter/DPDK command-line options. */
enum vr_opt_index {
#define NO_DAEMON_OPT           "no-daemon"
    NO_DAEMON_OPT_INDEX,
#define NO_HUGE_OPT             "no-huge"
    NO_HUGE_OPT_INDEX,
#define HELP_OPT                "help"
    HELP_OPT_INDEX,
#define VERSION_OPT             "version"
    VERSION_OPT_INDEX,
#define MEMPOOL_SIZE_OPT        "vr_mempool_sz"
    MEMPOOL_SIZE_OPT_INDEX,
#define PACKET_SIZE_OPT         "vr_packet_sz"
    PACKET_SIZE_OPT_INDEX,
#define VLAN_TCI_OPT            "vlan_tci"
    VLAN_TCI_OPT_INDEX,
#define VLAN_NAME_OPT           "vlan_fwd_intf_name"
    VLAN_NAME_OPT_INDEX,
#define VTEST_VLAN_OPT          "vtest_vlan"
    VTEST_VLAN_OPT_INDEX,
#define VDEV_OPT                "vdev"
    VDEV_OPT_INDEX,
#define NO_GRO_OPT              "no-gro"
    NO_GRO_OPT_INDEX,
#define NO_GSO_OPT              "no-gso"
    NO_GSO_OPT_INDEX,
#define NO_RX_MRG_BUF_OPT       "no-mrgbuf"
    NO_RX_MRG_BUF_INDEX,
#define BRIDGE_ENTRIES_OPT      "vr_bridge_entries"
    BRIDGE_ENTRIES_OPT_INDEX,
#define BRIDGE_OENTRIES_OPT     "vr_bridge_oentries"
    BRIDGE_OENTRIES_OPT_INDEX,
#define FLOW_ENTRIES_OPT        "vr_flow_entries"
    FLOW_ENTRIES_OPT_INDEX,
#define OFLOW_ENTRIES_OPT       "vr_oflow_entries"
    OFLOW_ENTRIES_OPT_INDEX,
#define MPLS_LABELS_OPT         "vr_mpls_labels"
    MPLS_LABELS_OPT_INDEX,
#define NEXTHOPS_OPT            "vr_nexthops"
    NEXTHOPS_OPT_INDEX,
#define VRFS_OPT                "vr_vrfs"
    VRFS_OPT_INDEX,
#define SOCKET_DIR_OPT          "vr_socket_dir"
    SOCKET_DIR_OPT_INDEX,
#define NETLINK_PORT_OPT        "vr_netlink_port"
    NETLINK_PORT_OPT_INDEX,
#define SOCKET_MEM_OPT          "socket-mem"
    SOCKET_MEM_OPT_INDEX,
#define LCORES_OPT              "lcores"
    LCORES_OPT_INDEX,
#define MEMORY_ALLOC_CHECKS_OPT "vr_memory_alloc_checks"
    MEMORY_ALLOC_CHECKS_OPT_INDEX,
    MAX_OPT_INDEX
};
</pre>

# Agent configuration
This is found in /etc/contrail/contrail-vrouter-agent.conf
A sample file is as below:
<pre>
root@cs-scale-07:~# cat /etc/contrail/contrail-vrouter-agent.conf | grep -v "\s*#\|^\s*$"
[CONTROL-NODE]
[DEFAULT]
log_file=/var/log/contrail/contrail-vrouter-agent.log
log_level=SYS_ERROR
sandesh_send_rate_limit=10
use_syslog=1
log_local=1
platform=dpdk
physical_interface_address=0000:00:00.0
physical_interface_mac=90:e2:ba:4c:63:f0
[DISCOVERY]
server=13.1.0.161
max_control_nodes=1
[DNS]
[HYPERVISOR]
type=kvm
vmware_mode=
vmware_physical_interface=
[FLOWS]
thread_count=4
[TASK]
[METADATA]
[NETWORKS]
control_network_ip=13.1.0.7
[VIRTUAL-HOST-INTERFACE]
name=vhost0
ip=13.1.0.7/24
gateway=13.1.0.254
physical_interface=bond0.141
[SERVICE-INSTANCE]
netns_command=/usr/bin/opencontrail-vrouter-netns
</pre>

# Provisioning
DPDK vrouter provisioning is done using the ''contrail-compute-setup'' command. More information about this can be found [here](https://github.com/Juniper/contrail-controller/tree/master/src/vnsw/provisioning)

# Start sequence of contrail-vrouter-dpdk
The code for this is present in /opt/contrail/bin/vrouter-functions.sh

This generally involves the following:
1) Find the fabric interfaces and bind it to DPDK using dpdk_nic_bind.py
2) Populate the contrail-vrouter-dpdk.ini with the proper bond info (if any)
3) Use supervisord to start the vrouter using the configuration present in contrail-vrouter-dpdk.ini

# Ports opened by the application
<pre>
root@cs-scale-07:~# netstat -anp | grep contrail | grep "\<LISTEN\>"
tcp        0      0 0.0.0.0:20914           0.0.0.0:*               LISTEN      10361/contrail-vrou
tcp        0      0 0.0.0.0:8085            0.0.0.0:*               LISTEN      10453/contrail-vrou
tcp        0      0 0.0.0.0:8097            0.0.0.0:*               LISTEN      10453/contrail-vrou
tcp        0      0 0.0.0.0:9091            0.0.0.0:*               LISTEN      10453/contrail-vrou
</pre>

# DPDK Containerization steps (Work in progress)
<pre>
On host:
1.edit /etc/sysctl.conf and add below paramteres
a.vm.nr_hugepages = 48341
b.vm.max_map_count = 96682
c.kernel.core_pattern = /var/crashes/core.%e.%p.%h.%t
2.mkdir -p /hugepages
3.echo “hugetlbfs    /hugepages    hugetlbfs defaults      0       0 “ >> /etc/fstab
4.sudo mount -t hugetlbfs hugetlbfs /hugepages
 
On container:
1.Install pciutils
2.Install below packages in the container
a.contrail-vrouter-dpdk-init_4.0.1.0-23_all.deb
b.contrail-vrouter-dpdk_4.0.1.0-23_all.deb
3./opt/contrail/bin/dpdk_nic_bind.py -b ixgbe 0000:02:00.0
4./opt/contrail/bin/dpdk_nic_bind.py -s
5.taskset 0xf  /usr/bin/contrail-vrouter-dpdk --no-daemon
</pre>
