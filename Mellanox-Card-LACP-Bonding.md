[[_TOC_]]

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
Preparing...                          ########################################
kmod-kernel-mft-mlnx-4.13.0-1.rhel7u5 ########################################
Installing knem RPM
Preparing...                          ########################################
Updating / installing...
knem-1.1.3.90mlnx1-OFED.4.6.2.0.8.1.g8########################################
Installing kmod-knem 1.1.3.90mlnx1 RPM
Preparing...                          ########################################
kmod-knem-1.1.3.90mlnx1-OFED.4.6.2.0.8########################################
Installing kmod-iser 4.7 RPM
Preparing...                          ########################################
kmod-iser-4.7-OFED.4.7.1.0.0.1.g1c4bf4########################################
Installing kmod-srp 4.7 RPM
Preparing...                          ########################################
kmod-srp-4.7-OFED.4.7.1.0.0.1.g1c4bf42########################################
Installing kmod-isert 4.7 RPM
Preparing...                          ########################################
kmod-isert-4.7-OFED.4.7.1.0.0.1.g1c4bf########################################
Installing kmod-rshim 1.8 RPM
Preparing...                          ########################################
kmod-rshim-1.8-0.g463f780.rhel7u5     ########################################
Installing mpi-selector RPM
Preparing...                          ########################################
Updating / installing...
mpi-selector-1.0.3-1.47100            ########################################
Installing user level RPMs:
Preparing...                          ########################################
ofed-scripts-4.7-OFED.4.7.1.0.0       ########################################
Preparing...                          ########################################
libibverbs-41mlnx1-OFED.4.7.0.0.2.4710########################################
Preparing...                          ########################################
libibverbs-devel-41mlnx1-OFED.4.7.0.0.########################################
Preparing...                          ########################################
libibverbs-devel-static-41mlnx1-OFED.4########################################
Preparing...                          ########################################
libibverbs-utils-41mlnx1-OFED.4.7.0.0.########################################
Preparing...                          ########################################
libmlx4-41mlnx1-OFED.4.5.0.0.3.47100  ########################################
Preparing...                          ########################################
libmlx4-devel-41mlnx1-OFED.4.5.0.0.3.4########################################
Preparing...                          ########################################
libmlx5-41mlnx1-OFED.4.7.0.3.3.47100  ########################################
Preparing...                          ########################################
libmlx5-devel-41mlnx1-OFED.4.7.0.3.3.4########################################
Preparing...                          ########################################
librxe-41mlnx1-OFED.4.4.2.4.6.47100   ########################################
Preparing...                          ########################################
librxe-devel-static-41mlnx1-OFED.4.4.2########################################
Preparing...                          ########################################
libibcm-41mlnx1-OFED.4.1.0.1.0.47100  ########################################
Preparing...                          ########################################
libibcm-devel-41mlnx1-OFED.4.1.0.1.0.4########################################
Preparing...                          ########################################
libibumad-43.1.1.MLNX20190905.1080879-########################################
Preparing...                          ########################################
libibumad-devel-43.1.1.MLNX20190905.10########################################
Preparing...                          ########################################
libibumad-static-43.1.1.MLNX20190905.1########################################
Preparing...                          ########################################
libibmad-5.4.0.MLNX20190423.1d917ae-0.########################################
Preparing...                          ########################################
libibmad-devel-5.4.0.MLNX20190423.1d91########################################
Preparing...                          ########################################
libibmad-static-5.4.0.MLNX20190423.1d9########################################
Preparing...                          ########################################
ibsim-0.7mlnx1-0.11.g85c342b.47100    ########################################
Preparing...                          ########################################
ibacm-41mlnx1-OFED.4.3.3.0.0.47100    ########################################
Preparing...                          ########################################
librdmacm-41mlnx1-OFED.4.7.0.3.3.47100########################################
Preparing...                          ########################################
librdmacm-utils-41mlnx1-OFED.4.7.0.3.3########################################
Preparing...                          ########################################
librdmacm-devel-41mlnx1-OFED.4.7.0.3.3########################################
Preparing...                          ########################################
opensm-libs-5.5.0.MLNX20190923.1c78385########################################
Preparing...                          ########################################
opensm-5.5.0.MLNX20190923.1c78385-0.1.########################################
Preparing...                          ########################################
opensm-devel-5.5.0.MLNX20190923.1c7838########################################
Preparing...                          ########################################
opensm-static-5.5.0.MLNX20190923.1c783########################################
Preparing...                          ########################################
dapl-2.1.10mlnx-OFED.3.4.2.1.0.47100  ########################################
Preparing...                          ########################################
dapl-devel-2.1.10mlnx-OFED.3.4.2.1.0.4########################################
Preparing...                          ########################################
dapl-devel-static-2.1.10mlnx-OFED.3.4.########################################
Preparing...                          ########################################
dapl-utils-2.1.10mlnx-OFED.3.4.2.1.0.4########################################
Preparing...                          ########################################
perftest-4.4-0.8.g7af08be.47100       ########################################
Preparing...                          ########################################
multiperf-3.0-0.13.gcdaa426.47100     ########################################
Preparing...                          ########################################
mstflint-4.13.0-1.41.g4e8819c.47100   ########################################
Preparing...                          ########################################
mft-4.13.0-102                        ########################################
Preparing...                          ########################################
srptools-41mlnx1-5.47100              ########################################
Preparing...                          ########################################
infiniband-diags-5.4.0.MLNX20190908.5f########################################
Preparing...                          ########################################
ibutils2-2.1.1-0.110.MLNX20190922.gd4e########################################
Preparing...                          ########################################
ibutils-1.5.7.1-0.12.gdcaeae2.47100   ########################################
Preparing...                          ########################################
cc_mgr-1.0-0.44.MLNX20190923.g5aec6dc.########################################
Preparing...                          ########################################
dump_pr-1.0-0.40.MLNX20190923.g5aec6dc########################################
Preparing...                          ########################################
ar_mgr-1.0-0.45.MLNX20190923.g5aec6dc.########################################
Preparing...                          ########################################
ibdump-5.0.0-3.47100                  ########################################
Preparing...                          ########################################
infiniband-diags-compat-5.4.0.MLNX2019########################################
Preparing...                          ########################################
qperf-0.4.9-9.47100                   ########################################
Preparing...                          ########################################
mxm-3.7.3112-1.47100                  ########################################
Preparing...                          ########################################
ucx-1.7.0-1.47100                     ########################################
Preparing...                          ########################################
ucx-devel-1.7.0-1.47100               ########################################
Preparing...                          ########################################
sharp-2.0.0.MLNX20190922.a9ebf22-1.471########################################
Preparing...                          ########################################
ucx-cma-1.7.0-1.47100                 ########################################
Preparing...                          ########################################
ucx-ib-1.7.0-1.47100                  ########################################
Preparing...                          ########################################
ucx-ib-cm-1.7.0-1.47100               ########################################
Preparing...                          ########################################
ucx-rdmacm-1.7.0-1.47100              ########################################
Preparing...                          ########################################
ucx-knem-1.7.0-1.47100                ########################################
Preparing...                          ########################################
hcoll-4.4.2938-1.47100                ########################################
Preparing...                          ########################################
openmpi-4.0.2rc3-1.47100              ########################################
Preparing...                          ########################################
mlnx-ethtool-5.1-1.47100              ########################################
Preparing...                          ########################################
mlnx-iproute2-5.2.0-1.47100           ########################################
Preparing...                          ########################################
mlnxofed-docs-4.7-1.0.0.1             ########################################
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