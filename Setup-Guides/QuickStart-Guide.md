[[_TOC_]]

# Prerequisites
*  [Prerequisites Steps](../Setup-Guides/Prerequisites)

# Single Node Setup
1. Install Provisioner CLI rpm (eos-prvsnr-cli)from from the eos release repo:   
http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful   
e.g.  
  $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/eos-prvsnr-cli-1.0.0-26_git1d0511b_el7.x86_64.rpm`  
**NOTE:** replace rpm with appropriate rpm file in above command.

1. Change directory to **/opt/seagate/eos-prvsnr/cli**  
    $ `cd /opt/seagate/eos-prvsnr/cli`

1. Execute setup-provisioner script  
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S`  
    **NOTE:** Check --help option in setup-provisioner for detailed usage information 
    
    4.1. Confirm whether the setup-provisioner has established the master-minion communication successfully:     
        `$ salt eosnode-1 test.ping`  
        eosnode-1:  
          True  
        It should return True for eosnode-1 as shown above. 

1. Install multipath and configure (if on Hardware)  
    **On Primary Node**
    1. $ `salt "*" pkg.install device-mapper-multipath`
    1. $ `salt "*" cmd.run "mpathconf --enable"`
    1. $ `salt "*" service.stop multipathd`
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
    1. $ `salt "*" cmd.run "multipath -F"`
    1. $ `salt "*" service.start multipathd`
    1. $ `multipath -ll|grep -B2 prio=50|grep mpath|sort -k2.2`    # For primary node (eosnode-1 storage list)
 
1. Scan SAS HBA:  
    $ `yum install sg3_utils -y`  
    $ `rescan-scsi-bus.sh`

1. Prepare the EOS deployment configuration file: ***cluster.sls***  
    e.g. hostname of eosnode, network interface for mgmt and data channels, disks for EOSCore, storage enclosure details etc.  
    * **Get disks to be used** Check which devices are attached to the system                                                                                        
    $ `lsblk`                 
    **NOTE:** Identify the disks to be used for metadata (/var/mero & SWAP) and for data storage and provide it in the cluster.sls  
    * Check network interfaces                                                                                                              
    $ `ip a`  
    **NOTES:**
      1. Identify the network interfaces to be used for mgmt and data channels.  
      1. If *data0* and *mgmt0* interfaces are not available on the system, any other interface name can also be provided e.g. *eth0* for *mgmt0* and *eno1* for *data0*.  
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
    * Update *cluster.sls* to provide above details.  
    $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
    **NOTE**: The reference template for single node can be seen at: `/opt/seagate/eos-prvsnr/pillar/components/samples/singlenode.cluster.sls`.  
    A sample *cluster.sls* for single node EOS deployment might look like this: 
    ```
    cluster:
      type: ees                           # single/ees/ecs
      node_list:
        - eosnode-1
        - eosnode-2
      eosnode-1:
        hostname: eosnode-1
        is_primary: true
        network:
          mgmt_nw:                  # Management network interfaces
            iface:
              - eth0
            ipaddr: 
            netmask: 255.255.255.0
          data_nw:                  # Data network interfaces
            iface: 
              - eth1
            ipaddr: 
            netmask: 255.255.255.0
          floating_ip:
          gateway_ip:               # Gateway IP of network
        storage:
          metadata_device:                # Device for /var/mero and possibly SWAP
            - /dev/sdb
          data_devices:                   # Data device/LUN from storage enclosure
            - /dev/sdc
      eosnode-2:
        hostname: eosnode-2
        is_primary: false
        network:
          mgmt_nw:                  # Management network interfaces
            iface:
              - eth0
            ipaddr: 
            netmask: 255.255.255.0
          data_nw:                  # Data network interfaces
            iface: 
              - eth1
            ipaddr: 
            netmask: 255.255.255.0
          floating_ip:
          gateway_ip:               # Gateway IP of network
        storage:
          metadata_device:                # Device for /var/mero and possibly SWAP
            - /dev/sdb
          data_devices:                   # Data device/LUN from storage enclosure
            - /dev/sdc
      storage_enclosure:
        id: storage_node_1            # equivalent to fqdn for server node
        type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
        controller:
          type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
          primary_mc:
            ip: 127.0.0.1
            port: 80
          secondary_mc:
            ip: 127.0.0.1
            port: 80
          user: user
          password: 'passwd'
    ```
    _NOTE: Values above should be based on target primary/secondary node and leave any other values intact_  
    **NOTE:** If above details are not provided correctly the cluster deployment might fail.  

1. Provide target build for EOS components.  
  By defualt the target build is last_successful, it is mentioned in the release.sls file as shown below   
  ```  
  $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls  
  eos_release:
        target_build: integration/centos-7.7.1908/last_successful  
  ```  
  If you want to change the target build, update this file to provide the build of your choice against *target_build* field in this file  

1.  Update pillar data  
    `salt "*" saltutil.refresh_pillar`

1. Deploy the single node cluster using `deploy-eos` command  
$ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -S`

1. Bootstrap the cluster using `bootstrap-eos` command 
$ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos -S`

# Dual Node Setup 
1. Identify the Primary node for setup  

1. Install CLI rpm from http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/. E.g.  
    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/eos-prvsnr-cli-1.0.0-26_git1d0511b_el7.x86_64.rpm`

1. Change directory to **/opt/seagate/eos-prvsnr/cli**  
    $ `cd /opt/seagate/eos-prvsnr/cli`  

1. Establish ssh passwordless communication between the nodes  
    On node1:  
    $ `ssh-keygen`  
    $ `ssh-copy-id <node2>`  
    On node2:  
    $ `ssh-keygen`  
    $ `ssh-copy-id <node1>`  

1. Prepare ssh_config_file **on primary node**  
    ssh config file should only mention about the remote nodes.  
    Since we are doing this on primary nodes,
    **only the details of second node needs to be provided in ssh config file**.  
    
    Here is the sample ssh config file where hostname of node2 is *eosdemo-151.mero.colo.seagate.com*:  
    
    **NOTE**: For most of the times you just need to update the HostName in this sample file, rest of the things can be kept as is (unless you are very sure about those options).  
    ```
    $ cat /opt/seagate/eos-prvsnr/ssh_config  
    Host eosnode-1
      HostName <Node1 or IP>
      User root
      UserKnownHostsFile /dev/null
      StrictHostKeyChecking no
      IdentityFile /root/.ssh/id_rsa
      IdentitiesOnly yes

    Host eosnode-2
      HostName <Node2 or IP>
      User root
      UserKnownHostsFile /dev/null
      StrictHostKeyChecking no
      IdentityFile /root/.ssh/id_rsa
      IdentitiesOnly yes
    ```  
    
    Confirm the ssh_config_file is correct by passing it to ssh command to the second node:      
    $ `ssh -F /opt/seagate/eos-prvsnr/ssh_config eosdemo-151.mero.colo.seagate.com`  
    This should work fine without asking any password or yes/no input for key addition.  

1. Execute setup-provisioner script  
    * Check --help option in setup-provisioner for usage information  
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --help`    
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -F /opt/seagate/eos-prvsnr/ssh_config_file -v`                            
    ~~**Note**: if setup_provisioner couldn't establish the master-minion configuration, check if the firewall is    
          disabled, if so, enable it and open the ports required for salt~~
    ~~* Check if firewall service is started, if not start the service~~  
    ~~$ `systemctl status firewalld`~~                                                 
    ~~$ `systemctl start firewalld`~~  
    ~~* Open firewall port for Salt~~    
    ~~$ `firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent`~~  
    ~~$ `firewall-cmd --reload`~~  

1. Scan SAS HBA (run only on hardware):  
    $ `yum install sg3_utils -y`  
    $ `rescan-scsi-bus.sh`

1. Install multipath and configure (if on Hardware)  
    **On Primary Node**
    1. $ `salt "*" pkg.install device-mapper-multipath`
    1. $ `salt "*" cmd.run "mpathconf --enable"`
    1. $ `salt "*" service.stop multipathd`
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
    1. $ `scp -F /opt/seagate/eos-prvsnr/ssh_config /etc/multipath.conf eosnode-2:/etc/multipath.conf`
    1. $ `salt "*" cmd.run "multipath -F"`
    1. $ `salt "*" service.start multipathd`
    1. $ `multipath -ll|grep -B2 prio=50|grep mpath|sort -k2.2`    # For primary node (eosnode-1 storage list)
    1. $ `multipath -ll|grep -B2 prio=10|grep mpath|sort -k2.2`    # For non-primary node (eosnode-2 storage list)

1. Update ***cluster.sls*** file (config pillar file for Salt provisioner)  
    * Check which devices are attached  
    $ `lsblk`
    
    * Check ethernet interface  
    $ `ip a`  
    $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
    
1. Prepare the EOS deployment configuration file: ***cluster.sls***  
    
    **NOTES:**
      1. Identify the network interfaces to be used for mgmt and data channels.  
      1. If *data0* and *mgmt0* interfaces are not available on the system, any other interface name can also be provided e.g. *eth0* for *mgmt0* and *eno1* for *data0*.  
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
    * Update *cluster.sls* to provide above details.    
    $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`    
    **NOTE**: The reference template for single node can be seen at: `/opt/seagate/eos-prvsnr/pillar/components/samples/ees.cluster.sls`.    
    A sample *cluster.sls* for single node EOS deployment might look like this:   
    ```  
    cluster:  
      type: ees                           # single/ees/ecs  
      node_list:  
        - eosnode-1  
        - eosnode-2  
      eosnode-1:  
        hostname: eosnode-1  
        is_primary: true  
        network:  
          mgmt_nw:                  # Management network interfaces  
            iface:  
              - eth0  
            ipaddr:   
            netmask: 255.255.255.0  
          data_nw:                  # Data network interfaces  
            iface:   
              - eth1  
            ipaddr:   
            netmask: 255.255.255.0  
          floating_ip:  
          gateway_ip:               # Gateway IP of network  
        storage:  
          metadata_device:                # Device for /var/mero and possibly SWAP  
            - /dev/sdb  
          data_devices:                   # Data device/LUN from storage enclosure  
            - /dev/sdc  
      eosnode-2:  
        hostname: eosnode-2  
        is_primary: false  
        network:  
          mgmt_nw:                  # Management network interfaces  
            iface:  
              - eth0  
            ipaddr:   
            netmask: 255.255.255.0  
          data_nw:                  # Data network interfaces  
            iface:   
              - eth1  
            ipaddr:   
            netmask: 255.255.255.0  
          floating_ip:  
          gateway_ip:               # Gateway IP of network  
        storage:  
          metadata_device:                # Device for /var/mero and possibly SWAP  
            - /dev/sdb  
          data_devices:                   # Data device/LUN from storage enclosure  
            - /dev/sdc  
      storage_enclosure:  
        id: storage_node_1            # equivalent to fqdn for server node  
        type: 5U84                    # Type of enclosure. E.g. 5U84/PODS  
        controller:  
          type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati   
          primary_mc:  
            ip: 127.0.0.1  
            port: 80  
          secondary_mc:  
            ip: 127.0.0.1  
            port: 80  
          user: user  
          password: 'passwd'  
    ```  
    _NOTE: Values above should be based on target primary/secondary node and leave any other values intact_  
    **NOTE:** If above details are not provided correctly the cluster deployment might fail.    
    _NOTE: Values above should be based on target primary/secondary node and leave any other values intact_    

