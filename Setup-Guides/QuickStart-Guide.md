[[_TOC_]]

# Prerequisites
Also check [these prerequisites](../Setup-Guides/Prerequisites) before starting the list below    
  * [ ] Ensure that **RHEL 7.7 OS is installed** and the kernel version is **3.10.0-1062.el7.x86_64**  
  * [ ] RedHat subscription-manager is disabled.  
  * [ ] Ensure that **direct network connection is done** between 2 servers nodes for private data network.   
  * [ ] Ensure that **SAS connections** from controllers to servers are **NOT cross connected**.  
  * [ ] Ensure that pools and volumes are created on controller and are mapped to both the servers.  
  * [ ] Ensure that `hostname -f` returns **long hostnames** (FQDNs) e.g. sm10-r22.pun.seagate.com & **NOT** sm10-r20  
  * [ ] Run eos-eos-prereqs script  **on both nodes**  
  $`bash <(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/eos-install-prereqs.sh)`
    **NOTE:** The system will be rebooted after the script is run  

# Known issues
Before running the commands, please take a look at the known issues:
* [Known Issues for dual node setup](Known-issues-for-deploy-eos)

# Dual Node Setup on Hardware
1. Ensure that the [Prerequisites](Setup-Guides/QuickStart-Guide#prerequisites) are met.  
  
1.  Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo **on both nodes**:   
    **NOTE**: Following command will install eos-provisioner-cli RPM from the build# **1054**

    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1054/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1054/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`  
    
    **Note** : To install eos-prvsnr-cli rpm from different build install, **replace 1054 with the required build number e.g 1080**

1.  Identify the Primary node for setup  
1.  Execute setup-provisioner script  **from primary node**  
    **NOTE**: Check [this](Known-issues-for-deploy-eos#known-issue-2) known issue#2 before you proceed
    - **Ensure that the long hostname is set**
    * Setup provisioner on Primary node of EES cluster using command  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --eosnode-2=<fqdn of second node> <URL to latest build>`  
    e.g. to isntall build 969 with eosnode-2's fqdn as *sm10-r20.pun.seagate.com* run:  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --eosnode-2=sm10-r20.pun.seagate.com http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1025/`
    
1.  Update storage devices (LUNs) in cluster.sls  

    **NOTE**: Checklist  
    * [ ]  Ensure volumes are created on storage and are available for multipath config (both nodes should display 16 devices)
    * [ ]  Ensure SAS cabling is in place and functional

    $ `salt "*" state.apply components.system.storage.multipath`    
   
1. Prepare the EOS deployment configuration file: **cluster.sls**  
    `/opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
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
             e.g. following interface was identified to be used for management channel on test system.  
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
            $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`
      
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
                            ipaddr:               <----------- Can be left blank if it's DHCP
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
1. Update storage_enclosure section in cluster.sls  
   **NOTE**: Update only the fields shown with <-----
   ```
    storage_enclosure:
    id: storage_node_1            # equivalent to fqdn for server node
    type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
    controller:
      type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
      primary_mc:
        ip: 127.0.0.1.    <-------- ip address of controller A
        port: 80
      secondary_mc:
        ip: 127.0.0.1.    <-------- ip address of controller A
        port: 80
      user: user          <--------
      password: 'passwd'  <--------
   ```
   save and close the clustre.sls file  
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


      Ensure that the interfaces mentioned in cluster.sls under data_nw section also got the ips assigned to them.  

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
               inet6 fe80::1e34:daff:fe52:21b9/64 scope link 
               [root@sm10-r20 ~]# 
               ```  
       **NOTE**: Note the ip addresses (172.19.20.10 & 192.168.0.1) that got assigned to the above network interfaces.
                   Ensure that same interfaces on the other node also has similar addresses assigned to them.  
   
1.  Deploy the EOS cluster components and bootstrap the cluster.  
    * [ ] Ensure that hostnames in /opt/seagate/eos-prvsnr/pillar/components/cluster.sls are FQDNs
      ```
      [root@sm10-r20 components]# grep -i hostname /opt/seagate/eos-prvsnr/pillar/components/cluster.sls
        hostname: sm10-r20.pun.seagate.com
        hostname: sm11-r20.pun.seagate.com
      [root@sm10-r20 components]# 
      ```

    - Refresh salt in memory pillar data  
    $ `salt '*' saltutil.refresh_pillar; salt '*' saltutil.sync_all`  

    - Run deploy-eos  
    $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -v`   

    **NOTE:** This will take some time to run, please be patient.

1. Check the corosync-pacemake cluster status using `pcs cluster status` command:  
     ```
     $ pcs cluster status  
     Cluster Status:
       Stack: corosync
       Current DC: sm27-r22.pun.seagate.com (version 1.1.20-5.el7-3c4c782f70) - partition with quorum
       Last updated: Mon Mar 16 15:06:24 2020
       Last change: Mon Mar 16 09:34:37 2020 by root via cibadmin on sm27-r22.pun.seagate.com
       2 nodes configured
       54 resources configured

     PCSD Status:
       sm27-r22.pun.seagate.com: Online
       sm28-r22.pun.seagate.com: Online
     ```
      
1. Check eos cluster status in detail with all the services listed using `pcs status`    
     ```
     $ pcs status
     Cluster name: eos_cluster
     Stack: corosync
     Current DC: sm27-r22.pun.seagate.com (version 1.1.20-5.el7-3c4c782f70) - partition with quorum
     Last updated: Mon Mar 16 15:09:59 2020
     Last change: Mon Mar 16 09:34:37 2020 by root via cibadmin on sm27-r22.pun.seagate.com

     2 nodes configured
     54 resources configured

     Online: [ sm27-r22.pun.seagate.com sm28-r22.pun.seagate.com ]

     Full list of resources:

      Clone Set: ClusterIP-clone [ClusterIP] (unique)
          ClusterIP:0        (ocf::heartbeat:IPaddr2):       Started sm27-r22.pun.seagate.com
          ClusterIP:1        (ocf::heartbeat:IPaddr2):       Started sm28-r22.pun.seagate.com
      Clone Set: lnet-clone [lnet]
          Started: [ sm27-r22.pun.seagate.com sm28-r22.pun.seagate.com ]
      Resource Group: c1
          ip-c1      (ocf::heartbeat:IPaddr2):       Started sm27-r22.pun.seagate.com
          lnet-c1    (ocf::seagate:lnet):    Started sm27-r22.pun.seagate.com
          consul-c1  (systemd:hare-consul-agent-c1): Started sm27-r22.pun.seagate.com
          hax-c1     (systemd:hare-hax-c1):  Started sm27-r22.pun.seagate.com
          mero-confd-c1      (systemd:m0d@0x7200000000000001:0x9):   Started sm27-r22.pun.seagate.com
          mero-ios-c1        (systemd:m0d@0x7200000000000001:0xc):   Started sm27-r22.pun.seagate.com
      Resource Group: c2
          ip-c2      (ocf::heartbeat:IPaddr2):       Started sm28-r22.pun.seagate.com
          lnet-c2    (ocf::seagate:lnet):    Started sm28-r22.pun.seagate.com
          consul-c2  (systemd:hare-consul-agent-c2): Started sm28-r22.pun.seagate.com
          hax-c2     (systemd:hare-hax-c2):  Started sm28-r22.pun.seagate.com
          mero-confd-c2      (systemd:m0d@0x7200000000000001:0x4f):  Started sm28-r22.pun.seagate.com
          mero-ios-c2        (systemd:m0d@0x7200000000000001:0x52):  Started sm28-r22.pun.seagate.com
      Clone Set: mero-kernel-clone [mero-kernel]
          Started: [ sm27-r22.pun.seagate.com sm28-r22.pun.seagate.com ]
      ldap-c1        (systemd:slapd):        Started sm27-r22.pun.seagate.com
      ldap-c2        (systemd:slapd):        Started sm28-r22.pun.seagate.com
      s3auth-c1      (systemd:s3authserver): Started sm27-r22.pun.seagate.com
      s3auth-c2      (systemd:s3authserver): Started sm28-r22.pun.seagate.com
      els-search-c1  (systemd:elasticsearch):        Started sm27-r22.pun.seagate.com
      els-search-c2  (systemd:elasticsearch):        Started sm28-r22.pun.seagate.com
      statsd-c1      (systemd:statsd):       Started sm27-r22.pun.seagate.com
      statsd-c2      (systemd:statsd):       Started sm28-r22.pun.seagate.com
      haproxy-c1     (systemd:haproxy):      Started sm27-r22.pun.seagate.com
      haproxy-c2     (systemd:haproxy):      Started sm28-r22.pun.seagate.com
      s3backcons-c1  (systemd:s3backgroundconsumer): Started sm27-r22.pun.seagate.com
      s3backprod-c1  (systemd:s3backgroundproducer): Started sm27-r22.pun.seagate.com
      s3backcons-c2  (systemd:s3backgroundconsumer): Started sm28-r22.pun.seagate.com
      s3backprod-c2  (systemd:s3backgroundproducer): Started sm28-r22.pun.seagate.com
      s3server-c1-1  (systemd:s3server@0x7200000000000001:0x22):     Started sm27-r22.pun.seagate.com
      s3server-c1-2  (systemd:s3server@0x7200000000000001:0x25):     Started sm27-r22.pun.seagate.com
      s3server-c1-3  (systemd:s3server@0x7200000000000001:0x28):     Started sm27-r22.pun.seagate.com
      s3server-c1-4  (systemd:s3server@0x7200000000000001:0x2b):     Started sm27-r22.pun.seagate.com
      s3server-c1-5  (systemd:s3server@0x7200000000000001:0x2e):     Started sm27-r22.pun.seagate.com
      s3server-c1-6  (systemd:s3server@0x7200000000000001:0x31):     Started sm27-r22.pun.seagate.com
      s3server-c1-7  (systemd:s3server@0x7200000000000001:0x34):     Started sm27-r22.pun.seagate.com
      s3server-c1-8  (systemd:s3server@0x7200000000000001:0x37):     Started sm27-r22.pun.seagate.com
      s3server-c1-9  (systemd:s3server@0x7200000000000001:0x3a):     Started sm27-r22.pun.seagate.com
      s3server-c1-10 (systemd:s3server@0x7200000000000001:0x3d):     Started sm27-r22.pun.seagate.com
      s3server-c1-11 (systemd:s3server@0x7200000000000001:0x40):     Started sm27-r22.pun.seagate.com
      s3server-c2-1  (systemd:s3server@0x7200000000000001:0x68):     Started sm28-r22.pun.seagate.com
      s3server-c2-2  (systemd:s3server@0x7200000000000001:0x6b):     Started sm28-r22.pun.seagate.com
      s3server-c2-3  (systemd:s3server@0x7200000000000001:0x6e):     Started sm28-r22.pun.seagate.com
      s3server-c2-4  (systemd:s3server@0x7200000000000001:0x71):     Started sm28-r22.pun.seagate.com
      s3server-c2-5  (systemd:s3server@0x7200000000000001:0x74):     Started sm28-r22.pun.seagate.com
      s3server-c2-6  (systemd:s3server@0x7200000000000001:0x77):     Started sm28-r22.pun.seagate.com
      s3server-c2-7  (systemd:s3server@0x7200000000000001:0x7a):     Started sm28-r22.pun.seagate.com
      s3server-c2-8  (systemd:s3server@0x7200000000000001:0x7d):     Started sm28-r22.pun.seagate.com
      s3server-c2-9  (systemd:s3server@0x7200000000000001:0x80):     Started sm28-r22.pun.seagate.com
      s3server-c2-10 (systemd:s3server@0x7200000000000001:0x83):     Started sm28-r22.pun.seagate.com
      s3server-c2-11 (systemd:s3server@0x7200000000000001:0x86):     Started sm28-r22.pun.seagate.com
     Daemon Status:
       corosync: active/enabled
       pacemaker: active/enabled
       pcsd: active/enabled

     ```
     **NOTE:** You may want to check [this known issue](Known-issues-for-deploy-eos#known-issue-4)
# Single Node Setup  
The single node setup is not support till further notice.
The guide can however be referred [here](SIngle-node-setup)
# References
## CLI Help   
*  http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI
