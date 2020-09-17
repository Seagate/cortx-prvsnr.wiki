### Pre-requisites:

1. Check and ensure that the IPMI is configured and BMC IPs are assigned on both nodes.
2. Ensure that RHEL 7.7 OS is installed and the kernel version is 3.10.0-1062.el7.x86_64<br/>
        Use: `lsb_release -a` command.
3. Ensure that direct network connection is done between 2 servers nodes for private data network.
4. Ensure that SAS connections from controllers to servers are NOT cross connected.
5. Ensure that pools and volumes are created on controller and are mapped to both the servers. This can be done via controller web-interface on "Mappings" page.
6. Ensure that all the volumes/LUNs mapped from storage enclosure to the servers are visible on both servers.<br/>
    Use: `lsblk -S|grep SEAGATE` command
7. Ensure metadata volume-groups and lvms's are not present on both the server<br/>
    Follow: [https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged) to fix
8. RedHat and HA subscriptions should be enabled on both the systems.
     Run following command to check if subscription manager is enabled  
      ```
      $ subscription-manager list | grep Status: | awk '{ print $2 }' && subscription-manager status | grep "Overall Status:" | awk '{ print $3 }'
      Subscribed  
      Current
      $  
      ```     
      If above output is seen then subscription manager is enabled. Check if HA license now in next step.    
      Run following command to check if High availability license is also enabled:  
      ```     
      $ subscription-manager repos --list | grep rhel-ha-for-rhel-7-server-rpms
       Repo ID:   rhel-ha-for-rhel-7-server-rpms  
      ```
9. Identify the primary node.
10. Set the root password on both the systems
    ```
    sudo su
    passwd root
    ```
11. Host the bundled ISO's over http on the new system apart from the systems that needs to be configured 
   ```
   1. Download the ISO's

   wget http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1/cortx_iso/cortx-release-1.0.0-RC1.iso
   wget http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1/3rd_party/cortx-prereqs-1.0.0-RC1.iso

   2. Mount the ISO's

   mkdir /var/www/html/{3rd_party,cortx_iso/}
   mount -o loop cortx-prereqs-1.0.0-RC1.iso  /var/www/html/3rd_party/
   mount -o loop cortx-release-1.0.0-RC1.iso /var/www/html/cortx_iso/

   3. Install and configure https to host the ISO's

   yum install httpd -y 
   mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf_backup
   systemctl restart httpd

   4. Verify whether the ISO is hosted by visiting http://HOSTNAME_OF_SERVER
   ```

### Steps for Cortx-Stack Deployment:

1. Install the latest version of cortx-prvsnr-cli rpm from build url **on both the nodes**:<br/>
    `yum install http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/cortx_iso/cortx-prvsnr-cli-1.0.0-2092_git43b7558_el7.x86_64.rpm`

2. Run below command to fulfill the pre-requisites **on both the nodes**:<br/>
    `sh /opt/seagate/cortx/provisioner/cli/cortx-prereqs.sh -t <base-url-bundled-iso>`

    E.g: `sh /opt/seagate/cortx/provisioner/cli/cortx-prereqs.sh -t http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/` <br/>

    here, below ISO's are mounted to base-url: http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/
    1. http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/3rd_party/
    2. http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/cortx_iso/
    3. http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/rhel7.7/

    fore more info about cortx Prerequisite script:

        $ /opt/seagate/cortx/provisioner/cli/cortx-prereqs.sh -h

        Usage:
            /opt/seagate/cortx/provisioner/cli/cortx-prereqs.sh [-t <target build url>] [--disable-sub-mgr] [-h|--help]

        OPTION:
        --disable-sub-mgr     For RHEL. To install prerequisites by disabling
                            subscription manager (usually, not recommended).
                            If this option is not provided it is expected that
                            either the system is not RHEL or system is already
                            registered with subscription manager.
        -t                    target build url pointed to release bundle base directory,
                            if specified the following directory structure is assumed:
                            <base_url>/
                                rhel7.7 or centos7.7   <- OS ISO is mounted here
                                3rd_party              <- CORTX 3rd party ISO is mounted here
                                cortx_iso              <- CORTX ISO (main) is mounted here

    #### NOTE: 
    1. We need to pass base-url of the mounted iso to -t parameter
    2. To deploy cortx stack successfully on RHEL servers the subscription manager either needs to be enabled (with standard HA license enabled) or completely disabled. 
    
