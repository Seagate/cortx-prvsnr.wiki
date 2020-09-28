# Auto-Deploy - Provisioner-CLI-Commands
[Auto-Deploy - Provisioner-CLI-Commands](Auto-Deploy---Provisioner-CLI-Commands)

# Setup Cluster - Provisioner CLI Commands

`setup_cluster` CLI command will setup Salt and Provisioner on the nodes.
Salt configuration will have multi-master support to recover/replace a node, if failed. 

# Before You Start  
Checklist:
  - [ ]  Do you have the right Management VIP for the setup?  
  - [ ]  Do you have the right Cluster IP for the setup?  
  - [ ]  Do you see the LUNs on execution of this command: lsblk -S?  
  - [ ]  Do both the systems on your setup have valid hostnames, are the hostnames accessible: ping <hostname>?  
  - [ ]  Do you have valid Username/Password for BMC on both server nodes? Have you tested them?  
  - [ ]  Do you have IPs for both storage controllers? (for inband these should be 10.0.0.2 & 10.0.0.3)?  
  - [ ]  Do you have the username and password for the controllers?  
  - [ ]  Have you checked if the controllers are accessible with the data that your have collected?  
  - [ ]  ssh <controller_username>@<controller_a_ip> (use controller password)  
  - [ ]  ssh <controller_username>@<controller_b_ip> (use controller password)  

# Steps: Setup Cluster:  

1.  Run **cortx-prereqs** script on both nodes  
    For **main** branch  
    ```
    curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/main/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr
    ```

    For **cortx-1.0** branch  
    ```
    curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/cortx-1.0/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr
    ```

1.  If deploying on a HW setup with mellanox cards, check if the drivers are installed:  
    ```
    [root@sm27-r22 lsiutil]# rpm -qa|grep mlnx
        libibverbs-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        libmlx5-41mlnx1-OFED.4.7.0.3.3.47329.x86_64
        libmlx4-41mlnx1-OFED.4.7.3.0.3.47329.x86_64
        ibsim-0.7mlnx1-0.11.g85c342b.47329.x86_64
        mlnx-ofa_kernel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        kmod-knem-1.1.3.90mlnx1-OFED.4.7.2.0.7.1.gec1f2f8.rhel7u7.x86_64
        kmod-kernel-mft-mlnx-4.13.3-1.rhel7u7.x86_64
        mlnx-fw-updater-4.7-3.2.9.0.x86_64
        dapl-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        libibverbs-devel-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        librxe-41mlnx1-OFED.4.4.2.4.6.47329.x86_64
        librxe-devel-static-41mlnx1-OFED.4.4.2.4.6.47329.x86_64
        librdmacm-devel-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        dapl-devel-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        libmlx5-devel-41mlnx1-OFED.4.7.0.3.3.47329.x86_64
        ibacm-41mlnx1-OFED.4.3.3.0.0.47329.x86_64
        libibverbs-devel-static-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        kmod-mlnx-ofa_kernel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        mlnx-ofa_kernel-devel-4.7-OFED.4.7.3.2.9.1.g457f064.rhel7u7.x86_64
        knem-1.1.3.90mlnx1-OFED.4.7.2.0.7.1.gec1f2f8.rhel7u7.x86_64
        librdmacm-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        libibcm-41mlnx1-OFED.4.1.0.1.0.47329.x86_64
        libmlx4-devel-41mlnx1-OFED.4.7.3.0.3.47329.x86_64
        libibcm-devel-41mlnx1-OFED.4.1.0.1.0.47329.x86_64
        dapl-utils-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        librdmacm-utils-41mlnx1-OFED.4.7.3.0.6.47329.x86_64
        srptools-41mlnx1-5.47329.x86_64
        libibverbs-utils-41mlnx1-OFED.4.7.0.0.2.47329.x86_64
        mlnx-ethtool-5.1-1.47329.x86_64
        dapl-devel-static-2.1.10mlnx-OFED.3.4.2.1.0.47329.x86_64
        mlnx-iproute2-5.2.0-1.47329.x86_64
        mlnx-ofed-all-4.7-3.2.9.0.rhel7.7.noarch
    ```

1.  Identify primary node and run below commands on primary node

    1.  Install provisioner api  
        Ensure Python3.6 is installed  
        ```  
        yum install -y python3 git
        ```

        **For M5 testing**:
        ```
        mkdir -p /root/projects; cd /root/projects
        git clone --branch pre-cortx-1.0 https://github.com/Seagate/cortx-prvsnr.git; cd cortx-prvsnr
        pip3 install -U ./api/python
        ```

        ~~For latest **main** branch:~~  
        ~~`pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@main#subdirectory=api/python`~~  

        ~~For latest **cortx-1.0** branch:~~  
        ~~`pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@cortx-1.0#subdirectory=api/python`~~    

    1.  Verify provisioner version (0.26.0 and above)
        ```
        $ provisioner --version
        ```
    
    1.  Copy config.ini file to some location:   
        
        Create a INI file `~/config.ini` as below  
        ```
        vi ~/config.ini
        ```
        Contents:  
        ```
        [cluster]
        cluster_ip=172.19.10.10
        mgmt_vip=10.10.10.11

        [storage_enclosure]
        type=RBOD
        controller.primary_mc.ip=10.0.0.1
        controller.secondary_mc.ip=10.0.0.2
        controller.user=manage
        controller.secret='!manage'

        [srvnode-1]
        hostname=srvnodes-1.localhost
        network.data_nw.public_ip_addr=172.19.0.21
        network.data_nw.iface=enp175s0f0, enp175s0f1
        bmc.user=ADMIN
        bmc.secret='adminBMC!'

        [srvnode-2]
        hostname=srvnodes-2.localhost
        network.data_nw.public_ip_addr=172.19.0.21
        network.data_nw.iface=enp175s0f0, enp175s0f1
        bmc.secret='adminBMC!'
        bmc.user=ADMIN

        [srvnode-3]
        hostname=srvnodes-3.localhost
        network.data_nw.public_ip_addr=172.19.0.22
        network.data_nw.iface=enp175s0f0, enp175s0f1
        bmc.secret='adminBMC!'
        bmc.user=ADMIN
        ```
        **Optional input** : `primary_data_ip , secondary_data_ip` remaining data from config.ini is mandatory.

    1.  Run setup_cluster provisioner cli command
        ```
        provisioner setup_cluster --console-formatter human \  
          --logfile --logfile-filename ./setup.log \  
          --srvnode1 <fqdn1/hostname> --srvnode2 <fqdn2/hostname> \  
          --config-path ~/config.ini --ha  
        ```

        Below are some advanced options:

        1.  [**Recommended**] --target-build: Specify build to use for setup. Default is last_successful. 
            E.g.: 
            ```
            provisioner setup_cluster --logfile --logfile-filename ./setup.log \  
              --source local --local-repo ~/projects/cortx-prvsnr \
              --srvnode1 fqdn1/hostname --srvnode2 fqdn2/hostname \  
              --config-path ~/config.ini --ha \  
              --target-build http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/custom-build-<#>/
            ```

            
            ~~`provisioner setup_cluster --logfile --logfile-filename ./setup.log \  
              --srvnode1 fqdn1/hostname --srvnode2 fqdn2/hostname \  
              --config-path ~/config.ini --ha \  
              --iso-cortx <path to cortx-1.0 ISO> \
              --iso-cortx-deps <path to cortx-prereq ISO>`~~ 


        1.  --update: Update current configuration. 

        1.  --local-repo: Cloned repository path.  
        (Specify if `local repo is undefined` error occurs)

    1.  Once setup_cluster command is executed successfully, verify salt master setup on both nodes (setup verification checklist)
        ```
        salt '*' test.ping  
        salt "*" service.stop puppet
        salt "*" service.disable puppet
        salt '*' pillar.get release  
        salt '*' grains.get node_id  
        salt '*' grains.get cluster_id  
        salt '*' grains.get roles  
        ```

        NOTE: If you have used `--config-path` in command skip step: 7 (below step)  
    1.  ~~If you have **not** passed `--config-path` param in command only then proceed, else skip this step  
      Update below fields in /opt/seagate/cortx/provisioner/cluster.sls  
        cluster IP:~~  
        ~~`provisioner pillar_set cluster/cluster_ip \"CLUSTER_IP\"`~~  

        ~~mgmt_vip:~~  
        ~~`provisioner pillar_set cluster/mgmt_vip \"MGMT_IP\"`~~  

        ~~bmc:~~  
        ~~`provisioner pillar_set cluster/srvnode-1/bmc/secret \"BMC_SECRET\"`~~  
        ~~`provisioner pillar_set cluster/srvnode-1/bmc/user \"BMC_USER\"`~~  
        ~~`provisioner pillar_set cluster/srvnode-2/bmc/secret \"BMC_SECRET\"`~~  
        ~~`provisioner pillar_set cluster/srvnode-2/bmc/user \"BMC_USER\"`~~  

        ~~data interface:~~  
        ~~`provisioner pillar_set cluster/srvnode-1/network/data_nw/iface [\"FIRST_DATA_INTERFACE\",\"SECOND_DATA_INTERFACE\"]`~~  
        ~~`provisioner pillar_set cluster/srvnode-2/network/data_nw/iface [\"FIRST_DATA_INTERFACE\",\"SECOND_DATA_INTERFACE\"]`~~  

        ~~data interface ip:~~  
        ~~`provisioner pillar_set cluster/srvnode-1/network/data_nw/ipaddr \"DATA_NW_IP\"`~~  
        ~~`provisioner pillar_set cluster/srvnode-2/network/data_nw/ipaddr \"DATA_NW_IP\"`~~  
          
        ~~Update below fields in storage_enclosure.sls~~
        ~~primary ip:~~  
        ~~`provisioner pillar_set storage_enclosure/controller/primary_mc/ip \"PRIMARY_MC_IP\"`~~  
        ~~secondary ip:~~  
        ~~`provisioner pillar_set storage_enclosure/controller/secondary_mc/ip \"SECONDARY_MC_IP\"`~~  
        controller secret key :~~  
        ~~`provisioner pillar_set storage_enclosure/controller/secret \"CONROLLER_SECRET\"`~~  

        ~~controller user name:~~  
        ~~`provisioner pillar_set storage_enclosure/controller/user \"CONTROLLER_USERNAME\"`~~  
        
    1.  Run deploy command to deploy cortx software stack:  
      `/opt/seagate/cortx/provisioner/cli/src/deploy -v`


## Known issues:  
1.  Known Issue 19: [Known Issue 19: LVM issue - auto-deploy fails during provisioning of storage component (EOS-12289)](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged)  
**NOTE:** Only local repo option is supported for provisioner installation, rpm's are not yet supported.

1.  Pillar data changes after node reboot
Reason: GlusterFS service doesn't automatically start after node reboot.
Solution: Restart Gluster services and re-mount shared volumes:
```
salt "*" service.start glusterd.service
salt "*" service.start glusterfsd.service
salt "*" service.start glusterfssharedstorage.service
salt "*" cmd.run "mount -a"
salt "*" saltutil.refresh_pillar
```

# Node Replacement  

**replace_node** CLI command helps to recover/replace node from failed state 

## Prerequisites: 
1.  At least one node must be in healthy state (salt master should be running)

## Steps: Run Replace Node
Refer Wiki: [Node-Replacement](Node-Replacement)