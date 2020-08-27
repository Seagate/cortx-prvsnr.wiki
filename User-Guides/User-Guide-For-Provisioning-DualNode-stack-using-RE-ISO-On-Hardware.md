# [**DEPRECATED**]
This doc is old-n-outdated and is maintained for reference purposes only

# Introduction
This page describes set-up of a basic Cortx dual-node configuration on hardware.

# Steps for single node installation on hardware

  Install CentOS (CentOS-7-x86_64-Minimal-1908.iso) on Hardware Node.

  ISO is available at http://mirrors.oit.uci.edu/centos/7.7.1908/isos/x86_64/CentOS-7-x86_64-Minimal-1908.iso

## Modify /etc/hosts entries on Hardware node
```
[root@srvnode-1 cortx-prvsnr]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

# Cluster
10.237.128.101 srvnode-1
10.237.128.101 s3.seagate.com sts.seagate.com iam.seagate.com srvnode-1

```
## Check hostname
Check if the hostname matches the hostname in command:  
$ `hostname -f`
If the hostname doesn't match the expected one, modify it using command:  
$ `hostnamectl set-hostname <fqdn>`  
E.g.  
$ `hostnamectl set-hostname srvnode-1.colo.seagate.com`

## Git clone latest Repo
```
#[root@srvnode-1 ]# cd /opt/seagate  
#rm -rf cortx-prvsnr  
#[root@srvnode-1 seagate]# git clone https://github.com/Seagate/cortx-prvsnr.git  
```
## Change to required branch
```
# git checkout -B main origin/main
```

~~## Verify default gateway~~  
  
>~~$ ip route | grep default~~  
>~~default via 10.237.64.1 dev eno1~~  
  
If not present, add using command:  
~~$ `route add default gw 10.237.128.1 dev ens33`~~

## Configure Mellanox switch interface
**Prerequisite:** 

Port connected Server Node are configured as 2x50G on switch and they are online and interfaces on server are in UP state.

## Assign Private IP to Mellanox interface
```
$  ip addr add 192.168.60.5 dev enp24s0f0
```
## Update ifcfg-\<interface\> file.
```
[root@srvnode-1 ~]# cat /etc/sysconfig/network-scripts/ifcfg-enp24s0f0
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=static
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPADDR=192.168.50.5
NETMASK=255.255.255.0
GATEWAY=192.168.50.1
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=enp24s0f0
UUID=cbaa3349-ee27-4c1e-a8f9-57aa6af90afe
DEVICE=enp24s0f0
ONBOOT=yes
[root@srvnode-1 ~]#
```

## Update cluster.sls
**Prerequisite :** 
Volumes created on storage and mapped to Server Node. 

Install device-mapper-multipath and Run mutltipath-ll to list device.
(https://www.thegeekdiary.com/how-to-install-and-configure-device-mapper-multipath-in-centos-rhel-67/)

**Provide data and metadata volume paths in format of** `/dev/disk/by-id/dm-name-mpath*`

**Each list (metadata devices, data devices) should have storage devices with the same size within the list**

e.g Meta Devices lit having all disks of size 50T and Data list with all disks having 100T

Refer EOS-1833 for more information on this.

#[root@srvnode-1 cortx-prvsnr]# cat pillar/components/cluster.sls
```
cluster:
  type: single                         # single/dual/cluster
  node_list:                        # List of nodes to be managed as part of this cluster
    - srvnode-1                     # minion ID for node-1
    # - srvnode-2                     # minion ID for node-2
  srvnode-1:                        # minion ID for node-1. Should match one from node_list above.
    fqdn: srvnode-1
    is_primary: true
    network:
      mgmt_if: eno1                # Management network interfaces for bonding
      data_if: enp24s0f0                # Management network interfaces for bonding
      gateway_ip: 10.237.64.1
    storage:
      metadata_device:              # Device for /var/mero and possibly SWAP
        - /dev/disk/by-id/dm-name-mpathb
        - /dev/disk/by-id/dm-name-mpathc
      data_devices:                 # Data device/LUN from storage enclosure
        - /dev/disk/by-id/dm-name-mpatha
        - /dev/disk/by-id/dm-name-mpathd
        - /dev/disk/by-id/dm-name-mpathe
        - /dev/disk/by-id/dm-name-mpathf

  # srvnode-2:                        # minion ID for node-2. Should match one from node_list above.
  #   fqdn: srvnode-2
  #   is_primary: false
  #   network:
  #     mgmt_if: mgmt0                # Management network interfaces for bonding
  #     data_if: data0                # Management network interfaces for bonding
  #     gateway_ip: 10.230.160.1
  #   storage:
  #     metadata_device:              # Device for /var/mero and possibly SWAP
  #       - /dev/sdb
  #     data_devices:                 # Data device/LUN from storage enclosure
  #       - /dev/sdc
  storage_enclosure:
    id: storage_node_1            # equivalent to fqdn for server node
    type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
    controller:
      type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
      primary_mc:
        ip: 10.237.67.58
        port: 80
      secondary_mc:
        ip: 10.237.67.59
        port: 80
      user: manage
      password: Seagate123$
```
## Setup Repo prior running salt commands
```
  yum clean all
  cd /opt/seagate/cortx/provisioner/
  /usr/bin/sh ./files/scripts/setup/bootstrap.sh
  salt-key -L
  cat /etc/salt/minion_id        -> make sure host entry in this file
  salt-key -A -y
  salt 'srvnode-1' test.ping
```
## Install components step by step
```
  # Execute these commands only on sevnode-1
  salt 'srvnode-1' state.apply components.misc.build_ssl_cert_rpms
  # For 2 node cluster, also run it separately on srvnode-2
  salt 'srvnode-2' state.apply components.misc.build_ssl_cert_rpms
  
  salt '*' state.apply components.system
  salt '*' state.apply components.system.storage
  salt '*' state.apply components.system.network
  salt '*' state.apply components.system.network.data.public
  salt '*' state.apply components.system.network.data.direct
  salt '*' state.apply components.misc_pkgs.rsyslog
  salt '*' state.apply components.system.firewall
  salt '*' state.apply components.system.logrotate
  salt '*' state.apply components.system.ntp

  salt '*' state.apply components.misc_pkgs.ssl_certs
  salt '*' state.apply components.ha.haproxy
  salt '*' state.apply components.misc_pkgs.openldap
  salt '*' state.apply components.misc_pkgs.rabbitmq
  salt '*' state.apply components.misc_pkgs.nodejs
  salt '*' state.apply components.misc_pkgs.elasticsearch
  salt '*' state.apply components.misc_pkgs.kibana
  salt '*' state.apply components.misc_pkgs.statsd

  # Only if dual node - Start
  salt 'srvnode-1' state.apply components.sync.software.openldap
  salt 'srvnode-2' state.apply components.sync.software.openldap
  salt 'srvnode-1' state.apply components.sync.software.rabbitmq
  salt 'srvnode-2' state.apply components.sync.software.rabbitmq
  # Only if dual node - End

  salt '*' state.apply components.lustre
  salt '*' state.apply components.motr
  salt '*' state.apply components.hare
  salt '*' state.apply components.s3server
  salt '*' state.apply components.sspl
  salt '*' state.apply components.csm
  
  # Bootstrap Node
  hctl bootstrap --mkfs /var/lib/hare/cluster.yaml

```

## If Haproxy found in Failed state
run below commands
```
setsebool -P haproxy_connect_any=1
systemctl restart s3authserver
systemctl restart haporoxy
```
