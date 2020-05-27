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

### Unboxing Procedure 

1.  Use the temporary user generated during boxing to log into node-1 (primary node)  
1.  Update user password  
1.  Sudo as root user  
    $ `sudo su`  
1.  Execute unboxing script as root user: 
    $ `/opt/seagate/eos-prvsnr/cli/factory_ops/unboxing/init`  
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
    1.  Recover (i.e. re-provision RabbitMQ) on both nodes 
    1.  Apply config for 
        1.  S3server 
        1.  CSM 
    1.  ~~Run salt formula for corosync-pacemaker setup on node-1~~  
        ~~$ `salt “eosnode-1” state.apply components.ha.corosync-pacemaker.config.base`~~  
    1.  Start HA cluster 
        $ pcs cluster start --all 
    1.  Bring HA cluster out of maintenance mode 
        $ `hctl node unmaintenance --all`  
    1.  Execute common config for SSPL 
    1.  Lock temporary user: cortxub 
    1.  Remove flag file after user confirms: 
        */opt/seagate/cortx/provisioner/generated_config/boxed*  
1.  Health-check: if HA cluster is healthy and no failover has occurred [Manual] 
    $ `pcs status`  
1.  The system is now ready for CSM on-boarding  
