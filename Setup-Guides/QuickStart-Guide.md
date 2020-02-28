[[_TOC_]]

# Prerequisites
*  [Prerequisites Steps](../Setup-Guides/Prerequisites)

**NOTE**:
**Known Issue 1**:  
```
minion fail to contact master.  
The real cause of this is unknown as this is not a consistent issue. Possibly network blip causes it. As a resolution try executing deploy-eos at least twice to confirm the issue
```

# Dual Node Setup 
1.  Identify the Primary node for setup  
  
1.  Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo **on both nodes**:   
  $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  
    This command will install provisioner RPM from last_successful build
    
    **Note** : For specific build install, use RPM from specific build . 
           e.g. To install provisioner-cli rpm from build no 786 run 
                $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/786/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/786/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  

   
1.  Modify contents of file `/root/.ssh/config` on primary node as suggested below:

    ```
    Host eosnode-1 <node-1 hostname> <node-1 fqdn>
        HostName <node-1 hostname or mgmt IP>
        User root
        UserKnownHostsFile /dev/null
        StrictHostKeyChecking no
        IdentityFile /root/.ssh/id_rsa_prvsnr
        IdentitiesOnly yes

    Host eosnode-2 <node-2 hostname> <node-2 fqdn>
        HostName <node-2 hostname or mgmt IP>
        User root
        UserKnownHostsFile /dev/null
        StrictHostKeyChecking no
        IdentityFile /root/.ssh/id_rsa_prvsnr
        IdentitiesOnly yes
    ```
    
    Copy `/root/.ssh/config` to other node(s)  
    $ `scp /root/.ssh/config eosnode-2:/root/.ssh/config`

1.  Execute setup-provisioner script  
    * Setup provisioner on Primary node of EES cluster using command  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -F /root/.ssh/config -v`  
    * If required, check --help option in setup-provisioner for usage information  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --help`    
    * Setup provisioner by default install the last_successfull build of eos-provisioner rpm.  
```
If the last_successful is not the desired build of provisioner then the build can be overridden by following option.  
e.g. if eos-provisioner rpm is to be installed from 760 integration build, run:  
      $ `./setup-provisioner -F ssh_conf_file <other optons if needed> 'integration/centos-7.7.1908/760'`  
```  

1.  Install multipath and configure (if provisioning Hardware)  
    The following command should:  
    1.  Rescan SCSI devices
    1.  Setup multipath
    1.  Add storage devices based on affinity (prio=50, prio=10) to **cluster.sls** file  
    
    $ `salt "*" state.apply components.system.storage.multipath`  
    
    **NOTE**: Checklist  
    * [ ]  Ensure volumes are created on storage and are available for multipath config
    * [ ]  Ensure SAS cabling is in place and functional

```
As a temp fix for [EOS-5769](https://jts.seagate.com/browse/EOS-5769), disable firewall on both nodes using command:
$ salt "*" service.stop firewalld
$ salt "*" service.disable firewalld
```

1. Prepare the EOS deployment configuration file: **cluster.sls**  
    ```
    WIP:  
    1. Auto-update hostname in /opt/seagate/eos-prvsnr/pillar/components/cluster.sls 
    2. Auto-update section ['cluster']['storage_enclosure'] once inband is setup between server and storage.
    3. Freeze section ['cluster']['eosnode-1']['network'] to use mgmt0 and data0 established using kickstart
    ```

    E.g. hostname of eosnode, network interface for mgmt and data channels, storage enclosure details etc.  
    
      *  Check network interfaces
          *  To get interfaces  
              $ `ip a`  
          *  TO get route (gateway) info  
              $ `ip r`  
              ```
              [root@eos-democ-197 /]# ip r
              default via 10.230.160.1 dev eth0 proto dhcp metric 100 
              10.230.160.0/21 dev eth0 proto kernel scope link src 10.230.161.141 metric 100 
              192.168.0.0/24 dev eth1 proto kernel scope link src 192.168.0.194 metric 101
              ```

          **NOTE:**  
          *  Identify the network interfaces to be used for mgmt and data channels.  
          *  If *data0* and *mgmt0* interfaces are not available on the system, any other interface name can also be provided e.g. *eth0* for *mgmt0* and *eth1* for *data0*.  
        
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
          Update both sections (eosnode-1, eosnode-2) for EES cluster
  
      1.  Update *cluster.sls* to provide above details  
          $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  

          **NOTE**: The reference template for single node can be seen at:  
                    `/opt/seagate/eos-prvsnr/pillar/components/samples/ees.cluster.sls`  
      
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
          **NOTE**: Values above should be based on target primary/secondary node and leave any other values intact. Failing to provide these details correctly  may result in cluster deployment failure.  

1. Provide target build for EOS components.  
    By defualt the target build is last_successful, it is mentioned in the release.sls file as shown below  

    ```  
    $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls  
    eos_release:
          target_build: integration/centos-7.7.1908/last_successful  
    ```  
    
    If you want to change the target build, update this file to provide the build of your choice against *target_build* field in this file  
    **NOTE:** Provide it only on the node1 (primary node)  
    
    ```
    WIP:
      Release parameter would be accepted as CLI argument for setup-provisioner script as:
      sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S --release <build_number>

      In near future, the repos would be mounted to the node as iso files.
    ```

1.  Setup network bonding  
    **Note**: Currently we lack the confidence for management interface bonding and do not recommend that although the step has been mentioned below:  
    1.  Setup network and bond data network  
        $ `salt "*" state.apply components.system.network`
    1.  Setup network and bond management network (it's crucial to provide correct gateway value in **cluster.sls** for management network to come-up post bonding)  
        $ `salt "*" state.apply components.system.network.management`
```
NOTE: As temporary workaround for build #786, until [EOS-5760](https://jts.seagate.com//browse/EOS-5760) lands.
After above step perform following actions:
1.  Open file /etc/sysconfig/network-scripts/ifcfg-data0
2.  Delete line: NETMASK="pillar['cluster'][node]['network']['data_nw']['netmask']"
3.  Run command: ifdown data0; ifup data0
```

1.  Deploy the single node cluster using `deploy-eos` command  
    $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos`  

```
NOTE: Fails on HW as it needs a system reboot for Mellanox drivers and related Lnet drivers to take effect. Being addressed with [EOS-5595](https://jts.seagate.com/browse/EOS-5595)
Follow steps as temporary workaround:
1.  Execute shutdown sequence:  
    $ salt "eosnode-2" system.reboot --async
    $ salt "eosnode-1" system.reboot --async
2.  After reboot recovery
    2.1  hctl bootstrap --mkfs /var/lib/hare/cluster.yaml
    2.2  salt "*" state.apply components.sspl
    2.3  salt "*" state.apply components.csm
```

~~1.  Bootstrap the cluster using `bootstrap-eos` command  
    $ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos`~~  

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


# Single Node Setup [Requires update]
1.  Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo:   
$ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  

1.  Modify contents of file `/root/.ssh/config` on primary node as suggested below:

    ```
    Host eosnode-1 <node-1 hostname> <node-1 fqdn>
        HostName <node-1 hostname or mgmt IP>
        User root
        UserKnownHostsFile /dev/null
        StrictHostKeyChecking no
        IdentityFile /root/.ssh/id_rsa_prvsnr
        IdentitiesOnly yes
    ```

1.  Execute setup-provisioner script  
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S`  

    **NOTE:** Check --help option in setup-provisioner for detailed usage information 
    
    *  Confirm whether the setup-provisioner has established the master-minion communication successfully:     
        ```
        $ salt eosnode-1 test.ping`  
        eosnode-1:  
          True  
        ```
        It should return True for eosnode-1 as shown above. 

1.  Install multipath and configure (if provisioning Hardware)  
    `$ salt "eosnode-1" state.apply components.system.storage.multipath`  

    **NOTE**: Checklist  
    * [ ]  Ensure volumes are created on storage and are available for multipath config
    * [ ]  Ensure SAS cabling is in place and functional

1.  Prepare the EOS deployment configuration file: **cluster.sls**  
    ```
    WIP:  
    1. Auto-update hostname in /opt/seagate/eos-prvsnr/pillar/components/cluster.sls 
    2. Auto-update section ['cluster']['storage_enclosure'] once inband is setup between server and storage.
    3. Freeze section ['cluster']['eosnode-1']['network'] to use mgmt0 and data0 established using kickstart
    ```

    E.g. hostname of eosnode, network interface for mgmt and data channels, storage enclosure details etc.  
    
      *  Check network interfaces
          *  To get interfaces  
              $ `ip a`  
          *  TO get route (gateway) info  
              $ `ip r`  
              ```
              [root@eos-democ-197 /]# ip r
              default via 10.230.160.1 dev eth0 proto dhcp metric 100 
              10.230.160.0/21 dev eth0 proto kernel scope link src 10.230.161.141 metric 100 
              192.168.0.0/24 dev eth1 proto kernel scope link src 192.168.0.194 metric 101
              ```
        **NOTES:**
        *  Identify the network interfaces to be used for mgmt and data channels.  
        *  If *data0* and *mgmt0* interfaces are not available on the system, any other interface name can also be provided e.g. *eth0* for *mgmt0* and *eth1* for *data0*.  
        *  Update network interfaces, netmask and gateway under section  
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

    *  Update *cluster.sls* to provide above details.  
        $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
        
        **NOTE**: The reference template for single node can be seen at: `/opt/seagate/eos-prvsnr/pillar/components/samples/singlenode.cluster.sls`.  

        A sample *cluster.sls* for single node EOS deployment might look like this: 
        ```
        cluster:
          type: single                           # single/ees/ecs
          node_list:
            - eosnode-1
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
        **NOTE**: Values above should be based on target primary/secondary node and leave any other values intact. Failing to provide these details correctly  may result in cluster deployment failure.  

1.  Provide target build for EOS components  
    By defualt the target build is last_successful, it is mentioned in the release.sls file as shown below:  
    ```  
    $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls  
    eos_release:
          target_build: integration/centos-7.7.1908/last_successful  
    ```  
    If you want to change the target build, update this file to provide the build of your choice against *target_build* field in this file  
    
    ```
    WIP:
      Release parameter would be accepted as CLI argument for setup-provisioner script as:
      sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S --release <build_number>
    ```


1.  Setup network bonding  
    **Note**: Currently we lack the confidence for management interface bonding and do not recommend that although the step has been mentioned below:  
    1.  Setup network and bond data network
      $ `salt "*" state.apply components.system.network`
    1.  Setup network and bond management network (it's crucial to provide correct gateway value in **cluster.sls** for management network to come-up post bonding)
      $ `salt "*" state.apply components.system.network.management`

1. Deploy the single node cluster using `deploy-eos` command  
$ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -S`  

1. Bootstrap the cluster using `bootstrap-eos` command  
$ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos -S`  

# References
## CLI Help   
*  http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI
