[[_TOC_]]

# Prerequisites

1. Make sure network interface used for data has IP assigned to it and its pinging. (Assign private IP if its not assigned)

Example:
```
4: enp24s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether ec:0d:9a:c1:53:64 brd ff:ff:ff:ff:ff:ff
    inet 192.168.60.5/24 brd 192.168.60.255 scope global noprefixroute enp24s0f0
       valid_lft forever preferred_lft forever
    inet6 fe80::41c6:bf93:741b:cb1d/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

If your requirement is to setup bonded interface then refer section for creating bond `LACP bonding` in - http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Mellanox-MLAG-and-LACP-configuration

Example :
```
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether ec:0d:9a:c1:51:34 brd ff:ff:ff:ff:ff:ff
    inet 100.1.1.3/24 brd 100.1.1.255 scope global bond0
       valid_lft forever preferred_lft forever
    inet6 fe80::ee0d:9aff:fec1:5134/64 scope link
       valid_lft forever preferred_lft forever

```
2. Make sure the Storage is configured with required number of Disk pools, Volumes and Mapped to server nodes.
   
   Refer this document for details -
   https://docs.google.com/document/d/1opC6jlu07PWLTAMw6QBWslmH_QNTdjAehNGsRDAwIN8/edit#heading=h.j01sdtgq5w0l

# Using CLI Utilities
1. Identify the Primary node for setup (in case of single node, the node itself is primary)  
1. Install CLI rpm from http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/provisioner/last_successful/. E.g.  
    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/provisioner/last_successful/eos-prvsnr-cli-1.0.0-154_giteaa0489_el7.x86_64.rpm`
1. Make all the repos to point to seagate mirrors of Centos repos


    $ `cp /opt/seagate/eos-prvsnr/files/etc/yum.repos.d/* /etc/yum.repos.d` 
1. Change directory to **/opt/seagate/eos-prvsnr/cli**  
    $ `cd /opt/seagate/eos-prvsnr/cli`
