[[_TOC_]]

# Prerequisites
*  [Prerequisites Steps](../Setup-Guides/Prerequisites)

# Dual Node Setup 
1.  Identify the Primary node for setup  
  
1.  Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo **on both nodes**:   
  $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/last_successful/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  
    This command will install provisioner RPM from last_successful build
    
    **Note** : For specific build install, use RPM from specific build . 
           e.g. To install provisioner-cli rpm from build no 786 run 
                $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/821/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/821/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  

1.  Execute setup-provisioner script  
    * Setup provisioner on Primary node of EES cluster using command  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --eosnode-2=<fqdn of second node> <build to install>`  
    e.g. to isntall build 969 with eosnode-2's fqdn as `sm10-r20.pun.seagate.com` run:  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --eosnode-2=sm10-r20.pun.seagate.com integration/centos-7.7.1908/969
    
1.  Update storage devices (LUNs) in cluster.sls  

    **NOTE**: Checklist  
    * [ ]  Ensure volumes are created on storage and are available for multipath config (both nodes should display 16 devices)
    * [ ]  Ensure SAS cabling is in place and functional

    $ `salt "*" state.apply components.system.storage.multipath`    
   

1. Prepare the EOS deployment configuration file: **cluster.sls**  
    E.g. network interface names for mgmt and data channels, storage enclosure details etc.  
    
      *  Check network interfaces
          *  To get interfaces  
              $ `ip a`  
          **NOTE:**  
          *  Identify the network interfaces to be used for mgmt and data channels.  
             For data channel, there should be two interfaces starting with enp as shown below   
             ```  
             3: enp175s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000  
                link/ether 1c:34:da:52:22:04 brd ff:ff:ff:ff:ff:ff  
             5: enp175s0f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000  
                link/ether 1c:34:da:52:22:05 brd ff:ff:ff:ff:ff:ff  
             ```  
             Find name of the management interface.  
             On one of the system following interface was identified to be used for management channel.  
             ```  
             2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
                link/ether ac:1f:6b:c6:38:3c brd ff:ff:ff:ff:ff:ff
                inet 10.237.66.12/22 brd 10.237.67.255 scope global noprefixroute dynamic eno1
                valid_lft 1193842sec preferred_lft 1193842sec
                inet6 fe80::fd7b:f588:266:a82b/64 scope link noprefixroute 
                valid_lft forever preferred_lft forever
             ```  

         *  Update this network details under network section for both the nodes in cluster.sls  
            **NOTE**: Update only the fields shown with <-----

            ```
            cluster:  
                cluster_ip: 172.19.220.10         <------------ put in the static ip provided by infra team  
                type: ees                           # single/ees/ecs  
                node_list:  
                    - eosnode-1  
                    - eosnode-2  
                eosnode-1:  
                    hostname: sm10-r20.pun.seagate.com  # setup-provisioner fills this
                    is_primary: true  
                    network:  
                        pvt_nw_addr: 192.168.0.0  # Do not change  
                        nw_search: pun.seagate.com  <----- change if needed, the value set here is systems in pune lab
                        mgmt_nw:                  # Management network interfaces  
                            iface:  
                            - eno1              <--------- Provide interface idetified for mgmt network.  
                            ipaddr:               <----------- Can be left blank if not sure.
                            netmask: 255.255.0.0  
                        data_nw:                  # Data network interfaces  
                            iface:   
                            - enp175s0f0         <--------------- first data network interface name  
                            - enp175s0f1         <--------------- second data network interface name
                            ipaddr: 172.19.20.10   <----------- put in the public data nw static IP received from infra team
                            netmask: 255.255.0.0  
                            roaming_ip:               # Keep blank will be populated by provisioner  
                            gateway_ip: null         # Gateway IP of network, leave it default value
               ```
          **NOTE**: Repeat/fill this information for eosnode-2's network section in cluster.sls
          
          **NOTE**: Values above should be based on target primary/secondary node and leave any other values intact. Failing to provide these details correctly  may result in cluster deployment failure.  

1. Refresh the in memory salt pillar data and sync up the custom salt modules on both the nodes  
        $ `salt '*' saltutil.refresh_pillar; salt '*' saltutil.sync_all`  

    This is required after any salt pillar file is modified.  

1.  Setup private & public data network   
    Set up the private data network between two nodes.
    Following command assigns the ip address to second data interface name provided in cluster.sls  
    The ip address is assigned based on the pvt_nw_addr field provided in cluster.sls (default is 192.168.0.0)    
    This also assigns the roaming ip addresses to second data network interface on both the nodes.   
    Also the static IP address provided for data_nw in cluster.sls gets assigned to first data network interface mentioned in cluster.sls  

    $ `salt "*" state.apply components.system.network.direct`  

    Once this runs successful, the cluster.sls gets updated with network detials.
    Following is the sample snippet from cluster.sls after running above command.

        ```  
            cluster:  
                cluster_ip: 172.19.220.10   
                type: ees                           # single/ees/ecs  
                node_list:  
                    - eosnode-1  
                    - eosnode-2  
                eosnode-1:  
                    hostname: sm10-r20.pun.seagate.com
                    is_primary: true  
                    network:  
                        pvt_nw_addr: 192.168.0.0  # Do not change  
                        nw_search: pun.seagate.com  
                        mgmt_nw:                  # Management network interfaces  
                            iface:  
                            - eno1                
                            ipaddr:             
                            netmask: 255.255.0.0  
                        data_nw:                  # Data network interfaces  
                            iface:   
                            - enp175s0f0          
                            - enp175s0f1        
                            ipaddr: 172.19.20.10  
                            netmask: 255.255.0.0  
                            roaming_ip: 192.168.0.3  <---------------- should be updated after runningn network.direct ccomponent
                            gateway_ip: null         # Gateway IP of network, leave it default value
         ```

      Ensure that it also has assigned the ip address to data network interfaces.  

               ```
               [root@sm10-r20 ~]# ip a
               3: enp175s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
               link/ether 1c:34:da:52:21:b8 brd ff:ff:ff:ff:ff:ff
               inet 172.19.20.10/16 brd 172.19.255.255 scope global enp175s0f0
               valid_lft forever preferred_lft forever
               inet6 fe80::1e34:daff:fe52:21b8/64 scope link 
               valid_lft forever preferred_lft forever
               5: enp175s0f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
               link/ether 1c:34:da:52:21:b9 brd ff:ff:ff:ff:ff:ff
               inet 192.168.0.1/24 brd 192.168.0.255 scope global enp175s0f1
               valid_lft forever preferred_lft forever
               inet 192.168.0.3/24 brd 192.168.0.255 scope global secondary enp175s0f1:c1
               valid_lft forever preferred_lft forever
               inet6 fe80::1e34:daff:fe52:21b9/64 scope link 
               valid_lft forever preferred_lft forever
               [root@sm10-r20 ~]# 
               ```               
         **NOTE**: Note the ip addresses that got assigned to the above network interfaces.
                   Ensure that same is assigned on the other node.  
   
1.  Deploy the cluster using `deploy-eos` command  
    $ `salt '*' saltutil.refresh_pillar; salt '*' saltutil.sync_all`  # needed since we updated network details in pillar  
    $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -v`  

   ** During deploy-eos.sh execution, after lustre installation nodes get rebooted. Please rerun above command again for remaining component installation.**


    **NOTE**: (EOS-5834/EOS-5836)
    
    Sometimes after reboot, host goes into maintenance mode. 
    To resolve this,  
    1. Login to host in maintenance mode and comment /var/mero and swap entries and reboot again. 
    2. Once host is up, uncomment /var/mero/ and swap entries on both the nodes and rerun the deploy-eos.sh on primary node.



**Known Issue 1**:  
```
[root@sm26-r19 ~]# sh /opt/seagate/eos-prvsnr/cli/deploy-eos
INFO: Updating salt pillar data
eosnode-1:
    True
eosnode-2:
    True
INFO: Applying 'components.system' for both nodes
eosnode-1:
    Minion did not return. [No response]
eosnode-2:
    Minion did not return. [No response]
ERROR: Minions returned with non-zero exit code
[root@sm26-r19 ~]#
``` 
1. Check the corosync-pacemake cluster status using command:
     `$ pcs cluster status`  
1. Check eos cluster status using command:
     `$pcs status`  


# Single Node Setup [Unsupported untill further update]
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
