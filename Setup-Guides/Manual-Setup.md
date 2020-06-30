[[_TOC_]]

# ⚠️ This is not the page you are looking for

Most users will want to read [Dual Node Setup on Hardware][dual-node-setup]
section of the \[not-so-\][QuickStart Guide][] instead.  The instructions there
use Provisioner CLI scripts (`setup-provisioner`, `deploy-eos`, etc.)
to deploy the cluster.  The [QuickStart Guide][] page is better maintained
and is more likely to reflect the latest changes in Provisioner.

This page provides instructions on how to install individual EOS
components using Salt commands without Provisioner CLI scripts.
The information on this page might be useful for debugging purposes or
in case anyone wants to teardown/install a specific component.
The Salt commands mentioned here will eventually get incorporated into
one of the Provisioner CLI scripts.

[QuickStart Guide]: ../Setup-Guides/QuickStart-Guide
[dual-node-setup]: ../Setup-Guides/QuickStart-Guide#dual-node-setup-on-hardware

# Prerequisites

* [Prerequisites Steps](../Setup-Guides/Prerequisites)                                                       

# Setup Steps            
1.  Install and setup Git on the target node
1.  Point to the supported YUM repos.  
    *Ref: http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/tree/master/files/etc/yum.repos.d*  
    **NOTE: Any repos not mentioned at above location should be removed.**  
1.  Clean yum database  
    $ `yum clean all`  
    $ `rm -rf /var/cache/yum`  
    ***Note**: You might be required to downgrade a few packages (like glibc and dependencies), in case there are setup issues.*
1.  Update hostname:  
    $ `hostnamectl set-hostname <hostname>`
1.  Install Provisioner CLI rpm (eos-prvsnr-cli) from the eos release repo on all nodes to be provisioned (requied to setup passwordless `ssh` communication):  
http://ci-storage.mero.colo.seagate.com/releases/eos/integration/rhel-7.7.1908/7/last_successful  
    e.g.  
    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/rhel-7.7.1908/last_successful/eos-prvsnr-cli-1.0.0-10_gitd2bb181_el7.x86_64.rpm`  
1.  Modify contents of file `/root/.ssh/config` on primary node as suggested below:
    ```
    Host srvnode-1 <node-1 hostname> <node-1 fqdn>
        HostName <node-1 hostname or mgmt IP>
        User root
        UserKnownHostsFile /dev/null
        StrictHostKeyChecking no
        IdentityFile /root/.ssh/id_rsa_prvsnr
        IdentitiesOnly yes

    Host srvnode-2 <node-2 hostname> <node-2 fqdn>
        HostName <node-2 hostname or mgmt IP>
        User root
        UserKnownHostsFile /dev/null
        StrictHostKeyChecking no
        IdentityFile /root/.ssh/id_rsa_prvsnr
        IdentitiesOnly yes
    ```
    Copy `/root/.ssh/config` to other nodes
1.  Install Provisioner rpm (eos-prvsnr) from the eos release repo:  
http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful  
    e.g. $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/rhel-7.7.1908/last_successful/eos-prvsnr-1.0.0-10_gitd2bb181_el7.x86_64.rpm`  

    **NOTE:** replace rpm with appropriate rpm file in above command.
1.  Install SaltStack:  
    $ `yum install -y salt-master salt-minion`  
1.  Copy Salt config files:  
```
$ cp /opt/seagate/eos-prvsnr/files/etc/salt/master /etc/salt/master
$ cp /opt/seagate/eos-prvsnr/files/etc/salt/minion /etc/salt/minion
```
1.  Setup minion_id  
    $ `vim /etc/salt/minion_id`  
    ***NOTE**: Minion id for first node is `srvnode-1`. For subsequent nodes it would be `srvnode-n`, where n is the node count.  
    E.g. srvnode-2 for second node and so on.*  
1.  Set salt-master fqdn in `/etc/salt/minion`  
    ```
    # Set the location of the salt master server. If the master server cannot be
    # resolved, then the minion will fail to start.
    master: srvnode-1                   # <== Change this value to match salt-master fqdn
    ```
1.  Restart Salt Minion:  
    $ `systemctl restart salt-minion`  
    $ `systemctl restart salt-master`    
1.  Register node into salt-master  
    $ `salt-key -L`  
    $ `salt-key -A -y`  
1.  Rescan SAS HBA:  
    $ `yum install sg3_utils -y`  
    $ `rescan-scsi-bus.sh`
