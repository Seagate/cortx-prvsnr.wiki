# Auto deploy on dual nodes  
Setup guide to deploy 2-node Cortx cluster on hardware using automated command.  

NOTE: This method is deprecated, please use these steps: [Auto-Deploy-Provisioner-CLI-Commands](Auto-Deploy-Provisioner-CLI-Commands).

# Note  
```
[root@sm11-r21 ~]# lsblk | grep srvnode
  ├─vg_metadata_srvnode--2-lv_main_swap    253:2    0   2.8T  0 lvm
  └─vg_metadata_srvnode--2-lv_raw_metadata 253:3    0   2.7T  0 lvm
  ├─vg_metadata_srvnode--1-lv_main_swap    253:4    0   2.8T  0 lvm
  └─vg_metadata_srvnode--1-lv_raw_metadata 253:5    0   2.7T  0 lvm

If it shows less then 5TB the build will not work.  
```

### Follow this before re-imaging system.. [ CHECK THIS "Known Issue 19: LVM issue" ]
https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged  

### Steps for Enabling In-band [Not for Beta builds]  
https://github.com/Seagate/cortx-prvsnr/wiki/In-band-Setup

### Steps to Deploy Dual Node Cluster  
1.  Ensure all [Prerequisites](https://github.com/Seagate/cortx-prvsnr/wiki/QuickStart-Guide#prerequisites) are followed.  
1.  In order to run end to end auto deployment script successfully the systems need to be in **clean state**   
    * Ensure both the nodes are either:  
      - freshly imaged  
      OR  
      - Cleanly teared down using ./destroy-cortx scirpt with --remove-prvsnr option.  
        - Check teardown steps [Teardown-Guide](https://github.com/Seagate/cortx-prvsnr/wiki/Teardown-Guide)  
1.  Download the auto-deploy-script on primary node:  
    For deploying Release branch build:  
    $ `curl "https://raw.githubusercontent.com/Seagate/cortx-prvsnr/release/cli/src/auto-deploy?token=APVYY2PZEFTWXPP2OHD74TC7DHDCW" -o auto-deploy; chmod a+x auto-deploy`  
    For deploying Cortx-Beta branch build:  
    $ `curl "https://raw.githubusercontent.com/Seagate/cortx-prvsnr/Cortx-v1.0.0_Beta/cli/src/auto-deploy-eos?token=APVYY2PY55A5LAXDTDP5NDC7BVTLM" -o auto-deploy; chmod a+x auto-deploy`  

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

1.  Run `cortx-prereqs.sh` script:
    ```
    Usage:
         ./cortx-prereqs.sh [-t <target build url>] [--disable-sub-mgr] [-h|--help]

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


    ```
    `-t` option should be used to provide a path to a hosted ISOs (i.e., available over `http://`) in case internal Seagate's yum repos are not accessible.

    For example, the address of the web server hosting the ISOs is `10.10.10.10` and the `base_url` is `/sgt/cortx`.
    In this case, the `cortx-prereqs.sh` will look like this:

    ```
    cortx-prereqs.sh -t http://10.10.10.10/sgt/cortx
    ```

    **Note:** You don't need to specify the exact path to each directory (rhel7.7, 3rd_party, cortx_iso), only base_url is required. However, on the web-server side, the following should be done:

    * Inside web-server's root, the following directories should be created (assuming `sgt/cortx` in this example):

    ```
    sgt/cortx/rhel7.7
    sgt/cortx/3rd_party
    sgt/cortx/cortx_iso
    ```

    * The respective ISO files should be loopback-mounted to these directories
    * The web-server's configuration should be set to export these directories over `http`

    **Note:** `file://` structure is NOT currently supported.

    Refer to this document - [Cortx-Deployment-with-custom-url-(Hosted-ISO)](https://github.com/Seagate/cortx-prvsnr/wiki/Cortx-Deployment-with-custom-url-(Hosted-ISO)) - to read more about using provisioner with the hosted ISOs (common in non-Seagate environments).

1.  Run `auto-deploy` script:  
    ```
    Usage:  
    auto-deploy { -s <node-2 hostname> -p <node-2 password>  
                      -C <cluster-ip> -V <management VIP>  
                      -t <target build url for CORTX>  
                      [Optional Arguments] }  
    Required Arguments:
        -s <node-2 hostname>  If using 2 node cluster, the fqdn of second node
        -p <node-2 password>  If using 2 node cluster, the root password of second node
        -C <cluster-ip>       Shared static virtual IP for Public Data network
        -V <management VIP>   Shared static virtual IP for Public Management network

    Optional Arguments:  
        -n  <NETWORK IF>      Public n/w interface name (default enp175s0f0) [Check using command `ip a`]  
        -N  <NETWORK IF>      Private n/w interface name (default enp175s0f1).  
                              Network interface for direct connect.  [Check using command `ip a`]  
        --b1  <BMC USER>      BMC User for Node-1. Default ADMIN
        --m1  <BMC PASSWORD>  BMC Password for Node-1. Default
        --b2  <BMC USER>      BMC User for Node-2. Default ADMIN
        --m2  <BMC PASSWORD>  BMC Password for Node-2. Default
        -i  <IP ADDRESS>      IP address for public n/w interface name on node-1.  
                              This IP will be assigned to the n/w interface  
                              provided for -n option.  
                              Omit this option if ip is already set by DHCP  
                              [Don't use this option for LCO Lab HW and VMs]
        -I  <IP ADDRESS>      IP address for public n/w interface name on node-2,  
                              This IP will be assigned to the n/w interface name  
                              provided for -N option.  
                              [Don't use this option for LCO Lab HW and VMs]
                              Omit this option if ip is already set by DHCP.  
        -A  <IP ADDRESS>      IP address of controller A (default 10.0.0.2)
        -B  <IP ADDRESS>      IP address of controller B (default 10.0.0.3)  
        -U  <USER NAME>       User for controller (default 'manage')  
        -P  <PASSWORD>        Password for controller (default 'passwd')  
    ```
    So, -s, -p, -C, -V & -t options are mandetaory. Rest of the options can be skipped depending upon the hardware and default values in cluster.sls and storage_enclosure.sls pillars.  

    **Run auto-deploy.**  
    e.g. for seconday node as **<FQDN_node_2>**, password seagate, cluster ip 172.19.222.27, mgmt vip 10.230.215.45, public network interface name as enp216s0f0, private network interface name enp216sof1, ip address of public network interface (enp216s0f0) is 172.19.22.27, ip address of public network interface (enp216s0f1) as 172.19.22.28, IP addresses of controller A & B as 10.230.10.2, 10.230.10.3 respectively, controller user name as 'manage' and password as '!manage' run following command to install CORTX build no 1846.  

    $ `auto-deploy -s **<FQDN_node_1>** -p 'seagate' -C 172.19.222.27 -V 10.230.215.45 -n enp216s0f0 -N enp216s0f1 -i 172.19.22.27 -I 172.19.22.28 -A 10.230.10.2 -B 10.230.10.3 -U manage -P 'Seagate123$' --b1 ADMIN --m1 ADSEFGRE --b2 ADMIN --m2 HYEQLPIZ -t http://cortx-storage.mero.colo.seagate.com/releases/cortx/github/master/rhel-7.7.1908/2628/prod/`    

    **Note:** As BMC credentials for PUNE systems are different, you need use optional parameter for password (--m1,--m2). See auto-deploy-cortx help.

    This will do following  
    - Install cortx-prvsnrr-cli rpms on both nodes  
    - run setup-provisioner  
    - configure pillar values provided as input to the script  
    - run deploy-cortx.  

    Since the script might take some time to finish the logs can be checked at `/var/log/seagate/provisioner/auto-deploy-cortx.log` to monitor the progress separately.  

1.  Check the corosync-pacemaker cluster status using `pcs cluster status` command:  
     ```
      $ pcs cluster status  
      Cluster Status:
        Stack: corosync
        Current DC: **<FQDN_node_1>** (version 1.1.20-5.el7-3c4c782f70) - partition with quorum
        Last updated: Mon Mar 16 15:06:24 2020
        Last change: Mon Mar 16 09:34:37 2020 by root via cibadmin on **<FQDN_node_1>**
        2 nodes configured
        54 resources configured

     PCSD Status:
       **<FQDN_node_1>**: Online
       **<FQDN_node_2>**: Online
     ```
      
1.  Check cortx cluster status in detail with all the services listed using `pcs status`    
    ```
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

    ```
    **NOTE:** You may want to check [Known Issue #4](Known-issues-for-deploy-cortx#known-issue-4)  

1.  If above output is seen as part of `pcs` commands mentioned in steps 5 & 6 the Cortx cluster is configured successfully.  