3. Run below command to deploy cortx components stack only **on the primary node**:<br/>
    `sh /opt/seagate/cortx/provisioner/cli/auto-deploy -s <node-2-hostname> -p <'root-user-password'> -C <cluster-ip> -V <management-VIP> -n <public-n/w-interface> -N <private-n/w-interface> -i <node-1-public-interface-ip> -I <node-2-public-interface-ip> -A <controller-A-ip> -B <controller-B-ip> -U <controller-user> -P <'controller-password'> --m1 <'node-1-bmc-password'> --m2 <'node-2-bmc-password'> -t <**base-url-bundled-iso**> --bundle`

    E.g 
    `sh /opt/seagate/cortx/provisioner/cli/auto-deploy -s sm27-r19.pun.seagate.com -p 'seagate1' -C 172.19.219.26 -V 10.237.65.68 -n enp175s0f0 -N enp175s0f1 -i 172.19.19.26 -I 172.19.19.27 -A 10.237.66.36 -B 10.237.66.116 -U manage -P 'Seagate123$' --m1 'ADMIN' --m2 'ADMIN' -t http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/ --bundle`

    Note: --bundle parameter is necessary along with the -t parameter for mounted iso deployment.
 
    For more info about auto-deploy command:

        $ /opt/seagate/cortx/provisioner/cli/auto-deploy -h
        Usage:
        auto-deploy { -s <secondary node hostname (srvnode-2)> -p <password for sec node>
        -C <cluster-ip> -V <management VIP>
        -t <target build url for CORTX> [--bundle]
        [Optional Arguments] }

        Optional Arguments:
        -n    <NETWORK IF>     Public n/w interface name (default enp175s0f0)
        -N    <NETWORK IF>     Private n/w interface name (default enp175s0f1).
                Network interface for direct connect.
        -i    <IP ADDRESS>     IP address for public n/w interface name on node-1.
                This IP will be assigned to the n/w interface
                provided with -n option.
                Omit this option if ip is already set by DHCP
        -I    <IP ADDRESS>     IP address for public n/w interface name on node-2,
                This IP will be assigned to the n/w interface name
                provided with -N option.
                Omit this option if ip is already set by DHCP.
        -A    <IP ADDRESS>     IP address of controller A (default 10.0.0.2)
        -B    <IP ADDRESS>     IP address of controller B (default 10.0.0.3)
        -U    <USER NAME>      User for controller (default 'manage')
        -P    <PASSWORD>       Password for controller (default 'passwd')

        --bundle               Switch to bundled release installation mode:
                target build url is treated as a base url of a
                a bundled distribution structure:
                    <base_url>/
                        rhel7.7 or centos7.7   <- OS ISO is mounted here
                        3rd_party              <- CORTX 3rd party ISO is mounted here
                        cortx_iso              <- CORTX ISO (main) is mounted here
        --b1  <BMC USER>       BMC User for Node-1. Default ADMIN
        --m1  <BMC PASSWORD>   BMC Password for Node-1. Default adminBMC!
        --b2  <BMC USER>       BMC User for Node-2. Default ADMIN
        --m2  <BMC PASSWORD>   BMC Password for Node-2. Default adminBMC!

        ----------- Caveats -------------
        1. The command must be run from primary node in the cluster.
        2. Ensure the setup is clean and no cortx rpms are installed.
        3. Ensure the ~/.ssh directory is empty.
        4. If optional arguments are skipped the default values in cluster.sls and
        storage_enclosure.sls are used.
        5. Ensure the BMC user and password are same for both nodes in the cluster.

        -------- Sample command ---------
        $ auto-deploy -s sm27-r22.pun.seagate.com -p 'seagate'
        -C 172.19.222.27 -V 10.230.215.45 -n enp216s0f0 -N enp216s0f1
        -i 172.19.22.27 -I 172.19.22.28 -A 10.230.10.2 -B 10.230.10.3 -U manage -P 'S34gate123!'
        -b manage -m 'admin!'
        -t http://cortx-storage.colo.seagate.com/releases/cortx_builds/RC1_iso_mount/ --bundle

