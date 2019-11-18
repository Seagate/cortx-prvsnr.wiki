[[_TOC_]]
# MLAG Configuration

Multi-Chassis Link Aggregation (MLAG) enables a server or switch with a two-port bond, such as a link aggregation group/LAG, EtherChannel, port group or trunk, to connect those ports to different switches and operate as if they are connected to a single, logical switch. This provides greater redundancy and greater system throughput.

# LACP Bonding
LACP(Link Aggregation Control Protocol) bonding creates Link aggregation that allows to combine multiple Ethernet links into a single logical link between two networked devices.

**Scenario :** Consider below topology for LACP bonding on hosts and bridge configuration on Switch  ( Single Switch Usecase)

![image](uploads/252e11aeacd0e5098404c85df3897daf/image.png)

**Server1 :** eosnode-1 , **Interfaces :** enp24s0f0, enp24s0f1 , **Bond IP:** 100.1.1.3, **Bondname:** bond0, **Switch Port:** swp2 (2x50Gbe)

**Server2 :** eosnode-2 , **Interfaces :** enp24s0f0, enp24s0f1 , **Bond IP:** 100.1.1.2, **Bondname:** bond0, **Switch Port:** swp3 (2x50Gbe)

**LACP bonds at host level**
1. On both the hosts create following interface files. ( Bond IPs should different )

   **Bond interface:** bond0
```
[root@eosnode-1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-bond0
DEVICE=bond0
NAME=bond0
TYPE=Ethernet
BONDING_MASTER=yes
IPADDR=100.1.1.3       # the other server should have different IP on the same subnet
NETMASK=255.255.255.0
BOOTPROTO=static
ONBOOT=yes
NM_CONTROLLED=no
BONDING_OPTS="mode=4 miimon=100 lacp_rate=1"
[root@eosnode-1 ~]#
```
**Interface 1:** enp24s0f0
```
[root@eosnode-1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-enp24s0f0
DEVICE=enp24s0f0
TYPE=Ethernet
NAME=enp24s0f0
ONBOOT=yes
MASTER=bond0
SLAVE=yes
BOOTPROTO=none
NM_CONTROLLED=no
[root@eosnode-1 ~]#
```
**Interface 2:** enp24s0f1
```
[root@eosnode-1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-enp24s0f1
DEVICE=enp24s0f1
TYPE=Ethernet
NAME=enp24s0f1
ONBOOT=yes
MASTER=bond0
SLAVE=yes
BOOTPROTO=none
NM_CONTROLLED=no
[root@eosnode-1 ~]#
```
3. Run below commands
```
ip link add bond0 type bond
ip link set bond0 type bond miimon 100 mode 4
ip link set enp24s0f0 down
ip link set enp24s0f0 master bond0
ip link set enp24s0f1 down
ip link set enp24s0f1 master bond0
ip link set bond0 up
ip add show
``` 

4. Restart network services using - `systemctl restart network`

5. Check if IPs get assigned to bond interfaces on both nodes using `ip a s` command. IPs won't ping each other since we haven't configured bridge for these bond interfaces to communicate.

# Configure Bridge with VLAN on Switch 

1. Login to Mellanox Switch using ssh 

2. Run command to see bond example `net example bond` to understand how create bonds.

3. Run below commands sequentially
```
net add bond eos-node-1 bond slaves swp2s0,swp2s1
net add bond eos-node-2 bond slaves swp3s0,swp3s1
net pending
net commit
```
4. Check bond members using `net show interface bondmems`
```
cumulus@cumulus:~$ net show interface bondmems
    Name    Speed   MTU  Mode     Summary
--  ------  -----  ----  -------  ----------------------
UP  swp2s0  50G    1500  LACP-UP  Master: eos-node-1(UP)
UP  swp2s1  50G    1500  LACP-UP  Master: eos-node-1(UP)
UP  swp3s0  50G    1500  LACP-UP  Master: eos-node-2(UP)
UP  swp3s1  50G    1500  LACP-UP  Master: eos-node-2(UP)

cumulus@cumulus:~$

```
5. Add above created bond members into VLAN with same ID 
```
net add bond eos-node-1 bridge access 1
net add bond eos-node-2 bridge access 1
net pending
net commit
```
6. Check bridge and VLAN using `net show bridge macs` and `net show bridge vlan`
```
cumulus@cumulus:~$ net show bridge macs

VLAN      Master  Interface   MAC                TunnelDest  State      Flags  LastSeen
--------  ------  ----------  -----------------  ----------  ---------  -----  ----------------
untagged  bridge  eos-node-1  b8:59:9f:6e:96:5d              permanent         2 days, 08:48:23
untagged  bridge  eos-node-2  b8:59:9f:6e:96:50              permanent         2 days, 08:48:23
cumulus@cumulus:~$
```
VLAN ID should be same for bond interface at hosts to communicate.
```
cumulus@cumulus:~$ net show bridge vlan

Interface   VLAN  Flags
----------  ----  ---------------------
eos-node-1     1  PVID, Egress Untagged
eos-node-2     1  PVID, Egress Untagged

cumulus@cumulus:~$

```
7. On hosts(eosnodes), ping bond interfaces. They should be able to ping each other
```
[root@eosnode-2 ~]# ping -I 100.1.1.3 100.1.1.2
PING 100.1.1.2 (100.1.1.2) from 100.1.1.3 : 56(84) bytes of data.
64 bytes from 100.1.1.2: icmp_seq=1 ttl=64 time=0.269 ms
64 bytes from 100.1.1.2: icmp_seq=2 ttl=64 time=0.160 ms
64 bytes from 100.1.1.2: icmp_seq=3 ttl=64 time=0.126 ms
64 bytes from 100.1.1.2: icmp_seq=4 ttl=64 time=0.121 ms
```


# Install MLNX_OFED Driver on EOS Nodes

**Download required driver ISO/tgz file from**
 https://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers&ssn=d55jukunuqkrtqe20jtnvlt4f2

![image](uploads/8fcb75f92d3405d59ff175a8a659fc56/image.png)

**Mount ISO or Extract tgz file on EOS nodes**
```
[root@eosnode-1 iso]# mount | grep iso
/MLNX_OFED_LINUX-4.7-1.0.0.1-rhel7.5-x86_64.iso on /mnt/iso type iso9660 (ro,relatime)
[root@eosnode-1 iso]# cd /mnt/iso
[root@eosnode-1 iso]#
```
**Run script - mlnxofedinstall**   
```
[root@eosnode-1 iso]# ./mlnxofedinstall
Logs dir: /tmp/MLNX_OFED_LINUX.8290.logs
General log file: /tmp/MLNX_OFED_LINUX.8290.logs/general.log
Verifying KMP rpms compatibility with target kernel...
Error: One or more required packages for installing MLNX_OFED_LINUX are missing.
Please install the missing packages using your Linux distribution Package Management tool.
Run:
yum install gtk2 atk cairo gcc-gfortran tcsh lsof tcl tk
[root@eosnode-1 iso]#
```
It may fail due to some package dependencies. 

**Install them using `yum install`**

`yum install gtk2 atk cairo gcc-gfortran tcsh lsof tcl tk`

Again run mlnxofedinstall script after dependent package installation. Install may upgrade firmware version of card as well
```
[root@eosnode-1 iso]# ./mlnxofedinstall
Logs dir: /tmp/MLNX_OFED_LINUX.11753.logs
General log file: /tmp/MLNX_OFED_LINUX.11753.logs/general.log
Verifying KMP rpms compatibility with target kernel...
This program will install the MLNX_OFED_LINUX package on your machine.
Note that all other Mellanox, OEM, OFED, RDMA or Distribution IB packages will be removed.
Those packages are removed due to conflicts with MLNX_OFED_LINUX, do not reinstall them.

Do you want to continue?[y/N]:y


Starting MLNX_OFED_LINUX-4.7-1.0.0.1 installation ...

Installing mlnx-ofa_kernel RPM
Preparing...                          ########################################
Updating / installing...
mlnx-ofa_kernel-4.7-OFED.4.7.1.0.0.1.g########################################
Configured /etc/security/limits.conf
Installing kmod-mlnx-ofa_kernel 4.7 RPM
Preparing...                          ########################################
kmod-mlnx-ofa_kernel-4.7-OFED.4.7.1.0.########################################
Installing mlnx-ofa_kernel-devel RPM
Preparing...                          ########################################
Updating / installing...
mlnx-ofa_kernel-devel-4.7-OFED.4.7.1.0########################################
Installing kmod-kernel-mft-mlnx 4.13.0 RPM
...
...
...
...
...
...  
Preparing...                          ########################################
mpitests_openmpi-3.2.20-e1a0676.47100 ########################################
Device (18:00.0):
        18:00.0 Ethernet controller: Mellanox Technologies MT27800 Family [ConnectX-5]
        Link Width: x16
        PCI Link Speed: 8GT/s

Device (18:00.1):
        18:00.1 Ethernet controller: Mellanox Technologies MT27800 Family [ConnectX-5]
        Link Width: x16
        PCI Link Speed: 8GT/s


Installation finished successfully.


Preparing...                          ################################# [100%]
Updating / installing...
   1:mlnx-fw-updater-4.7-1.0.0.1      ################################# [100%]

Added 'RUN_FW_UPDATER_ONBOOT=no to /etc/infiniband/openib.conf

Attempting to perform Firmware update...
Querying Mellanox devices firmware ...

Device #1:
----------

  Device Type:      ConnectX5
  Part Number:      MCX516A-CCA_Ax
  Description:      ConnectX-5 EN network interface card; 100GbE dual-port QSFP28; PCIe3.0 x16; tall bracket; ROHS R6
  PSID:             MT_0000000012
  PCI Device Name:  18:00.0
  Base GUID:        ec0d9a0300c150fc
  Base MAC:         ec0d9ac150fc
  Versions:         Current        Available
     FW             16.20.1010     16.26.1040
     PXE            3.5.0210       3.5.0803
     UEFI           N/A            14.19.0014

  Status:           Update required

---------
Found 1 device(s) requiring firmware update...

Device #1: Updating FW ...                                                                               Done

Restart needed for updates to take effect.
Log File: /tmp/MLNX_OFED_LINUX.11753.logs/fw_update.log
To load the new driver, run:
/etc/init.d/openibd restart
[root@eosnode-1 iso]#
```
**Restart the driver** 
```
[root@eosnode-1 iso]# /etc/init.d/openibd restart
Unloading HCA driver:                                      [  OK  ]
Loading HCA driver and Access Layer:                       [  OK  ]
[root@eosnode-1 iso]#
```
**Reboot the host if firmware update is done as part of driver installation**
```
[root@eosnode-1 iso]# reboot
```
**Check the ports’ mode is **Ethernet****, See the parameter  `link_layer`
```
[root@eosnode-1 ~]#  ibv_devinfo
hca_id: mlx5_1
        transport:                      InfiniBand (0)
        fw_ver:                         16.26.1040
        node_guid:                      ec0d:9a03:00c1:50fd
        sys_image_guid:                 ec0d:9a03:00c1:50fc
        vendor_id:                      0x02c9
        vendor_part_id:                 4119
        hw_ver:                         0x0
        board_id:                       MT_0000000012
        phys_port_cnt:                  1
        Device ports:
                port:   1
                        state:                  PORT_ACTIVE (4)
                        max_mtu:                4096 (5)
                        active_mtu:             1024 (3)
                        sm_lid:                 0
                        port_lid:               0
                        port_lmc:               0x00
                        link_layer:             Ethernet

hca_id: mlx5_0
        transport:                      InfiniBand (0)
        fw_ver:                         16.26.1040
        node_guid:                      ec0d:9a03:00c1:50fc
        sys_image_guid:                 ec0d:9a03:00c1:50fc
        vendor_id:                      0x02c9
        vendor_part_id:                 4119
        hw_ver:                         0x0
        board_id:                       MT_0000000012
        phys_port_cnt:                  1
        Device ports:
                port:   1
                        state:                  PORT_ACTIVE (4)
                        max_mtu:                4096 (5)
                        active_mtu:             1024 (3)
                        sm_lid:                 0
                        port_lid:               0
                        port_lmc:               0x00
                        link_layer:             Ethernet

[root@eosnode-1 ~]#
```
```
[root@eosnode-1 ~]#  ibv_devinfo | grep link_layer
                        link_layer:             Ethernet
                        link_layer:             Ethernet
[root@eosnode-1 ~]#
```
Run commands - `mst start` and `mst status -v`
```
[root@eosnode-1 ~]# mst start
Starting MST (Mellanox Software Tools) driver set
Loading MST PCI module - Success
Loading MST PCI configuration module - Success
Create devices
-W- Missing "lsusb" command, skipping MTUSB devices detection
Unloading MST PCI module (unused) - Success
```
```
[root@eosnode-1 ~]# mst status -v
MST modules:
------------
    MST PCI module is not loaded
    MST PCI configuration module loaded
PCI devices:
------------
DEVICE_TYPE             MST                           PCI       RDMA            NET                       NUMA
ConnectX5(rev:0)        /dev/mst/mt4119_pciconf0.1    18:00.1   mlx5_1          net-enp24s0f1             0  

ConnectX5(rev:0)        /dev/mst/mt4119_pciconf0      18:00.0   mlx5_0          net-enp24s0f0             0  

[root@eosnode-1 ~]#

```
Run the ibdev2netdev utility to see all the associations between the Ethernet devices and the IB devices/ports.
```
[root@eosnode-1 ~]#  ibdev2netdev
mlx5_0 port 1 ==> enp24s0f0 (Up)
mlx5_1 port 1 ==> enp24s0f1 (Up)
[root@eosnode-1 ~]#
```

# Reference links

**Cumulus Linux User Guide **

https://img-en.fs.com/file/user_manual/cumulus-linux-user-guide.pdf

**How To Install iperf and Test Mellanox Adapters Performance**

https://community.mellanox.com/s/article/howto-install-iperf-and-test-mellanox-adapters-performance

**Performance Tuning for Mellanox adapters**

hhttps://community.mellanox.com/s/article/performance-tuning-for-mellanox-adapters

**Lossless RoCE configuration for Mellanox switches**

https://community.mellanox.com/s/article/lossless-roce-configuration-for-spectrum-based-cumulus-switches-in-dscp-based-qos-mode--ver--3-6-x