1. Execute setup-provisioner script  
    *  For single node  
    $ `sh ./setup-provisioner -S`
    *  For dual node (Needs appropriate changes to [ssh_config file](#SSH_Config_File))  
    $ `sh ./setup-provisioner -F <path to ssh_config_file>`
1. Check minion config file for master entry on primary node  
    $ 'vi /etc/salt/minion'

1. Check file **minion_id** on Master (primary node)
    $ `cat /etc/salt/minion_id`
    *  For primary node it should be **eosnode-1**
    _NOTE: This file should be pre-set by the setup-prvsnr script
1. Check and start following services if not already started:  
    *  $ `systemctl status salt-master`
    *  $ `systemctl status salt-minion`  
  _To start the services_  
    *  $ `systemctl start salt-master`
    *  $ `systemctl start salt-minion`
1. Update cluster.sls file (config pillar file for Salt provisioner)
    *  Read the file
    $ `sh /opt/seagate/eos-prvsnr/cli/configure-eos cluster --show-file-format >cluster.sls`  
    
    $`vim cluster.sls`  
    Modify the following contents of the file:
    ```
    fqdn: <primary node fqdn>
    network:
        gateway_ip: 10.0.2.2
        data_if: <NIC for Management Interface>
        mgmt_if: <NIC for Data Interface>
    storage:
        data_devices:
        - <Data device 1 path>
        - <Data device 2 path>
        - <Data device n path>
        metadata_device:
        - <Metadata device path>

    storage_enclosure:
      controller:
        user: user
        password: passwd
        primary_mc:
          ip: 127.0.0.1
          port: 8090
        secondary_mc:
          ip: 127.0.0.1
          port: 8090
    ```
    _NOTE: Values above should be based on target primary node and leave any other values intact_  
    
    Write back the configuration to the system  
    ```
    $ sh /opt/seagate/eos-prvsnr/cli/configure-eos cluster --file ./cluster.sls  
    eos-demo-0113.mero.colo.seagate.com:  
      True
    ```  
1. Deploy Cluster

# Manual Setup
## Pre-setup Checklist
1.  Disable SE Linux:  
    $ `vi /etc/selinux/config`  
    **Set SELINUX=disabled**  
    ```
    # This file controls the state of SELinux on the system.
    # SELINUX= can take one of these three values:
    #     enforcing - SELinux security policy is enforced.
    #     permissive - SELinux prints warnings instead of enforcing.
    #     disabled - No SELinux policy is loaded.
    SELINUX=disabled
    # SELINUXTYPE= can take one of three two values:
    #     targeted - Targeted processes are protected,
    #     minimum - Modification of targeted policy. Only selected processes are protected.
    #     mls - Multi Level Security protection.
    SELINUXTYPE=targeted
    ```  
    **Restart node**  
    $ `shutdown -r now`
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
1.  Rescan SAS HBA:  
    $ `rescan-scsi-bus.sh`
1.  Install SaltStack:  
    $ `yum install -y salt-master salt-minion`  
1.  Setup minion_id  
    $ `vim /etc/salt/minion_id`  
    ***NOTE**: Minion id for first node is `eosnode-1`. For subsequent nodes it would be `eosnode-n`, where n is the node count.  
    E.g. eosnode-2 for second node and so on.*  
1.  Set salt-master fqdn in `/etc/salt/minion`  
    ```
    # Set the location of the salt master server. If the master server cannot be
    # resolved, then the minion will fail to start.
    master: eosnode-1                   # <== Change this value to match salt-master fqdn
    ```
1.  Restart Salt Minion:  
    $ `systemctl restart salt-minion`  
1.  Register node into salt-master  
    $ `salt-key -L`  
    $ `salt-key -A -y`  
1.  Install multipath and configure  
    **Primary Node**  
    1. $ `yum install -y device-mapper-multipath`  
    1. $ `mpathconf --enable`  
    1. $ `systemctl stop multipathd`  
    1. $ `multipath -F`  
    1. $ `systemctl start multipathd`  
    
    **Other nodes**  
    1. $ `yum install -y device-mapper-multipath`  
    1. $ `systemctl stop multipathd`  
    1. Copy file `/etc/multipath.conf` and `/etc/multipath/bindings` to other nodes.  
    1. $ `systemctl start multipathd`  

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
    1.  Update **/opt/seagate/eos-prvsnr/cluster.sls**  
    1.  Update **/opt/seagate/eos-prvsnr/release.sls**  

## Use Salt to Provision EOS Components
1. Setup System  
    $ `salt '*' state.apply components.system`  
1. Setup Storage  
    $ `salt '*' state.apply components.system.storage`  
1. Setup SSPL  
    $ `salt '*' state.apply components.sspl`  
1. Setup EOS Core  
    $ `salt '*' state.apply components.eoscore`  
1. Setup Halon  
    $ `salt '*' state.apply components.halon`  
1. Build SSL certs rpm package for S3server  
    $ `salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms`  
    $ `salt 'eosnode-2' state.apply components.misc.build_ssl_cert_rpms`  
1. Setup HAProxy  
    $ `salt '*' state.apply components.ha.haproxy`  
1. Setup OpenLDAP  
    $ `salt '*' state.apply components.misc.openldap`  
1. Setup S3Server  
    $ `salt '*' state.apply components.s3server`  
1. Bootstrap cluster  
    $ `salt 'eosnode-2' state.apply components.post_setup`  
    $ `salt 'eosnode-1' state.apply components.post_setup`  
1. Setup CSM  
    $ `salt '*' state.apply components.csm`  
1. Check cluster status  
    $ `hctl mero status`  

The setup is now ready. To validate the setup please refer to [Sanity Tests](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Sanity-Testing) page.

# References
  ## SSH Config File
  Sample file:   
  ```
  Host eosnode-1
    HostName <EOSNODE-1-HOSTNAME-OR-IP-1>
    User root
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
    IdentityFile <PATH-TO-SSH-KEY>
    IdentitiesOnly yes

  Host eosnode-2
    HostName <EOSNODE-2-HOSTNAME-OR-IP>
    User root
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
    IdentityFile <PATH-TO-SSH-KEY>
    IdentitiesOnly yes
  ```