4. Once the auto-deploy command is successfully executed, check cortx cluster status from the **primary node** in detail with all the services listed using `pcs status`

        $ pcs status
        Cluster name: cortx_cluster
        Stack: corosync
        Current DC: **<FQDN_node_1>** (version 1.1.20-5.el7-3c4c782f70) - partition with quorum
        Last updated: Mon Mar 16 15:09:59 2020
        Last change: Mon Mar 16 09:34:37 2020 by root via cibadmin on **<FQDN_node_1>**

        2 nodes configured
        54 resources configured

        Online: [ **<FQDN_node_1>** **<FQDN_node_2>** ]

        Full list of resources:

        Clone Set: ClusterIP-clone [ClusterIP] (unique)
            ClusterIP:0        (ocf::heartbeat:IPaddr2):       Started **<FQDN_node_1>**  
            ClusterIP:1        (ocf::heartbeat:IPaddr2):       Started **<FQDN_node_2>**  
        Clone Set: lnet-clone [lnet]
            Started: [ **<FQDN_node_1>** **<FQDN_node_2>** ]
        Resource Group: c1
            ip-c1      (ocf::heartbeat:IPaddr2):       Started **<FQDN_node_1>**
            lnet-c1    (ocf::seagate:lnet):    Started **<FQDN_node_1>**
            consul-c1  (systemd:hare-consul-agent-c1): Started **<FQDN_node_1>**
            hax-c1     (systemd:hare-hax-c1):  Started **<FQDN_node_1>**
            mero-confd-c1      (systemd:m0d@0x7200000000000001:0x9):   Started **<FQDN_node_1>**
            mero-ios-c1        (systemd:m0d@0x7200000000000001:0xc):   Started **<FQDN_node_1>**
        Resource Group: c2
            ip-c2      (ocf::heartbeat:IPaddr2):       Started **<FQDN_node_2>**
            lnet-c2    (ocf::seagate:lnet):    Started **<FQDN_node_2>**
            consul-c2  (systemd:hare-consul-agent-c2): Started **<FQDN_node_2>**
            hax-c2     (systemd:hare-hax-c2):  Started **<FQDN_node_2>**
            mero-confd-c2      (systemd:m0d@0x7200000000000001:0x4f):  Started **<FQDN_node_2>**
            mero-ios-c2        (systemd:m0d@0x7200000000000001:0x52):  Started **<FQDN_node_2>**
        Clone Set: mero-kernel-clone [mero-kernel]
            Started: [ **<FQDN_node_1>** **<FQDN_node_2>** ]
        ldap-c1        (systemd:slapd):        Started **<FQDN_node_1>**
        ldap-c2        (systemd:slapd):        Started **<FQDN_node_2>**
        s3auth-c1      (systemd:s3authserver): Started **<FQDN_node_1>**
        s3auth-c2      (systemd:s3authserver): Started **<FQDN_node_2>**
        els-search-c1  (systemd:elasticsearch):        Started **<FQDN_node_1>**
        els-search-c2  (systemd:elasticsearch):        Started **<FQDN_node_2>**
        statsd-c1      (systemd:statsd):       Started **<FQDN_node_1>**
        statsd-c2      (systemd:statsd):       Started **<FQDN_node_2>**
        haproxy-c1     (systemd:haproxy):      Started **<FQDN_node_1>**
        haproxy-c2     (systemd:haproxy):      Started **<FQDN_node_2>**
        s3backcons-c1  (systemd:s3backgroundconsumer): Started **<FQDN_node_1>**
        s3backprod-c1  (systemd:s3backgroundproducer): Started **<FQDN_node_1>**
        s3backcons-c2  (systemd:s3backgroundconsumer): Started **<FQDN_node_2>**
        s3backprod-c2  (systemd:s3backgroundproducer): Started **<FQDN_node_2>**
        s3server-c1-1  (systemd:s3server@0x7200000000000001:0x22):     Started **<FQDN_node_1>**
        s3server-c1-2  (systemd:s3server@0x7200000000000001:0x25):     Started **<FQDN_node_1>**
        s3server-c1-3  (systemd:s3server@0x7200000000000001:0x28):     Started **<FQDN_node_1>**
        s3server-c1-4  (systemd:s3server@0x7200000000000001:0x2b):     Started **<FQDN_node_1>**
        s3server-c1-5  (systemd:s3server@0x7200000000000001:0x2e):     Started **<FQDN_node_1>**
        s3server-c1-6  (systemd:s3server@0x7200000000000001:0x31):     Started **<FQDN_node_1>**
        s3server-c1-7  (systemd:s3server@0x7200000000000001:0x34):     Started **<FQDN_node_1>**
        s3server-c1-8  (systemd:s3server@0x7200000000000001:0x37):     Started **<FQDN_node_1>**
        s3server-c1-9  (systemd:s3server@0x7200000000000001:0x3a):     Started **<FQDN_node_1>**
        s3server-c1-10 (systemd:s3server@0x7200000000000001:0x3d):     Started **<FQDN_node_1>**
        s3server-c1-11 (systemd:s3server@0x7200000000000001:0x40):     Started **<FQDN_node_1>**
        s3server-c2-1  (systemd:s3server@0x7200000000000001:0x68):     Started **<FQDN_node_2>**
        s3server-c2-2  (systemd:s3server@0x7200000000000001:0x6b):     Started **<FQDN_node_2>**
        s3server-c2-3  (systemd:s3server@0x7200000000000001:0x6e):     Started **<FQDN_node_2>**
        s3server-c2-4  (systemd:s3server@0x7200000000000001:0x71):     Started **<FQDN_node_2>**
        s3server-c2-5  (systemd:s3server@0x7200000000000001:0x74):     Started **<FQDN_node_2>**
        s3server-c2-6  (systemd:s3server@0x7200000000000001:0x77):     Started **<FQDN_node_2>**
        s3server-c2-7  (systemd:s3server@0x7200000000000001:0x7a):     Started **<FQDN_node_2>**
        s3server-c2-8  (systemd:s3server@0x7200000000000001:0x7d):     Started **<FQDN_node_2>**
        s3server-c2-9  (systemd:s3server@0x7200000000000001:0x80):     Started **<FQDN_node_2>**
        s3server-c2-10 (systemd:s3server@0x7200000000000001:0x83):     Started **<FQDN_node_2>**
        s3server-c2-11 (systemd:s3server@0x7200000000000001:0x86):     Started **<FQDN_node_2>**
        Daemon Status:
        corosync: active/enabled
        pacemaker: active/enabled
        pcsd: active/enabled