1. Install multipath and configure (if on Hardware)  
    **On each node**
    1. $ `yum install -y device-mapper-multipath`
    1. $ `mpathconf --enable`
    1. $ `systemctl stop multipathd`
    1. Update `/etc/multipath.conf` with  
    ```
    defaults {
        polling_interval 10
        max_fds 8192
        user_friendly_names yes
        find_multipaths yes
    }

    devices {
        device {
            vendor "SEAGATE"
            product "*"
            path_grouping_policy group_by_prio
            uid_attribute "ID_SERIAL"
            prio alua
            path_selector "service-time 0"
            path_checker tur
            hardware_handler "1 alua"
            failback immediate
            rr_weight uniform
            rr_min_io_rq 1
            no_path_retry 18
        }
    }
    blacklist {
    }
    ```
    1. $ `systemctl start multipathd`
    1. $ `multipath -ll|grep -B2 prio=50|grep mpath|sort -k2.2`  

1.  Identify and register list of storage SCSI devices with Provisioner  
    1.  Select device list for eosnode-1 (use command below to identify the nodes):  
        $ `multipath -ll|grep mpath|sort -k2.2`  
        Sample:  
        ```
        storage:
          metadata_device:              # Device for /var/mero and possibly SWAP
            - /dev/disk/by-id/dm-name-mpathaa
          data_devices:                 # Data device/LUN from storage enclosure
            - /dev/disk/by-id/dm-name-mpathab
            - /dev/disk/by-id/dm-name-mpathac
            - /dev/disk/by-id/dm-name-mpathad
            - /dev/disk/by-id/dm-name-mpathae
            - /dev/disk/by-id/dm-name-mpathaf
            - /dev/disk/by-id/dm-name-mpathag
            - /dev/disk/by-id/dm-name-mpathah
         ```  
    1.  Repeat for other nodes  
    1.  Update network interfaces, netmask and gateway under section  
        ```
        network:
          mgmt_nw:                  # Management network interfaces
            iface:
              - eno1
              - eno2
            ipaddr: 
            netmask: 
          data_nw:                  # Data network interfaces
            iface: 
              - enp175s0f0
              - enp175s0f0
            ipaddr: 172.19.10.101
            netmask: 255.255.255.0
          gateway_ip: 10.230.160.1              # Gateway IP of network
        ```  
        If you find bond0 already configured, just update the interfaces as below  
        ```
        network:
          mgmt_nw:                  # Management network interfaces
            iface:
              - eno1
            ipaddr: 
            netmask: 
          data_nw:                  # Data network interfaces
            iface: 
              - bond0
            ipaddr:
            netmask: 255.255.255.0
          gateway_ip: 10.230.160.1              # Gateway IP of network
        ```  
        Update both sections for ees cluster
    1.  Update **/opt/seagate/eos-prvsnr/pillar/components/cluster.sls**  
        ```
        cluster:  
            cluster_ip: 172.19.220.10         <------------ Update with static ip for public data network provided by infra team  
            type: ees                           # single/ees/ecs  
            mgmt_vip:                          <------------ Update with static ip for public network provided by infra team 
            node_list:  
                - srvnode-1  
                - srvnode-2  
            eosnode-1:  
              hostname: sm10-r20.pun.seagate.com  # setup-provisioner fills this
              is_primary: true  
              bmc:
                  ip: <BMC_IP>              <--- Autoupdates, so change only if requried
                  user: <BMC_User>          <--- Update with BMC User if required
                  secret: <BMC_Secret>      <--- Update with BMC Password if required
              network:  
                  pvt_nw_addr: 192.168.0.0  # Do not change 
                  # Parameter is used to configure management network interface if no DHCP is set up.
                  nw_search: pun.seagate.com  <----- Default for Pune lab. Change if needed. For LCO lab use colo.seagate.com.
                  mgmt_nw:                  # Management network interfaces  
                      iface:  
                      - eno1              <--------- Provide interface identified for mgmt network.  
                      ipaddr:               <----------- Can be left blank if it's DHCP
                      netmask: 255.255.0.0  <----------- Can be updated depending on IP address.
                  data_nw:                  # Data network interfaces  
                      iface:   
                      - enp175s0f0         <--------------- first data network interface name  
                      - enp175s0f1         <--------------- second data network interface name
                      ipaddr: 172.19.20.10   <----------- if DHCP is not enabled, put in the public data nw static IP received from infra team
                      netmask: 255.255.0.0   <----------- Can be updated depending on IP address.
                      roaming_ip:               # Keep blank will be populated by provisioner  
                      gateway_ip: null         # Gateway IP of network, leave it default value
        ```  
    1.  Update **/opt/seagate/eos-prvsnr/pillar/components/storage_enclosure.sls**  
        ```
        storage_enclosure:
          id: storage_node_1            # equivalent to fqdn for server node
          type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
          controller:
            type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
            primary_mc:
              ip: 10.0.0.2    <-------- ip address of controller A (if without in-band)
              port: 80
            secondary_mc:
              ip: 10.0.0.3    <-------- ip address of controller B (if without in-band)
              port: 80
            user: manage          <-------- Controller access user
            secret: '!passwd'     <-------- Controller access secret
        ```
    1.  Update **/opt/seagate/eos-prvsnr/pillar/components/release.sls**  
    1.  Update pillar data  
        `salt "*" saltutil.refresh_pillar`

