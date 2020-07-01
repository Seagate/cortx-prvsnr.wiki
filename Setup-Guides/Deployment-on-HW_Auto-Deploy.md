# Auto deploy on dual nodes  
Setup guide to deploy 2-node Cortx cluster on hardware using automated command.  

1.  Ensure all [[Prerequisites](https://github.com/Seagate/cortx-prvsnr/wiki/QuickStart-Guide#prerequisites)](Setup-Guides/QuickStart-Guide#prerequisites) are followed.  
1.  In order to run end to end auto deployment script successfully the systems need to be in **clean state**   
    * Ensure both the nodes are either:  
      - freshly imaged  
      OR  
      - Cleanly teared down using ./destroy-cortx scirpt with --remove-prvsnr option.  
        - Check teardown steps [[Teardown-Guide](https://github.com/Seagate/cortx-prvsnr/wiki/Teardown-Guide)](Setup-Guides/Teardown-Guide)  
1.  Download the auto-deploy-script on primary node:  
    For deploying Master branch build:  
    $ `curl "http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/auto-deploy-eos" -o auto-deploy; chmod a+x auto-deploy`  
    For deploying Cortx-Beta branch build:  
    $ `curl "http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/Cortx-v1.0.0_Beta/cli/src/auto-deploy-eos" -o auto-deploy; chmod a+x auto-deploy`  
    For renaming branch:  
    $ `curl "http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/cortx-rename-work-new/cli/src/auto-deploy" -o auto-deploy; chmod a+x auto-deploy`  
1.  Gather following details before proceeding further:  
    1.  Secondary node hostname.  
    1.  Secondary node password  
    1.  Cluster IP  (Public data IP)  
    1.  Management VIP (for csm)  
    1.  Network interface name for public data network  
    1.  Network interface name for private data network (direct connect)  
    1.  IP address for n/w interface provided for point 5  
    1.  IP address for interface provided for point 5  
    1.  Controller A IP address  
    1.  Controller B IP address  
    1.  User name of controller  
    1.  Password for controller user  
1.  Run auto-deploy-cortx script:  
    ```
    Usage:  
    auto-deploy-cortx { -s <node-2 hostname> -p <node-2 password>  
                      -C <cluster-ip> -V <management VIP>  
                      -t <target build url for CORTX>  
                      [Optional Arguments] }  
    Optional Arguments:  
        -n  <NETWORK IF>    Public n/w interface name (default enp175s0f0)  
        -N  <NETWORK IF>    Private n/w interface name (default enp175s0f1).  
                            Network interface for direct connect.  
        -i  <IP ADDRESS>    IP address for public n/w interface name on node-1.  
                            This IP will be assigned to the n/w interface  
                            provided for -n option.  
                            Omit this option if ip is already set by DHCP  
        -I  <IP ADDRESS>    IP address for public n/w interface name on node-2,  
                            This IP will be assigned to the n/w interface name  
                            provided for -N option.  
                            Omit this option if ip is already set by DHCP.  
        -A  <IP ADDRESS>    IP address of controller A (default 10.0.0.2)
        -B  <IP ADDRESS>    IP address of controller B (default 10.0.0.3)  
        -U  <USER NAME>     User for controller (default 'manage')  
        -P  <PASSWORD>      Password for controller (default 'passwd')  
      --b1  <BMC USER>      BMC User for Node-1. Default ADMIN
      --m1  <BMC PASSWORD>  BMC Password for Node-1. Default adminBMC!
      --b2  <BMC USER>      BMC User for Node-2. Default ADMIN
      --m2  <BMC PASSWORD>  BMC Password for Node-2. Default adminBMC!

    ```
    So, -s, -p, -C, -V & -t options are mandetaory. Rest of the options can be skipped depending upon the hardware and default values in cluster.sls and storage_enclosure.sls pillars.  

    **Run auto-deploy.**  
    e.g. for seconday node as sm28-r22.pun.seagate.com, password seagate, cluster ip 172.19.222.27, mgmt vip 10.230.215.45, public network interface name as enp216s0f0, private network interface name enp216sof1, ip address of public network interface (enp216s0f0) is 172.19.22.27, ip address of public network interface (enp216s0f1) as 172.19.22.28, IP addresses of controller A & B as 10.230.10.2, 10.230.10.3 respectively, controller user name as 'manage' and password as '!manage' run following command to install CORTX build no 1846.  

    $ `auto-deploy -s sm27-r22.pun.seagate.com -p 'seagate' -C 172.19.222.27 -V 10.230.215.45 -n enp216s0f0 -N enp216s0f1 -i 172.19.22.27 -I 172.19.22.28 -A 10.230.10.2 -B 10.230.10.3 -U manage -P 'Seagate123$' --b1 ADMIN --m1 ADSEFGRE --b2 ADMIN --m2 HYEQLPIZ -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1846/`    

    **Note:** As BMC credentials for PUNE systems are different, you need use optional parameter for password (--m1,--m2). See auto-deploy-cortx help.

    This will do following  
    - Install cortx-prvsnrr-cli rpms on both nodes  
    - run setup-provisioner  
    - configure pillar values provided as input to the script  
    - run deploy-cortx.  

    Since the script might take some time to finish the logs can be checked at `/var/log/seagate/provisioner/auto-deploy-cortx.log` to monitor the progress separately.  

1.  Check the corosync-pacemake cluster status using `pcs cluster status` command:  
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
      
1.  Check cortx cluster status in detail with all the services listed using `pcs status`    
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
    **NOTE:** You may want to check [Known Issue #4](Known-issues-for-deploy-cortx#known-issue-4)  

1.  If above output is seen as part of `pcs` commands mentioned in steps 5 & 6 the Cortx cluster is configured successfully.  
