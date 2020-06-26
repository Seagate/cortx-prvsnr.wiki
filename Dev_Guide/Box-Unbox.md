[[_TOC_]]

# Boxing-Unboxing-SW_Update-Factory Install  

## Boxing  

### Pre-requisites 

1.  Factory setup complete and successful 
1.  Sanity tests executed and successful 
1.  System in healthy state (No failover has happened, and services are functioning as desired) 

### Boxing Procedure  

1.  Health-check: if HA cluster is healthy and no failover has occurred [Manual]  
1.  Collect system-wide support bundle [Manual]  
1.  Execute unboxing script as root user:  
    $ /opt/seagate/eos-prvsnr/cli/factory_ops/boxing/init  
    This script essentially does:  
    1.  Put the HA (High Availability) cluster into maintenance mode  
        $ `hctl node maintenance --all`  
    1.  Stop HA cluster  
        $ `pcs cluster stop –all`  
    1.  Stop and teardown RabbitMQ cluster  
    1.  Ensure Lnet service is in dead state  
    1.  Backup files  
        1.  */etc/multipath/bindings*  
        1.  */etc/multipath.conf* 
    1.  Create temporary user for unboxing (**cortxub**)  
        <span style="color:red">Ensure the user information displayed is correctly captured and noted in safe place</span>   
    1.  ~~Unmount /var/mero and SWAP?~~  
        1.  ~~Cleanup /tmp~~  
        1.  ~~Cleanup /var/log?~~  
    1.  Create boxing flag file on primary node (ensures user executes unboxing script on primary node only): 
        */opt/seagate/cortx/provisioner/generated_config/boxed*  
    1.  Power-off storage node controllers (Currentlty set to reset the controllers rather than shutdown, due to lab access restrictions) 
    1.  Power off node-2 & node-1 
 
## Unboxing  

### Pre-requisites 

1.  Ensure procedure in Cortx Lyve Drive Rack Edge: PreBoarding requirements  has been followed and networking is configured 

    #### Check if IP addresses for public data interface (enpXXXs0f0) are assigned by DHCP.  
    Run following command (on both nodes) to check:
    ```
    [root@sm10-r20 ~]# ip -o addr | grep enp | grep f0
    3: enp175s0f0    inet6 fe80::1e34:daff:fe52:21b8/64 scope link \       valid_lft forever preferred_lft forever
    [root@sm10-r20 ~]# 
    ```
    **NOTE:** In above example the IP address is not assigned.    

1.  Keep following checklist handy before running unboxing command:  
    [] Management network VIP  
    [] Data network VIP   
    IP addresses for public data interface are **NOT assigned by DHCP**
    [] IP address of public data network interface for server A  
    [] IP address of public data network interface for server B

   
### Unboxing Procedure 

1.  Use the temporary user generated during boxing to log into node-1 (primary node)  
1.  Update user password  
1.  Sudo as root user  
    $ `sudo su`  
1.  Execute unboxing script as root user: 

    If public data network interfaces are already assigned the static ip addresses (check prerequisite step)   
        $ `/opt/seagate/eos-prvsnr/cli/factory_ops/unboxing/init -C <Data network VIP> -M <Management Network VIP>`  

    If public data network interfaces are already assigned the static ip addresses (check prerequisite step)   
        $ `/opt/seagate/eos-prvsnr/cli/factory_ops/unboxing/init -C <Data network VIP> -M <Management Network VIP> --Ia <public data network ip for server A> --Ib <public data network ip for server B>`  

    
    This script essentially does: 
    1.  Verify the IPs and hostnames have been acquired by the nodes by accessing the nodes  
    1.  Check boxing flag file and go ahead only if boxed file is present 
/opt/seagate/cortx/provisioner/generated_config/boxed 
    1.  Check if IP is available on management network interface on node. 
    1.  Check if hostname is available on node. Wait till node gets a hostname. 
    1.  Ping across nodes over direct network to check connectivity and fetch peer hostname.  
        Wait till success.  
        From node-1 
        $ `ping -c1 -Ienp175s0f1 eosnode-2`  
        From node-2 
        $ `ping -c1 -Ienp175s0f1 eosnode-1`  
    1.  Updates /root/.ssh/config file  
    1.  Update Salt minion files [/etc/salt/minion] on both nodes  
    1.  Update cluster.sls with hostnames obtained for node-1 and node-2  
    1.  Update cluster.sls with Management VIP and Data network VIP  
    1.  Update cluster.sls with static Public data network interface IPs (if they are provided with --Ia and --Ib options).  
    1.  Update cluster.sls with BMC IP addresses  
    1.  Apply config for 
        1.  S3server 
        1.  CSM 
    1.  ~~Run salt formula for corosync-pacemaker setup on node-1~~  
        ~~$ `salt “eosnode-1” state.apply components.ha.corosync-pacemaker.config.base`~~  
    1.  Start HA cluster 
        $ pcs cluster start --all 
    1.  Bring HA cluster out of maintenance mode 
        $ `hctl node unmaintenance --all`  
    1.  Configure data network VIP  
        1.  ~~Run salt formula for configuring Data network VIP~~  
        ~~$ `salt “*” state.apply components.ha.corosync-pacemaker.config.cluster_ip`~~      
    1.  Configure management network VIP  
        1.  ~~Run salt formula for configuring management network VIP~~  
        ~~$ `salt “*” state.apply components.ha.corosync-pacemaker.config.mgmt_vip`~~      
    1.  Configure Cluster fencing with Stonith   
        ~~Run salt formula for Stonith fencing on both nodes~~  
        ~~$ `salt “*” state.apply components.ha.corosync-pacemaker.config.stonith`~~   
    1.  Lock temporary user: cortxub 
    1.  Remove flag file after user confirms: 
        */opt/seagate/cortx/provisioner/generated_config/boxed*  

1.  At the end of unboxing the command waits for the confirmation from user.    
    ```
    **********************************************************   
    Please validate the following:   
      1. Check if all IP addresses have been assigned [run: ip a]   
      2. Check if system has been assigned a hostname [run: hostname -f]   
      3. Check HA cluster is up [run: pcs status].   
      All resources should show as started. Check for fails.]  
    **********************************************************"    
    Does Unboxing look good (y/n)?  
    ```
    Before confirming y or n check the unboxing is successful by running following commands:   
    $ `ip -o addr`  
      Check if all the IPs are assigned as expected.  
    $ `hostname -f`  
      Check if hostnames are as expected.  
    $ `pcs status`  
      Check if all services are listed as Started.  
1.  Put y if everything looks good, this will end the unboxing command with following message:  
    ```
    *************************SUCCESS!!********************************
    The system is ready for use.
    User cortxub has been locked and can no longer be used for login.
    ******************************************************************
    ```  

1.  In case any services are shown as stopped as part of `pcs status` output.        
    e.g.  Cluster_IP resource might be in `stopped` state after unboxing, try to refresh the resource.
    ```
    Clone Set: ClusterIP-clone [ClusterIP] (unique)
     ClusterIP:0        (ocf::heartbeat:IPaddr2):       Stopped
     ClusterIP:1        (ocf::heartbeat:IPaddr2):       Stopped

    ```
    If above output is seen then refresh ClusterIP resource using following command from server A.  
    ``` 
    $ sudo pcs resource refresh ClusterIP:0
      Cleaned up ClusterIP:0 on srvnode-2
      Cleaned up ClusterIP:0 on srvnode-1
      Cleaned up ClusterIP:1 on srvnode-2 
      Cleaned up ClusterIP:1 on srvnode-1
      Waiting for 4 replies from the CRMd.... OK
    $ sudo pcs resource refresh ClusterIP:1
      Cleaned up ClusterIP:0 on srvnode-2
      Cleaned up ClusterIP:0 on srvnode-1 
      Cleaned up ClusterIP:1 on srvnode-2
      Cleaned up ClusterIP:1 on srvnode-1
      Waiting for 4 replies from the CRMd.... OK
    ```
    Check if the ClusterIP resources are started now:  
    ```
    $ sudo pcs status | grep ClusterIP  
      Clone Set: ClusterIP-clone [ClusterIP] (unique)
         ClusterIP:0        (ocf::heartbeat:IPaddr2):       Started  
         ClusterIP:1        (ocf::heartbeat:IPaddr2):       Started  
    ```
1.  If any resources are listed under `Failed resource Actions` as part of pcs status output:   
    **NOTE:** It's normal if some resources are listed under Failed resource Actions section, it happens when cluster is reconfigured/restarted.  
    Run following command to cleanup the Failed resource Actions

    $ `sudo pcs resource cleanup`  

    Check pcs status again to confirm that the resources are cleaned up from Failed resource Action section.

1.  The system is now ready for CSM on-boarding  