# Use Salt to Provision EOS Components

1. Setup System  
    $ `salt '*' state.apply components.system`  
1. Setup Storage  
    $ `salt '*' state.apply components.system.storage`  
1. Setup Network (If bond0 absent)  
    $ `salt '*' state.apply components.system.network`  
1. Setup 3rd party components  
    1. Build SSL certs rpm package for S3server  
    $ `salt '*' state.apply components.misc_pkgs.build_ssl_cert_rpms`  
    1. Setup Corosync-Pacemaker  
    $ `salt 'srvnode-2' state.apply components.ha.corosync-pacemaker`  
    $ `salt 'srvnode-1' state.apply components.ha.corosync-pacemaker`  
    1. Setup Rsyslog  
    $ `salt '*' state.apply components.misc_pkgs.rsyslog`  
    1. Setup ElasticSearch  
    $ `salt '*' state.apply components.misc_pkgs.elasticsearch`
    1. Setup HAProxy  
    $ `salt '*' state.apply components.ha.haproxy`  
    1. Setup OpenLDAP  
    $ `salt '*' state.apply components.misc_pkgs.openldap`  
    ~~1. Setup Consul  
    $ `salt '*' state.apply components.misc_pkgs.consul`~~  
    1. Setup Kibana  
    $ `salt '*' state.apply components.misc_pkgs.kibana`  
    1. Setup node.js  
    $ `salt '*' state.apply components.misc_pkgs.nodejs`  
    1. Setup RabbitMQ  
    $ `salt 'srvnode-1' state.apply components.misc_pkgs.rabbitmq`  
    $ `salt 'srvnode-2' state.apply components.misc_pkgs.rabbitmq`  
    1. Setup statsd  
    $ `salt '*' state.apply components.misc_pkgs.statsd`  

1. Setup IO path components
    1. Setup Lustre Client  
    $ `salt '*' state.apply components.misc_pkgs.lustre`  
    1. Setup EOS Core  
    $ `salt '*' state.apply components.motr`  
    1. Setup S3Server  
    $ `salt '*' state.apply components.s3server`  
    1. Setup Hare  
    $ `salt 'srvnode-2' state.apply components.hare`  
    $ `salt 'srvnode-1' state.apply components.hare`  
    $ `salt '*' state.apply components.ha.ees_ha`  
    1. Bootstrap cluster  
    $ `salt '*' state.apply components.post_setup`  
    1. Check cluster status  
    ```
    $ hctl status  
     Profile: 0x7000000000000001:0x22
     Data Pools:
      0x6f00000000000001:0x23
      Services:
          eos-demo-0283.mero.colo.seagate.com  (RC)
          [started   ] hax                  0x7200000000000001:0x6         10.230.162.160@tcp:12345:1:1  
          [started   ] confd                0x7200000000000001:0x9         10.230.162.160@tcp:12345:2:1  
          [started   ] ioservice            0x7200000000000001:0xc         10.230.162.160@tcp:12345:2:2  
          [started   ] s3server             0x7200000000000001:0x16        10.230.162.160@tcp:12345:3:1  
          [started   ] s3server             0x7200000000000001:0x19        10.230.162.160@tcp:12345:3:2  
          [started   ] s3server             0x7200000000000001:0x1c        10.230.162.160@tcp:12345:3:3  
          [started   ] s3server             0x7200000000000001:0x1f        10.230.162.160@tcp:12345:3:4  
    ```
1. Setup Management Stack
    1. Setup SSPL  
    $ `salt '*' state.apply components.sspl`  
    1. Setup CSM  
    $ `salt '*' state.apply components.csm`  

The setup is now ready. To validate the setup please refer to [Sanity Tests](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Sanity-Testing) page.