1. Provide target build for EOS components.  
    By defualt the target build is last_successful, it is mentioned in the release.sls file as shown below  

    ```  
    $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls  
    eos_release:
          target_build: integration/centos-7.7.1908/last_successful  
    ```  
    
    If you want to change the target build, update this file to provide the build of your choice against *target_build* field in this file  
    **NOTE:** Provide it only on the node1 (primary node)  

1. Setup Network  
    $ `salt '*' state.apply components.system.network`  
  
1. Deploy Cluster using script `deploy-eos`  
    $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos`

1. Bootstrap Cluster using script `bootstrap-eos`  
    $ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos`

1. Check cluster status using command `hctl status`
    ```
    [root@sm20-r22 ~]# hctl status
    Profile: 0x7000000000000001:0x59
    Data Pools:
        0x6f00000000000001:0x5a
    Services:
        sm20-r22  (RC)
        [started   ] hax                  0x7200000000000001:0x6         172.19.22.20@o2ib:12345:1:1
        [started   ] confd                0x7200000000000001:0x9         172.19.22.20@o2ib:12345:2:1
        [started   ] ioservice            0x7200000000000001:0xc         172.19.22.20@o2ib:12345:2:2
        [started   ] s3server             0x7200000000000001:0x22        172.19.22.20@o2ib:12345:3:1
        [started   ] s3server             0x7200000000000001:0x25        172.19.22.20@o2ib:12345:3:2
        [started   ] s3server             0x7200000000000001:0x28        172.19.22.20@o2ib:12345:3:3
        [started   ] s3server             0x7200000000000001:0x2b        172.19.22.20@o2ib:12345:3:4
        sm21-r22
        [started   ] hax                  0x7200000000000001:0x31        172.19.22.21@o2ib:12345:1:1
        [started   ] confd                0x7200000000000001:0x34        172.19.22.21@o2ib:12345:2:1
        [started   ] ioservice            0x7200000000000001:0x37        172.19.22.21@o2ib:12345:2:2
        [started   ] s3server             0x7200000000000001:0x4d        172.19.22.21@o2ib:12345:3:1
        [started   ] s3server             0x7200000000000001:0x50        172.19.22.21@o2ib:12345:3:2
        [started   ] s3server             0x7200000000000001:0x53        172.19.22.21@o2ib:12345:3:3
        [started   ] s3server             0x7200000000000001:0x56        172.19.22.21@o2ib:12345:3:4
    ```  
  
# References
## CLI Help   
*  http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI
